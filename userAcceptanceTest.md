# 受け入れテスト

共通確認項目

1.  `npm run dist`を実行します
2.  `npm run watch`を実行します
3.  <http://localhost:8000/dist/demo/development.html> を開きます
4.  ブラウザの開発ツールを起動します。
5.  以下のテストを実行して、エラーが出ないこと

## `F`と`M`キーでの切り替え

### 背景

-   v4.5.6でSimpleモードからRelationモードに遷移するように変更

### -- 手段 --

#### Fキー

1.  Relationがなく同一TypeのEntityを複数もつSpanがないannotationを読み込む（editor2）
2.  Fキーを押す
3.  Relationモードになること
4.  Fキーを押す
5.  simpleモードになること
6.  Fキーを押す
7.  Relationモードになること
8.  Fキーを押す
9.  simpleモードになること

#### Mキー

1.  Relationがなく同一TypeのEntityを複数もつSpanがないannotationを読み込む（editor2）
2.  Mキーを押す
3.  Relationモードになること
4.  Mキーを押す
5.  simpleモードになること
6.  Mキーを押す
7.  Relationモードになること
8.  Mキーを押す
9.  simpleモードになること

## ラベル編集時にオートコンプリートを表示して、ダイアログをクリックすると、次からオートコンプリートがダイアログの下に表示される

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
9.  候補がダイアログの後ろ表示さること

## Relationの編集

### 作る、変える、消す

1.  Spanを２つ作る
2.  Relationモードにする
3.  Relationを作る
4.  作ったRelationが選択される
5.  RelationのValueを変更する
6.  Relationの線が細くならないこと
7.  Modificationを追加する
8.  作ったRelationを消す
9.  Entityを片方消す
10. Spanが残っていたらSpanを消す（SpanのEntityがゼロ個になると、Spanは自動的に削除されます）
11. 全て戻す

## ホバー

### 連動

1.  EntityをホバーするとRelationも強調する
2.  RelationのラベルをホバーするとRelationも強調する

### 見た目の変化

1.  ホバーするとModificationにシャドウ

2.  Entity自身にもシャドウ
3.  Relationはラベルのテキストにもシャドウ

## Relationの作成

### ctrl

1.  Relationモードにする
2.  ctrl（Macの場合はCmd）を押しながらRelationを作る
3.  選んでいたEntityと作ったRelationが選択される

### shift

1.  Relationモードにする
2.  shiftを押しながらRelationを作る
3.  あとに選んだEntityと作ったRelationが選択される

## オートコンプリート

### 背景

1.  4.3.0でオートコンプリートを導入
2.  ラベルでconfigとsource server(オートコンプリートの問い合わせ先サーバー。HTML上のautocompletion_ws属性で設定します)を検索します
3.  4.5.5でjQuery UIをtextae.jsに同梱した時、オートコンプリートの候補が選択できなくなりました
4.  jQuery UIのcore部分とjQuery UIのオートコンプリート機能のバージョン不一致で、オートコンプリートの候補を選択したときにエラーが起きた
5.  5.0.0でtypeの編集機能を追加した際に、オートコンプリートで検索結果のラベルを`Value:`の右に、idをValue欄に表示するように変更しました

### -- 手段 --

#### Entity

1.  Editor1を選択
2.  Termモードにする
3.  Entityを選択する
4.  `Change Label[W]`ボタンを押す
5.  既存のidを消す
6.  `par`を入力
7.  候補に`parent@http://dbpedia.org/ontology/parent`が表示されること
8.  `parent@http://dbpedia.org/ontology/parent`を選択する
9.  Valueの右に`parent`が表示されること
10. Valueの値が`http://dbpedia.org/ontology/parent`になること
11. `OK`ボタンを押す
12. Entityのラベルが`parent`になること

#### Relation

1.  Editor1を選択
2.  Relationモードにする
3.  Relationを選択する
4.  `Change Label[W]`ボタンを押す
5.  既存のidを消す
6.  `par`を入力
7.  候補に`parent@http://dbpedia.org/ontology/parent`が表示されること
8.  `parent@http://dbpedia.org/ontology/parent`を選択する
9.  Valueの右に`parent`が表示されること
10. Valueの値が`http://dbpedia.org/ontology/parent`になること
11. `OK`ボタンを押す
12. RelationのラベルがRelation IDと`http://dbpedia.org/ontology/parent`になること

## オートコンプリートからType定義を追加更新したときのUndo

### 背景

1.  オートコンプリートで選択したTypeをconfigに保存します
2.  Undo/Redoが可能です

### EntityのTypeを追加

