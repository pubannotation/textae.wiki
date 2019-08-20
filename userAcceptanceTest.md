# 受け入れテスト

共通確認項目

1.  ブラウザの開発ツールを起動して実行して、エラーが出ないこと

## Relationの曲率設定にEntityの位置が必要

### 背景

1.  Relationの移動時にRelationのカーブの曲率を修正しています
2.  RelationのカーブはEntityの位置から決めます
3.  Relation描画開始前にEntityを削除するとエラーが起きます
4.  Undo/Redo時は一連の処理が終わるまでRelationのレンダリングをスキップしています
5.  Entityの位置はキャッシュしたGridの位置から求めています
6.  5.0.0の開発中、spanの移動時にGridの位置をキャッシュから削除したら、キャッシュ削除とリレーション移動が入れ違い、Gridの位置が取れずにエラーが発生しました

### -- 手段 --

1.  Termモードにする
2.  RelationのあるSpanを4回サイズ変更する
3.  z4回,y４回を繰り返す

## DOMのidから`:`または`.`を削除

### 背景

1.  annotation.jsonのidからEntityのDOMのidを生成している
2.  idに`:`または`.`が含まれていると、擬似クラス、クラスセレクタと見なされidとして指定できなくなる
3.  4.1.14で対応しました。
4.  DOMのidからidの`:`または`.`を削除します。

### -- 手段 --

1.  Editor1で1_annotations.jsonを読みこむ
2.  `null`のEntityをクリックできること
3.  `null`のEntityのidが`editor0__EE1ab`であること
4.  `null`のEntityのtitleが`E1:a:b`であること
5.  `parent`のEntityをクリックできること
6.  `parent`のEntityのidが`editor0__ET1ab`であること
7.  `parent`のEntityのtitleが`T1.a.b`であること

## アノテーション保存

### URL

1.  アノテーション保存ダイアログを開く(editor1)
2.  URLに保存する
3.  指定したファイル名`.dev_data.json`のファイルができていること
4.  指定したファイル名`.dev_data.json`のファイルに変更内容が反映されていること

### Local

1.  アノテーション保存ダイアログを開く
2.  Localに保存する
3.  指定したファイル名のファイルがダウンロードできること
4.  ダウンロードしたファイルに変更内容が反映されていること

### Clipboard

1.  アノテーション保存ダイアログを開く
2.  `Click to see the json source in a new window`をクリックする
3.  新しいタブが開いてannotation.jsonが表示されること（Google ChromeでuBlock Origin拡張を入れていると開きません、テスト時に無効化してください）
4.  表示したjsonに変更内容が反映されていること

### URLが指定されていなければsaveボタンを押せない

1.  アノテーション保存ダイアログを開く
2.  URL欄を空にする
3.  保存ダイアログ上のSaveボタンが無効になること

## コンフィグレーション保存

### URL

1.  editor1を選択
2.  `Select Label [Q]`ボタンをクリックする
3.  コンフィグレーション保存ダイアログを開く
4.  URLに保存する
5.  指定したファイル名`.dev_data.json`のファイルができていること
6.  指定したファイル名`.dev_data.json`のファイルに変更内容が反映されていること

### Local

1.  editor1を選択
2.  `Select Label [Q]`ボタンをクリックする
3.  コンフィグレーション保存ダイアログを開く
4.  Localに保存する
5.  指定したファイル名のファイルがダウンロードできること
6.  ダウンロードしたファイルに変更内容が反映されていること

### Diff

1.  editor1を選択
2.  `Select Label [Q]`ボタンをクリックする
3.  Type定義を編集する
4.  コンフィグレーション保存ダイアログを開く
5.  `Configuration differences`にdiffが表示されること

### URLが指定されていなければsaveボタンを押せない

1.  editor1を選択
2.  `Select Label [Q]`ボタンをクリックする
3.  コンフィグレーション保存ダイアログを開く
4.  URL欄を空にする
5.  保存ダイアログ上のSaveボタンが無効になること

## アノテーション読み込み

### URLが指定されていなければOpenボタンを押せない

1.  アノテーション読み込みダイアログを開く
2.  URLが空の時は`Open`ボタンは無効
3.  Localのファイルが選択されていない時は`Open`ボタンは無効

## コンフィグレーション読み込み

### URLが指定されていなければOpenボタンを押せない

