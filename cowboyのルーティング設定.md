## cowboyのドキュメント

cowboyの使い方については[公式ドキュメント](https://ninenines.eu/docs/en/cowboy/2.0/guide/)に詳細があります。

## cowboyアプリの設定手順

cowboyアプリの作成は以下の手順で進めます。

### 1. cowboyのライブラリの組み込み

前節の[1. mix.exsのdepsに組み込みたいライブラリを指定](https://github.com/ohr486/elixir_handson_demo/wiki/%E3%83%A9%E3%82%A4%E3%83%96%E3%83%A9%E3%83%AA%E3%81%AE%E7%B5%84%E3%81%BF%E8%BE%BC%E3%81%BF#%E3%83%A9%E3%82%A4%E3%83%96%E3%83%A9%E3%83%AA%E3%81%AE%E7%B5%84%E3%81%BF%E8%BE%BC%E3%81%BF)を参考にcowboyモジュールを、mix.exsのdepsに指定します。

```
  defp deps do
    [
      {:cowboy, git: "https://github.com/ninenines/cowboy.git", tag: "2.0.0-pre.7"} # ココ! cowboyを追加
    ]
  end
```

(注意) 今回のハンズオンで作成するデモアプリでは、github上のバージョン2.0.0-pre.7を使用します。

### 2. cowboyモジュールを作成するアプリに組み込む

前節の[2. モジュールをアプリに組み込む](https://github.com/ohr486/elixir_handson_demo/wiki/%E3%83%A9%E3%82%A4%E3%83%96%E3%83%A9%E3%83%AA%E3%81%AE%E7%B5%84%E3%81%BF%E8%BE%BC%E3%81%BF#2-%E3%83%A2%E3%82%B8%E3%83%A5%E3%83%BC%E3%83%AB%E3%82%92%E3%82%A2%E3%83%97%E3%83%AA%E3%81%AB%E7%B5%84%E3%81%BF%E8%BE%BC%E3%82%80)を参考に、アプリにcowboyを組み込みます。

```
  def application do
    [extra_applications: [:logger, :cowboy], # ココ! cowboyを追加
     mod: {Demo.Application, []}]
  end
```

### 3. ルーティングを定義する

### 4. ルーティングひ紐づけられたハンドラを作成する