1.  Editor1を選択
2.  Termモードにする
3.  `Select Label [Q]`ボタンをクリックする
4.  パレットに`http://dbpedia.org/ontology/parent`があること
5.  `http://dbpedia.org/ontology/parent`のラベルが空であること
6.  Entityを選択する
7.  `Change Label[W]`ボタンを押す
8.  `par`を入力
9.  `parent@http://dbpedia.org/ontology/parent`を選択する
10. `OK`ボタンを押す
11. `Select Label [Q]`ボタンをクリックする
12. パレットに`http://dbpedia.org/ontology/parent`があること
13. `http://dbpedia.org/ontology/parent`のラベルが`parent`であること
14. パレットの`Upload`ボタンに星マークがつくこと
15. `Undo [Z]`ボタンをクリックする
16. Entityのラベルが変更前に戻ること
17. `Select Label [Q]`ボタンをクリックする
18. パレットに`http://dbpedia.org/ontology/parent`があること
19. `http://dbpedia.org/ontology/parent`のラベルが空であること
20. `Upload`ボタンの星マークが消えること

### RelationのTypeを追加

1.  Editor1を選択
2.  Termモードにする
3.  `Select Label [Q]`ボタンをクリックする
4.  パレットに`http://dbpedia.org/ontology/parent`がないこと
5.  Relationを選択する
6.  `Change Label[W]`ボタンを押す
7.  `par`を入力
8.  `parent@http://dbpedia.org/ontology/parent`を選択する
9.  `OK`ボタンを押す
10. `Select Label [Q]`ボタンをクリックする
11. パレットに`http://dbpedia.org/ontology/parent`があること
12. `http://dbpedia.org/ontology/parent`のラベルが`parent`であること
13. パレットの`Upload`ボタンに星マークがつくこと
14. `Undo [Z]`ボタンをクリックする
15. Relationのラベルが変更前に戻ること
16. `Select Label [Q]`ボタンをクリックする
17. パレットに`http://dbpedia.org/ontology/parent`がないこと
18. `Upload`ボタンの星マークが消えること

## 外部JavaScriptでEditorを初期フォーカスできること

1.  <http://localhost:8000/dist/editor.html> を開く
2.  Editor1が選択されていること（背景色がベージュ）

## Viewモード

### 背景

1.  4.1.6開発中にurlにmodeパラメーターをつけるとViewモードにならなくなりました
2.  4.5.0でurlパラメーターを廃止し、必要な場合は外部のJavaScriptで属性に設定することにしました
3.  5.0.0で`Upload`ボタンの制御を有効無効から、星マークの有無に変更しました
4.  5.0.0の開発中にTypeDomのDOM要素の構成を変更したときに、TypeValuesへのイベントハンドラー無効化処理をいれわすれたため、Typeラベルのリンクがクリックできないバグがありました

### 期待する振る舞い

#### -- 手段 --

1.  Viewモードにする
2.  Viewボタンが押下状態であること
3.  要素を選択できないこと
    1.  Span
    2.  Type
    3.  Entity
    4.  Relation
4.  Typeラベルがリンクになる
5.  saveできる
6.  loadできる
7.  TypeGapを変更できる
8.  LineHeightを変更できる
9.  EntityをホバーするとRelationも強調される
10. Termモードに変更できる
11. Relationモードに変更できる

### annotationファイルの自動修正時に`Upload`ボタンに星マークがつく

#### -- 手段 --

1.  Viewモードで開く
2.  invalid.jsonを読み込む
3.  `Upload`ボタンに星マークがつくこと
4.  Termモードに変更する
5.  `Upload`ボタンに星マークがついたままであること

## 新しく作ったRelationをラベルを使って複数選択

1.  新規にRelationを作る
2.  他のRelationを選択
3.  Ctrlを押しながら新しく作ったRelationのラベルをクリック
4.  両方のRelationが選択されること

## Relationのラベル

1.  Relationモードにする
2.  Relationのラベルをクリックする
3.  Relationが選択されること
4.  Relationのラベルをホバーする
5.  Relationがホバーされること

## 既存の要素を消す

### メイン

1.  Relationを消す
2.  Entityを消す
3.  Spanを消す
4.  RelationのあるSpanを消す
5.  RelationのあるEntityを消す
6.  全て戻す
7.  選択されないこと
8.  やり直す
9.  全て戻してからやり直すのを4回繰り返す

## Relationの選択状態

### Relationを選択解除したときに矢印だけだ大きくなったままにならない

1.  Relationモードに変更
2.  Relationをホーバーしながら選択
3.  選択を解除
4.  大きい矢印が残らないこと

### Relationを選択してTermモードに切り替える

1.  Relationを選択
2.  Termモードに切り替える
3.  Relationモードに切り替える
4.  同じRelationを選択できること

## リサイズするとGridを移動する

### 背景

