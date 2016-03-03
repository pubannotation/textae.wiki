## 開発を始めるには

※[Node.js](http://nodejs.org/)が必要です。

```
git clone git@github.com:pubannotation/textae.git
cd textae/
npm install
npm i -g grunt-cli
grunt less
npm run watch
```

ブラウザで以下のURLが開きます。
```
http://localhost:8000/dev/development.html?config=1_config.json%3Faaa&target=1_annotations.json%3Fbbbb%3Daaa%0D%0A&autocompletion_ws=%2Fdev%2Fautocomplete%3Forder%3Ddesc
```
