---
title: Kubernetesに入門してみた 実践編
date: 2026-12-23
draft: false
tags: ["Kubernetes"]
---

## 目的
[前回](../learn-kubernetes02/)の「Kubernetesに入門してみた 基本的な概念編」では、Kubernetesの概要や基本的な概念について学びました。Pod、Service、Deploymentなどのリソースの役割や、Kubernetesクラスタの構成要素について理解しました。
今回は、実際にKubernetesクラスタ上でアプリケーションを動かしてみることで、Kubernetesの操作方法やトラブルシューティングの方法を学びます。

この記事では、以下の流れで進めます。

1. Podを作成して、状態を確認する
2. Podがうまく動かないときに、原因を調べるコマンドを使ってみる
3. 見つけた原因を、コマンドで直す
4. 日々の作業やデバッグを楽にするコツを紹介する

### 環境
クラスタには、Docker上にKubernetesクラスタを作れる[kind](https://kind.sigs.k8s.io/)を使っています。自分のPCだけで手軽にクラスタを作ったり壊したりできるので、学習用に向いています。

```bash
$ kind create cluster
$ kubectl get nodes
NAME                 STATUS   ROLES           AGE   VERSION
kind-control-plane   Ready    control-plane   1m    v1.xx.x
```

NodeのSTATUSが `Ready` になっていれば、クラスタの準備は完了です。

## Podの作成
### マニフェストを書く
Kubernetesでは、「どんなリソースを、どんな状態で動かしたいか」をYAML形式のファイルに書きます。このファイルを**マニフェスト**と呼びます。
まずは、Webサーバーのコンテナを1つ動かすPodのマニフェストを書いてみます。

```yaml
# myapp.yaml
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

それぞれの項目の意味は以下の通りです。

| 項目 | 意味 |
| --- | --- |
| `apiVersion` | 使用するKubernetes APIのバージョン。Podは `v1` |
| `kind` | 作成するリソースの種類。今回は `Pod` |
| `metadata.name` | Podの名前。kubectlで操作するときにこの名前を指定する |
| `spec.containers` | Podの中で動かすコンテナの一覧 |
| `name` | コンテナの名前 |
| `image` | 使用するコンテナイメージ（`イメージ名:タグ`） |
| `ports.containerPort` | コンテナが待ち受けるポート番号 |

### Podを作成して確認する
マニフェストファイルを作成したら、`kubectl apply` コマンドでPodを作成します。

```bash
$ kubectl apply -f myapp.yaml
pod/myapp created
```

`pod/myapp created` と表示されれば、Podの作成は成功です。
`kubectl get pods` コマンドでPodの状態を確認してみましょう。

```bash
$ kubectl get pods
NAME    READY   STATUS    RESTARTS   AGE
myapp   1/1     Running   0          10s
```

各列の意味は以下の通りです。

- **READY**: 起動完了しているコンテナ数 / Pod内のコンテナ数
- **STATUS**: Podの状態
- **RESTARTS**: コンテナが再起動した回数
- **AGE**: Podが作成されてからの経過時間

STATUSが `Running` になっていれば、Podは正常に起動しています。
作成してからすぐに確認すると、`ContainerCreating` と表示される場合があります。これは、イメージのダウンロードやコンテナの起動がまだ終わっていないためです。少し時間を置いてから再度確認してみましょう。

## トラブルシューティング
Podがうまく動かないときは、基本的に以下の順番で調べていきます。

1. `kubectl get` で**何が起きているか**（状態）を確認する
2. `kubectl describe` で**なぜ起きているか**（イベント）を確認する
3. `kubectl logs` で**アプリケーションの中で何が起きているか**（ログ）を確認する
4. それでもわからなければ、`kubectl exec` や `kubectl debug` などでコンテナの中に入って調べる

### PodのSTATUSを確認する
まずは `kubectl get pods` でSTATUSを確認します。よく見るSTATUSと、次に確認することは以下の通りです。

| STATUS | 状態 | 次に確認すること |
| --- | --- | --- |
| `Pending` | Podの作成要求は受け付けられたが、まだPodを起動するためのリソースが確保できていない | リソース（CPU・メモリ）不足やノードの状態を `kubectl describe` で確認 |
| `ContainerCreating` | イメージのダウンロードやコンテナの起動中 | 少し待つ。長時間続く場合は `kubectl describe` で確認 |
| `Running` | Podが正常に起動している | 動作がおかしい場合は `kubectl logs` で確認 |
| `Completed` | コンテナの処理が正常に終了した（バッチ処理などで見られる） | 想定外の終了なら `kubectl logs` で確認 |
| `ErrImagePull` / `ImagePullBackOff` | イメージの取得に失敗した。`ImagePullBackOff` は時間を空けて取得を再試行している状態 | イメージ名・タグ、レジストリへの接続を `kubectl describe` で確認 |
| `Error` | コンテナが異常終了した | `kubectl logs` でアプリケーションのエラーを確認 |
| `CrashLoopBackOff` | コンテナが起動と異常終了を繰り返している | `kubectl logs --previous` と `kubectl describe` で終了理由を確認 |
| `OOMKilled` | コンテナがOut Of Memory（OOM）により強制終了された | Podのメモリ制限やアプリケーションのメモリ使用量を確認 |
| `Terminating` | Podが削除される途中 | 長時間続く場合は `kubectl describe` で確認 |
| `Unknown` | ノードと通信できず、Podの状態が取得できない | ノードの状態を `kubectl get nodes` で確認 |

### kubectl get
Podの名前や状態、再起動回数などを一覧で確認するコマンドです。

`--output`（`-o`）オプションを使うことで、出力形式を変更できます。例えば、`-o wide` を指定すると、PodのIPアドレスや、どのノードで動いているかも表示されます。

```bash
$ kubectl get pods -o wide
NAME    READY   STATUS    RESTARTS   AGE   IP           NODE                 NOMINATED NODE   READINESS GATES
myapp   1/1     Running   0          10s   10.244.0.5   kind-control-plane   <none>           <none>
```

`-o yaml` や `-o json` を指定すると、Podの全情報をYAML/JSON形式で確認できます。
さらに `-o jsonpath` を使うと、その中から必要な項目だけを取り出せます。例えば、PodのIPアドレスだけを取得したい場合は、以下のようにコマンドを実行します。

```bash
$ kubectl get pod myapp -o jsonpath='{.status.podIP}'
10.244.0.5
```

また、`-v` オプションでkubectlのログレベルを変更できます。`-v=6` のように数字を大きくするほど詳細なログが表示され、kubectlが裏側でどのAPIにリクエストを送っているかなどを確認できます。

```bash
$ kubectl get pods -v=6
```

### kubectl describe
`kubectl get` でPodの状態を確認しても、**なぜ**その状態になっているのかはわかりません。そんな時は、`kubectl describe` コマンドを使ってPodの詳細情報を確認してみましょう。

```bash
$ kubectl describe pod myapp
```

出力の最後の方にある `Events` の項目に、Podに起きた出来事が時系列で記録されています。例えば、存在しないタグ（`1.1`）のイメージを指定した場合は、以下のようなメッセージが表示されます。

```
Events:
  Type     Reason     Age                From               Message
  ----     ------     ----               ----               -------
  Normal   Scheduled  45s                default-scheduler  Successfully assigned default/myapp to kind-control-plane
  Normal   Pulling    20s (x2 over 45s)  kubelet            Pulling image "blux2/hello-server:1.1"
  Warning  Failed     18s (x2 over 43s)  kubelet            Failed to pull image "blux2/hello-server:1.1": ... not found
  Warning  Failed     18s (x2 over 43s)  kubelet            Error: ErrImagePull
  Normal   BackOff    5s (x2 over 42s)   kubelet            Back-off pulling image "blux2/hello-server:1.1"
  Warning  Failed     5s (x2 over 42s)   kubelet            Error: ImagePullBackOff
```

上から読むと、「Podがノードに割り当てられた（`Scheduled`）→ イメージの取得を開始した（`Pulling`）→ イメージが見つからず失敗した（`Failed`）→ 時間を空けて再試行している（`BackOff`）」という流れがわかります。
このメッセージから、イメージの取得に失敗していることがわかります。イメージ名やタグが正しいか、ネットワークの設定が正しいかなどを確認してみましょう。

これらのEventsの内容は、トラブルシューティングの際に非常に役立ちます。Podが正常に起動しない場合は、まず `kubectl describe` コマンドで詳細情報を確認することをおすすめします。

### kubectl logs
Podの状態が `Running` になっているのに、アプリケーションが正常に動作していない場合は、`kubectl logs` コマンドでコンテナのログを確認してみましょう。コンテナの標準出力・標準エラー出力に出力されたログを確認することができます。

```bash
$ kubectl logs myapp
2026/12/20 12:00:00 Starting server on port 8080
```

よく使うオプションは以下の通りです。

- `--container`（`-c`）: 複数のコンテナがあるPodで、ログを見るコンテナを指定する
- `--follow`（`-f`）: ログをリアルタイムで追い続ける
- `--previous`（`-p`）: 1つ前に終了したコンテナのログを見る。`CrashLoopBackOff` で再起動を繰り返している場合に、落ちる直前のログを確認するのに便利

```bash
$ kubectl logs myapp -c hello-server
2026/12/20 12:00:00 Starting server on port 8080
```

### kubectl exec
`kubectl exec` コマンドを使うと、動いているコンテナの中でコマンドを実行できます。`-it` を付けてシェルを起動すれば、コンテナの中に入って設定ファイルや環境変数などを直接確認できます。

```bash
$ kubectl exec -it myapp -- sh
```

`--` の後ろに、コンテナ内で実行したいコマンドを書きます。シェルに入らず、コマンドを1回だけ実行することもできます。

```bash
$ kubectl exec myapp -- env
```

ただし、コンテナイメージに `sh` などのコマンドが入っていない場合は使えません。セキュリティやサイズ削減のために、シェルすら入っていない最小限のイメージ（distrolessなど）もよく使われます。そのような場合は、次の `kubectl debug` を使います。

### kubectl debug
`kubectl debug` コマンドを使うことで、Podにデバッグ用のコンテナを一時的に追加して、Podの状態を確認することができます。調べたいコンテナにツールが入っていなくても、デバッグ用のコンテナに必要なツールを入れておけば調査できます。
例えば、curlが入ったイメージをデバッグ用コンテナとして追加するには、以下のようにコマンドを実行します。

```bash
$ kubectl debug -it myapp --image=curlimages/curl:latest --target=hello-server -- sh
# 省略
$ curl http://localhost:8080
Hello, World!
```

- `--image`: デバッグ用コンテナで使うイメージ
- `--target`: 調査対象のコンテナ名。指定すると、そのコンテナのプロセスも見えるようになる

同じPod内のコンテナはネットワークを共有しているので、デバッグ用コンテナから `localhost:8080` にアクセスすると、hello-serverコンテナにつながります。
このようにPod内でcurlコマンドを使って、アプリケーションが正常に動作しているかを確認することができます。

### kubectl run
`kubectl run` コマンドを使うと、マニフェストを書かずにコマンド1つでPodを作成できます。
トラブルシューティングでは、**クラスタ内の別のPodから**対象のPodにアクセスできるかを確認したいときに便利です。例えば、curlの入ったPodを一時的に作って、先ほど `-o wide` で確認したPodのIPアドレスにアクセスしてみます。

```bash
$ kubectl run curl --image=curlimages/curl:latest --rm -it --restart=Never -- curl http://10.244.0.5:8080
Hello, World!
```

- `--rm`: コマンドの終了後にPodを自動で削除する
- `-it`: 実行結果をターミナルに表示する
- `--restart=Never`: コマンドが終わってもPodを再起動しない

`kubectl debug` が「対象のPodの中から」調べるのに対して、`kubectl run` は「別のPodから」調べるイメージです。Pod自体は正常でも、Pod間の通信やServiceの設定に問題がある場合の切り分けに役立ちます。

### kubectl port-forward
PodのIPアドレスはクラスタの中でしか使えないので、そのままでは自分のPCからアクセスできません。
`kubectl port-forward` コマンドを使うと、自分のPCのポートへのアクセスをPodのポートに転送できます。

```bash
$ kubectl port-forward myapp 8080:8080
Forwarding from 127.0.0.1:8080 -> 8080
```

`ローカルのポート:Podのポート` の形で指定します。この状態のまま、別のターミナルからアクセスしてみます。

```bash
$ curl http://localhost:8080
Hello, World!
```

ブラウザで `http://localhost:8080` を開いて確認することもできます。終了するときは、port-forwardを実行しているターミナルで `Ctrl + C` を押します。
なお、port-forwardはあくまで動作確認用です。本番環境でアプリケーションを公開する場合は、前回紹介したServiceを使います。

## 障害を直すkubectlコマンド
原因がわかったら、次は直します。ここでは、先ほどの `kubectl describe` の例のように、存在しないタグ `1.1` を指定してしまったPodを直す場面を例にします。

### kubectl edit
`kubectl edit` コマンドを使うと、クラスタ上で動いているリソースの設定を、エディタで直接書き換えられます。

```bash
$ kubectl edit pod myapp
```

エディタ（環境変数 `KUBE_EDITOR` や `EDITOR` で指定したもの。未指定なら `vi`）が開き、Podの現在の設定がYAMLで表示されます。`image` の行を探して正しいタグに書き換え、保存して閉じると、変更がすぐにクラスタに反映されます。

```yaml
spec:
  containers:
  - image: blux2/hello-server:1.0 # 1.1 → 1.0 に修正
```

```bash
$ kubectl get pods
NAME    READY   STATUS    RESTARTS   AGE
myapp   1/1     Running   1          3m
```

STATUSが `Running` になれば修正完了です。

`kubectl edit` は手軽ですが、注意点が2つあります。

- **手元のマニフェストファイルは変わらない**: クラスタ上の設定だけが変わるので、次に `kubectl apply -f myapp.yaml` を実行すると元の誤った設定に戻ってしまいます。マニフェストファイルも忘れずに修正しましょう。普段は「マニフェストファイルを直して `kubectl apply` し直す」方法がおすすめです。
- **Podの設定はほとんど書き換えられない**: Podで後から変更できるのは、コンテナイメージなどの一部の項目だけです。それ以外を変えたい場合は、Podを作り直す必要があります。

### kubectl delete
`kubectl delete` コマンドで、リソースを削除できます。

```bash
# Pod名を指定して削除
$ kubectl delete pod myapp
pod "myapp" deleted

# マニフェストファイルに書かれたリソースを削除
$ kubectl delete -f myapp.yaml
```

障害対応では、**Podを削除して作り直す**ことで復旧させる場面があります。例えば、`kubectl edit` で変更できない項目を直したいときや、一時的な不具合でPodの調子が悪いときです。

ただし、Podを直接作成した場合は、削除するとそのまま消えてしまい、誰も作り直してくれません。一方、Deploymentで作成したPodであれば、削除してもReplicaSetが「あるべき数」に戻すために新しいPodを自動で作成してくれます。

```bash
$ kubectl get pods
NAME                            READY   STATUS    RESTARTS   AGE
hello-server-6cf8c7b9d4-2xk8p   1/1     Running   0          10m

$ kubectl delete pod hello-server-6cf8c7b9d4-2xk8p
pod "hello-server-6cf8c7b9d4-2xk8p" deleted

$ kubectl get pods
NAME                            READY   STATUS    RESTARTS   AGE
hello-server-6cf8c7b9d4-x7wjd   1/1     Running   0          5s
```

名前の違う新しいPod（AGEが5s）が作成されています。これが前回学んだKubernetesの**自己修復**です。
なお、`kubectl delete` は元に戻せない操作です。特に本番環境では、削除するリソースの名前やNamespaceをよく確認してから実行しましょう。

## デバッグに役立つコツ
### 自動補完
kubectlはサブコマンドやオプションが多く、Pod名もランダムな文字列を含むので、毎回手で入力するのは大変です。シェルの自動補完を設定しておくと、`Tab` キーでコマンドやリソース名を補完できるようになります。

bashの場合は、以下を `~/.bashrc` に追記します。

```bash
source <(kubectl completion bash)
```

`kubectl` を `k` と短く打てるようにエイリアスを設定する人も多いです。その場合は、エイリアスでも補完が効くように以下も追記します。

```bash
alias k=kubectl
complete -o default -F __start_kubectl k
```

zshなど他のシェルの設定方法は、[公式ドキュメント](https://kubernetes.io/ja/docs/tasks/tools/included/optional-kubectl-configs-bash-linux/)を参照してください。

### 役立つツール
kubectl以外にも、Kubernetesの操作を楽にしてくれるツールがあります。

- [stern](https://github.com/stern/stern): 複数のPodのログをまとめて表示できるツールです。`kubectl logs` は基本的に1つのPodのログしか見られませんが、sternなら `stern hello-server` のように指定するだけで、名前に `hello-server` を含むすべてのPodのログを色分けして同時に追えます。Deploymentで複数のPodを動かしているときに便利です。
- [k9s](https://k9scli.io/): ターミナル上で動くKubernetesの管理画面（TUI）です。Podの一覧表示、ログの確認、シェルへの接続、削除などを、キーボード操作だけで行えます。クラスタの状態をリアルタイムで眺められるので、全体を把握しやすくなります。
- [starship](https://starship.rs/): シェルのプロンプトをカスタマイズするツールです。今操作しているKubernetesのクラスタ（コンテキスト）やNamespaceをプロンプトに表示できるので、「本番環境だと思わずにコマンドを実行してしまった」という事故を防げます。

### kubectlの代表的なプラグイン
kubectlは、プラグインで機能を追加できます。プラグインは、プラグインマネージャーの[krew](https://krew.sigs.k8s.io/)を使うと簡単にインストールできます。

- [kubectx](https://github.com/ahmetb/kubectx): 操作するクラスタ（コンテキスト）を切り替えるツールです。開発環境と本番環境など、複数のクラスタを扱うときに便利です。
- [kubens](https://github.com/ahmetb/kubectx): 操作対象のNamespaceを切り替えるツールです。一度切り替えておけば、毎回 `-n <Namespace名>` を付けなくて済みます。

```bash
# krewでインストール
$ kubectl krew install ctx
$ kubectl krew install ns

# コンテキストの一覧表示と切り替え
$ kubectl ctx
$ kubectl ctx kind-kind

# Namespaceの一覧表示と切り替え
$ kubectl ns
$ kubectl ns kube-system
```

## まとめ
今回は、実際にKubernetesクラスタ上でPodを動かし、トラブルシューティングの方法を学びました。

- **状態を見る**: `kubectl get` でPodのSTATUSを確認する
- **原因を調べる**: `kubectl describe` のEventsと `kubectl logs` のログを確認する。必要に応じて `kubectl exec`、`kubectl debug`、`kubectl run`、`kubectl port-forward` で動作を確かめる
- **直す**: `kubectl edit` で設定を書き換えるか、マニフェストを直して `kubectl apply` する。必要に応じて `kubectl delete` でPodを作り直す
- **楽をする**: 自動補完やstern、k9sなどのツールを使って、日々の操作を効率化する

Podがうまく動かないときも、まずは `get` → `describe` → `logs` の順番で落ち着いて確認すれば、多くの場合は原因にたどり着けます。

## 参考資料
- つくって、壊して、直して学ぶKubernetes入門
- [kubectlチートシート](https://kubernetes.io/ja/docs/reference/kubectl/cheatsheet/)
- [Podのライフサイクル](https://kubernetes.io/ja/docs/concepts/workloads/pods/pod-lifecycle/)
- [実行中のPodのデバッグ](https://kubernetes.io/docs/tasks/debug/debug-application/debug-running-pod/)
