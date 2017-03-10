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



