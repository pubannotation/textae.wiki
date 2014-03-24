## 開発を始めるには

※[Node.js](http://nodejs.org/)が必要です。

```
git clone git@bitbucket.org:jdkim/textae-term.git
cd textae-term/
git fetch && git checkout aggressive
npm install
grunt dev
```

ブラウザで以下のURLを開きます。
```
http://localhost:8000/src
```


## distのテスト

[CasperJS](http://casperjs.org/)を使います。
CasperJSとPhantomJSのインストールが必要です。

```
casperjs test test/dist/test_demo_bionlp-st-ge.js
```
※いまのところ事前に grunt dev して開発用のサーバを起動しておく必要があります。