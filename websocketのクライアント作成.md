## WebSocketとは

[WebSocket](https://ja.wikipedia.org/wiki/WebSocket)とは、Webにおける双方向通信のプロトコルの1つで、サーバーとクライアント(ブラウザ)間で接続を維持しデータの受け渡しを行う通信規格です。

CowboyもWebSocketに対応しており、WebSocket専用の[ハンドラ](https://ninenines.eu/docs/en/cowboy/2.0/guide/ws_handlers/)を使用することでWebSocket通信を実現できます。