## Gruntの使用方法

### 事前準備
利用するnpmパッケージをインストールします。

```
npm install
```

### 配布用ファイルの作成

最新の配布用ファイルを作成します。
```
grunt dist
```

## 開発環境での起動方法

```
grunt dev
```

以下のURLを開くと実行可能です。
```
http://localhost:8000/src/?config=/config.json&target=/annotations.json
```

ブラウザにブラウザ拡張をインストールすると、JavaScriptファイルを変更した際に自動的にリロードします。
[How do I install and use the browser extensions? – LiveReload Help & Support](http://feedback.livereload.com/knowledgebase/articles/86242-how-do-i-install-and-use-the-browser-extensions-)
