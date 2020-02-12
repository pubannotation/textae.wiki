# 受け入れテスト

共通確認項目

1.  `npm run dist`を実行します
2.  `npm run watch`を実行します
3.  <http://localhost:8000/dist/demo/development.html> を開きます
4.  ブラウザの開発ツールを起動します。
5.  以下のテストを実行して、エラーが出ないこと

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

## コピー&ペースト

### span

1.  Spanを選択してコピーする
2.  他のSpanを選択して貼り付ける
3.  選択したSpanの全てのEntityとAttributeが、対象Spanに張り付く
4.  Relation、Modificationはコピーされない

### Type

1.  Typeを選択してコピーする
2.  他のSpanを選択して貼り付ける
3.  選択したTypeの全てのEntityとAttributeが、対象Spanに張り付く
4.  Relation、Modificationはコピーされない

### Entity

3.  Entityを選択してコピーする
4.  他のSpanを選択して貼り付ける
5.  選択した全てのEntityとそのAttribute、対象Spanに張り付く
6.  Relation、Modificationはコピーされない

## configでEntityのTypeにlabel属性を定義

### 背景

1.  4.3.0からconfigにEntityのTypeにlabelを定義できるようになりました

### -- 手段 --

1.  labelが定義されたconfig入りannotationを指定してEditorをひらく（editor1）
2.  Entityを選択する
3.  `w`キーを押して、Typeを`http://www.yahoo.co.jp`に変更します
4.  Typeの表示が`Regulation`になること
5.  Vアイコンを押してViewモードに切り替える
6.  Typeのラベルがリンクになること
7.  リンクをクリックすると`http://www.yahoo.co.jp`が開くこと

## shiftを押してSpanを選択

### 背景

1.  Spanのidを文字列順ソートして、正しい並び順を取得できなかったことがあります

### -- 手段 --

1.  idが100を跨いぐSpanを含む範囲を、後ろから選択する
2.  範囲内のSpanを全て選択できること

### コピー

1.  shiftで複数のSpanをえらぶ
2.  コピーする
3.  貼り付けする
4.  選択してるSpanの全てのEntityがコピーされること

### 削除

1.  shiftで複数のSpanをえらぶ
2.  削除する
3.  選択してるSpanが全て削除されること

## Termモード

### 背景

1.  4.1.18でtextをRelationより前に表示するようにしました。

### -- 手段 --

1.  Termモードにする
2.  textがRelationとRelationのラベルの手前に表示されること

## Modification

### 見た目

1.  Entityにnegationだけなら、Entityの上にxを表示
2.  Entityにspeculationだけなら、Entityの上に?を表示
3.  Entityにnegationとspeculationがついたら、xの上に?を表示

### ボタン

1.  選択したEntity/Relationが全てnegation/speculationを持つと押下状態になる

### 編集

1.  Entity/Relationを選択し
2.  negation/speculationボタンを押下状態にするとx/?がつく
3.  negation/speculationボタンを押下状態を解除するとx/?が外れる

### Undo/Redo

1.  RelationモードでEntityのModification編集を戻す、やりなおす
2.  RelationモードでRelationのModification編集を戻す、やりなおす

## Type定義編集をannotationファイルに保存

### Entity

1.  Editor1を選択する
2.  Termモードにする
3.  Entityを選択する
4.  `Change Label[W]`ボタンを押す
5.  既存のValueを消す
6.  `pro`を入力
7.  `productionCompany@http://dbpedia.org/ontology/productionCompany`を選択
8.  OKボタンを押す
9.  `Upload [U]`ボタンを押す
10. `Click to see the json source in a new window.`をクリック
11. `config.Entity Types`に`{"id":"http://dbpedia.org/ontology/productionCompany","label":"productionCompany"}`が含まれていること

### Relation

1.  Editor1を選択する
2.  Relationモードにする
3.  Relationを選択する
4.  `Change Label[W]`ボタンを押す
5.  既存のValueを消す
6.  `pro`を入力
7.  `productionCompany@http://dbpedia.org/ontology/productionCompany`を選択
8.  OKボタンを押す
9.  `Upload [U]`ボタンを押す
10. `Click to see the json source in a new window.`をクリック
11. `config.Relation Types`に`{"id":"http://dbpedia.org/ontology/productionCompany","label":"productionCompany"}`が含まれていること

## Attributeの削除

### 背景

1.  5.0.0でAttributeを導入した際に、Attributeの削除ができませんでした。
2.  編集後のAttributeと同じAttributeを編集前のAttributeから探してきて、すべて見つかったときには変更なしとしてモデルの更新をスキップしていました。
3.  Attributeを減らしたときに変更があることを検知できませんでした。
4.  5.0.2で修正

### -- 手段 --

1.  Termモードにする
2.  AttributeのあるEntityを選択する
3.  Wキーを押す
4.  `Remove`ボタンを押す
5.  OKボタンが押す
6.  選択したEntityからAttributeが削除されること

## Attributeの追加

### 背景

1.  5.0.0でAttitudeを追加しました

### -- 手段 --

#### コントロールバー

1.  Termモードにする
2.  Entityを選択する
3.  `Add Attributes [T]`ボタンを押す
4.  Attributeが追加されること

#### ショートカットキー

1.  Termモードにする
2.  Entityを選択する
3.  Tキーを押す
4.  Attributeが追加されること

#### 1つのEntityは同一のPredicateのAttributeをひとつまでしか持てない

##### ショートカットキー

1.  Termモードにする
2.  Entityを選択する
3.  Tキーを押す
4.  Attributeが追加されること
5.  Tキーを押す
6.  Attributeが追加されないこと

##### 編集ダイアログ

1.  Termモードにする
2.  Entityを選択する
3.  Tキーを押す
4.  Attributeが追加されること
5.  Wキーを押す
6.  `add an attribute`ボタンを押す
7.  Predicate欄に`some_predicate`を入力する
8.  OKボタンが押せなくなること
9.  赤字で`An entity cannot have more than one attribute with the same predicate`が表示されること

#### 1つのattributeを複数回レンダリングしないこと

##### 背景

1.  5.0.0の開発中にattributesを二重表示するバグがありました

##### -- 手段 --

1.  Spanを作る
2.  attributesを追加する
3.  包含Spanを作る
4.  最初に作ったSpanのAttributeが2個表示されないこと

## アノテーション保存時にメッセージをalertify.jsで表示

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

## SimpleモードでのEntity追加したらメッセージをalertify.jsで表示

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

## コンフィグレーション保存

### 背景

1.  5.0.0 でコンフィグレーションの保存機能を追加しました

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

### コンフィグレーション保存時にメッセージをalertify.jsで表示

#### 背景

1.  5.0.0 開発中にサーバーに保存するときの、トーストメッセージが間違っていました

#### -- 手段 --

