# 受け入れテスト

共通確認項目

1.  `npm run dist`を実行します
2.  `npm run watch`を実行します
3.  <http://localhost:8000/dist/demo/development.html> を開きます
4.  ブラウザの開発ツールを起動します。
5.  以下のテストを実行して、エラーが出ないこと

## Viewモード

### 背景

1.  4.1.6開発中にurlにmodeパラメーターをつけるとViewモードにならなくなりました
2.  4.5.0でurlパラメーターを廃止し、必要な場合は外部のJavaScriptで属性に設定することにしました
3.  5.0.0で`Upload`ボタンの制御を有効無効から、星マークの有無に変更しました
4.  5.0.0の開発中にTypeDomのDOM要素の構成を変更したときに、TypeValuesへのイベントハンドラー無効化処理をいれわすれたため、Typeラベルのリンクがクリックできないバグがありました
5.  5.0.5から、Attributeのラベルも、URLだったらViewモードでリンクとして表示することにしました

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
5.  Attributeラベルがリンクになる
6.  saveできる
7.  loadできる
8.  TypeGapを変更できる
9.  LineHeightを変更できる
10. EntityをホバーするとRelationも強調される
11. Termモードに変更できる
12. Relationモードに変更できる

### annotationファイルの自動修正時に`Upload`ボタンに星マークがつく

#### -- 手段 --

1.  Viewモードで開く
2.  invalid.jsonを読み込む
3.  `Upload`ボタンに星マークがつくこと
4.  Termモードに変更する
5.  `Upload`ボタンに星マークがついたままであること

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
2.  `prefix.json`を開く
3.  ソースを表示する
4.  namespace に id を追加していないこと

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

## ラベル編集時にオートコンプリートを表示して、ダイアログをクリックすると、次からオートコンプリートがダイアログの下に表示される

#### 背景

1.  4.4.2で対応
2.  ラベル編集時にオートコンプリートの候補を表示して、ダイアログをクリックしたとき
3.  ダイアログのz-indexがインクリメントされ、オートコンプリートの候補のz-indexより大きくなります
4.  以降、オートコンプリートの候補を表示した際にダイアログの裏に表示されます
5.  5.0.0の開発中に、ことなる再現手順があることを発見しました
6.  5.0.5で対応しました

#### -- 手段 --

1.  Editor1を選択する
2.  Termモードにする
3.  Entityを選択する
4.  `Change Label[W]`ボタンを押す
5.  既存のidを消す
6.  `par`を入力
7.  候補に`parent@http://dbpedia.org/ontology/parent`が表示されること
8.  編集ダイアログのinput要素をクリックする
9.  `par`を入力しなおす
10. 候補に`parent@http://dbpedia.org/ontology/parent`が表示されること

## オートコンプリート

### 背景

1.  4.3.0でオートコンプリートを導入
2.  ラベルでconfigとsource server(オートコンプリートの問い合わせ先サーバー。HTML上のautocompletion_ws属性で設定します)を検索します
3.  4.5.5でjQuery UIをtextae.jsに同梱した時、オートコンプリートの候補が選択できなくなりました
4.  jQuery UIのcore部分とjQuery UIのオートコンプリート機能のバージョン不一致で、オートコンプリートの候補を選択したときにエラーが起きた
5.  5.0.0でtypeの編集機能を追加した際に、オートコンプリートで検索結果のラベルを`Value:`の右に、idをValue欄に表示するように変更しました
6.  5.0.5でオートコンプリートの候補がダイアログの裏に隠れるバグを修正した際に、候補の末尾の文字が見きれない用に右寄せにしました。

### -- 手段 --

#### Entity

1.  Editor1を選択
2.  Termモードにする
3.  Entityを選択する
4.  `Change Label[W]`ボタンを押す
5.  既存のidを消す
6.  `par`を入力
7.  候補に`parent@http://dbpedia.org/ontology/parent`が右寄せで表示されること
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
7.  候補に`parent@http://dbpedia.org/ontology/parent`が右寄せで表示されること
8.  `parent@http://dbpedia.org/ontology/parent`を選択する
9.  Valueの右に`parent`が表示されること
10. Valueの値が`http://dbpedia.org/ontology/parent`になること
11. `OK`ボタンを押す
12. RelationのラベルがRelation IDと`http://dbpedia.org/ontology/parent`になること

## Relationのラベル

1.  Relationモードにする
2.  Relationのラベルをホバーする
3.  Relationがホバーされること
4.  Relationのラベルをクリックする
5.  Relationが選択されること

## 既存の要素を消す

### メイン

1.  Relationモードにする
2.  Relationを消す
3.  Entityを消す
4.  Termモードにする
5.  Spanを消す
6.  RelationのあるSpanを消す
7.  RelationのあるEntityを消す
8.  全て戻す
9.  選択されないこと
10. やり直す
11. 全て戻してからやり直すのを4回繰り返す

## Relationの選択状態

### Relationを選択解除したときに矢印だけだ大きくなったままにならない

1.  Relationモードにする
2.  Relationをホーバーしながら選択
3.  選択を解除
4.  大きい矢印が残らないこと

### Relationを選択してTermモードに切り替える

1.  Relationを選択
2.  Termモードにする
3.  Relationモードにする
4.  同じRelationを選択できること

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
