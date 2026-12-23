---
title: Goならわかるシステムプログラミングを読んでみた
date: 2027-01-10
draft: true
tags: ["Go", "Low-level programming"]
---

# 目次

# デバッガーを使う
VSCodeでGoのデバッグを行うためには、まずVSCodeにGo拡張機能をインストールする必要があります。次に、デバッグ構成を設定し、ブレークポイントを設定してコードを実行することで、変数の値や関数の呼び出し順序などを確認できます。


# Println()の仕組み
fmt.Printlnは、標準出力に文字列を出力するための関数です。内部的には、os.Stdoutという標準出力のファイルディスクリプタに対して書き込みを行っています。
```fmt/print.go
func Println(a ...any) (n int, err error) {
    return Fprintln(os.Stdout, a...)
}
```
Fprintlnは、指定されたio.Writerに対して書き込みを行う関数です。os.Stdoutは、標準出力のio.Writerとして機能します。
```fmt/print.go
func Fprintln(w io.Writer, a ...any) (n int, err error) {
    p := newPrinter()
    p.doPrintln(a)
    n, err = w.Write(p.buf)
    p.free()
    return
}
```
ここでは、newPrinter()でプリンタを作成し、doPrintln(a)で引数をフォーマットしてバッファに書き込みます。
w.Write()をステップインしてみます。

```os/file.go
func (f *File) Write(b []byte) (n int, err error) {
    if err := f.checkValid(); err != nil {
        return 0, err
    }
    n, e := f.write(b)
    if e < 0 {
        //(省略)
```
f.write(b)のwrite()は非公開メソッドを呼んでいます。この部分をステップインしてみます。

```os/file_unix.go
func (f *File) write(b []byte) (n int, err error) {
    n, err = f.pfd.Write(b)
    runtime.KeepAlive(f)
    return n, err
}
```
構造体fのpfdフィールドは、*poll.FD型です。poll.FD型は、ファイルディスクリプタを管理するための構造体です。pfd.Write(b)をステップインしてみます。

```internal/poll/fd_unix.go
func (fd *FD) Write(b []byte) (n int, err error) {
    if err := fd.writeLock(); err != nil {
        return 0, err
    }
    defer fd.writeUnlock()
    n, err = fd.pfd.Write(b)
    return n, err
    // (省略)
}
```
fd.pfdは、poll.FDの内部で使用されるファイルディスクリプタを表す構造体です。pfd.Write(b)をステップインしてみます。
```internal/poll/fd_unix.go
func (fd *FD) Write(p []byte) (int, error) {
    // (省略)
    var nn int
    for {
        max := len(b)
        if fd.IsStream && max-nn > maxRW {
            max = nn + maxRW
        }
        n, err := ignoringEINTRIO(syscall.Write, fd.Sysfd, p[nn:max])
        // (省略)
        if err != nil {
            return nn, err
        }
        // (省略)
    }
}
```
forループ内で、syscall.Writeを呼び出しています。syscall.Writeは、低レベルのシステムコールを呼び出すための関数です。ここで、fd.Sysfdは、ファイルディスクリプタの整数値を表します。
```syscall/syscall_unix.go
func Write(fd int, p []byte) (n int, err error) {
    n, _, e1 := Syscall(SYS_WRITE, uintptr(fd), uintptr(unsafe.Pointer(&p[0])), uintptr(len(p)))
    if e1 != 0 {
        err = e1
    }
    return
}
```
Syscall関数は、指定されたシステムコールを呼び出すための関数です。SYS_WRITEは、書き込みを行うためのシステムコール番号です。uintptr(fd)は、ファイルディスクリプタをuintptr型に変換しています。uintptr(unsafe.Pointer(&p[0]))は、バイトスライスの先頭アドレスをuintptr型に変換しています。uintptr(len(p))は、バイトスライスの長さをuintptr型に変換しています。これらの引数をSyscall関数に渡すことで、低レベルの書き込み操作が行われます。 