1.  editor1を選択
2.  `Select Label [Q]`ボタンをクリックする
3.  コンフィグレーション保存ダイアログを開く
4.  `Save`ボタンをクリックする
5.  右上に`configuration saved`と緑色のトースト表示がされること

## ローカルファイルからアノテーション読み込み

### ファイルが指定されていなければOpenボタンを押せない

1.  アノテーション読み込みダイアログを開く
2.  Localのファイルが選択されていない時は`Open`ボタンは無効

### ローカルファイルからはテキストファイルが読み込める

#### 背景

1.  5.0.0 で機能を追加

#### 手段

1.  `target.txt`をファイルから読み込む
2.  アノテーションが読み込めること

### JSONでもテキストでもないファイルをファイルから読み込んだらエラーをalertify.jsで表示

#### 背景

1.  エラーが起きていました
2.  5.0.0 で対応

#### 手段

1.  適当なjsonでもtextでもないファイルを読み込む
2.  右上に`ファイル名(local file) is not a annotation file or its format is invalid.`と赤色のトースト表示がされること

## コンフィグレーション読み込み

### 背景

1.  5.0.0 でEntityとTypeの定義を書いたコンフィグレーションを動的に（htmlのconfig属性以外の方法で）読み込みできるようになりました。

### URLが指定されていなければOpenボタンを押せない

1.  editor1を選択
2.  `Select Label [Q]`ボタンをクリックする
3.  コンフィグレーション読み込みダイアログを開く
4.  URLが空の時は`Open`ボタンは無効
5.  Localのファイルが選択されていない時は`Open`ボタンは無効

### JSONでないファイルをサーバーから読み込んだらエラーをalertify.jsで表示

#### 背景

1.  5.0.0の開発中にエラーが起きていました
2.  5.0.0 で対応

#### 手段

1.  editor1を選択
2.  `Select Label [Q]`ボタンをクリックする
3.  コンフィグレーション読み込みダイアログを開く
4.  URL欄に`development.html`を入力し、`Open`ボタンを押して、サーバーから読み込む
5.  右上に`http://localhost:8000/dist/demo/development.html is not a configuration file or its format is invalid.`と赤色のトースト表示がされること

### JSONでないファイルをファイルから読み込んだらエラーをalertify.jsで表示

#### 背景

1.  editor1を選択
2.  `Select Label [Q]`ボタンをクリックする
3.  コンフィグレーション読み込みダイアログを開く
4.  エラーが起きていました
5.  5.0.0 で対応

#### 手段

1.  適当なjsonでもtextでもないファイルを読み込む
2.  右上に`ファイル名(local file) is not a configuration file or its format is invalid.`と赤色のトースト表示がされること

## Firefox用

### Gridの位置

#### 背景

1.  Firefoxでは大量のSpanからoffsetTop/offsetLeftを取得すると意図しない値が取れることがあります
2.  代わりにgetBoundingClientRect()を使います

#### -- 手段 --

1.  <http://pubannotation.org/docs/sourcedb/PMC/sourceid/1315279/divs/10/annotations.json> を開く
2.  Gridの位置がずれないこと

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

## AttributeのあるEntityとAttributeのないEntityを選択しして、Attributeを編集、削除する

### 背景

1.  5.0.0 の開発中に、Entityから削除対象のAttributeが取れなかった時にエラーが起きていました。

### -- 手動 --

1.  AttributeがないEntityを選択
2.  AttributeがあるEntityも選択
3.  Attributeを編集する
4.  エラーが発生せずに更新されること
5.  Attributeを削除する
6.  エラーが発生せずに削除されること

## Term/Simple 自動切り替え

### Termモードになるannotationの初期表示

1.  Editor1を選択
2.  Termボタンが押下状態であること
3.  Simpleボタンが押下状態でないこと

### Simpleモードになるannotaionの初期表示

1.  Editor2を選択
2.  Termボタンが押下状態であること
3.  Simpleボタンが押下状態であること

### RelationモードからTerm/Simpleへの自動切り替え

#### Termモードになる場合

1.  Editor1を選択
2.  Relationボタンを押す
3.  Relationモードになること
4.  Termボタンを押す
5.  Termモードになること

#### Simpleモードになる場合

1.  Editor2を選択
2.  Relationボタンを押す
3.  Relationモードになること
4.  Termボタンを押す
5.  Simpleモードになること

## namespace

### 背景

1.  4.1.11から`annotations.json`にnamespaceを書けるようになりました。
2.  prefixが`_base`だとhttpで始まらない全てのTypeに反映されます
3.  uriで指定した値とTypeが結合して、uriになります
4.  prefixが`_http`以外はprefixと一致した部分が置きかわります
5.  5.0.5でselection attributeとstring attributeにもnamespaceを適用しました。

### -- 手段 --

1.  Viewモードで`prefix.json`を開く
2.  最初のSpanのTypeがpubannotation.orgへのリンクになっていること
3.  最初のSpanのAttributeがpubannotation.orgへのリンクになっていること
4.  第二のSpanのTypeが「googleでproteinを検索した結果画面」へのリンクになっていること
5.  第二のSpanのAttributeが「googleでproteinを検索した結果画面」へのリンクになっていること
6.  第三のSpanのTypeがabc.comへのリンクになっていること(abc.comを開くとabc.go.comへ自動的に遷移します)
7.  第三のSpanのAttributeがabc.comへのリンクになっていること(abc.comを開くとabc.go.comへ自動的に遷移します)

### namespaceを更新しない

1.  アノテーション保存ダイアログを開く
2.  ソースを表示する
3.  namespace に id を追加していないこと

## Relationをホバーする

1.  Relationモードにする
2.  Relationのラベルをホバーする
3.  Relationのラベルが濃くなること
4.  Relationの線が太くなること
5.  Relationの矢印が大きくなること

## Relationを選択する

### 背景

1.  5.0.0の開発中に初期表示されているGoogle Chromeでは初期表示しRelationを選択しても太くならないことに気が付きました。

### 初期表示されているRelation

1.  Relationモードにする
2.  初期表示されているRelationを選択する
3.  Modificationが太字になること
4.  Relationは線が太くなる、矢印が大きくなる、ラベルが太字になること（Google Chromeでは線が太くならない）
5.  Relationを選択したときに、speculationが隠れないこと
6.  コントロールバーの`label入力`アイコンが有効になること
7.  コントロールバーの`negation`アイコンが有効になること
8.  コントロールバーの`speculation`アイコンが有効になること
9.  コントロールバーの`delete`アイコンが有効になること

### 作成したRelation

1.  Relationモードにする
2.  Relationを作成する
3.  作成したRelationを選択する
4.  Modificationが太字になること
5.  Relationは線が太くなる、矢印が大きくなる、ラベルが太字になること
6.  Relationを選択したときに、speculationが隠れないこと
7.  コントロールバーの`label入力`アイコンが有効になること
8.  コントロールバーの`negation`アイコンが有効になること
9.  コントロールバーの`speculation`アイコンが有効になること
10. コントロールバーの`delete`アイコンが有効になること

