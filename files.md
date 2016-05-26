# ファイル構成について

## ディレクトリ構成

- dev
- dist
- src


devは開発用データファイル置き場です。
distは配布用ファイル置き場です。
srcはソースファイル置き場です。

## JavaScriptのファイル構成

### 主要なコンポーネント

以下の三つに分かれています。

- editor
- contorol
- tool

editorは編集領域の初期化、入力制御、データ編集、画面描画を行います。
contorlはアイコンバーの初期化、入力制御、画面描画を行います。
toolはeditorとcontrolの相互作用の管理、キーボードの入力制御、情報ダイアログの描画を行います。

### その他のJavaScirptファイル

- jquery.textae.js
- main.js

jquery.textaeはtexteaの関数をjQueryプラグインとして公開しています。
mainは初期化処理を実行します。