1.  editor1を選択
2.  `Select Label [Q]`ボタンをクリックする
3.  コンフィグレーション読み込みダイアログを開く
4.  URLが空の時は`Open`ボタンは無効
5.  Localのファイルが選択されていない時は`Open`ボタンは無効

## メッセージをtoastrで表示

### SimpleモードでのEntity追加

#### 背景

1.  SimpleモードではEntityを追加しても反応がありません
2.  4.1.8で追加時にトースト表示することにしました

#### -- 手段 --

1.  Simpleモードにする
2.  既存のSpanを選択する
3.  `E`キーを連打する
4.  トーストメッセージが表示されること
5.  戻してやり直す
6.  トーストメッセージが表示されないこと

### コンフィグレーション保存時メッセージ

#### 背景

1.  5.0.0 でコンフィグレーションの保存機能を追加しました
2.  サーバーに保存するときのみ、トーストメッセージが間違っていました

#### -- 手段 --

1.  editor1を選択
2.  `Select Label [Q]`ボタンをクリックする
3.  コンフィグレーション保存ダイアログを開く
4.  `Save`ボタンをクリックする
5.  右上に`configuration saved`と緑色のトースト表示がされること

### アノテーション保存時メッセージ

#### 背景

1.  ステータスバーにメッセージを表示していました。
2.  Editorが大きいと隠れていた
3.  トーストを使って表示します

#### -- 手段 --

1.  annotationを保存する
2.  右上に`annotation saved`と緑色のトースト表示がされること
3.  サーバを落とす
4.  サーバにannotationを保存する
5.  右上に`could not save`と赤色のトースト表示がされること

* * *

## コピー&ペースト

### 選択してコピーする

1.  Spanを選択してコピーする
2.  Typeを選択してコピーする
3.  Entityを選択してコピーする

### 貼付ける

1.  選択したSpanの全てのEntityとAttributeが、対象Spanに張り付く
2.  選択したTypeの全てのEntityとAttributeが、対象Spanに張り付く
3.  選択した全てのEntityとそのAttribute、対象Spanに張り付く
4.  Relation、Modificationはコピーされない

## オートコンプリートの候補はconfigを優先して表示＠distribute

1.  <http://localhost:8000/dist/demo/bionlp-st-ge/demo-multi.html?autocompletion_ws=%2Fdev%2Fautocomplete&mode=edit> を開く
2.  二つ目のEditorを選択する
3.  Entityを選択する
4.  `Change Label[W]`ボタンを押す
5.  既存のidを消す
6.  `pro`を入力
7.  候補に`production company@http://dbpedia.org/ontology/productionCompany`が表示されること

## 複数Editorを切り替えた時に、オートコンプリートのsourceが切り替わる＠distribute

1.  <http://localhost:8000/dist/demo/bionlp-st-ge/demo-multi.html> を開く
2.  Editor1を選択する
3.  Entityを選択する
4.  `Change Label[W]`ボタンを押す
5.  既存のValueを消す
6.  `pro`を入力
7.  `productionCompany@http://dbpedia.org/ontology/productionCompany`を選択
8.  Entityのラベルが`productionCompany`になること
9.  二つ目のEditorを選択する
10. 1_annotations.jsonを読み込む
11. Entityを選択する
12. `Change Label[W]`ボタンを押す
13. 既存のValueを消す
14. `pro`を入力
15. `production coompany@http://dbpedia.org/ontology/productionCompany`を選択
16. Entityのラベルが`production coompany`になること

## 特定のURLからannotationsファイルを読み込んだときにステータスバーにファイルの絶対パスが表示されること

### 背景

1.  5.0.0の開発中にステータスバーにパスが表示されないURLを発見しました。

### 手段

1.  日本語text(ChromeとSafariでステータスバーの表示がおかしい) <http://pubannotation.org/projects/%E6%96%B0%E7%9D%80%E8%AB%96%E6%96%87%E3%83%AC%E3%83%93%E3%83%A5%E3%83%BC/docs/sourcedb/FirstAuthor/sourceid/10005/divs/0/annotations.json>

## 手動Replicate時に元SpanのTypeのAttributeをコピーすること

### 背景

1.  5.0.0.でAttributeを追加しました。Replicateの対象にしました。

### -- 手段 --

1.  Termモードにする
2.  文字列`suppressor`のSpanにTypeを作る
3.  Attributeを追加する
4.  上記Spanだけを選択する
5.  `Replicate Span annotation [R]`ボタンを押下する
6.  レプリカが作られること
7.  レプリカに、選択していたSpanのTypeのAttributeが作られること