## ワイルドカードありのtypeを追加したときに、既存のEntityに設定が反映されること

### 背景

1.  5.0.0からtype定義にはワイルドカード`*`を導入しました。
2.  idがワイルドカード`*`で終わるTypeのcolorとlabelは、idが前方一致するtypeに反映されます。
3.  一致したtype定義がcolorとlabelを持つ場合は、それが優先されます。
4.  Type定義を更新しても、Spanを移動するなどして再レンダリングされるまで、既存のEntityの色に反映されませんでした。
5.  5.0.2で修正

### -- 手段 --

1.  Termモードにする
2.  `Select Label [Q]`ボタンをクリックする
3.  `Add new type`ボタンをクリックする
4.  `Id`欄に`http*`を入力する
5.  `Color`欄を変更する
6.  `OK`ボタンを押す
7.  既存のEntityの色が変わること

## editorを選択して、Entityをクリックすると、Entityが選択される

### 背景

1.  4.4.0の開発中に、Editorのfocus out時に、要素の選択解除をしたら、Entityクリック時にEntityが選択できなくなりました
2.  イベントの発生順序がmouse up, focus out, focus inのため、Entity選択後に、選択解除されます

### -- 手段 --

1.  Termモードにする
2.  Editorをクリックする
3.  Entityをクリックする
4.  Entityの真ん中が赤くなること

## ブラウザをリサイズして、カーソルがぐるぐる中にEditorをクリックした

### 背景

1.  4.3.4開発中のできごと
2.  ぐるぐる表示中は、操作禁止にするためEditorのbefore擬似要素をz−index最大で表示しています
3.  before擬似要素の表示位置はwindowサイズ100%です
4.  before擬似要素のfocusイベントも親要素のfocusイベントとして発火します
5.  z−indexが同じ要素html上後の要素の方が上に描画されます
6.  ぐるぐる表示中はどのEditorをクリックしても、一番したのEditorのfocusイベントが発火します
7.  ぐるぐる表示をbefore擬似要素から、divに変更します。また、divはtoolが管理して一つだけ持ちます。

### -- 手段 --

1.  Termモードにする
2.  ブラウザをリサイズする
3.  ぐるぐるが出ている間にEditorをクリックする
4.  一番下のEditorが選択されずに、クリックしたEditorが選択されること

## multi tracks

### Editモード

#### 背景

1.  multi tracksでもjson上のannotation.textの位置は変わりません。
2.  JSON validatorの導入時にannotation.textをtrack内から取ろうとするバグがありました。
3.  4.1.10でalertからトーストに表示方法を変更しました
4.  5.0.0で`Upload`ボタンの制御を有効無効から、星マークの有無に変更しました

#### -- 手段 --

1.  multi_tracks.jsonが読み込めること
2.  読み込んだ時にトーストが表示されること
3.  文面は`track annotations have been merged to root annotations.`
4.  Relationにtrack idが表示されること
5.  `Upload`ボタンに星マークがつくこと

### Viewモード

#### 背景

1.  4.1.13からViewモードでは、トーストを表示しません
2.  4.1.13からViewモードでは、`Upload`ボタンを有効にしません
3.  4.5.6から？Viewモードでは、トーストを表示します
4.  5.0.0で`Upload`ボタンの制御を有効無効から、星マークの有無に変更しました

#### -- 手段 --

1.  Editor2を開く
2.  Viewモードにする（View-SimpleモードでないとTermモードに自動遷移します）
3.  `multi_tracks.json`を開く
4.  読み込んだ時にトーストが表示されること
5.  文面は`track annotations have been merged to root annotations.`
6.  `Upload`ボタンに星マークがつくこと

## アノテーション保存

### Relationのフォーマット

#### 背景

1.  5.0.0で、Attributeを扱う様になった時に内部的に型の名前とAttributeをあわせて管理するTypeModelを導入しました
2.  Relationの保存時にフォーマットを修正する処理が抜けていました
3.  5.0.1で対応

#### -- 手段 --

1.  アノテーション保存ダイアログを開く(editor0)
2.  `Click to see the json source in a new window`をクリックする
3.  Relationのフォーマットが `"relations":[{"id":"R1","pred":"associated_with","subj":"T0","obj":"T1"},{"id":"R2","pred":"associated_with","subj":"T2","obj":"T3"},{"id":"R3","pred":"associated_with","subj":"T4","obj":"T5"},{"id":"R4","pred":"associated_with","subj":"T6","obj":"T7"}]`であること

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

## 作ってUndoしてもキーボードショートカットが有効

### 背景

1.  4.3.4からキーボードイベントをbody全体からeditor単位でとるように変更
2.  editorかその子要素（SpanかEntity Type）がフォーカスを持っていないとキーイベントが拾えない
3.  通常の削除時は右要素を自動選択する
4.  作成のUndo時は、削除を実行するが、自動選択しない
5.  Focus対象がなくなった時に自動でeditorを選択するようにした

### -- 手段 --

#### Termモード

1.  Termモードにする
2.  Spanを作成する
3.  Spanが選択されること
4.  Undoする
5.  Spanが削除されること
6.  `Hキー`を押してキーボードヘルプが表示されること

#### Relationモード

1.  Relationモードにする
2.  Relationを作成する
3.  Undoする
4.  Relationが削除されること
5.  `Hキー`を押してキーボードヘルプが表示されること

## Span作成、Relation作成をRedoしてもキーボードショートカットが有効

### 背景

1.  Span作成時、Spanを選択してSpanをfocusする
2.  Relation作成時は、Spanを選択解除して、Spanをblurする
3.  手動でRelationを作る時はeditorをfocusしていた
4.  RedoでRelationを作る時は、editorをfocusしておらず、focusがbodyに移った
5.  キーボードイベントが取得できなくなった
6.  4.5.6でRedoでRelationを作成時もeditorをfocusするようにした

### -- 手段 --

1.  Spanを２つ作る
2.  Relationモードにする
3.  Relationを作る
4.  `z`キーを3回押して、1-3の操作をUndoする
5.  `y`キーを3回押して、1−3の操作をRedoする
6.  `Hキー`を押してキーボードヘルプが表示されること

## ステータスバーの表示

### URLをデコードして表示する

#### 背景

1.  URLが長い場合に、 `Source:` の後ろで改行され、URLがフッターの範囲外に出てしまい表示されていませんでした
2.  日本語URLは長いため、上記の現象がおきやすかったです
3.  5.0.0 からステータスバーに表示するURLをURLデコードします

#### -- 手段 --

