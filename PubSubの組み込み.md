## phoenix_pubsub

今回のデモではチャットのPubSub機能は[phoenix_pubsub](https://github.com/phoenixframework/phoenix_pubsub)を使って実装します。
phoenix_pubsubは名前の通り[phoenix](http://www.phoenixframework.org/)のチャネルの基盤となるPubSub機能を提供するライブラリですが、単体でも利用できます。

## phoenix_pubsubの組み込み

[cowboyモジュールの組み込み](https://github.com/ohr486/elixir_handson_demo/wiki/cowboy%E3%83%A2%E3%82%B8%E3%83%A5%E3%83%BC%E3%83%AB%E3%81%AE%E7%B5%84%E3%81%BF%E8%BE%BC%E3%81%BF)でcowboyをアプリに組み込んだ様に、phoenix_pubsubを以下の手順で組み込みます。

### 1. mix.exsの設定

``mix.exs``の``deps``に``phoenix_pubsub``を追加します。

```
  defp deps do
    [
      {:cowboy, git: "https://github.com/ninenines/cowboy.git", tag: "2.0.0-pre.7"},
      {:phoenix_pubsub, "~> 1.0"} # ココ! これを追加
    ]
  end
```

### 2. アプリへの組み込み

``mix.exs``の``application``にも同様に組み込みます。

```
  def application do
    # Specify extra applications you'll use from Erlang/Elixir
    [extra_applications: [:logger, :cowboy, :phoenix_pubsub], # ココ! に追加
     mod: {Demo.Application, []}]
  end
```

### 3. スーパバイザーにPubSubのプロセスを追加

``lib/demo/application.ex``の中でアプリのスーパバイザー(``Demo.Supervisor``)が定義されているので、
そこにPubSubのスーパバイザーを監視対象として登録します。

```
  def start(_type, _args) do
    import Supervisor.Spec, warn: false

    # Define workers and child supervisors to be supervised
    children = [
      # Starts a worker by calling: Demo.Worker.start_link(arg1, arg2, arg3)
      # worker(Demo.Worker, [arg1, arg2, arg3]),
      worker(__MODULE__, [], function: :start_cowboy),
      supervisor(Phoenix.PubSub.PG2, [:chat_pubsub, []]) # ココ! :chat_pubsubという名前でPubSubのスーパバイザーを追加
    ]

    # See http://elixir-lang.org/docs/stable/elixir/Supervisor.html
    # for other strategies and supported options
    opts = [strategy: :one_for_one, name: Demo.Supervisor]
    Supervisor.start_link(children, opts)
  end
```

## PubSubの動作確認

``iex -S mix``でアプリを起動して以下の操作を実行して動作確認をします。

### 1. トピックの購読を開始(subscribe)

トピックの購読は``Phoenix.PubSub.subscribe(PubSubプロセス名, トピック名)``で行います。
スーパバイザで``:chat_pubsub``という名前でPubSubを監視対象に加えたので、``topic1``という名前のトピックを購読するには以下の操作を行います。

```
iex > Phoenix.PubSub.subscribe(:chat_pubsub, "topic1")
:ok
iex >
```

### 2. トピックにメッセージを送信(broadcast)

メッセージの送信は``Phoenix.PubSub.broadcast(PubSubプロセス名, トピック名, メッセージ)``で行います。
``topic1``に``my-message``を送信するには以下の様に実行します。

```
iex > Phoenix.PubSub.broadcast(:chat_pubsub, "topic1", "my-message")
:ok
iex >
```

### 3. メッセージの受信確認(flush)

メッセージが届いているかどうかは、コンソール上で``flush()``を実行すれば確認できます。
上の操作の直後にメッセージを確認すると、

```
iex > flush()
"my-message"
:ok
iex >
```

と``my-message``が受け取れていることがみて取れます。

### 4. トピックの購読を停止(unsubscribe)

購読を停止するには``Phoenix.PubSub.unsubscribe(PubSubプロセス名, トピック名)``とします。

```
iex > Phoenix.PubSub.unsubscribe(:chat_pubsub, "topic1")
:ok
iex >
```
