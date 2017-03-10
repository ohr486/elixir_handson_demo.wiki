## websocketのルーティング定義

[websocketのクライアント作成](https://github.com/ohr486/elixir_handson_demo/wiki/websocket%E3%81%AE%E3%82%AF%E3%83%A9%E3%82%A4%E3%82%A2%E3%83%B3%E3%83%88%E4%BD%9C%E6%88%90)で作成したクライアントは、``ws://localhost:4000/websocket``に対して接続をしようと試みるので、このパスに対応するルーティングを``start_cowboy``関数に追加します。

```
  def start_cowboy do
    routes = [
      {"/", Demo.HelloHandler, []},
      {"/greet/:name", Demo.GreetHandler, []},
      {"/websocket", Demo.WebSocketHandler, []}, # ココ！ websocket用のルーティング
      {"/static/[...]", :cowboy_static, {:priv_dir, :demo, "static_files"}}
    ]
    dispatch = :cowboy_router.compile([{:_, routes}])
    opts = [{:port, 4000}]
    env = %{dispatch: dispatch}
    {:ok, _pid} = :cowboy.start_clear(:http, 10, opts, %{env: env})
  end
```