1.  <http://pubannotation.org/projects/%E6%96%B0%E7%9D%80%E8%AB%96%E6%96%87%E3%83%AC%E3%83%93%E3%83%A5%E3%83%BC/docs/sourcedb/FirstAuthor/sourceid/10005/divs/0/annotations.json> を読み込みます
2.  `http://pubannotation.org/projects/新着論文レビュー/docs/sourcedb/FirstAuthor/sourceid/10005/divs/0/annotations.json` と表示されること

### URLが長いときは...を表示する

#### 背景

1.  URLが長い場合に、 `Source:` の後ろで改行され、URLがフッターの範囲外に出てしまい表示されていませんでした
2.  5.0.0 からステータスバーに表示するURLが長いときは省略して表示し、改行されないようにしました

#### -- 手段 --

1.  Editor0を選択
2.  ブラウザの幅を縮める
3.  URLの末尾が切れて`...`が表示されること

### annotationsファイルをURLで読み込んだとき

1.  絶対URLパスで読み込んだとき、ファイルの絶対パスが表示されること（editor0）
2.  絶対URLパスで読み込んだとき、リンクが開けること（editor0）
3.  相対URLパスで読み込んだとき、ファイルの絶対パスが表示されること（editor1）
4.  相対URLパスで読み込んだとき、リンクが開けること（editor1）

### annotationsファイルをローカルファイルから読み込んだとき

1.  annotationsファイルのファイル名と`(local file)`が表示されること

### annotationsをinlineで指定したとき

1.  inlineでannotationsファイルを読み込んだ場合は`inline`が表示されること（editor5）

## text-boxの下側の空白が狭い

### 背景

1.  line-heightで行の高さを設定すると上下に伸びる
2.  上だけに伸びているように見せたい
3.  上はpadding-topで隙間を開けることができる
4.  下の隙間を減らしたい
5.  4.1.8でpadding-topを無視して高さを設定しなおす事で実現
6.  4.5.6でinlineアノテーションに含まれる連続した空白を読み取るために`textae-editor`に`white-space:pre`スタイルを設定しました
7.  このときHTMLタグの改行も表示に反映され、text-boxの下の幅が広くなっていました
8.  5.0.0で`textae-editor__body`と`textae-editor__footer`から改行を取り除いて、text-boxの下を狭くしました

### -- 手段 --

#### 初期表示

1.  annotationを開く
2.  下側の隙間が狭いこと

#### TypeGap変更

1.  Setingダイアログを開く
2.  TypeGapを変更する
3.  高さが再計算されること
4.  下側の隙間が狭いこと

### リサイズ時に高さが再計算されること

#### 背景

1.  リサイズすると行数が変わるので、高さを再計算します。
2.  4.1.11で対応しました。

#### -- 手段 --

1.  1_annotations.jsonを開く
2.  リサイズする
3.  下側の隙間が狭いこと

## ショートカットキー

### 全体的な動作確認

#### 背景

1.  ショートカットキーを見直したので動作確認
2.  5.0.0でAttributeを追加するためにショートカットキーを追加しました

#### -- 手段 --

1.  図が正しくでること
2.  図の通りに動作すること

### New Entity

#### 背景

1.  EntityをEntryと間違えて書いた

#### -- 手段 --

1.  ショートカットキー図を表示する
2.  `E`の説明が`New Entity`であること

### Switch edit mode

#### 背景

1.  `Switch View mode` を `Switch edit mode` に変えた
2.  4.1.16でアイコンを変更した

#### -- 手段 --

1.  ショートカットキー図を表示する
2.  `F`と`M`の説明が`Switch edit mode`であること
3.  `F`と`M`のアイコンが`T/R`アイコンであること

### ショートカットキーFでのモード切り替え

#### 背景

-   モード切り替え時にSpanかEntityが選択されていたら、選択解除する
-   SpanとEntityは選択解除時に、対応するhtml要素をblurしていた
-   Editor、Span、Entityの全てからフォーカスが外れるため、キーボードショートカットが効かなくなった
-   blurは不要な処理なので削除した
-   4.5.6で対応

#### -- 手段 --

1.  Termモードにする
2.  Entityを選択する
3.  `F`キーを押す
4.  Relationモードになること
5.  `F`キーを押す
6.  Termモードになること

## Block Spanを通常のSpanに戻したら、折り返しをやめる

### 背景

1.  5.0.0の開発中に発生
2.  `textae-editor__span--wrap`追加判定ロジックを、Block Spanのときのみ追加するように修正しました。
3.  `textae-editor__span--wrap`削除判定ロジックも、Block Spanのときのみ実行していました。
4.  Block Span出なかったときも、`textae-editor__span--wrap`削除します。

### -- 手段 --

1.  Termモードにする
2.  通常のSpanを作る
3.  TypeをSentenceに変える
4.  Block Spanに変わる
5.  通常のSpanに戻す
6.  Spanが改行されること

## SpanのEntityにAttributeがある時、EntityのTypeを変えてもAttributeが消えない

### 背景

1.  5.0.0 の開発中に、AttributeのあるEntityのTypeを変えると、Attributeが消えました

### -- 手段 --

1.  Termモードにする
2.  Spanを作る
3.  Typeを作る
4.  Attributeを作る
5.  Typeを変更
6.  Attributeが表示されていること

## inlineで連続した空白を含むannotationを開けること

### 背景

1.  inlineのannotationのtextに、連続した空白が含まれていた場合、埋め込んだ時点で、１つの空白にまとめられていた
2.  annotationのtexteに、連続した空白が含まれていた場合、Editor上に表示する文字列ので、１つの空白にまとめられていた
3.  `textae-editor`クラスと、`textae-editor__body__text-box__paragraph-margin`クラスに、`white-space: pre`スタイルを指定が必要
4.  v4.5.7で対応

### -- 手段 --

1.  editor9を開く
2.  `stomach`のSpanがズレていないこと

## Type定義編集パレットの表示

### パレットの表示項目

#### Termモード

1.  config入りannotationを指定してEditorをひらく(1_annotations.json)
2.  Termモードにする
3.  パレットを開く
4.  全行にTypeのidが表示されること
5.  idが`http://wwww.yahoo.co.jp`のTypeのlabelに`Regulation`が表示されること
6.  idがURLのTypeの右端にアイコンが表示される
7.  Typeの使用数が表示されること
8.  全選択ボタンが表示されること
9.  編集ボタンが表示されること
10. 削除ボタンが表示されること
11. EntityがないTypeの削除ボタンが有効であること

#### Relationモード

1.  config入りannotationを指定してEditorをひらく(1_annotations.json)
2.  Relationモードにする
3.  パレットを開く
4.  全行にTypeのidが表示されること
5.  idがURLのTypeの右端にアイコンが表示される
6.  Typeの使用数が表示されること
7.  全選択ボタンが表示されること
8.  編集ボタンが表示されること
9.  削除ボタンが表示されること