1.  4.1.10の修正中に、リサイズしても、二段目より上のTypeが横に移動するだけで縦に移動しなくなりました。
2.  4.4.3の修正中に、Gridだけ移動して、Relationが移動しなくなりました

### -- 手段 --

1.  ウインドウをリサイズする
2.  GridがSpanに追従して移動すること
3.  RelationがGridに追従して移動すること

### 親Spanを消したあともGridが移動する

#### 背景

1.  Gridの位置変更はSpanの親子をたどって計算しています
2.  親Spanを消した時に子から親の参照を消しを忘れるバグがありました
3.  親を持つSpanは位置変更が掛からなくなっていました

#### -- 手段 --

1.  Spanを覆うSpanを作る
2.  作ったSpanを削除する
3.  リサイズするとGridが移動すること

### Relationを選択してリサイズする

1.  Relationモードにする
2.  Relationを選択
3.  リサイズして選択したRelationを移動する
4.  矢印が小さくならないこと
5.  ホバーしても、線が細くならないこと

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

## タイプ変更をUndoしたとき、変更対象を選択しない

### Entity

1.  Termモードにする
2.  タイプを変更する
3.  戻す
4.  選択されないこと

### Relation

1.  Relationモードにする
2.  タイプを変更する
3.  戻す
4.  選択されないこと

## 起動直後

### 背景

1.  `4.4.0`からデフォルト文字列を表示します
2.  annotationがない場合も、Editorはサイズがありクリックできます
3.  起動時に一番上のEditorを選択する機能を消します

### -- 手段 --

1.  Editorが選択されていないこと（背景色が白い）
2.  Editorをクリック
3.  Editorが選択されること（背景色がベージュ）

## configのlabel属性

### 背景

1.  4.3.0からconfigにlabelを設定できるようになりました

### -- 手段 --

1.  config入りannotationを指定してEditorをひらく(1_annotations.json)
2.  Entityを選択する
3.  `w`キーを押して、Typeを`http://www.yahoo.co.jp`に変更します
4.  Typeの表示が`Regulation`になること
5.  Vアイコンを押してViewモードに切り替える
6.  Typeのラベルがリンクになること
7.  リンクをクリックすると`http://www.yahoo.co.jp`が開くこと

## namespace

### 背景

1.  4.1.11からannotations.jsonにnamespaceを書けるようになりました。
2.  prefixが`_base`だとhttpで始まらない全てのTypeに反映されます
3.  uriで指定した値とTypeが結合して、uriになります
4.  prefixが`_http`以外はprefixと一致した部分が置きかわります

### -- 手段 --

1.  Viewモードで`prefix.json`を開く
2.  最初のSpanのTypeがpubannotation.orgへのリンクになっていること
3.  第二のSpanのTypeが「googleでproteinを検索した結果画面」へのリンクになっていること
4.  第三のSpanのTypeがabc.comへのリンクになっていること(abc.comを開くとabc.go.comへ自動的に遷移します)

### namespaceを更新しない

1.  アノテーション保存ダイアログを開く
2.  `prefix.json`を開く
3.  ソースを表示する
4.  namespace に id を追加していないこと

## モード切り替えボタン

### 背景

1.  モード切り替えが分かりずらい
2.  4.1.16でモード切り替え用のボタンを追加しました
3.  5.0.0で`Upload`ボタンの制御を有効無効から、星マークの有無に変更しました

### -- 手段 --

#### モード切り替えシナリオ

1.  Termモードになるannotationを編集モードで開く（editor1）
2.  Termボタンを押す
3.  Termモードに既になっていて、変わらないこと
4.  Viewボタンを押す
5.  Viewモードになること
6.  Termボタンを押す
7.  Termモードになること
8.  Relationボタンを押す
9.  Relationモードになること
10. Simpleボタンが無効になること
11. Viewボタンを押す
12. Viewモードになること
13. Relationボタンを押す
14. Relationモードになること
15. Termボタンを押す
16. Termモードになること
17. Simpleボタンを押す
18. Simpleモードになること
19. Viewボタンを押す
20. Viewモードになること
21. Simpleボタンが押下されたままであること
22. Termボタンを押す
23. Simpleモードになること
24. Relationボタンを押す
25. Relationモードになること
26. Viewボタンを押す
27. Viewモードになること
28. Simpleボタンを押す
29. View-Simpleモードになること

#### Viewモードにしても`Upload`ボタンに星マークがついたままである

1.  編集モードで開く
2.  `invalid.json`を開く
3.  不正なデータを検出してダイアログを表示すること
4.  `Upload`ボタンに星マークがつくこと
5.  `View Mode`ボタンを押す
6.  `Upload`ボタンに星マークがついたままであること

## shiftでSpanを選んで編集

### コピー

