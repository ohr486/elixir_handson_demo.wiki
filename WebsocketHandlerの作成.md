# ハンドラの作成

[HelloWorld画面の作成](https://github.com/ohr486/elixir_handson_demo/wiki/HelloWorld%E7%94%BB%E9%9D%A2%E3%81%AE%E4%BD%9C%E6%88%90)や[ルーティング内の変数の利用](https://github.com/ohr486/elixir_handson_demo/wiki/%E3%83%AB%E3%83%BC%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0%E5%86%85%E3%81%AE%E5%A4%89%E6%95%B0%E3%81%AE%E5%88%A9%E7%94%A8)同様に、``lib/demo``ディレクトリ以下に``web_socket_handler.ex``を作成します。

## cowboy_websocket

cowboy_websocketモジュールはWebSocketハンドラのインターフェースを定義しており、
ハンドラーモジュール内で``@behaviour :cowboy_websocket``と宣言し、[必要なコールバック関数](https://ninenines.eu/docs/en/cowboy/2.0/manual/cowboy_websocket/)を実装することで、WebSocketを扱える様になります。

``cowboy_websocket``が実装を要求するコールバック関数は必須関数が3つ、任意の関数が2つの合計5つです。

```
# [必須]最初の接続時に呼ばれるコールバック関数
def init(req, state) do
  ...
  {:cowboy_websocket, req, state} 又は {:cowboy_websocket, req, state, opts}
end

# [任意]プロトコルがHTTPからWebSocketに変わった(Upgradeした)時に1度だけ呼ばれるコールバック関数
def websocket_init(state) do
  ...
end

# [必須]WebSocketの接続でデータを受け取った時に呼ばれるコールバック関数
def websocket_handle(in_frame, state) do
  ...
end

# [必須]ハンドラのプロセスがElixir(Erlang)のメッセージを受け取った時に呼ばれるコールバック関数
def websocket_info(info, state) do
  ...
end

# [任意]接続がきれた時に呼ばれるコールバック関数
def terminate(reason, undefined, state) do
  ...
  :ok
end
```

## クライアントへのメッセージ送受信

``websocket_init``,``websocket_handle``,``websocket_info``の3つのコールバック関数は、
``{:reply, {:text, データ}, opts}``を関数の結果として返すと、
WebSocketで接続しているクライアントにデータが送信されます。

また``websocket_handle``でクライアントから(テキスト)データを受信すると、
``{:text, データ}``という形式でデータ(in_frame)が引数となって関数がコールされます。

チャット機能を実現する為に、[PubSubの組み込み](https://github.com/ohr486/elixir_handson_demo/wiki/PubSub%E3%81%AE%E7%B5%84%E3%81%BF%E8%BE%BC%E3%81%BF)の、``subscribe``,``broadcast``,``unsubscribe``をそれぞれ使って、以下の様な関数を定義します。

### 1. 1度だけ通信開始時にsubscribeする

WebSocketの通信が始まった際に一度だけcallされる``websocket_init``の中でトピック(チャットルーム名)の購読を行います。

```
  def websocket_init(opts) do
    Phoenix.PubSub.subscribe(:chat_pubsub, "mytopic")
    {:ok ,opts}
  end
```

### 2. クライアントからデータが送信された時に、受け取ったデータをbroadcastする

クライアントからデータを受け取ると``websocket_handle``がcallされるので、
その中でメッセージをブロードキャスト(送信)します。

ただし、クライアントからのテキストデータの受信は``{:text, データ}``という形式なので、
引数がそのパターンにマッチした場合のみブロードキャストし、それ以外の場合は何もしません。

```
  # クライアントからテキストデータ(content)を受信しているのでbroadcastする
  def websocket_handle({:text, content}, opts) do
    Phoenix.PubSub.broadcast(:chat_pubsub, "mytopic", {:text, content})
    {:ok, opts}
  end

  # テキスト以外のデータを受信しているので何もしない
  def websocket_handle(_frame, opts) do
    {:ok, opts}
  end
```

### 3. PubSubモジュールがbroadcastしたメッセージを各プロセスが受信

2.でPubSubモジュールの``broadcast``でトピックを購読しているプロセスに対してメッセージ(``{:text, データ}``)を送信しました。
そのメッセージを受け取ったプロセスは、``websocket_info``が引数が``{:text, データ}``としてcallされます。

この時、クライアントにメッセージを送信(チャットメッセージを表示させる)すればチャット機能が実現できます。
``websocket_info``の結果を``{:reply, {:text, データ}, opts}``とすればクライアント(ブラウザ)にメッセージを送信するので、
以下の様に``websocket_info``を実装します。

```
  # PubSubでbroadcastされたメッセージを受け取り、それが{:text, データ}のパターン
  def websocket_info({:text, content}, opts) do
    {:reply, {:text, content}, opts} # クライアントにメッセージを送信する
  end

  # {:text, データ}以外のパターン
  def websocket_info(_info, opts) do
    {:ok, opts} # 何もしない
  end
```

### 4. 接続が切断されると購読を停止(unsubscribe)する

接続が切断されると、``terminate``がcallされるので、以下の様にして購読を停止します。

```
  # 接続が切断された時に、購読を停止する
  def terminate(_reason, _req, _opts) do
    Phoenix.PubSub.unsubscribe(:chat_pubsub, "mytopic")
    :ok
  end
```

## チャットの実装

以上の関数を実装したハンドラは[こちら](https://github.com/ohr486/elixir_handson_demo/blob/master/lib/demo/web_socket_handler.ex)になります。

モジュールの最初に、``@behaviour :cowboy_websocket``と宣言している事に注意してください。

## 動作確認

それでは、``http://localhost:4000/static/chat.html``を開いて動作を確認してみてください。
複数のブラウザで画面を開いてチャットが実現されているのを確認できたでしょうか？

![チャットデモ](https://github.com/ohr486/elixir_handson_demo/wiki/images/chat-demo.png)