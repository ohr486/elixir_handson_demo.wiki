## 画面仕様

作成するHelloWorld画面は、以下の様な仕様とします。

| URL | ステータスコード | ヘッダ | ボディ |
| --- | --- | --- | --- |
| / | 200 | content-type : text/plain | "Hello, Cowboy Handler!" という文字列 |

## 必要な作業

HelloWorld画面を作成する為、以下の作業を行います。

### 1. ルーティングに定義を追加
[cowboyのルーティング設定](https://github.com/ohr486/elixir_handson_demo/wiki/cowboy%E3%81%AE%E3%83%AB%E3%83%BC%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0%E8%A8%AD%E5%AE%9A)を参考に、[cowboyのルーティングコンパイル設定](https://github.com/ohr486/elixir_handson_demo/wiki/cowboy%E3%81%AE%E3%83%AB%E3%83%BC%E3%83%86%E3%82%A3%E3%83%B3%E3%82%B0%E3%82%B3%E3%83%B3%E3%83%91%E3%82%A4%E3%83%AB%E8%A8%AD%E5%AE%9A)の``start_cowboy``関数にルーティング定義``{"/", Demo.HelloHandler, []}``を追加します。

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

### 2. Demo.HelloHandlerを作成

[cowboyのハンドラ設定](https://github.com/ohr486/elixir_handson_demo/wiki/cowboy%E3%81%AE%E3%83%8F%E3%83%B3%E3%83%89%E3%83%A9%E8%A8%AD%E5%AE%9A)を参考に、``lib/demo``ディレクトリ以下に``hello_handler.ex``ファイルを以下の様に作成してください。

```
defmodule Demo.HelloHandler do
  def init(req, opts) do
    headers = %{"content-type" => "text/plain"}
    body = "Hello, Cowboy Handler!"
    req2 = :cowboy_req.reply(200, headers, body, req)
    {:ok, req2, opts}
  end
end
```

### 3. Access!

それでは、``iex -S mix``でアプリを起動して、``http://localhost:4000/``にアクセスしてみましょう。

```
~/G/elixir_handson_demo ❯❯❯ iex -S mix
Erlang/OTP 19 [erts-8.2] [source] [64-bit] [smp:4:4] [async-threads:10] [hipe] [kernel-poll:false]

Compiling 5 files (.ex)
Generated demo app
Interactive Elixir (1.4.1) - press Ctrl+C to exit (type h() ENTER for help)
iex(1)>
```

```
$ url http://localhost:4000/
Hello, Cowboy Handler! 
$ curl -I http://localhost:4000/
HTTP/1.1 200 OK
content-length: 22
content-type: text/plain
date: Fri, 10 Mar 2017 08:46:46 GMT
server: Cowboy

$
```

ブラウザでアクセスすると以下の様になります。

![Hello画面](https://github.com/ohr486/elixir_handson_demo/wiki/images/hello-handler.png)
