## ハンドラの構成

ハンドラの公式ドキュメントは[こちら](https://ninenines.eu/docs/en/cowboy/2.0/guide/handlers/)になります。

ハンドラはモジュールとして定義し、引数を2つとる``init``(コールバック)関数が必要です。
``init``はリクエストオブジェクト(``req``)と、ルーティングで定義した初期値(``opts``)の2つを引数にとり、
``:ok``、リクエスト(``req``)、初期値(``opts``)を返却する関数です。

```
def init(req0, opts0) do
  # リクエスト(req),optsに対する操作を行う
  # その際、req, optsを更新する場合もある
  req1 = ...
  opts1 = ...
  {:ok, req1, opts1}
end
```