#### Lock Edit Config

1.  config入りannotationを指定してEditorをひらく(1_annotations.json)
2.  Termモードにする
3.  設定ダイアログをひらく`Lock Edit Config`にチェックを入れること
4.  パレットを開く
5.  全選択ボタンが表示されないこと
6.  編集ボタンが表示されないこと
7.  削除ボタンが表示されないこと

### モードに応じてパレットに表示するTypeを変更

#### Termモード

1.  Termモードにする
2.  パレットを開く
3.  EntityのTypeが表示されること

#### Simpleモード

1.  Simpleモードにする
2.  パレットを開く
3.  EntityのTypeが表示されること

#### Relationモード

1.  Relationモードにする
2.  パレットを開く
3.  RelationのTypeが表示されること

#### Viewモード

1.  Viewモードにする
2.  パレットが開けないこと

### パレットの表示位置

1.  Termモードにする
2.  Entityを選択する
3.  `Select Label [Q]`ボタンをクリックする
4.  パレットがボタンの近くに開くこと
5.  `Q`キーを押す
6.  パレットがマウスカーソルの近くに開くこと

### パレットは画面サイズに合わせて縮小する

#### 上下

1.  ブラウザの上下のサイズをパレットより小さくする
2.  Termモードにする
3.  Entityを選択する
4.  `Q`キーを押す
5.  パレットが画面からはみ出ないこと
6.  パレットの上下に1pxずつ隙間ができること
7.  スクロールして、画面外のTypeを選択できること

#### 左右

1.  ブラウザの左右のサイズをパレットより小さくする
2.  Termモードにする
3.  Entityを選択する
4.  `Q`キーを押す
5.  パレットが画面からはみ出ないこと
6.  パレットの左右に1pxずつ隙間ができること

### パレットは画面からはみ出ない

#### 下

1.  Termモードにする
2.  一番下の行のEntityを選択する
3.  `Q`キーを押す
4.  パレットが画面からはみ出ないこと

#### 右

1.  Termモードにする
2.  右端ギリギリのEntityを選択する
3.  `Q`キーを押す
4.  パレットが画面からはみ出ないこと

### パレットはドラッグできる

1.  Termモードにする
2.  Entityを選択する
3.  `Q`キーを押す
4.  パレットがドラッグアンドドロップで移動できること

## コンフィグレーションに変更があるときは保存ボタンに星マークを表示

### 背景

1.  5.0.0 でコンフィグレーションの保存機能を追加しました

### 手段

1.  editor0を選択
2.  Settingダイアログで`Lock Edit Config`のチェックを外す
3.  `Select Label [Q]`ボタンをクリックする
4.  コンフィグレーション保存ボタンに星マークがついていること
5.  Localに保存する
6.  コンフィグレーション保存ボタンに星マークが消えること
7.  Type定義を変更する
8.  コンフィグレーション保存ボタンに星マークがついていること
9.  UNDOする
10. コンフィグレーション保存ボタンに星マークが消えること
11. REDOする
12. コンフィグレーション保存ボタンに星マークがついていること
13. Localに保存する
14. コンフィグレーション保存ボタンに星マークが消えること

## Relationモード

### 背景色

1.  Relationモードにする
2.  背景が薄ピンク色になること

## shiftを押してSpanを範囲選択

1.  Termモードにする
2.  Spanを1つ選ぶ
3.  2つ以上のSpanを選んでいると、最後に選んだSpanだけが選択される
4.  shiftを押しながら２つ以上離れたSpanを選ぶ
5.  両端を含む、間のSpanが選択される
6.  Spanの他にEntityを選択していても選ばれる
7.  パラグラフが違っても選ばれる

## 複数Editorを切り替えた時に、オートコンプリートのsourceが切り替わる＠distribute

1.  <http://localhost:8000/dist/demo/bionlp-st-ge/demo-multi.html> を開く
2.  HTMLのautocompletion_ws属性でURLを指定してあるEditorを選択する（1つめのEditor）
3.  Entityを選択する
4.  `Change Label[W]`ボタンを押す
5.  既存のValueを消す
6.  `pro`を入力
7.  `productionCompany@http://dbpedia.org/ontology/productionCompany`を選択
8.  Entityのラベルが`productionCompany`になること
9.  autocompletion_ws属性を指定していないエディタを選択する（二つ目のEditor）
10. 1_annotations.jsonを読み込む
11. Entityを選択する
12. `Change Label[W]`ボタンを押す
13. 既存のValueを消す
14. `pro`を入力
15. `production coompany@http://dbpedia.org/ontology/productionCompany`を選択
16. Entityのラベルが`production coompany`になること

## autocompletion_ws属性

### autocompletion_ws属性でURLを指定すると、オートコンプリートの候補を指定URLから取得する

1.  <http://localhost:8000/dist/demo/bionlp-st-ge/demo-multi.html> を開く
2.  一つ目のEditorを選択する
3.  Entityを選択する
4.  `Change Label[W]`ボタンを押す
5.  既存のValueを消す
6.  `Lig`を入力
7.  候補に`Light stuff@http://www.yahoo.co.jp`が表示されること

### autocompletion_ws属性が指定されていなくても、configからオートコンプリートの候補を取得

1.  <http://localhost:8000/dist/demo/bionlp-st-ge/demo-multi.html> を開く
2.  二つ目のEditorを選択する
3.  Entityを選択する
4.  `Change Label[W]`ボタンを押す
5.  既存のValueを消す
6.  `pro`を入力
7.  候補に`production company@http://dbpedia.org/ontology/productionCompany`が表示されること

## 対象Denotationの削除して戻すと、連動してAttributeも戻ること

### Attributeを持つSpanを消して戻したら、Attributeが表示されること

#### 背景

1.  5.0.0の開発中に、Spanを消して戻したときに、元あったAttributeが表示されないことがありました。

#### -- 手段 --

1.  Termモードにする
2.  Spanを作る
3.  Attributeを追加する
4.  Spanを削除する
5.  戻す
6.  Attributeが表示されること

### Attributeを持つEntityを消して戻したら、Attributeが表示されること

#### 背景

1.  5.0.0の開発中に、Entityを消して戻したときに、元あったAttributeが表示されないことがありました。

#### -- 手段 --

1.  Termモードにする
2.  Spanを作る
3.  Typeの異なるEntityを追加する
4.  どちらかのEntityにAttributeを追加する
5.  Attributeを持つEntityを削除する
6.  戻す
7.  Attributeが表示されること

## 対象Denotationの削除に連動してModificationが消えること

### Modificationを持つSpanを消したら、Modificationも消えること

#### 背景

1.  5.0.0の開発中に、Spanを消しても、そのEntityのModificationがデータ上から消えずのこることがありました。