1.  shiftで複数のSpanをえらぶ
2.  コピーする
3.  貼り付けする
4.  選択してるSpanの全てのEntityがコピーされること

### 削除

1.  shiftで複数のSpanをえらぶ
2.  削除する
3.  選択してるSpanが全て削除されること

## パスに日本語を含むURLからannotationsファイルを読み込んだときにステータスバーにデコードしたURLを表示する

### 背景

1.  5.0.0の開発中にステータスバーにパスが表示されないURLを発見しました。
2.  パスに日本語を含むURLをURLエンコードしたままステータスバーに表示すると、URLが長くなりすぎます
3.  Firefoxでは一定長で切られ、ChromeとSafariでは改行されて、見えなくなります
4.  長過ぎるURLを省略して表示するで統一してもいいのですが、人間が見たいのはデコードしたURLなので、ステータスバーに表示する
    URLをデコードします

### 手段

1.  <http://pubannotation.org/projects/%E6%96%B0%E7%9D%80%E8%AB%96%E6%96%87%E3%83%AC%E3%83%93%E3%83%A5%E3%83%BC/docs/sourcedb/FirstAuthor/sourceid/10005/divs/0/annotations.json> を読み込む
2.  ステータスバーに表示されるURLがデコードされていて、日本語になっていること

## shiftを押してSpanを選択

### 背景

1.  Spanのidを文字列順ソートして、正しい並び順を取得できなかったことがあります

### -- 手段 --

1.  idが100を跨いぐSpanを含む範囲を、後ろから選択する
2.  範囲内のSpanを全て選択できること

## Spanは必ずEntityを持つ

### Entityを自動作成

#### 背景

1.  4.1.8でEntityにつけるidのprefixを`E`から`T`に変えました

#### -- 手段 --

1.  Termモードにする
2.  Spanを作成する
3.  defaultのTypeのEntityができること
4.  Entityのidが`T`で始まること

## コピーしたEntityを削除してから貼付ける

1.  Entityを選択する
2.  コピーする
3.  削除する
4.  別のSpanを選択する
5.  貼付ける

## 重複してコピーしない

1.  SpanとそのEntityを選択してコピーする
2.  貼付けたときに重複しないこと

## Termモード

### 背景

1.  4.1.18でtextをRelationより前に表示するようにしました。

### -- 手段 --

1.  編集モードで開く
2.  Termボタンをおして(Simpleボタンは押し下げない)、Termモードに切り替える
3.  textがRelationとRelationのラベルの手前に表示されること

## Modification

### 見た目

1.  Entityにnegationだけならx
2.  Entityにspeculationだけなら?
3.  Entityにnegationてspeculationがついたらxの上に?

### ボタン

1.  選択したEntity/Relationが全てnegation/speculationを持つと押下状態になる

### 編集

1.  Entity/Relationを選択し
2.  negation/speculationボタンを押下状態にするとx/?がつく
3.  negation/speculationボタンを押下状態を解除するとx/?が外れる

### Undo/Redo

1.  RelationモードでEntityのModification編集を戻す、やりなおす
2.  RelationモードでRelationのModification編集を戻す、やりなおす

## Type編集をannotationファイルに保存

### Entity

1.  Termモードにする
2.  Entityを選択する
3.  `Change Label[W]`ボタンを押す
4.  既存のValueを消す
5.  `pro`を入力
6.  `productionCompany@http://dbpedia.org/ontology/productionCompany`を選択
7.  `Upload [U]`ボタンを押す
8.  `Click to see the json source in a new window.`をクリック
9.  `config.Entity Types`に`{"id":"http://dbpedia.org/ontology/productionCompany","label":"productionCompany"}`が含まれていること

### Relation

1.  Relationモードにする
2.  Relationを選択する
3.  `Change Label[W]`ボタンを押す
4.  既存のValueを消す
5.  `pro`を入力
6.  `productionCompany@http://dbpedia.org/ontology/productionCompany`を選択
7.  `Upload [U]`ボタンを押す
8.  `Click to see the json source in a new window.`をクリック
9.  `config.Relation Types`に`{"id":"http://dbpedia.org/ontology/productionCompany","label":"productionCompany"}`が含まれていること

## Editorの下の要素をクリックできる

### 背景

1.  テキストの余白が上に大きく、下は少ないように見せています
2.  実際のテキストはパラグラフの中央にあります
3.  Editorの下に透明のパラグラフがはみ出しています
4.  はみ出たパラグラフの下の要素がクリックできません
5.  4.4.0でEditorの`over-flow`スタイルに`hidden`属性を設定。はみ出たパラグラフを非表示にしました
6.  5.0.0でコンテキストメニューを追加したときに、コンテキストメニューをEditorからはみ出させたくなりました
7.  `over-flow`スタイルを設定する要素を、`.textae-editor`から、パラグラフのすぐ親の要素`.textae-editor__body__text-box`に変更しました

