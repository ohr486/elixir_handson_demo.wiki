## WebSocketとは

[WebSocket](https://ja.wikipedia.org/wiki/WebSocket)とは、Webにおける双方向通信のプロトコルの1つで、サーバーとクライアント(ブラウザ)間で接続を維持しデータの受け渡しを行う通信規格です。

CowboyもWebSocketに対応しており、WebSocket専用の[ハンドラ](https://ninenines.eu/docs/en/cowboy/2.0/guide/ws_handlers/)を使用することでWebSocket通信を実現できます。

## WebSocketによるチャット作成

ここからはWebSocketを使ったChatアプリの作成を行なっていきます。

### WebSocketクライアント

本ハンズオンではクライアント側の実装はスコープ外としています。クライアントは以下のhtmlを利用してください。

[chat.html](https://github.com/ohr486/elixir_handson_demo/blob/master/priv/static_files/chat.html)
```
<html lang="ja">
  <head>
    <meta charset="utf-8"/>
    <script src="http://localhost:4000/static/jquery.min.js"></script>
    <title>Elixir-Chat-Websocket</title>
    <style>
      input { display: block; }
      ul { list-style: none; }
    </style>
  </head>
  <body>
    チャットメッセージ
    <ul id="messages"></ul>
    <form id="chatbox">
      <textarea></textarea>
      <input type="submit" value="送信" />
    </form>
    <script>
      $(function(){
        var socket = null;
        var msgBox = $("#chatbox textarea");
        var messages = $("#messages");
        $("#chatbox").submit(function(){
          if (!msgBox.val()) return false;
          if (!socket) {
            alert("エラー: WebSocket接続が行われていません。");
            return false;
          }
          socket.send(msgBox.val());
          msgBox.val("");
          return false;
        });
        if (!window["WebSocket"]) {
          alert("エラー: WebSocketに対応していないブラウザです。")
        } else {
          socket = new WebSocket("ws://localhost:4000/websocket");
          socket.onmessage = function(e) {
            messages.append($("<li>").text(e.data));
          }
        }
      });
    </script>
  </body>
</html>
```

このhtmlファイルと[jqueryのライブラリファイル](https://github.com/ohr486/elixir_handson_demo/raw/master/priv/static_files/jquery.min.js)を、``priv/static_files``以下に配置してください。

静的ファイルは``/static/...``としてアクセスできるので、チャットページは[http://localhost:4000/static/chat.html](http://localhost:4000/static/chat.html)として確認することができます。

![chat画面](https://github.com/ohr486/elixir_handson_demo/wiki/images/chat-client.png)