## ハンドラの構成

ハンドラの公式ドキュメントは[こちら](https://ninenines.eu/docs/en/cowboy/2.0/guide/handlers/)になります。

ハンドラはモジュールとして定義し、引数を2つとるinit(コールバック)関数が必要です。
initはリクエストオブジェクト(req)と、ルーティングで定義した初期値(opts)の2つを引数にとり、
``:ok``、レスポンスオブジェクト(resp)、初期値(opts)を返却する関数です。

```
def init(req, opts) do
  # リクエスト(req),optsに対する、レスポンス(resp)を生成する
  resp = ...
  {:ok, resp, opts}
end
```