### -- 手段 --

1.  Editor1の下のinputをクリックする
2.  inputにフォーカスがうつること
3.  inputに文字が入力できること

## 特殊なType文字列

### ドメインな文字列

#### 背景

1.  TypeのValueにurlを指定した場合は短縮してラベルに表示します
2.  Typeが`http://pubmed.org/`のときにディレクトリ名を取得しようとして空文字を取得していた
3.  ラベルが空だと正しくレンダリングできません
4.  4.1.8で対応しました

#### -- 手段 --

1.  Typeが`http://pubmed.org/`を含むannotation.jsonを開く(1_annotations.json)
2.  Typeの表示が`pubmed.org`になること

### ドメインがlocalhost

1.  既存のEntityを選択する
2.  TypeのValueを`http://localhost:8000/abc`に変更する
3.  Typeの表示がabcになること

### httpで始まるURLではない文字列

1.  既存のEntityを選択する
2.  TypeのValueを`http://hoge`に変更する
3.  Typeの表示が`http://hoge`になること

## SpanのEntityを同じものに変更してもEntityが消えない

### 背景

1.  4.2.2でSpanのEntityを同じものに変えると消えました
2.  Typeを同じものに変更した場合は、実行しません

### -- 手段 --

1.  Entityを一つ選択する
2.  `w`キーを押す
3.  変更せずに`OK`ボタンを押す
4.  Entityが消えないこと

## アノテーション保存時にメッセージをtoastrで表示

### 背景

1.  ステータスバーにメッセージを表示していました。
2.  Editorが大きいと隠れていた
3.  トーストを使って表示します

### -- 手段 --

1.  annotationを保存する
2.  右上に`annotation saved`と緑色のトースト表示がされること
3.  サーバを落とす
4.  サーバにannotationを保存する
5.  右上に`could not save`と赤色のトースト表示がされること

## DOMのidから`:`または`.`を削除

### 背景

1.  annotation.jsonのidからEntityのDOMのidを生成している
2.  idに`:`または`.`が含まれていると、擬似クラス、クラスセレクタと見なされidとして指定できなくなる
3.  4.1.14で対応しました。
4.  DOMのidからidの`:`または`.`を削除します。

### -- 手段 --

1.  Editor1で1_annotations.jsonを読みこむ
2.  `null`のEntityをクリックできること
3.  `null`のEntityのDOM要素の`id`属性が`editor0__EE1ab`であること
4.  `null`のEntityのDOM要素の`title`属性が`E1:a:b`であること
5.  `parent`のEntityをクリックできること
6.  `parent`のEntityのDOM要素の`id`属性が`editor0__ET1ab`であること
7.  `parent`のEntityのDOM要素の`title`属性が`T1.a.b`であること

## SimpleモードでのEntity追加したらメッセージをtoastrで表示

### 背景

1.  SimpleモードではEntityを追加しても反応がありません
2.  4.1.8で追加時にトースト表示することにしました

### -- 手段 --

1.  Simpleモードにする
2.  既存のSpanを選択する
3.  `E`キーを連打する
4.  トーストメッセージが表示されること
5.  戻してやり直す
6.  トーストメッセージが表示されないこと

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

## save_to パラメーター

### 背景

1.  5.0.0 から`save_to`パラメーターを導入
2.  現状では、保存ダイアログのURL欄に、`source`パラメーターで指定したannotation.jsonのURLを初期表示します。
3.  `save_to`パラメーターが指定されている場合は、`save_to`パラメーターのURLを表示します。

### -- 手段 --

1.  editor6を選択
2.  アノテーション読込みダイアログを表示する
3.  URL欄に`3_annotations.json`が表示されること
4.  アノテーション保存ダイアログを表示する
5.  URL欄に`http://pubannotation.org/projects/penguin-fly/docs/sourcedb/PubMed/sourceid/10089213/annotations.json`が表示されること

### コンフィグレーション保存ダイアログには影響を与えない

1.  editor6を選択
2.  `Select Label [Q]`ボタンをクリックする
3.  コンフィグレーション保存ダイアログを開く
4.  URL欄が空であること

## 未保存変更があるときに、別のアノテーションを読み込もうとすると確認ダイアログを表示

### 背景

1.  保存していない変更があるか状態を持っています
2.  変更があるときにloadしようとすると確認ダイアログを表示します
3.  一度保存すると変更状態をリセットします
4.  確認ダイアログを表示しなくなります

### 手順

1.  変更する
2.  読込みする
3.  確認ダイアログが出る
4.  キャンセルする
5.  保存する
6.  読込みする
7.  保存する
8.  前回の保存内容と差があること