#### -- 手段 --

1.  Termモードにする
2.  Spanを作る
3.  Entityを作る
4.  Modificationを追加する
5.  Spanを削除する
6.  Modificationが削除されること。保存したデータからModificationが消えていること

## 選択中に削除すると右の要素を選択する

### Span

1.  Spanを選択する
2.  Spanを削除する
3.  右のSpanが選択されること

### Entity label

1.  Entity labelを選択する
2.  Entity labelを削除する
3.  右のEntity labelが選択されること

### Entity

1.  Entityを選択する
2.  Entityを削除する
3.  右のEntityが選択されること

### Spanを縮めて消した時に、次のSpanを選択

#### 背景

1.  4.4.1で対応
2.  ボタンか`d`キーでSpanを削除した時は、右のSpanを選択していたが、Spanを縮めて削除した時は選択していなかった

#### Boundary Detection有効時

##### Spanの耳をひっぱてちぢめる

1.  Termモードにする
2.  `Boundary Detection`ボタンを押下状態にする
3.  Spanを選択せずに右から縮めてSpanを消す
4.  右のSpanが選択されること
5.  Spanを選択せずに左から縮めてSpanを消す
6.  右のSpanが選択されること
7.  Spanを選択して右から縮めてSpanを消す
8.  右のSpanが選択されること
9.  Spanを選択して左から縮めてSpanを消す
10. 右のSpanが選択されること

#### Boundary Detection無効時

##### Spanの耳をひっぱてちぢめる

1.  Termモードにする
2.  `Boundary Detection`ボタンを押上状態にする
3.  Spanを選択せずに右から縮めてSpanを消す
4.  右のSpanが選択されること
5.  Spanを選択せずに左から縮めてSpanを消す
6.  右のSpanが選択されること
7.  Spanを選択して右から縮めてSpanを消す
8.  右のSpanが選択されること
9.  Spanを選択して左から縮めてSpanを消す
10. 右のSpanが選択されること

### Relationは選択解除

1.  Relationを選択する
2.  Relationを削除する
3.  選択解除されること

## TypeGap

### TypeGapのデフォルト値

1.  Settingダイアログを開く
2.  Simpleモードが0（変更不可）
3.  Termモードが2
4.  Relationモードが2

### TypeGapを変更したらLineHeightを自動計算する

1.  TypeGapを変更したらLineHeightを自動計算する
2.  Setting DialogのLineHeightの値が更新されること
3.  Gridが正しい位置に表示されること

### TypeGapの値が保存されている

#### 背景

1.  TypeGapの値を保存しなくなっていた。
2.  4.1.8で修正

#### -- 手段 --

1.  Relationモードにする
2.  TypeGapを3にする
3.  Simpleモードにする
4.  TypeGapが0になること
5.  Relationモードにする
6.  TypeGapが3になること

## Relation描画は非同期

### 高速にRelationのあるSpanを削除して戻す

#### 背景

1.  Relationの移動時にRelationのカーブの曲率を修正しています
2.  RelationのカーブはEntityの位置から決めます
3.  Relationの移動が非同期です
4.  Relationを作ってから移動するまでの間にEntityが削除されることがある
5.  RelationはModelからは削除されない（？）
6.  removedフラグをチエックする必要があります

#### -- 手段 --

1.  RelationのあるSpanを削除する
2.  `z`と`y`をできる限り高速に連打する
3.  30回、Undo/Redoを繰り返しても、エラーがでないこと

### 高速にRelationを作ってRelationを作る

#### 背景

1.  Relation描画は非同期です
2.  Relationを追加後、Relation描画開始前にデータを削除するとエラーが起きます
3.  Undo/Redo時は一連の処理が終わるまでRelationのレンダリングをスキップしています

#### -- 手段 --

1.  Relationを作る
2.  Relationを作る
3.  z, z, y, yを10回なるべく高速に繰り返す

### 高速にRelationを作ってModificationを作る

#### 背景

1.  Modificationの描画はRelation描画後に行います
2.  Relation描画は非同期です
3.  RelationにModificationを追加後、Modification描画開始前にデータを削除するとエラーが起きます
4.  Undo/Redo時は一連の処理が終わるまでRelationのModificationのレンダリングをスキップしています

#### -- 手段 --

1.  Relationを作る
2.  Modificationを足す
3.  z, z, y, yを10回なるべく高速に繰り返す

## 行の高さを変更してannotationを読み直すと行が再計算されること

### 背景

1.  ファイルを読み直したときに行の高さを再計算していませんでした
2.  4.4.3で再計算することにしました

### -- 手段 --

1.  Settingダイアログで行の高さを変更する
2.  行の高さが変わること
3.  Gridの位置が変わること
4.  読込みダイアログを表示
5.  URLからannotationを読み込む
6.  行の高さが再計算されること

## ファイル読み込み時のGridを再配置

### 背景

ファイル読み込み時のGridを再配置の契機が不自然だったので変更しました。

1.  前：TypeGapを-1以外に設定した時
2.  今：annotationDataが`all.change`イベントを出した時

### -- 手段 --

1.  読込みダイアログを表示
2.  URLからannotationを読み込む
3.  Gridが正しい位置に表示されること
4.  ローカルファイルからannotationを読み込む
5.  Gridが正しい位置に表示されること

## URLからアノテーション読み込み

### URLが指定されていなければOpenボタンを押せない

1.  アノテーション読み込みダイアログを開く
2.  URL欄が空の時は`Open`ボタンは無効
3.  Localのファイルが選択されていない時は`Open`ボタンは無効

### 読み込み失敗メッセージ

#### 背景

1.  読み込み失敗時のメッセージが素っ気なかった
2.  4.1.12から優しくなりました

#### -- 手段 --

1.  存在しないファイルを読み込む
2.  赤いトーストが表示されること
3.  `Could not load the target.`が表示されること

### annotation.json以外のファイルを読み込んだらエラーメッセージを表示する

#### 背景

1.  コンソールにエラーを表示して、ぐるぐるが出たままでした。
2.  継続して使うことができませんでした。
3.  4.4.3で導入
4.  5.0.0でエラーメッセージを`This is not a json file of annotations.`から詳細化しました。

#### -- 手段 --

1.  読込みダイアログを表示
2.  URL欄に`development.html`を入力
3.  `Open`ボタンをクリック
4.  赤いトーストが表示されること
5.  `http://localhost:8000/dist/demo/development.html is not a annotation file or its format is invalid.`が表示されること

### URLからはテキストファイルは読み込めない

#### 背景

1.  5.0.0 でローカルファイルからのテストファイル読み込み機能を追加しました。

#### 手段

1.  読込みダイアログを表示
2.  URL欄に`http://localhost:8000/dev/target.txt`を入力し、`Open`ボタンを押して、サーバーから読み込む
3.  右上に`http://localhost:8000/dev/target.txt is not a annotation file or its format is invalid.`と赤色のトースト表示がされること

