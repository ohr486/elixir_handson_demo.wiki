## ルーティングのコンパイル

cowboyによってルーティングが読み込み実行される際、事前にコンパイルされている必要があります。
コンパイルは``cowboy_router``モジュールの``compile``関数で行えます。

```
:cowboy_router.compile(ルーティング定義)
```

## 起動処理への組み込み

[cowboyモジュールの組み込み](https://github.com/ohr486/elixir_handson_demo/wiki/cowboy%E3%83%A2%E3%82%B8%E3%83%A5%E3%83%BC%E3%83%AB%E3%81%AE%E7%B5%84%E3%81%BF%E8%BE%BC%E3%81%BF)のcowboyの起動設定の中で、ルーティングの定義、コンパイル、cowboyの起動処理を行います。

``cowboy_start``を以下の様に実装してください。

```
  def start_cowboy do
    routes = [
      # ここにルーティングのパス定義を記述する
    ]
    dispatch = :cowboy_router.compile([{:_, routes}]) # 全てのホストに対して上のパスを定義する
    opts = [{:port, 4000}] # 4000番ポートで接続する
    env = %{dispatch: dispatch}

    # TCPによるコネクションに備えて待機(Listen)
    {:ok, _pid} = :cowboy.start_clear(
                    :http,       # Listener名
                    10,          # コネクションをacceptするプロセス数
                    opts,        # トランスポートオプション（port番号など）
                    %{env: env}) # プロトコルオプション（コンパイルしたルーティングなど）
  end
```

[:cowboy.start_clear](https://ninenines.eu/docs/en/cowboy/2.0/manual/cowboy.start_clear/)でTCPによるコネクション受付を開始します。
この例では4000番ポートで``routes``で定義されるTCP通信のアクセスを受け付けます。