## ダイアログを開いているときにEditorをクリックしてもパレットを閉じない

### 背景

1.  jQueryUIダイアログを開いた時に表示されるベールをクリックすると、Editor外を選択したと判定してEditorの選択を解除していました
2.  jQueryUIダイアログは閉じた時に、ダイアログを開いたときに選択していた要素を選択し直す機能があります。このため一見わかりません
3.  パレットはエディタの選択が解除された時点で、閉じます。
4.  ベールが表示されているのに、その下にあるものが操作できるように見えます。これに違和感があります
5.  5.0.0で、jQueryUIダイアログのベールをクリックイベントを無視する対応しました

### -- 手段 --

1.  `Select Label [Q]`ボタンをクリックする
2.  パレットが開くこと
3.  アノテーション読込みダイアログを開く
4.  ベールをクリックする
5.  パレットが閉じないこと

## 対象Denotationの削除に連動してAttributeが消えること

### Attributeを持つSpanを消したら、Attributeも消えること

#### 背景

1.  5.0.0の開発中に、Spanを消しても、そのEntityのAttributeがデータ上から消えずのこることがありました。

#### -- 手段 --

1.  Termモードにする
2.  Spanを作る
3.  Entityを2つ作る
4.  Attributeを追加する
5.  Spanを削除する
6.  新しいSpanを作る。Attributeが勝手につかないこと

### Attributeを持つEntityを消したら、Attributeも消えること

#### 背景

1.  5.0.0の開発中に、Entityを消しても、そのAttributeが画面上から消えずのこることがありました。

#### -- 手段 --

1.  Termモードにする
2.  Spanを作る
3.  Entityを2つ作る
4.  Attributeを追加する
5.  先頭のEntityを選択する
6.  削除する
7.  Attributeが削除されること。EntityをホバーしてもAttributeが表示されないこと

## 非multi trackファイル読み込み

### 背景

1.  非multi tracksでもtrack idを表示しようとして、取得できずundefinedを表示していました。

### -- 手段 --

1.  Editモードにする
2.  通常のjsonを読み込む(1_annotations.json)
3.  トーストが表示されないこと
4.  Relationに`undefined`が表示されないこと(idとTypeを表示)

## Firefox用

### パレットのアイコン

#### 背景

1.  5.0.0でType定義の編集機能を追加しました
2.  編集機能用のアイコンのボタンのデフォルトスタイルが、Firefoxで異なるため、パレットのレイアウトが崩れていました。

#### -- 手段 --

1.  Editor1を選択
2.  Termモードにする
3.  `Select Label [Q]`ボタンをクリックする
4.  パレットの操作アイコンが1行で表示されること

### コンテキストメニュー

#### 背景

1.  5.0.0の開発中にFirefoxで、マウスの右ボタンを押下するとコンテキストメニューが開き、放すと閉じるバグがありました。
2.  Firefoxではマウスの右クリックでclickイベントが発火します。
3.  MouseEventのFirefoxの独自プロパティ`which`を使って、クリックしたボタンを判別し、右クリックの時はコンテキストメニューを閉じません。

#### -- 手段 --

1.  FirefoxでEditorを開く
2.  マウスの右ボタンを押下する
3.  コンテキストメニューが表示されること
4.  マウスの右ボタンを放す
5.  コンテキストメニューが表示されたままであること

### Gridの位置

#### 背景

1.  Firefoxでは大量のSpanからoffsetTop/offsetLeftを取得すると意図しない値が取れることがあります
2.  代わりにgetBoundingClientRect()を使います

#### -- 手段 --

1.  Multi tracks
2.  <http://pubannotation.org/docs/sourcedb/PMC/sourceid/1315279/divs/10/annotations.json>
3.  Gridの位置がずれないこと

## パレットからのインスタンス選択

### 背景

1.  5.0.0でTypeの編集機能に、Typeのインスタンスを選択する機能を追加しました

### -- 手段 --

1.  Editor1を選択
2.  Termモードにする
3.  `Select Label [Q]`ボタンをクリックする
4.  `Select all the cases of this type`ボタンをクリックする
5.  Typeを持つEntityがすべて選択されること
6.  TypeにAttributeはあってもなくても選択されること
7.  Relationモードにする
8.  `Select Label [Q]`ボタンをクリックする
9.  `Select all the cases of this type`ボタンをクリックする
10. Typeを持つRelationがすべて選択されること

## 別のannotatianを開いて高さが再計算されること

### 背景

1.  annotationによって行数が変わるので高さを再計算しなくてはいけません。

### -- 手段 --

1.  1_annotations.jsonを開く
2.  multi_tracks.jsonを開く
3.  高さが再計算されること
4.  下側の隙間が狭いこと