## 自動レプリケーション機能

### Boundary Detection有効時の動作

1.  `Auto Replicate`ボタンを押下状態にする
2.  単語の一部を選択する
3.  単語単位でレプリカが作られること

### Boundary Detection無効時の動作

1.  `Auto Replicate`ボタンを押下状態にする
2.  単語の一部を選択する
3.  文字単位でレプリカが作られること

## 手動レプリケーション機能

### Boundary Detection有効時の動作

1.  Spanを選択する
2.  `Replicate`ボタンを押下する
3.  単語単位でレプリカが作られること

### Boundary Detection無効時の動作

1.  Spanを選択する
2.  `Replicate`ボタンを押下する
3.  文字単位でレプリカが作られること

### 元SpanのTypeのAttributeをコピーすること

#### 背景

1.  4.4.1でSpanをレプリケーションする際につけるTypeをdefaultから、元SpanについているTypeに変更しました
2.  5.0.0でEntityのTypeにAttributeが追加されました
3.  Attributeもレプリケーションできるようになりました

#### -- 手段 --

1.  Termモードにする
2.  レプリケーション可能な文字列のSpanにTypeを二種類以上、いずれかのTypeに複数のEntity、1つ以上のAttributeを作る
3.  上記Spanだけを選択する
4.  `Replicate Span annotation [R]`ボタンを押下する
5.  レプリカが作られること
6.  レプリカに、選択していたSpanのType（1つのラベルとすべてのAttribute）のEntityが一つずつ作られること

### AttributeのついたSpanをReplicateしてUndo/Redoできること

#### 背景

1.  5.0.0.でAttributeを追加しました。Replicateの対象にしました。
2.  Attributeを作成するためには対象となるEntityのidが必要です。
3.  コマンド実行時にEntityを作成してからAttributeを作成するコマンドを生成していました。
4.  Redoでコマンドを実行するときに、前回実行時に作成したAttributeを作るコマンドを破棄せずに追加するバグがありました。
5.  Redo後にUndoした際に、同じAttributeを2回消そうとしてエラーが起きていました。
6.  subCommandsをオブジェクトのプロパティとして持つのをやめ、コマンド実行時に生成したコマンドだけを`revert`関数に埋め込むようにしました。

#### -- 手段 --

1.  Termモードにする
2.  文字列`suppressor`のSpanにTypeを作る
3.  Attributeを追加する
4.  上記Spanだけを選択する
5.  `Replicate Span annotation [R]`ボタンを押下する
6.  レプリカが作られること
7.  レプリカに、選択していたSpanのTypeのAttributeが作られること
8.  Undoする
9.  Redoする
10. もう一度Undoする

## ステータスバーの表示非表示

### 背景

1.  4.1.6でステータスバーのデフォルト非表示になりました
2.  status_barオプションで切り替えます
3.  値はonとoffの２つです

### -- 手段 --

1.  属性のstatus_barにonを指定するとステータスバーが表示されること（editor1）
2.  属性のstatus_barを指定しないとステータスバーが表示されないこと（editor2）

## 最後のSpanを耳をひっぱて縮めて消す

### 背景

1.  4.4.1 の開発中
2.  Spanを耳をひっぱて縮めたときに、右のSpanを選択する機能を追加
3.  最後のSpanは右にSpanがいない。しかし選択しようとしてエラーを起こした

### -- 手段 --

1.  一番最後のSpanを耳をひっぱって縮めて消す
2.  エラーが起きないこと

## モデルからModificationを削除

### 背景

1.  Modificationの表示だけ消してモデルから消さないバグがありました
2.  同じIDのEntityを作った時に最初からModificationがついて表示されていました
3.  同じIDのRelationを作った時に最初からModificationがついて表示されていました
4.  4.4.1でEntity => Relation => Modificationの連鎖削除時に、モデルから消さないバグを修正しました

### Entity

1.  Entityを作る
2.  作ったEntityにModificationをつける
3.  作ったEntityを消す
4.  Entityを作る
5.  作ったEntityにModificationがつかないこと

### Relation

1.  Relationを作る
2.  作ったRelationにModificationをつける
3.  作ったRelationを消す
4.  Relationを作る
5.  作ったRelationにModificationがつかないこと

### RelationをEntityから消す

1.  Relationを作る
2.  作ったRelationにModificationをつける
3.  作ったRelationを親Entityを選択して消す
4.  Relationを作る
5.  作ったRelationにModificationがつかないこと

## パラグラフ

### パラグラフをまたいでSpanを作成できない

1.  パラグラフをまたいでテキストを選択する
2.  Alertが表示されること

## annotations validator

### 不正データの表示

#### 背景

1.  annotation.jsonに不正なデータが入っていた場合にエラーがおきていました
2.  4.1.8でannotation.jsonのデータチェック機能を追加しました
3.  元のデータを修正しているので、`Upload`ボタンを有効にします
4.  4.1.12でクロスするSpanの検出機能を追加しました
5.  4.1.15でダイアログタイトルのミススペルを修正しました
6.  5.0.0で`Upload`ボタンの制御を有効無効から、星マークの有無に変更しました

#### -- 手段 --

1.  invalid.jsonを読みこむ
2.  不正なデータを検出してダイアログを表示すること
3.  ダイアログのタイトルが`The following erroneous annotations ignored`であること
4.  `Spans with boundary-cross.`に`T5`が表示されること

### 表示内容の更新

#### 背景

1.  4.1.8に一度不正内容を表示すると、別の不正ファイルを読んでも内容が変わらないバグがありました。
2.  4.1.10で修正しました。

#### -- 手段 --

1.  invalid.jsonを読む
2.  invalid_multi.jsonを読む
3.  invalid_multiの不正内容(Track 1 annotations.以下)が表示されること

## コントロールバーのアイコンのtooltip

### 背景

1.  4.1.8で`Edit Relation`を`Relation Edit Mode`に修正しました
2.  4.1.12で高さ調整アイコンを追加しました
3.  4.1.17で`Simple Mode`を`Simple View`に修正しました
4.  4.1.17で`Auto Adjust LineHeight`を`Adjust LineHeight`に修正しました
5.  5.0.0で`Add Attributes [T]`を追加しました

### -- 手段 --

1.  Relation Edit Modeをホバーする
2.  tooltipが`Relation Edit Mode`であること
3.  Simple Viewをホバーする
4.  tooltipが`Simple View`であること
5.  リフレッシュアイコンをホバーする
6.  tooltipが`Adjust LineHeight`であること
7.  `Add Attributes [T]`アイコンをホバーするtooltipが`Add Attributes [T]`であること

## 削除してUndoしてもキーボードショートカットが有効

### 背景

