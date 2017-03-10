## 画面仕様

作成するHelloWorld画面は、以下の様な仕様とします。

| URL | ステータスコード | ヘッダ | ボディ |
| --- | --- | --- | --- |
| / | 200 | content-type : text/plain | "Hello, World" という文字列 |

## 必要な作業

HelloWorld画面を作成する為、以下の作業を行います。

### 1. ルーティングに定義を追加

[cowboyのルーティングコンパイル設定](https://github.com/ohr486/elixir_handson_demo/wiki/cowboy%E3%81%AE%E3%83%AB%E3%83%BC%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0%E3%82%B3%E3%83%B3%E3%83%91%E3%82%A4%E3%83%AB%E8%A8%AD%E5%AE%9A)の``start_cowboy``関数にルーティング定義``{"/", Demo.HelloHandler, []}``を追加します。

```
  def start_cowboy do
    routes = [
      {"/", Demo.HelloHandler, []} # ココ! / にアクセスするとDemo.HelloHandlerが初期値``[]``の処理が走る
    ]
    dispatch = :cowboy_router.compile([{:_, routes}])
    opts = [{:port, 4000}]
    env = %{dispatch: dispatch}
    {:ok, _pid} = :cowboy.start_clear(:http, 10, opts, %{env: env})
  end
```

### 2. HelloHandlerを作成