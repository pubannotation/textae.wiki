## 開発を始めるには

※[Node.js](http://nodejs.org/)が必要です。

```
git clone https://github.com/jdkim/textae.git
cd textae/
npm install
grunt dev
```

ブラウザで以下のURLが開きます。
```
http://localhost:8000/src
```


## distのテスト

[CasperJS](http://casperjs.org/)を使います。
CasperJSとPhantomJSのインストールが必要です。

```
casperjs test test/dist/test_demo_bionlp-st-ge.js
```
※いまのところ事前に grunt dev を実行して開発用のサーバを起動しておく必要があります。