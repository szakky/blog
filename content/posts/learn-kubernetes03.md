---
kubernetesに入門してみた 実践編
date: 2026-12-20
draft: false
tags: ["kubernetes"]
---

# 目次

# Podの作成
```myapp.yaml
apiVersion: v1
kind: Pod
metadata:
  name: myapp
spec:
    containers:
    - name: hello-server
      image: blux2/hello-server:1.0
      ports:
      - containerPort: 8080
```

マニフェスト(.yaml)ファイルを作成したら、kubectlコマンドでPodを作成します。

```bash
$ kubectl apply -f myapp.yaml
pod/myapp created
```
`pod/myapp created`と表示されれば、Podの作成は成功です。
kubetctl get podsコマンドでPodの状態を確認してみましょう。

```bash
$ kubectl get pods
NAME      READY   STATUS    RESTARTS   AGE
myapp     1/1     Running   0          10s
```
STATUSがRunningになっていれば、Podは正常に起動しています。
作成してからすぐに確認コマンドを入力すると、ContainerCreatingと表示される場合があります。これは、Podの作成が完了する前に確認コマンドを実行したためです。少し時間を置いてから再度確認してみましょう。

## トラブルシューティング
1. PodのSTATUSの状態を確認する
Pending: kubernetesクラスタからはPodの作成要求は受け付けられたが、まだPodを起動するためのリソースが確保できていない状態です。リソース不足やノードの状態などを確認してみましょう。
Running: Podが正常に起動している状態です。
Completed: Podが正常に終了した状態です。Podのコンテナが終了している場合は、kubectl logsコマンドでログを確認してみましょう。
Unknown:
ErrImagePull: Imageの取得に失敗した状態です。kubectl describe podコマンドで詳細を確認してみましょう。
Error: コンテナが異常終了した状態です。kubectl describe podコマンドで詳細を確認してみましょう。
OOMKilled: コンテナがOut Of Memory(OOM)により強制終了された状態です。Podのリソース制限を確認してみましょう。
Terminating: Podが削除される途中の状態です。kubectl describe podコマンドで詳細を確認してみましょう。
2. kubectlコマンドを使う
`kubectl get`: 
- Podの状態を確認するコマンドです。Podの名前や状態、再起動回数などを確認できます。
- `--output(-o)`オプションを使うことで、出力形式を変更できます。例えば、`-o wide`を指定すると、以下のようにPodのIPアドレスやノード名などの詳細情報も表示されます。
```bash
$ kubectl get pods -o wide
NAME      READY   STATUS    RESTARTS   AGE   IP           NODE       NOMINATED NODE   READINESS GATES
myapp     1/1     Running   0          10s   10.244.0.5   node1     <none>           <none>
```
- jsonpathを使うことで、Podの情報をJSON形式で取得することもできます。例えば、PodのIPアドレスだけを取得したい場合は、以下のようにコマンドを実行します。
```bash
$ kubectl get pods -o jsonpath='{.items[*].status.podIP}'
```
- --vでkubectlの出力結果のログレベルを変更することができます。ログレベルを上げることで、より詳細な情報を取得することができます。

`kubectl describe`
kubectl getコマンドでPodの状態を確認しても、なぜその状態になっているのかはわかりません。そんな時は、kubectl describeコマンドを使ってPodの詳細情報を確認してみましょう。
```yaml
$ kubectl describe pod myapp
```
最後の方にある、Eventsの項目に、Podの状態が変化した理由が記録されています。例えば、以下のようなメッセージが表示される場合があります。
```
Warning  Failed     10s (x3 over 30s)  kubelet,  Failed to pull image "blux2/hello-server:1.0": rpc error: Unknown desc = failed to resolve image "blux2/hello-server:1.0": no such host
```
メッセージから、イメージの取得に失敗していることがわかります。イメージ名やタグが正しいか、ネットワークの設定が正しいかなどを確認してみましょう。
これらのEventesの内容は、トラブルシューティングの際に非常に役立ちます。Podが正常に起動しない場合は、まずkubectl describeコマンドで詳細情報を確認することをおすすめします。

`kubectl logs`
Podの状態がRunningになっているのに、アプリケーションが正常に動作していない場合は、kubectl logsコマンドでコンテナのログを確認してみましょう。コンテナの標準出力に出力されたログを確認することができます。例えば、以下のようにコマンドを実行します。
```bash
$ kubectl logs myapp
2026/12/20 12:00:00 Starging server on port 8080
```
`--container(-c)`オプションを使うことで、複数のコンテナがあるPodの特定のコンテナのログを確認することもできます。例えば、以下のようにコマンドを実行します。
```bash
$ kubectl logs myapp -c hello-server
2026/12/20 12:00:00 Starging server on port 8080
```
