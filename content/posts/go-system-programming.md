---
title: Goならわかるシステムプログラミングを読んでみた
date: 2027-01-10
draft: true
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