1.  4.3.4からキーボードイベントをbody全体からeditor単位でとるように変更
2.  editorかその子要素（SpanかEntity Type）がフォーカスを持っていないとキーイベントが拾えない
3.  通常の作成時は新要素を自動選択する
4.  削除のUndo時は、作成を実行するが、自動選択しない
5.  Undoの時は自動でeditorを選択するようにした

### -- 手段 --

#### Termモード

1.  Termモードにする
2.  Spanを削除する
3.  右のSpanが選択されること
4.  Undoする
5.  Spanが作成されること
6.  `Hキー`を押してキーボードヘルプが表示されること

#### Relationモード

1.  Relationモードにする
2.  Relationを削除する
3.  Undoする
4.  Relationが作成されること
5.  `Hキー`を押してキーボードヘルプが表示されること

## ダイアログを閉じたときにEditorが選択されている

### 背景

1.  jQueryダイアログの閉じるボタンをクリックしたときに、Editor外をクリックしたと判定してEditorの選択を解除していました
2.  4.5.0でjQueryダイアログ上のクリックイベントを無視するようにしました

### -- 手段 --

1.  Editor1を選択する
2.  `Hキー`を押す
3.  キーボードヘルプが表示されること
4.  右上のXボタンをクリックする
5.  Editor1を選択されたままであること（背景色がベージュ）

## inline annotationのコントロールバーが初期化されること

1.  Editor5を選択する
2.  コントロールバーのアイコンが有効になる
    1.  View Mode
    2.  Term Edit Mode
    3.  Relation Edit Mode
    4.  Simple View
    5.  Setting
    6.  Adjust LineHeight

## annotationなし

### 背景

1.  開発中はannotationなしで開きません。エラーの見落としが多いです。
2.  `4.4.0`から、annotationがない時はデフォルト文字列を表示します。
3.  `4.5.0`から、html属性で`mode="edit"`をつけない場合はViewモードになり、Viewモードの場合はコントロールバーを表示しなくしました。

### Editモード

1.  アノテーションのないEditorを表示する(devの場合はeditor7)
2.  Editor中に`Currently, the document is empty. Use the "import" button or press the key "i" to open a document with annotation.`が表示されること
3.  エディタを選択するとコントロールバーが表示されること

### Viewモード

1.  アノテーションのないEditorを表示する(devの場合はeditor8)
2.  Editor中に`Currently, the document is empty. Use the "import" button or press the key "i" to open a document with annotation.`が表示されること
3.  エディタを選択してもコントロールバーが表示されないこと

## 選択

### 連動

#### 背景

1.  5.0.0でラベルの下にAttributeを表示するようになりました。
2.  Attributeをクリックした際もラベルをクリックしたのと同様に、すべてのEntityを選択します。

#### -- 手段 --

1.  全てのEntityを選択するとラベルも選択(赤い枠を表示)される
2.  ラベルをクリックすると全てのEntityが選択される
3.  Attributeをクリックすると全てのEntityが選択される

### モード変更時は選択を解除

#### 背景

1.  4.1.16の開発中にRelationモードに切り替えた際にラベルのシャドウがクリアされなくなるバグが出ました。

#### -- 手段 --

1.  Termモードにする
2.  Typeの全てのEntityを選択する
3.  ラベルに赤いシャドウがつくこと
4.  Relationモードにする
5.  ラベルの赤いシャドウが消えること

### Bodyクリックで選択解除

#### 要素を選択する

1.  Span
2.  Entity
3.  Relation

#### Bodyをクリックする

1.  選択が解除される
2.  各ビューで実施（安定している時は1モードに省略する）
    1.  Simpleモード
    2.  Termモード
    3.  Relationモード

## Setting Dialog

### タイトル

#### 背景

1.  タイトルを変更しました。

#### -- 手段 --

1.  Setting Dialogを開く
2.  Setting Dialogのタイトルが`Setting`であること

### 設定項目

#### 背景

1.  4.1.16でinstance/Simpleモードの切り替えチェックボックスを消しました。

#### -- 手段 --

1.  Setting Dialogを開く
2.  Type Gapがあること
3.  Line Heightがあること

### Line Heightをpxで指定

#### 背景

1.  4.1.12でLine Heightの単位をpxに変えました
2.  4.1.11までは指定値x16pxを行の高さに設定していました
3.  4.2.1で、LineHeightを変更してもGridが移動しなくなっていました

#### -- 手段 --

1.  Setting Dialogを開く
2.  Line Heightを増やす
3.  行の高さがpx単位で変更できること
4.  最大500pxまで選べること
5.  設定した値に応じて行の高さが変わること
6.  行の高さに合わせてGridが移動すること

## バウンダリー

### 動作確認

#### 背景

1.  テキストをドラッグするとdelimiter characterまで自動的に調整してくれる機能があります
2.  4.1.7で、この機能を`Boundary Detection`ボタンでOn/Offできるようになりました
3.  ショートカットキーは`b`です

### -- 手段 --

1.  `Boundary Detection`ボタンを押下状態にする
2.  単語の一部を選択する
3.  単語全体がSpanになること
4.  `Boundary Detection`ボタンを押上状態にする
5.  単語の一部を選択する
6.  単語の選択部分がSpanになること

### Spanをのばす縮める

#### Boundary Detection有効時の動作

1.  Spanをのばす
2.  右に
3.  左に
4.  Spanを縮める
5.  戻す
6.  単語単位で変更されること

#### Boundary Detection無効時の動作

1.  Spanをのばす
2.  右に
3.  左に
4.  Spanを縮める
5.  戻す
6.  文字単位で変更されること

### 隣の単語と単語の一部がSpanになっているときに残りをSpanにする

#### Boundary Detection有効時の動作

1.  隣の単語と単語の一部までがSpanになっている単語（例：`oter met`）の、残りの部分を選択する
2.  Spanができないこと
3.  テキストの選択が解除されること

#### Boundary Detection無効時の動作

1.  隣の単語と単語の一部までがSpanになっている単語（例：`oter met`）の、残りの部分を選択する
2.  Spanができること

### Boundary Detectionの境界検出

#### 背景

1.  前の文字が無い場合の境界判定に失敗して無限ループになるバグがありました。
2.  4.1.8で対応しました。

#### パラグラフの端っこでのBoundary Detection

1.  `Boundary Detection`ボタンを押下状態にする
2.  最初の単語をSpanにする
3.  パラグラフの最後の単語をSpanにする
4.  最後の単語（ピリオドなどがあれば含む）をSpanにする
5.  全て戻す

#### Boundary Detection有効時に先頭の文字を含み区切り文字を含まないSpanを縮める

1.  一番先頭の単語を区切り文字（空白やハイフン）を含めずにSpanにする
2.  後ろから前に縮める
3.  無限ループになって固まらないこと
4.  Spanが削除されること