## inlineで連続した空白を含むannotationを開けること

### 背景

1.  inlineのannotationのtextに、連続した空白が含まれていた場合、埋め込んだ時点で、１つの空白にまとめられていた
2.  annotationのtexteに、連続した空白が含まれていた場合、Editor上に表示する文字列ので、１つの空白にまとめられていた
3.  `textae-editor`クラスと、`textae-editor__body__text-box__paragraph-margin`クラスに、`white-space: pre`スタイルを指定が必要
4.  v4.5.7で対応

### -- 手段 --

1.  editor8を開く
2.  `stomach`のSpanがズレていないこと

## config指定

### configなし

1.  空のEditorを開く(<http://localhost:8000/dist/demo/bionlp-st-ge/demo-empty.html>)
2.  configなしのannotationを開く(2_annotation.json)
3.  Termモードにする
4.  Spanを作る
5.  Typeが`something`であること
6.  パレットを開く
7.  Typeが`something`だけであること

### 属性よりannotationファイル内をを優先

1.  configありのEditorを開く(<http://localhost:8000/dist/demo/bionlp-st-ge/demo-cdn.html>)
2.  config入りannotationを指定してEditorをひらく(1_annotations.json)
3.  Termモードにする
4.  Spanを作る
5.  annotation内のconfigが使用され、Proteinがピンクであること

## 意図しないスクロールが起きないこと

### 背景

1.  Editorを選択切り替えの検知にブラウザのfocusイベントを監視し、focusメソッドでfocusイベントを発生させていました
2.  Editorのfocusメソッドを呼ぶと、ブラウザによってEditorがスクロールします（SafariではEditorの最上部がスクロールイン、ChromeではEditorの最下部がスクロールイン）
3.  5.0.0 で、意図しないスクロールを防止するため、Editor選択をブラウザのfocusイベントからEditor内のカスタムイベントに置き換えました

### Editor内のGrid, Relation, Spanをクリックしたときにeditorを選択すること

1.  Editorを選択解除する
2.  Editor内のGridをクリックする
3.  Editorが選択されること
4.  Editorを選択解除する
5.  Editor内のSpanをクリックする
6.  Editorが選択されること
7.  Editorを選択解除する
8.  Editor内のRelationをクリックする
9.  Editorが選択されること

### Gridをクリックして意図しないスクロールしないこと

1.  ChromeまたはSafariでEditorを開く
2.  Editorをスクロールして、上部をスクロールアウトさせること
3.  Gridをクリックする
4.  Editorがスクロールしないこと

### Relationを作成して意図しないスクロールしないこと

1.  ChromeまたはSafariでEditorを開く
2.  Editorをスクロールして、上部をスクロールアウトさせること
3.  Relationを作成する
4.  Editorがスクロールしないこと

## Relationを作った時にEditorが選択解除されない

### 背景

1.  4.4.0からEditorのfocus out時に、Editorを選択解除します
2.  Relationを作った時は、Editorを選択解除されたくないので、focusし直します
3.  5.0.0でEditor選択をfocusイベントから、カスタムイベントに変更しました

### -- 手段 --

1.  Relationボタンを押す
2.  Entityを選択する
3.  異なるEntityを選択する
4.  Relationができること
5.  Editorが選択されていること（背景色がピンク）

## ラベル編集時にオートコンプリートを表示して、ダイアログをクリックすると、次からオートコンプリートがダイアログの下に表示されないこと

#### 背景

1.  4.4.2で対応
2.  ラベル編集時にオートコンプリートの候補を表示して、ダイアログをクリックしたとき
3.  ダイアログのz-indexがインクリメントされ、オートコンプリートの候補のz-indexより大きくなります
4.  以降、オートコンプリートの候補を表示した際にダイアログの裏に表示されます
5.  5.0.0の開発中に、ことなる再現手順があることを発見しました

#### -- 手段 --

1.  Editor1を選択する
2.  Termモードにする
3.  Entityを選択する
4.  `Change Label[W]`ボタンを押す
5.  既存のidを消す
6.  `par`を入力
7.  候補に`parent@http://dbpedia.org/ontology/parent`が表示されること
8.  編集ダイアログのinput要素をクリックする
9.  候補がダイアログの手前に表示されつづけること