## line-height変更

### 背景

1.  4.1.8でtext−boxの下の隙間を小さくした
2.  4.1.16の開発中にモジュール読み込み構文の修正漏れでエラーを起こしていました。

### -- 手段 --

1.  Setingダイアログを開く
2.  line-heightを変更する
3.  高さが再計算されること
4.  下側の隙間が狭いこと

## ファイル読み込み時の認証情報入力

### 背景

1.  4.1.19からBasic認証付きのanntation.jsonの読み込みに対応しました。

### -- 手段 --

1.  <http://127.0.0.1:8000/dev/private.json> を読み込む
2.  認証ダイアログが開くこと
3.  ユーザーに`Jin-Dong Kim`、パスワードに`passpass`を設定してログインボタンを押す
4.  annotations.jsonを読み込めること
5.  一度認証に成功するとブラウザがユーザーとパスワードを記憶します。もう一度試す場合はブラウザを再起動すること

## Entityを作成すると自動選択

### 背景

1.  新規EntityのIDをanntotian.jsonのdennotationのidから連番で降っています
2.  TではじまるIDを生成したIDとして扱っていました
3.  annotation.jsonにidがTではじまって数字以外を含むdennotation（たとえばT1.a.b）を入れると新規IDが常にTNaNになります
4.  Entityを何個作ってもTNaNが振られます
5.  作成後IDでDOMを選択する際に、最初の一個が選択されます
6.  4.1.14で対応しました
7.  生成したIDをT数字のみに制限しました

### -- 手段 --

1.  Termモードにする
2.  Spanを作る
3.  Entityを追加する
4.  二つの作ったEntityが選択されること
5.  Spanを作る
6.  後に作ったSpanのEntityだけが選択されること(前に作ったSpanのEntityが選択されないこと)

### AttributeのあるEntityとAttributeのないEntityを選択しして、Attributeを編集、削除する

#### 背景

1.  5.0.0 の開発中に、Entityから削除対象のAttributeが取れなかった時にエラーが起きていました。

#### -- 手動 --

1.  AttributeがないEntityを選択
2.  AttributeがあるEntityも選択
3.  Attributeを編集する
4.  エラーが発生せずに更新されること
5.  Attributeを削除する
6.  エラーが発生せずに削除されること

## 外部JavaScriptでURLパラメータから属性に設定した値が反映されること

### 背景

1.  4.5.0でURLパラメータを読むのをやめました
2.  外部のJavaScriptでtextae-editorに設定した属性は読みます
3.  外部のJavaScriptでtextae-editorにURLパラメータの値を設定するサンプルの動作確認をします

### -- 手段 --

1.  <http://localhost:8000/dist/editor.html?mode=edit&source=%2Fdev%2F1_annotations.json> を開く
2.  1_annotationsが表示されること
3.  Editor1を選択する
4.  Editモードであること

## 上下キーでSpanとEntityの選択を切り替える

### 上キーでSpanとEntityの選択を切り替える

1.  Termモードにする
2.  Spanを選択する
3.  `上キー`を押す
4.  Spanの一番先頭のTypeのlabelが選択されること
5.  複数EntityがあるTypeのlabelを選択する
6.  `上キー`を押す
7.  Typeの一番先頭のEntityが選択されること

### 下キーでSpanとEntityの選択を切り替える

1.  Termモードにする
2.  複数EntityがあるTypeの一つのEntityを選択する
3.  `下キー`を押す
4.  Typeのlabelが選択されること
5.  複数EntityがあるTypeのlabelを選択する
6.  `下キー`を押す
7.  TypeのSpanが選択されること

## Term/Simple 自動切り替え

### Termモードになるannotationの初期表示

1.  編集モードで開く
2.  Relationのあるannotationを読み込む
3.  （editor1、distでは1_annotations.jsonを読み込む）
4.  Termボタンが押下状態であること
5.  Simpleボタンが押下状態でないこと

### Simpleモードになるannotaionの初期表示

1.  Relationがなく同一TypeのEntityを複数もつSpanがないannotationを読み込む
2.  （editor2、distでは2_annotations.jsonを読み込む）
3.  Termボタンが押下状態であること
4.  Simpleボタンが押下状態であること

### RelationモードからTerm/Simpleへの自動切り替え

#### Termモードになる場合

1.  Relationがあるannotationを読み込む
2.  （editor1、distでは1_annotations.jsonを読み込む）
3.  Relationボタンを押す
4.  Relationモードになること
5.  Termボタンを押す
6.  Termモードになること

#### Simpleモードになる場合

1.  Relationがなく同一TypeのEntityを複数もつSpanがないannotationを読み込む
2.  （editor2、distでは2_annotations.jsonを読み込む）
3.  Relationボタンを押す
4.  Relationモードになること
5.  Termボタンを押す
6.  Simpleモードになること

