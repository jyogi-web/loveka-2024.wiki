# Node.js環境構築

## Node.jsインストール

nvm(node version manager)を用いた環境構築を推奨

->プロジェクトごとにバージョンがころころ変わるためNode.jsのバージョン管理ツールを使うことが世間的には推奨されている

基本的には[以下の記事](https://zenn.dev/y_2_k/articles/e419bcf729e82d)を参照

Node.jsのバージョンは ~~**v23.2.0**~~

v18.13.0にしました（デプロイの関係上）

### 参考記事
https://zenn.dev/y_2_k/articles/e419bcf729e82d

nodeがインストールされているかを確認する
```bash
nvm --version
1.1.12(ここのバージョン人によって違うかも)
```
```bash
node -v
>v23.2.0
```

---

## ここから先は「nodeがインストールできた&クローンは済んでる」ことを確認

## NodeModule＆各ライブラリのインストール
コマンドプロンプトで
```
npm install
```
でNodeの環境をプロジェクトごとに作成する
package.jsonの中に書いてあるライブラリはnpm installの時に一緒に入るらしい
npmについてはググってください

サーバーの実行
```bash
npm app.mjs
```
もしくは
```bash
npm start
```

ネットワークに関するアクセス許可について出てくると思うので**許可**を押す

動作確認

> http://localhost:3000

結果

> Hello World!