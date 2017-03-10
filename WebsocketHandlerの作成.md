# ハンドラの作成

[HelloWorld画面の作成](https://github.com/ohr486/elixir_handson_demo/wiki/HelloWorld%E7%94%BB%E9%9D%A2%E3%81%AE%E4%BD%9C%E6%88%90)や[ルーティング内の変数の利用](https://github.com/ohr486/elixir_handson_demo/wiki/%E3%83%AB%E3%83%BC%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0%E5%86%85%E3%81%AE%E5%A4%89%E6%95%B0%E3%81%AE%E5%88%A9%E7%94%A8)同様に、``lib/demo``ディレクトリ以下に``web_socket_handler.ex``を作成します。

## cowboy_websocketビヘイビア

ビヘイビアとはプロセスの振る舞い(規約)を意味する用語です。

cowboy_websocketモジュールはWebSocketハンドラの振る舞いを定義しており、
ハンドラーモジュール内で``@behaviour :cowboy_websocket``と宣言し、[必要なコールバック関数](https://ninenines.eu/docs/en/cowboy/2.0/manual/cowboy_websocket/)を実装することで、WebSocketを扱える様になります。





## 