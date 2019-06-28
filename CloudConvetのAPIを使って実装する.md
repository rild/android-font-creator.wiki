# 0. はじめに
いろんなファイルの変換をしてくれるサイト
[CloudConvert](https://cloudconvert.com/api/v1)

- APIが提供されている
- [制限付きで無料で使わせてくれる](https://cloudconvert.com/pricing)

<img src="https://i.gyazo.com/785f235079ca8c72ad6e14dfb9d4b279.png">

# 1. アカウントを作る
メールアドレスがあれば作れる。
無料。
<details><summary>説明</summary><div>

## API とは？

Application Programming Interfaceの略。
サーバー上のプログラムを動かすためのコマンドみたいなイメージ。
httpでリクエスト送ったりする。

## API key を取得する
[API key とは](https://www.google.com/search?q=api+key&oq=api+key+&aqs=chrome..69i57j0j69i60l3j0.981j0j7&sourceid=chrome&ie=UTF-8)

サイトを利用するための鍵。
秘密にすること。
GitHubとかにアップロードをしないように気をつける。
厳密にはAndroidのコード上に書くことは非推奨。
</div></details>

# 2. APIを curl コマンドで試してみる
CloudConvert API を試してみる。
実際に svg ファイルを ttf ファイルに変換することをやってみる。
まずは API コマンドを *自分で* 叩く(実行する)。
最終的に、API コマンドを叩くプログラムを実装することでアプリに API リクエストを送らせる。

## 必要なもの

- terminal アプリとか (curl コマンドを実行できるアプリ)
- font svg ファイル (変換する対象) 
- CloudConvert 上で取得した api key 

## 実行するコマンド

```
curl -L "https://api.cloudconvert.com/v1/convert" -F file=@"./sample.svg" -F "apikey=kkkkkkkkkk" -F "inputformat=svg" -F "outputformat=ttf" -F "input=upload" -F "wait=true" -F "download=true" > "outputfile.ttf"
```

`apikey=kkkkkkkkkk` の部分はサイト上で取得した api key ( [API V1](https://cloudconvert.com/dashboard/api/v1/keys) )

`file=@"../sample.svg"` これで svg ファイルのあるパスを指定する

# 3. Android アプリに組み込んでみる

Javaのプログラム上で API リクエストを送れるようにしないといけない。
必要なもの？
- Android のアプリで通信ができるようにするライブラリ
 - RetrofitでCloudConvertAPIのラッパー作る？
- CloudConvertのAPIを実行できるようにするライブラリ
 - Androidでの動かし方がわからない
 - ライブラリがある [link](https://github.com/aioobe/cloudconvert)

- [ ] Retrofit で file upload ができるようにする


Retrofit でファイルのダウンロードをする
https://woshidan.hatenablog.com/entry/2016/03/04/083000

Retrofit でファイルのアップロードをする
https://qiita.com/DKN915/items/272a34dff2f1fc97d79e

# その他

やらなければいけないこと
- [ ] AndroidアプリでCloudConvertへのAPIリクエストを送れるようにする
- [ ] Androidアプリでfont-svgファイルを編集できるようにする
 - [ ] フォントのパスデータを文字のユニコードに紐づけて編集できるようにする
 - [ ] フォントの名前を編集できるようにする


https://developer.android.com/training/articles/keystore?hl=ja#java