## 行の高さ調整アイコン

### 背景

1.  4.1.12で行の高さ調整アイコンを追加しました。
2.  4.1.16の開発中にモジュール読み込み構文の修正漏れでエラーを起こしていました。

### -- 手段 --

1.  もっとも高いGridを削除する
2.  `Adjust LineHeight`アイコンをクリックする
3.  高さが調整されること
4.  もっとも高いGridより高いGridを作る
5.  `Adjust LineHeight`アイコンをクリックする
6.  高さが調整されること

## Simpleモードで上のTypeにAttributeがあるときにAttributeが下のTypeの背後に隠れないこと

### 背景

1.  5.0.0からAttributeを追加しました
2.  Simpleモードでは、Attributeが下のTypeに隠れてしまいました。
3.  いままではTypeGapを含めた高さをTypeDomに固定値で設定していました。SimpleモードではLabelの高さの固定値でした。
4.  Attributeの数に応じてTypeDomの高さを自動調整するために、TypeDom内のDomのレイアウトを修正しました。
5.  TypeDomの中に、TypeGapの高さを設定するためのTypeGap用のDOM要素を追加し、TypeGapに応じた高さの設定をTypeDomから分離しました。
6.  LabelとAttributeを表示するDOM要素TypeValuesを追加しました。この高さをautoにしAttributeの数に応じて可変にしました。
7.  Gridの位置は、TypeGap + EntityPane + Label + Attributeの高さの和を、Span座標から引いた位置に絶対指定で配置します。

### -- 手段 --

1.  Termモードにする
2.  Spanを作る
3.  Typeを2つ以上作る
4.  最下段以外のTypeにAttributeを追加する
5.  Simpleモードでにする
6.  最下段以外のTypeのAttributeが、その下のTypeの背後に隠れないこと

## コントロールバー

### control属性

#### 背景

1.  4.5.0からhtml上のcontrol属性でコントロールバーを表示・非表示を設定できるようになりました

#### -- 手段 --

1.  control属性が`visible`のEditorは選択しなくてもコントロールバーが表示されていること（editor2）
2.  control属性が`hidden`のEditorを選択してもコントロールバーが表示されないこと（editor3）

### Editor毎に表示

#### 背景

1.  4.4.3まで複数Editorがあってもコントロールバーを一つ表示していました
2.  4.5.0からコントロールバーはEditor毎に表示します

#### -- 手段 --

1.  各Editorの最上部にコントロールバーが表示されないこと
2.  編集可能なEditorを選択する（editor1）
3.  Editorの上部にコントロールバーが表示されること
4.  Viewモードにする
5.  コントロールバーが表示されたままであること

### スクロールしたときにEditorの表示領域上部に張り付く

#### 背景

1.  5.0.0のコンテキストメニュー追加時に、コントロールバーのみstickyして、コンテキストメニューはstickyしないことにしました。

#### -- 手段 --

1.  Editorを選択する
2.  ブラウザをスクロールする
3.  Editorがスクロールしても、コントロールバーがスクロールアウトせず、Editorの最上部にいつづけること
4.  ブラウザをもっとスクロールする
5.  Editorがスクロールアウトするときに、コントロールバーも一緒にスクロールアウトすること

### Editorの幅に合わせて折り返し

#### 背景

1.  コントロールバーはEditorの幅に合わせて、折り返してアイコンを表示します
2.  コントロールバーの高さが固定であったため、2段目以降はにアイコンだけが表示されていました
3.  4.5.1からコンロトールバーの高さも調整します

#### -- 手段 --

1.  ウインドウの幅をコントロールバーより短くする
2.  アイコンが2段以上に折り返されて表示されること
3.  アイコンの高さに合わせて、コントロールバーの高さが伸びること

### TextAE

1.  TextAEをクリックすると新しいタブで`http://textae.pubannotation.org/`が開くこと

## WindowsのChromeで最大化ボタンを押した時にGridの位置がズレる

### 背景

1.  4.4.3で発見
2.  リサイズに合わせてGridが移動したあとにSpanが移動しているようにみえる
3.  リサイズ時のGridの移動を二回行うことで解消
4.  本当はキューとかで管理して、最後のGrid移動の後に一回だけ追加したい
5.  5.0.0の開発中に3の処理が不要になっていることを確認して削除した

### -- 手段 --

1.  development.htmlを編集してeditorを一つにする
2.  <http://pubannotation.org/projects/ICD10/docs/sourcedb/PubMed/sourceid/10024669/annotations.json> を開く
3.  最大化ボタンを何度か押す
4.  GridとSpanの位置がずれないこと
