# たまにやるテスト

## annotationファイル内のbegin, endを整数に自動変換する

### 背景

1.  annotationファイル内のbegin, endが文字列の場合、クロススパンの検出時にエラーが出ます
2.  annotationファイル内のbegin, endが小数点を含む場合、生成するspanのDOMのIDに`.`が含まれ、DOMのIDとして不正な形式になります
3.  5.3.1から、begin, endの値を自動的に整数に変換します

### -- 手段 --

1.  invalid.jsonを読みこむ
2.  トーストが表示されること
3.  一番最初のSpanをクロススパンにする
4.  alertが表示されること
5.  annotationをソース表示する
6.  `E21`のbeginが、ダブルクォートされた文字列ではなく、数値であること
7.  `E21`のendが、少数ではなく、整であること

## Entity編集後も選択状態を保持

1.  Simpleモードにする
2.  Typeを選択する
3.  Typeを編集する
4.  Type編集後もラベルが選択されていること

## Relation編集ダイアログ

### Wキー

1.  Relationモードにする
2.  Relationを選択する
3.  `W`キーを押す
4.  編集ダイアログが開くこと
5.  選択したRelationのTypeのidが表示されること

### 複数Relation選択時はは元の文字列は表示されない

#### 背景

1.  どの要素のTypeを表示すればいいのかわからないので

#### -- 手段 --

1.  Relationモードにする
2.  複数Relationを選択する
3.  Typeを編集する
4.  空文字が表示されること

## Entity編集ダイアログ

### 背景

1.  5.0.0 からAttributeが追加されました。
2.  Typeは`Predicate`が`type`になりました。
3.  Typeの`id`は`Value`に呼び方が変りました。

#### Change Label[W]ボタン

1.  Termモードにする
2.  Entityを選択する
3.  `Change Label[W]`ボタンを押す
4.  編集ダイアログが開くこと
5.  ダイアログのタイトルが`Please edit type and attributes`であること
6.  `Predicate`欄に`type`が表示されること
7.  `Value`欄に選択したEntityのTypeのidが表示されること
8.  選択したEntityのAttributeのPredicateとValueが表示されること

#### Wキー

1.  Termモードにする
2.  Entityを選択する
3.  `W`キーを押す
4.  編集ダイアログが開くこと

#### コンテキストメニュー

1.  Termモードにする
2.  Entityを選択する
3.  右クリックする
4.  コンテキストメニューが開くこと
5.  コンテキストメニューの
6.  `Change Label[W]`ボタンを押す
7.  編集ダイアログが開くこと

### 複数Entity選択時は最初のTypeと最初のAttributeを表示すること

#### 背景

1.  どの要素のTypeを表示すればいいのかわからないので
2.  5.0.0 でAttribute編集を追加した際に、全部消してしまうと再入力が大変すぎるので、なるべく残すようにしました。

#### -- 手段 --

1.  Termモードにする
2.  複数Entityを選択する
3.  Typeを編集する
4.  Value欄に最初のTypeのValueが表示されること
5.  すべてのAttributeのPredicateが表示されること
6.  AttributeのPredicateが重複した際は、最初のValueが表示されること

### 編集確定

#### OKボタン

1.  Termモードにする
2.  Entityを選択する
3.  `W`キーを押す
4.  編集ダイアログが開くこと
5.  文字を変更する
6.  `OK`ボタンを押す
7.  Entityのidが変わること

#### Enterキー

1.  Termモードにする
2.  Entityを選択する
3.  `W`キーを押す
4.  編集ダイアログが開くこと
5.  文字を変更する
6.  `Enter`キーを押す
7.  Entityのidが変わること

### 編集キャンセル

#### 閉じるボタン

1.  Termモードにする
2.  Entityを選択する
3.  `W`キーを押す
4.  編集ダイアログが開くこと
5.  文字を変更する
6.  `X`ボタンを押す
7.  Entityのidが変わらないこと

#### Escキー

1.  Termモードにする
2.  Entityを選択する
3.  `W`キーを押す
4.  編集ダイアログが開くこと
5.  文字を変更する
6.  `Esc`キーを押す
7.  Entityのidが変わらないこと

## Numeric Attribute定義の`default`, `min`, `max`, `step`がNumber型であること

### 背景

1.  5.1.0で、パレットから、Numeric Attributeの定義を追加する機能を追加しました。
2.  新規のNumeric Attributeの定義を追加する際に、input要素の入力値をNumber型に変換せずに設定していたため、文字列型で作成していました。
3.  5.2.7で、Number型への変換を追加して、対応しました。

### -- 手順 --

1.  Editor1を選択
2.  Termモードにする
3.  `Q`キーを押してパレットを開く
4.  `Add new attribute`タブをクリックする
5.  Attribute typeを`numeric`に変更
6.  `Predicate`を入力する
7.  ,`Default`, `Min`, `Max`, `Step`に数値を入力する
8.  `OK`ボタンをクリックする
9.  パレットの`Upload`アイコンをクリック
10. Configuration differencesに表示される、追加したAttribute定義の`default`, `min`, `max`, `step`がNumber型である(ダブルクォートされていない)こと

## Attribute定義の順序変更

### 背景

1.  5.3.6で、パレットのAttributeタブをドラッグアンドドロップして、Attribute定義の順序を変更する機能を追加しました。

### -- 手順 --

1.  Editor1を選択
2.  Termモードにする
3.  `Q`キーを押してパレットを開く
4.  `denote`タブを選択する
5.  `denote`タブをドラッグして、`warning`タブの前の矢印の上に移動する、タブの左側に空間ができること
6.  ドロップする
7.  `denote`タブが、`warning`タブの前に移動すること
8.  Zキーを押す
9.  `denote`タブが先頭に戻ること

## Ctrl/Cmdを押して複数選択した要素を編集できる

1.  Spanを複数選択してEntityをコピー
2.  Spanを複数選択して貼付け
3.  Spanを複数選択して削除
4.  Entityを複数選択してコピーして、Spanに貼りけ
5.  Entityを複数選択してType変更
6.  Entityを複数選択してAttribute追加
7.  Entityを複数選択してAttribute編集
8.  Entityを複数選択してAttribute削除
9.  Entityを複数選択してModification追加・削除
10. Entityを複数選択して削除
11. Relationを複数選択してType変更
12. Relationを複数選択してModification追加・削除
13. Relationを複数選択して削除

## Rockなannotationを開く

### 一般的な

1.  Multi tracks（レンダリングに時間がかかる） <http://pubannotation.org/docs/sourcedb/PMC/sourceid/1315279/divs/10/annotations.json>
2.  行がたくさん(不正データあり) <http://pubannotation.org/projects/BLAH2015_Annotations_test_5/docs/sourcedb/PMC/sourceid/4300004/divs/16/annotations.json>
3.  cross Spanがたくさん <http://pubannotation.org/projects/BLAH2015_Annotations_test_5/docs/sourcedb/PMC/sourceid/4300004/divs/1/annotations.json>
4.  Spanがたくさん <http://pubannotation.org/projects/genia-medco-coref/docs/sourcedb/PubMed/sourceid/10022882/annotations.json>

## Simpleモード

### 動作確認

1.  Simpleモードにする
2.  SettingダイアログのTypeGapの背景色がグレーになり変更できないこと
3.  Editor上にInstanceが表示されないこと
4.  Editor上にAttributeが表示されること
5.  Editor上にRelationが表示されないこと

## Configurationの自動更新

### 背景

1.  5.3.0で、ConfigurationにAttribute定義がないときにAttributeをふくむAnnotationファイルを開けるように、AnnotationファイルのAttributeの情報からAttribute定義を生成する機能を、導入しました
2.  5.3.5 から、config中のSelecitonAttribute定義のvaluesプロパティにdefault値が無いときに、自動生成するようになりました。

### -- 手段 --

1.  Editor1を選択
2.  パレットを開く
3.  `denote`のデフォルト値が`Cell`（annotaion中で最も使われている値）であること
4.  `selection with empty values`のデフォルト値が`default`であること
5.  `selection with null values`のデフォルト値が`default`であること
6.  `selection without values`のデフォルト値が`default`であること
7.  自動生成されたAttribute定義`success`があること
8.  `success`がflag attributeであること
9.  自動生成されたAttribute定義`precision`があること
10. `precision`がnumeric attributeであること
11. `precision`のminが1.1であること
12. `precision`のmaxが100.002であること
13. `precision`のstepが0.001であること
14. `precision`のdefaultが10であること
15. `remark`がstring attributeであること
16. `remark`のdefaultがsuspiciousであること

## コンフィグレーション読み込み

### 背景

1.  5.0.0 で、EntityとTypeの定義を書いたコンフィグレーションを動的に（htmlのconfig属性以外の方法で）読み込みできるようになりました。
2.  5.0.2 で、configのJSON schemeを使ったバリデーションを追加しました。
3.  5.3.3 から、config中のAttribute定義に必須プロパティが無いときに、アラートにpredとプロパティ名を表示します。
4.  5.3.5 から、config中のSelecitonAttribute定義にvaluesプロパティが無いときに、自動生成するようになりました。

### 必須プロパティのないAttributes定義を読み込んだらエラーをalertify.jsで表示

#### -- 手段 --

1.  `Select Label [Q]`ボタンをクリックする
2.  コンフィグレーション読み込みダイアログを開く
3.  `invalid_attributes_config.json`を読み込む
4.  右上に`Invalid configuration: The attribute type whose predicate is 'category' misses a mandatory property, 'values'.`と赤色のトースト表示がされること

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
3.  5.3.0 で再びエラーになりました
4.  5.3.4 で対応

#### -- 手段 --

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
6.  5.3.0 でアラートを表示せずに、configを初期化するようになりました
7.  5.3.4 で対応

#### -- 手段 --

1.  適当なjsonでもtextでもないファイルを読み込む
2.  右上に`ファイル名(local file) is not a configuration file or its format is invalid.`と赤色のトースト表示がされること

## 必須プロパティのないAttributes定義をふくむAnnotationファイルを読み込んだらエラーをalertify.jsで表示

### 背景

1.  5.3.3 から、config中のAttribute定義に必須プロパティが無いときに、アラートにpredとプロパティ名を表示します。

### -- 手段 --

1.  読込みダイアログを表示
2.  URL欄に`invalid_attributes_annotation.json`を入力
3.  `Open`ボタンをクリック
4.  赤いトーストが表示されること
5.  右上に`Invalid configuration: The attribute type whose predicate is 'rate' misses a mandatory property, 'default'.`と赤色のトースト表示がされること

## パレットを開いて、Editorを選択解除するとパレットが閉じる

1.  Editorをクリックする
2.  Editorが選択されていること（背景色がベージュ）
3.  Termモードにする
4.  Entityを選択する
5.  `Select Label [Q]`ボタンをクリックする
6.  パレットがボタンの近くに開くこと
7.  一番上のinputをクリックする
8.  Editorが選択解除されること（背景色が白）
9.  パレットが閉じること

## config指定

### 属性よりannotationファイル内を優先

#### 背景

1.  config属性が指定されている場合、初期化時にconfigを読み込みます
2.  config読み込みの完了がアノテーションよりあとになることがあるため、初期表示ではconfigが優先されることがあります
3.  手動でアノテーションを読み込んだ際は、属性よりannotationファイル内をを優先します
4.  5.0.2でannotation属性とconfig属性を同時に指定した時は、annotationファイル内にcongfigがないときだけ、configを読み込むことにしました。

#### -- 手段 --

1.  Editor1を開く
2.  annotation内のconfigが使用され、Proteinがピンクであること
3.  configなしannotationを指定してEditorをひらく(2_annotations.json)
4.  config属性のconfigが使用され、Proteinが青であること

### configのないannotationを読み込んだらdefaultタイプをリセットする

#### 背景

1.  5.0.0 の開発中に、configのないannotationを読み込んでもdefaultタイプをリセットしないバグが起きました

#### -- 手段 --

1.  Editor0を開く
2.  configありのannotationを開く(1_annotation.json)
3.  configなしのannotationを開く(2_annotation.json)
4.  Termモードにする
5.  Spanを作る
6.  Typeが`something`であること
7.  パレットを開く
8.  Typeが`something`だけであること

### configなし

1.  Editor0を開く
2.  configなしのannotationを開く(2_annotation.json)
3.  Termモードにする
4.  Spanを作る
5.  Typeが`something`であること
6.  パレットを開く
7.  Typeが`something`だけであること

## Block Spanを選択して、上下キーを押しても選択が切り替わらない

### 背景

1.  4.2.1の開発中
2.  selectionModel中では、Type編集等の対象とするために、Block SpanのEntityも選択する
3.  選択EntityをselectionModelから取得したら、選択できていることになった
4.  選択EntityをDOMから取得することにした

### -- 手段 --

1.  Block Spanを選択する
2.  `上キー`を押す
3.  Block Spanが選択されたままであること
4.  Block Spanを選択する
5.  `下キー`を押す
6.  Block Spanが選択されたままであること

## 左右キーで選択Entityを変更するときBlock Span（のDOM上に表示されていないEntity）を飛ばす

### 背景

1.  データモデル上ではBlockSpanもEntityを持っています
2.  データモデル上でEntityを探すと、DOM上に存在しないEntityも検出していまいます。
3.  左右の要素はDOM要素上で検索しています。

### -- 手段 --

1.  Block Spanの右隣のSpanのEntityを選択する
2.  `左キー`を押す
3.  左隣のEntityが選択されること
4.  Block Spanの左隣のSpanのEntityを選択する
5.  `右キー`を押す
6.  右隣のEntityが選択されること

### Block Spanの左に作ったEntityに左右キーで移動できる

#### 背景

1.  4.2.1から発生
2.  左右キーで移動するEntityの順序をDOMの順序から取得します
3.  Gridを作るときは右のSpanのGridの前に挿入します
4.  Block SpanはGridが無いので、新規Gridの挿入に失敗し最後に追加していました
5.  4.4.2で修正
6.  すぐ右のSpanにGridがなかったときは次のSpanのGridを辿ります。

#### -- 手段 --

1.  Block Spanを作る
2.  Block Spanのすぐ左に新しいSpanを作る
3.  新しく作ったSpanのEntityを選択する
4.  `右キー`を押す
5.  右隣のEntityが選択されること
6.  `左キー`を押す
7.  左隣のEntityが選択されること

## EntityとRelationを同時に選択した時のLabel編集はRelationのLabelを表示

### 背景

1.  selectionModelはidだけを保持しています
2.  idは外部（anntation.js）から指定されることがあります
3.  idだけでは何を選択しているかわかりません
4.  selectionModelはEntityとRelationに分かれています
5.  編集モードに応じて参照するselectionModelを切り替えます

### -- 手段 --

1.  Relationモードにする
2.  Entityを選択する
3.  Ctrlを押しながらRelationを選択する
4.  Labelを編集する
5.  Relationの元の文字列が表示されること

## Ctrl/Cmdを押して複数選択

1.  要素を複数選択する
    1.  Span
    2.  Entity
    3.  Relation
2.  SpanとEntityは同時に選択できる
3.  EntityとRelationは同時に選択できる(Entity -> Relationの順のみ)

## 左右キーで選択Entityを変更

### -- 手段 --

1.  Entityを選択する
2.  `左キー`を押す
3.  左隣のEntityが選択されること
4.  `右キー`を押す
5.  右隣のEntityが選択されること

### 左右キーで端っこより先に選択を変更できない

#### Termモード

1.  先頭のEntityを選択する
2.  `左キー`を押す
3.  選択するEntityが変わらないこと
4.  最後のEntityを選択する
5.  `右キー`を押す
6.  選択するEntityが変わらないこと

#### Simpleモード

1.  先頭のEntity labelを選択する
2.  `左キー`を押す
3.  選択するEntity labelが変わらないこと
4.  最後のEntity labelを選択する
5.  `右キー`を押す
6.  選択するEntityが変わらないこと

#### Relationモード

1.  先頭のEntityを選択する
2.  `左キー`を押す
3.  選択するEntityが変わらないこと
4.  最後のEntityを選択する
5.  `右キー`を押す
6.  選択するEntityが変わらないこと

## 選択時の見た目の変化

### 背景

1.  5.0.0になるときに、labelの編集機能を追加しました。
2.  `Show label list editor [Q]`ボタンをクリックするとパレットで、labelを編集します。
3.  変更対象を選んでいるかどうかによらず、`Show label list editor [Q]`は常に有効です。

### Entity

1.  Entityを選択する
2.  Entityの真ん中が赤色になること

### コントロールバー

1.  Termモードにする
2.  Entityを選択する
3.  コントロールバーの`Show label list editor [Q]`アイコンが有効になること
4.  コントロールバーの`Change label [W]`アイコンが有効になること
5.  コントロールバーの`Negation [X]`アイコンが有効になること
6.  コントロールバーの`Speculation [S]`アイコンが有効になること
7.  コントロールバーの`Add attributes [T]`アイコンが有効になること
8.  コントロールバーの`Delete [D]`アイコンが有効になること
9.  コントロールバーの`Copy [C]`アイコンが有効になること

## 左右キーで選択Spanを変更

### -- 手段 --

1.  Spanを選択する
2.  `左キー`を押す
3.  左隣のSpanが選択されること
4.  `右キー`を押す
5.  右隣のSpanが選択されること

### 左右キーで端っこより先に選択を変更できない

#### Termモード

1.  先頭のSpanを選択する
2.  `左キー`を押す
3.  選択するSpanが変わらないこと
4.  最後のSpanを選択する
5.  `右キー`を押す
6.  選択するSpanが変わらないこと

#### Simpleモード

1.  先頭のSpanを選択する
2.  `左キー`を押す
3.  選択するSpanが変わらないこと
4.  最後のSpanを選択する
5.  `右キー`を押す
6.  選択するSpanが変わらないこと

### Spanを削除して左右キー選択を変更

#### 背景

1.  4.2.1の開発中に判明。Span削除時にSpanTreeを更新しておらず、
2.  左右Spanが削除後のSpanを参照していた。

#### -- 手段 --

1.  Spanを選択する
2.  `Dキー`を押す
3.  選択したSpanが削除されること
4.  削除したSpanの左隣のSpanを選択する
5.  `右キー`を押す
6.  右隣のSpanが選択されること

## ローカルファイルからアノテーション読み込み

### ファイルが指定されていなければOpenボタンを押せない

1.  アノテーション読み込みダイアログを開く
2.  Localのファイルが選択されていない時は`Open`ボタンは無効

### ローカルファイルからはテキストファイルが読み込める

#### 背景

1.  5.0.0 で機能を追加

#### -- 手段 --

1.  `target.txt`をファイルから読み込む
2.  アノテーションが読み込めること

### JSONでもテキストでもないファイルをファイルから読み込んだらエラーをalertify.jsで表示

#### 背景

1.  エラーが起きていました
2.  5.0.0 で対応

#### -- 手段 --

1.  適当なjsonでもtextでもないファイルを読み込む
2.  右上に`ファイル名(local file) is not a annotation file or its format is invalid.`と赤色のトースト表示がされること

## Block Span

### 作る

1.  Editor1を選択
2.  Termモードにする
3.  通常のSpanを作る
4.  TypeをSentenceに変える
5.  Block Spanに変わる

### 表示

1.  Block Spanがピンク色のSpanで表示されること
2.  Block Spanが改行されること（一語は改行しない）

### 編集

1.  のびる
2.  ちぢむ
3.  コピーできる
4.  貼付けできる
5.  削除できる
6.  Typeを変えられる

### 選択

1.  ctrl（Macの場合はCmd）を押してSpanを複数選択できる
2.  shiftを押してSpanを範囲選択できる

### Block Spanを通常のSpanに戻したら、Entityが表示されること

#### 背景

1.  4.2.1から発生
2.  上キーの移動可能チェックにGridのDOMの有無を使うことにした
3.  EntityがなくなったpaneとGridを消す
4.  EntityのTypeを変更時に、新しいEntityを作って、古いEntityを消す順に変更
5.  Entityの削除で、同じtitleのDOMの一つ目だけが取れていたため、通常Spanでは上手く動いた
6.  Block Spanは古いEntityがないため、新しいEntityを削除した
7.  処理順を、古いEntityを削除、新しいEntityを作成、EntityがなくなったpaneとGridを消すの3段階に変更して、対応

#### -- 手段 --

1.  Termモードにする
2.  通常のSpanを作る
3.  TypeをSentenceに変える
4.  Block Spanに変わる
5.  TypeをProteinに変える
6.  SpanにTypeとEntityが表示されること

### Block Spanに他のTypeをつけたら折り返しをやめる

#### 背景

Block SpanにSentence以外のTypeを作ると上手く表示できない。

1.  Gridはdivなので折り返せない。位置がズレる
2.  Block Spanでなくなった時にGrid位置が再計算しないとズレたままになる
3.  Block SpanにSentence以外のTypeをつけたら、通常Spanになって正しい位置に表示されることを確認

#### -- 手段 --

1.  行を越えるSpanを作る
2.  折り返さないこと
3.  TypeをSentenceに変える
4.  Block Spanに変わる
5.  折り返すこと
6.  他のTypeを追加する
7.  折り返しをやめること
8.  追加したTypeの高さがBlock Spanの真上であること
9.  追加したTypeの幅がBlock Spanと同じであること
10. 追加したTypeの左端がBlock Spanと同じであること
11. 色はピンクのままであること

## 左右キーに連動してスクロールすること

### 背景

1.  5.0.0 でAttributeを追加した際に、TypeのDOM構造を変更しました
2.  DOMの取得にpreviousElementSibling, nextElementSiblingを使っているところをElement.closestまたはElement.querySelectorにおきかえました。
3.  機能が壊れていないか確認します。

### TermモードのEntity

1.  Termモードにする
2.  Entityを選択する
3.  `左キー`を何回も押して、表示領域外のEntityを選択する
4.  選択したEntityが表示される位置に表示されること
5.  `右キー`を何回も押して、表示領域外のEntityを選択する
6.  選択したEntityが表示される位置に表示されること

### SimpleモードのEntity

#### 背景

1.  SimpleモードではEntityが非表示のためfocusが当たらない
2.  Entityを選んだ時はlabelをfocusを当てて対応した

#### -- 手段 --

1.  Simpleモードにする
2.  Entityを選択する
3.  `左キー`を何回も押して、表示領域外のEntityを選択する
4.  選択したEntityが表示される位置に表示されること
5.  `右キー`を何回も押して、表示領域外のEntityを選択する
6.  選択したEntityが表示される位置に表示されること

### Span

1.  Spanを選択する
2.  `左キー`を何回も押して、表示領域外のSpanを選択する
3.  選択したSpanが表示される位置に表示されること
4.  `右キー`を何回も押して、表示領域外のSpanを選択する
5.  選択したSpanが表示される位置に表示されること

## Modificationのあるオブジェクトを削除

### 背景

1.  Modificationのあるオブジェクトを削除するとエラーが起きるバグがありました
2.  renderModificationを抽出する際に、buttonStateHelperの渡し漏れです
3.  4.1.8の開発中に発生して修正しました

### -- 手段 --

1.  1_annotations.jsonを開く
2.  Modificationを持つEntityを削除します
3.  Modificationを持つRelationを削除します

## Relation付きのSpanを伸ばす/縮める

1.  Termモードにする
2.  Relation付きのSpanを伸ばす/縮める
3.  Relationが選択されないこと

## SpanのEntityが一つの時、EntityのTypeを変えてもEntityが消えない

### 背景

1.  4.2.1で、SpanにEntityが一つの時、EntityのTypeを変えると消えました
2.  Entity変更時の処理順が古いEntity削除、新しいEntity追加でした
3.  Entityを削除して、Entityが0個になるとGridを削除します
4.  （Block Span選択時の上キー押下時に上レイヤーが選択可能か判定を簡単にするため）
5.  新しいEntityを追加する時に、Gridを追加します。
6.  Gridの位置を設定しないためGridが表示領域外にあり、Entityが消えたように見えます
7.  処理順を新しいEntity追加、古いEntity削除に変え、Entity数が0にならないようにしました

### -- 手段 --

1.  Editor1を選択
2.  `T1.a.b`のTypeを変更
3.  表示されていること

## コンテキストメニュー

### 背景

1.  5.0.0でコンテキストメニューを追加しました。

### Entityを選択してコンテキストメニューを開いたときにEntityを選択したままであること

#### 背景

1.  5.0.0の開発中に、右クリックで`mouseup`イベントは発火するため、エディタのbodyをクリックしたと判断してEntityの選択を解除したことがありました。
2.  エディタのbodyがリッスンするイベントを`click`イベント（右クリックでは発火しない、代わりに`contextmenu`イベントが発火する）に変更して対応しました。

#### -- 手段 ---

1.  Entityを選択する
2.  Editor上の何も無いところでマウスの右ボタンを押下する
3.  コンテキストメニューが表示されること
4.  Entityを選択されたままであること

### コンテキストメニュー常に右クリックした座標にひらく

#### 背景

1.  5.0.0の開発中に、コンテキストメニューの開く位置が右クリックしたオブジェクトによって、変わっていました。

#### -- 手段 ---

1.  Editor上の何も無いところでマウスの右ボタンを押下する
2.  ポインターの座標を左上として、コンテキストメニューが表示されること
3.  Editorの文字を上でマウスの右ボタンを押下する
4.  ポインターの座標を左上として、コンテキストメニューが表示されること
5.  Spanの上でマウスの右ボタンを押下する
6.  ポインターの座標を左上として、コンテキストメニューが表示されること
7.  Entityの上でマウスの右ボタンを押下する
8.  ポインターの座標を左上として、コンテキストメニューが表示されること
9.  relationの上でマウスの右ボタンを押下する
10. ポインターの座標を左上として、コンテキストメニューが表示されること
11. コントロールバーの上でマウスの右ボタンを押下する
12. ポインターの座標を左上として、コンテキストメニューが表示されること
13. ステータスバーの上でマウスの右ボタンを押下する
14. ポインターの座標を左上として、コンテキストメニューが表示されること

### コンテキストメニュー上を右クリックすると、クリックした右下にコンテキストメニューがひらく

#### 背景

1.  5.0.0の開発中に、コンテキストメニュー上を右クリックしたときに、クリックした位置ではなくEditorからの相対位置でコンテキストメニューが開いていました。

#### -- 手段 ---

1.  マウスの右ボタンを押下する
2.  コンテキストメニューが表示されること
3.  コンテキストメニュー上を右クリックする
4.  ポインターの座標を左上として、コンテキストメニューが表示されること

### 別Editorをクリックしたらコンテキストメニューを閉じる

#### 背景

1.  5.0.0の開発中に、コンテキストメニューを開いているときに、別のEditorをクリックしたときにコンテキストメニューを閉じる挙動を追加しました。

#### -- 手段 ---

1.  マウスの右ボタンを押下する
2.  コンテキストメニューが表示されること
3.  別のEditorを左クリックする
4.  コンテキストメニューが閉じること
5.  マウスの右ボタンを押下する
6.  コンテキストメニューが表示されること
7.  別のEditorを右クリックする
8.  コンテキストメニューが閉じること

### 左クリックでコンテキストメニューを閉じる

#### 背景

1.  5.0.0の開発中に、コンテキストメニューを開いているときに、コンテキストメニュー以外の場所を左クリックされたしてもコンテキストメニューが閉じないバグがありました。

#### -- 手段 ---

1.  マウスの右ボタンを押下する
2.  コンテキストメニューが表示されること
3.  コンテキストメニュー以外の場所を左クリックする
4.  コンテキストメニューが閉じること

### macOSでコンテキストメニューを開ける

#### 背景

1.  5.0.0の開発中にmacOSで、マウスの右ボタンを押下するとコンテキストメニューが開き、放すと閉じるバグがありました。

#### -- 手段 ---

1.  マウスの右ボタンを押下する
2.  コンテキストメニューが表示されること
3.  マウスの右ボタンを放す
4.  コンテキストメニューが表示されたままであること

## Spanを伸ばす/縮めるたときに折り返さないこと

### 背景

1.  5.0.0の開発中に、Spanを伸ばす/縮めるロジックを変えました。
2.  Entityを消して作り直すのをやめ、モデル上のSpanのみを作り直しEntityのSpanへの参照を新しいSpanに変更するロジックに変更しました。
3.  画面上のSpan作成時に`textae-editor__span--wrap`（テキスト折り返し用のクラス）を一度追加し、Entityを作り直した際に、`textae-editor__span--wrap`を消していたロジックが露見しました。
4.  `textae-editor__span--wrap`追加判定ロジックを、Block Spanのときのみ追加するように修正しました。

### -- 手段 --

1.  Termモードにする
2.  行を越えるSpanを作る
3.  折り返さないこと
4.  Spanを伸ばす
5.  折り返さないこと

## 親子Spanの親子とも左端が画面の左端にある親Spanを選択して、左から縮めたときに、親子Spanが縮まること

### 背景

1.  anchorNodeが子Spanで、focusNodeが親Spanのときは必ずanchorNodeのSpan（子Span）を広げる処理をしていました
2.  5.3.2で、focusNode（親Span）が選択されているときは、親Spanを縮める処理にする判定を追加しました

### -- 手段 --

1.  Termモードにする
2.  画面左端から複数の単語をSpanにする
3.  作ったSpan内の左端の単語をSpanにする
4.  親Spanを選択して、左から、子Spanを超えて、縮める
5.  親Spanが縮まること

## Attribute付きのSpanを伸ばす/縮める

### 画面上のAttributeが増えないこと

#### 背景

1.  5.0.0の開発中にAttributeのあるSpanを伸ばしたり縮めると、画面上のAttributeが増えることがありました。
2.  Entityの場合は既にDOMがある場合に二重に描かないチェックを指定していました。
3.  Attributeでは同様のチェックが抜けていました。

#### -- 手段 --

1.  Termモードにする
2.  Spanを作る
3.  Attributeを追加する
4.  Attribute付きのSpanを伸ばす
5.  画面上のAttributeの数が増えないこと
6.  Attribute付きのSpanを縮める
7.  画面上のAttributeの数が増えないこと

### 戻したときにAttributeの表示が消えないこと

#### 背景

1.  5.0.0の開発中に新規追加したAttributeのあるSpanを伸ばしたり縮めたあとに戻すと、Attributeが消えることがありました。

#### -- 手段 --

1.  Termモードにする
2.  Spanを作る
3.  Attributeを追加する
4.  Attribute付きのSpanを伸ばす
5.  戻す
6.  Attributeが消えないこと
7.  Attribute付きのSpanを縮める
8.  戻す
9.  Attributeが消えないこと

## Modification付きのSpanを伸ばす/縮める

### 背景

1.  5.0.0の開発中まで気づかなかった

### -- 手段 --

1.  Termモードにする
2.  Spanを作る
3.  Modificationを追加する
4.  Modification付きのSpanを伸ばす
5.  Modificationが消えないこと
6.  Modification付きのSpanを縮める
7.  Modificationが消えないこと

## editorを選択して、editor外をクリックすると、editorが選択解除される

1.  フォーカスされない要素をclickしても、Editorを選択解除していませんでした
2.  4.4.2からEditor外をclick時に、Editorを選択解除します

### -- 手段 --

1.  Editorをクリックする
2.  Editorが選択されていること（背景色がベージュ）
3.  一番上のinputの横の`Wellcome!`をクリックする
4.  Editorが選択解除されること（背景色が白）

## Editorを選択解除してもSpanとEntityとRelationは選択解除しない

### 背景

1.  4.4.0の開発中に、Editorのfocus out時に、要素の選択解除をしたら、Entityクリック時にEntityが選択できなくなりました
2.  イベントの発生順序がmouse up, focus out, focus inのため、Entity選択後に、選択解除されます

### -- 手段 --

#### Span

1.  Editorをクリックする
2.  Editorが選択されていること（背景色がベージュ）
3.  Termモードにする
4.  Spanを選択する
5.  一番上のinputをクリックする
6.  Editorが選択解除されること（背景色が白）
7.  Spanが選択されたままであることこと

#### Entity

1.  Editorをクリックする
2.  Editorが選択されていること（背景色がベージュ）
3.  Termモードにする
4.  Entityを選択する
5.  一番上のinputをクリックする
6.  Editorが選択解除されること（背景色が白）
7.  Entityが選択されたままであることこと

#### Relation

1.  Editorをクリックする
2.  Editorが選択されていること（背景色がベージュ）
3.  Relationモードにする
4.  Relationを選択する
5.  一番上のinputをクリックする
6.  Editorが選択解除されること（背景色が白）
7.  Entityが選択されたままであることこと

## Termモード

### 背景

1.  4.1.18でtextをRelationより前に表示するようにしました。

### -- 手段 --

1.  Termモードにする
2.  textがRelationとRelationのラベルの手前に表示されること

## RelationモードからTermモードに切り替えたときにRelationがつくれないこと

### 背景

1.  5.2.3で、EditRelationをリファクタリングしたときに、バインドしたイベントハンドラーのリストをreturnする処理が抜けて、モード切り替え時に、Relationモード用の尾イベントハンドラーが解放されませんでした。その結果、RelationモードからTermモードに切り替えても、Relationがつくれました。
2.  5.3.2で、修正しました

### -- 手段 --

1.  Relationモードにする
2.  Termモードにする
3.  Spanを2つ作る
4.  選択中でないEntityをクリックする
5.  Relationが作られずに、クリックしたEntityが選択されること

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

#### -- 手段 --

1.  読込みダイアログを表示
2.  URL欄に`http://localhost:8000/dev/target.txt`を入力し、`Open`ボタンを押して、サーバーから読み込む
3.  右上に`http://localhost:8000/dev/target.txt is not a annotation file or its format is invalid.`と赤色のトースト表示がされること

## Attributeの削除

### 背景

1.  5.0.0で、Attributeを追加するためにのショートカットキーTを追加しました
2.  5.0.2で、1~5のキーで選択中のEntityへ、Attributeを追加、shiftと同時押しで削除するようにしました
3.  5.0.5で、Attributeのショートカットキーを1~9までに増やしました
4.  5.2.0で、AttributeのショートカットキーTを廃止しました
5.  5.2.3 で編集ダイアログの編集機能は廃止され、パレットを開くボタンに代わりました

### ショートカット

1.  Editor1を選択
2.  Termモードにする
3.  Entityを選択する
4.  1キーを押す、Attributeを追加させること
5.  Shiftを押しながら1キーを押すと、選択中のEntityの該当predicateのAttributeが削除されること
6.  Tキーを押しても何も起きないこと

### パレット

1.  Editor1を選択
2.  Termモードにする
3.  Entityを選択する
4.  1キーを押す、Attributeを追加させること
5.  1キーをもう一度押すと、Value選択用のパレットが表示されること
6.  パレットの`Remove from selected entity`ボタンを押すと、選択中のEntityの該当predicateのAttributeが削除されること

### 編集ダイアログ

1.  Termモードにする
2.  Entityを選択する
3.  1キーを押す
4.  Attributeが追加されること
5.  Wキーを押す
6.  `Remove`ボタンを押す
7.  選択中のEntityの該当predicateのAttributeが削除されること

## Attributeの編集

### 背景

1.  5.0.0で、Attributeを追加するためにのショートカットキーTを追加しました
2.  5.0.2で、1~5のキーで選択中のEntityへ、Attributeを追加、shiftと同時押しで削除するようにしました
3.  5.0.5で、Attributeのショートカットキーを1~9までに増やしました
4.  5.2.0で、AttributeのショートカットキーTを廃止しました
5.  5.2.3 で編集ダイアログの編集機能は廃止され、パレットを開くボタンに代わりました

### ショートカット

1.  Editor1を選択
2.  Termモードにする
3.  Entityを選択する
4.  1キーを押す、Attributeを追加させること
5.  1キーをもう一度押すと、Value選択用のパレットが表示されること
6.  パレットのValueを押すと、選択中のEntityの該当predicateのAttributeのValueが変更できること

### 編集ダイアログ

1.  Termモードにする
2.  Entityを選択する
3.  1キーを押す
4.  Attributeが追加されること
5.  Wキーを押す
6.  `Edit`ボタンを押す
7.  パレットが開くこと
8.  denoteタブが選ばれていること

## Attributeの追加

### 背景

1.  5.0.0でAttitudeを追加しました
2.  5.2.0 でショートカットキーTを廃止しました
3.  5.2.3 で編集ダイアログの編集機能は廃止され、パレットを開くボタンに代わりました

### -- 手段 --

#### パレット

1.  Editor1を選択
2.  Termモードにする
3.  Entityを選択する
4.  パレットを開く
5.  denoteタブを選択する
6.  `Add to selected entity`ボタンを押す
7.  Attributeが追加されること

#### ショートカットキー

1.  Editor1を選択
2.  Termモードにする
3.  Entityを選択する
4.  1キーを押す
5.  Attributeが追加されること

#### 1つのattributeを複数回レンダリングしないこと

##### 背景

1.  5.0.0の開発中にattributesを二重表示するバグがありました

##### -- 手段 --

1.  Spanを作る
2.  attributesを追加する
3.  包含Spanを作る
4.  最初に作ったSpanのAttributeが2個表示されないこと

## Setting Dialog

### タイトル

#### 背景

1.  タイトルを変更しました。

#### -- 手段 --

1.  Setting Dialogを開く
2.  Setting Dialogのタイトルが`Setting`であること

### 設定項目

#### 背景

1.  4.1.16で、instance/Simpleモードの切り替えチェックボックスを消しました
2.  5.3.2で、バージョン番号の表示を追加しました

#### -- 手段 --

1.  Setting Dialogを開く
2.  Type Gapがあること
3.  Line Heightがあること
4.  Versionがあること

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

## Spanを作成して戻す

### 背景

1.  Undo時のrevert処理をfactory（モジュール外に公開する参照用オブジェクト）から取得していました
2.  削除処理を変更するとrevert処理にまで影響が出ていました
3.  revert処理は個々のcommandの情報だけで作れる
4.  4.1.8でfactoryを参照せずにロジカルに生成するようにしました
5.  4.2.1の開発中に、Span削除時にunfocusするためのDOM要素が取得できずにエラーが起きました

### -- 手段 --

1.  Spanを作る
2.  戻す

## Spanを選択して削除

### 背景

1.  4.2.1の開発中に、Span削除時にunfocusするためのDOM要素が取得できずにエラーが起きました

### -- 手段 --

1.  Spanを選択する
2.  `Dキー`を押す
3.  選択したSpanが削除されること
4.  Spanを選択する
5.  `Deleteボタン`（ゴミ箱アイコン）を押す
6.  選択したSpanが削除されること

## 複数Entityをまとめて消したときにSpanも削除する

### 背景

1.  EntityのないSpanを削除する機能があります
2.  Entityを一つずつ消して行く場合は正常に動いていました
3.  Entityを複数選択してまとめて消してSpanのEntityがなくなったときに、Spanが残るバグがありました
4.  4.1.8で対応しました
5.  4.2.1の開発中に、Span削除時にunfocusするためのDOM要素が取得できずにエラーが起きました

### -- 手段 --

1.  Spanに複数のEntityを作る
2.  Spanを選択解除する
3.  すべてのEntityを選択し、削除
4.  Spanが削除されること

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

## Relationの作成

### ctrl

1.  Relationモードにする
2.  ctrl（Macの場合はCmd）を押しながらRelationを作る
3.  選んでいたEntityと作ったRelationが選択される

### shift

1.  Relationモードにする
2.  shiftを押しながらRelationを作る
3.  あとに選んだEntityと作ったRelationが選択される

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

## ホバー

### 連動

1.  EntityをホバーするとRelationも強調する
2.  RelationのラベルをホバーするとRelationも強調する

### 見た目の変化

1.  ホバーするとModificationにシャドウ
2.  Entity自身にもシャドウ
3.  Relationはラベルのテキストにもシャドウ

## annotationなし

### 背景

1.  開発中はannotationなしで開きません。エラーの見落としが多いです。
2.  `4.4.0`から、annotationがない時はデフォルト文字列を表示します。
3.  `4.5.0`から、html属性で`mode="edit"`をつけない場合はViewモードになり、Viewモードの場合はコントロールバーを表示しなくしました。

### Editモード

1.  Editor7を選択する
2.  Editor中に`Currently, the document is empty. Use the "import" button or press the key "i" to open a document with annotation.`が表示されること
3.  エディタを選択するとコントロールバーが表示されること

### Viewモード

1.  Editor8を選択する
2.  Editor中に`Currently, the document is empty. Use the "import" button or press the key "i" to open a document with annotation.`が表示されること
3.  エディタを選択してもコントロールバーが表示されないこと

## ラベル編集時にオートコンプリートを表示して、ダイアログをクリックすると、次からオートコンプリートがダイアログの下に表示される

#### 背景

1.  ラベル編集時にオートコンプリートの候補を表示して、ダイアログをクリックしたとき、ダイアログのz-indexがインクリメントされ、オートコンプリートの候補のz-indexより大きくなります。以降、オートコンプリートの候補を表示した際にダイアログの裏に表示されます。4.4.2で対応
2.  5.0.0の開発中に、ダイアログ内のinput要素をクリックしたときに再現することを発見。5.0.5で対応しました

#### -- 手段 --

1.  Editor1を選択
2.  Termモードにする
3.  Entityを選択する
4.  `Change Label[W]`ボタンを押す
5.  既存のidを消す
6.  `par`を入力
7.  候補に`parent@http://dbpedia.org/ontology/parent`が表示されること
8.  編集ダイアログのinput要素をクリックする
9.  `par`を入力しなおす
10. 候補に`parent@http://dbpedia.org/ontology/parent`が表示されること

## ショートカットキー

### 全体的な動作確認

#### 背景

1.  ショートカットキーを見直したので動作確認

#### -- 手段 --

1.  図が正しくでること
2.  図の通りに動作すること

### ショートカットキーFでのモード切り替え

#### 背景

1.  SpanとEntityは選択解除時に、対応するhtml要素をblurしていた
2.  Editor、Span、Entityの全てからフォーカスが外れるため、キーボードショートカットが効かなくなった
3.  4.5.6で、blurは不要な処理なので削除した

#### -- 手段 --

1.  Termモードにする
2.  Entityを選択する
3.  `F`キーを押す
4.  Entityが選択解除されること
5.  Relationモードになること
6.  `F`キーを押す
7.  Termモードになること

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

### 一回Simpleモードにしてから元のモードに戻したときにTypeGapの値が保存されている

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

## アノテーションが無いときに行の高さが41pxになること

### 背景

1.  5.0.0 でアノテーションが無いときに行の高さがなくなっていました
2.  5.2.4 で対応しました

### -- 手段 --

1.  Editor7を選択する
2.  `.textae-editor__body__text-box`のline-heightが`41px`であること
3.  `.textae-editor__body__text-box`のpadding-topが`20.5px`であること
4.  Setting ダイアログを開く
5.  Line Heightの値が41であること

## スタイルで行の高さを指定できること

### 背景

1.  4.1.14 で行の高さをスタイルで上書きできるようになりました

### -- 手段 --

1.  Editor2を選択する
2.  `.textae-editor__body__text-box`のline-heightが`14px`であること
3.  `.textae-editor__body__text-box`のpadding-topが`7px`であること
4.  Setting ダイアログを開く
5.  Line Heightの値が14であること

## shiftを押してSpanを範囲選択

1.  Termモードにする
2.  Spanを1つ選ぶ
3.  2つ以上のSpanを選んでいると、最後に選んだSpanだけが選択される
4.  shiftを押しながら２つ以上離れたSpanを選ぶ
5.  両端を含む、間のSpanが選択される
6.  Spanの他にEntityを選択していても選ばれること
7.  パラグラフが違っても選ばれること
8.  Block Spanも選択されること

## アノテーション保存

### Relationのフォーマット

#### 背景

1.  5.0.0で、Attributeを扱う様になった時に内部的に型の名前とAttributeをあわせて管理するTypeModelを導入しました
2.  Relationの保存時にフォーマットを修正する処理が抜けていました
3.  5.0.1で対応

#### -- 手段 --

1.  アノテーション保存ダイアログを開く(editor0)
2.  `Click to see the json source in a new window`をクリックする
3.  Relationのフォーマットのpredが`"pred":{"_name":"associated_with","_entity":null}`の形式にならずに、 `"relations":[{"id":"R1","pred":"associated_with","subj":"T0","obj":"T1"},{"id":"R2","pred":"associated_with","subj":"T2","obj":"T3"},{"id":"R3","pred":"associated_with","subj":"T4","obj":"T5"},{"id":"R4","pred":"associated_with","subj":"T6","obj":"T7"}]`であること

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
3.  4.5.6からViewモードでも、トーストを表示します
4.  5.0.0で`Upload`ボタンの制御を有効無効から、星マークの有無に変更しました

#### -- 手段 --

1.  Editor2を開く
2.  Viewモードにする（View-SimpleモードでないとTermモードに自動遷移します）
3.  `multi_tracks.json`を開く
4.  読み込んだ時にトーストが表示されること
5.  文面は`track annotations have been merged to root annotations.`
6.  `Upload`ボタンに星マークがつくこと

## save_to パラメーター

### 背景

1.  5.0.0 から`save_to`パラメーターを導入
2.  現状では、保存ダイアログのURL欄に、`source`パラメーターで指定したannotation.jsonのURLを初期表示します。
3.  `save_to`パラメーターが指定されている場合は、`save_to`パラメーターのURLを表示します。

### -- 手段 --

1.  editor6を選択
2.  アノテーション読込みダイアログを表示する
3.  URL欄に`../../dev/3_annotations.json`が表示されること
4.  アノテーション保存ダイアログを表示する
5.  URL欄に`http://pubannotation.org/projects/penguin-fly/docs/sourcedb/PubMed/sourceid/10089213/annotations.json`が表示されること

### コンフィグレーション保存ダイアログには影響を与えない

1.  editor6を選択
2.  `Select Label [Q]`ボタンをクリックする
3.  コンフィグレーション保存ダイアログを開く
4.  URL欄が空であること

## 境界検出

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

## パラグラフをまたいでSpanを作成できない

### 背景

1.  5.0.0で、コンテキストメニューの右クリックでSpanを作成しないようにするために、clickイベントの代わりにmouseupイベントを監視するようにしたところアラート表示がされなくなっていました。
2.  5.2.8で、パラグラフのみclickイベントを監視して、アラートを表示できるように戻しました。
3.  5.2.8で、アラート表示がテキスト選択解除のあとになるようにスリープを入れました。

### -- 手段 --

1.  パラグラフをまたいでテキストを選択する
2.  アラートが表示されること
3.  テキスト選択が解除されていること

## inline annotationのコントロールバーが初期化されること

1.  Editor5を選択する
2.  コントロールバーのアイコンが有効になる
    1.  View Mode
    2.  Term Edit Mode
    3.  Relation Edit Mode
    4.  Simple View
    5.  Setting
    6.  Adjust LineHeight

## ダイアログを閉じたときにEditorが選択されている

### 背景

1.  jQueryダイアログの閉じるボタンをクリックしたときに、Editor外をクリックしたと判定してEditorの選択を解除していました
2.  4.5.0でjQueryダイアログ上のクリックイベントを無視するようにしました

### -- 手段 --

1.  Editor1を選択
2.  `Hキー`を押す
3.  キーボードヘルプが表示されること
4.  右上のXボタンをクリックする
5.  Editor1を選択されたままであること（背景色がベージュ）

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

## Numeric AttributeのObjectを編集した後も、objの型がNumber型であること

### 背景

1.  5.0.4 からNumeric AttributeのObjectを専用のダイアログで編集出来るようになりました。
2.  Numeric AttributeをObjectを編集した際に、input要素の入力値をNumber型に変換せずに設定していたため、objの型が文字列型に変わっていました。
3.  5.2.7で、Number型への変換を追加して、対応しました。

### -- 手段 --

1.  Editor1を選択
2.  Termモードにする
3.  AttributeのないEntityを選択する
4.  `4`キーを押してNumeric Attributeを追加する
5.  `4`キーを押してNumeric Attributeの編集ダイアログを開く
6.  Objectの値を変更して、OKボタンが押す
7.  Save Annotationダイアログを開く
8.  `Click to see the json source in a new window.`リンクをクリックする
9.  表示されたAnnotation内のattributes配列の最後のattributeのobjがNumber型である(ダブルクォートされていない)こと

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

## 最後のSpanを耳をひっぱて縮めて消す

### 背景

1.  4.4.1 の開発中
2.  Spanを耳をひっぱて縮めたときに、右のSpanを選択する機能を追加
3.  最後のSpanは右にSpanがいない。しかし選択しようとしてエラーを起こした

### -- 手段 --

1.  一番最後のSpanを耳をひっぱって縮めて消す
2.  エラーが起きないこと

## ステータスバーの表示非表示

### 背景

1.  4.1.6でステータスバーのデフォルト非表示になりました
2.  status_barオプションで切り替えます
3.  値はonとoffの２つです

### -- 手段 --

1.  属性のstatus_barにonを指定するとステータスバーが表示されること（editor1）
2.  属性のstatus_barを指定しないとステータスバーが表示されないこと（editor2）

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

## 自動レプリケーション機能

### Boundary Detection有効時の動作

1.  `Auto Replicate`ボタンを押下状態にする
2.  単語の一部を選択する
3.  単語単位でレプリカが作られること

### Boundary Detection無効時の動作

1.  `Auto Replicate`ボタンを押下状態にする
2.  単語の一部を選択する
3.  文字単位でレプリカが作られること

## オートコンプリートの候補がダイアログの下に隠れないこと

### 背景

1.  4.3.0でオートコンプリート導入。候補をconfigとsource server(オートコンプリートの問い合わせ先サーバー。HTML上のautocompletion_ws属性で設定します)から検索します
2.  4.5.5でjQuery UIをtextae.jsに同梱した時、オートコンプリートの候補が選択できなくなりました。jQuery UIのcore部分とjQuery UIのオートコンプリート機能のバージョン不一致で、オートコンプリートの候補を選択したときにエラーが起きた。4.5.6で対応
3.  5.0.0でtypeの編集機能を追加した際に、オートコンプリートで検索結果のラベルを`Value:`の右に、idをValue欄に表示するように変更しました
4.  5.0.0でRelationのラベルもEntityと同様の短縮表示しました
5.  5.0.5でオートコンプリートの候補がダイアログの裏に隠れるバグを修正した際に、同時に、候補の末尾の文字が見切れない用に右寄せにしました
6.  5.0.5でAttributeのないEntityを編集するときに、オートコンプリートの候補の2つ目以降が見切れていました。5.2.6でダイアログの高さに最小値を設定しました

### -- 手段 --

#### Entity

1.  Editor1を選択
2.  Termモードにする
3.  AttributeのないEntityを選択する
4.  `Change Label[W]`ボタンを押す
5.  既存のidを消す
6.  `pro`を入力
7.  候補に`production@http://dbpedia.org/ontology/production`が右寄せで表示されること
8.  候補に`productionCompany@http://dbpedia.org/ontology/productionCompany`が右寄せで表示されること
9.  2つ目以降の候補が隠れないこと
10. `production@http://dbpedia.org/ontology/production`を選択する
11. Valueの右に`production`が表示されること
12. Valueの値が`http://dbpedia.org/ontology/production`になること
13. `OK`ボタンを押す
14. Entityのラベルが`production`になること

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
12. Relationのラベルが`parent`になること

## オートコンプリートの候補を表示したときにEntityダイアログに横スクロールバーが表示されないこと

### 背景

1.  5.0.6でEntityダイアログのオートコンプリートの候補の幅を、なるべく値が省略されないように、広くしました。
2.  Firefoxでは、Entityダイアログに横スクロールバーが表示されていました。5.2.7で候補の幅を5px短くして、対応しました。

### --- 手段 ---

1.  Editor1を選択
2.  Termモードにする
3.  AttributeのないEntityを選択する
4.  `Change Label[W]`ボタンを押す
5.  既存のidを消す
6.  `par`を入力
7.  候補に`parent@http://dbpedia.org/ontology/parent`が表示されること
8.  ダイアログに横スクロールバー表示されないこと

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

## Editorの自動選択

### 背景

1.  1画面に複数のエディタを組み込めるように、エディタの選択は外部スクリプトで行っています
2.  5.2.4まではsetTimeoutを使って、選択時間を遅らせて自動選択していました
3.  textaeのfocusイベントリスナーはloadイベントでバインドしています
4.  htmlの読み込みに時間がかかった場合、textae側がlistenする前に、外部スクリプトがfocusし自動選択に失敗していました
5.  5.2.5で、外部スクリプトをloadイベントで実行することで確実にエディタが自動選択されるようになりました

### -- 手段 --

1.  Editor0が自動選択されること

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

## Relationモード

### 背景色

1.  Relationモードにする
2.  背景が薄ピンク色になること

## コンフィグレーションをUNDO/REDOしたときにトーストを表示

### 背景

1.  5.2.0 からコンフィグレーションのUNDO/REDO実行時にトーストを表示します

### -- 手段 --

1.  Type定義を変更する
2.  UNDOする
3.  緑色のトーストが表示されること
4.  REDOする
5.  緑色のトーストが表示されること

## コンフィグレーションに変更があるときは保存ボタンに星マークを表示

### 背景

1.  5.0.0 でコンフィグレーションの保存機能を追加しました

### -- 手段 --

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

## inlineで連続した空白を含むannotationを開けること

### 背景

1.  inlineのannotationのtextに、連続した空白が含まれていた場合、埋め込んだ時点で、１つの空白にまとめられていた
2.  annotationのtexteに、連続した空白が含まれていた場合、Editor上に表示する文字列ので、１つの空白にまとめられていた
3.  `textae-editor`クラスと、`textae-editor__body__text-box__paragraph-margin`クラスに、`white-space: pre`スタイルを指定が必要
4.  v4.5.7で対応

### -- 手段 --

1.  editor9を開く
2.  `stomach`のSpanがズレていないこと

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

## Numeric AttributeのValueの編集

### 背景

1.  5.2.0 からEntityパレットでNumeric AttributeのValueが編集出来るようになりました。

### Numeric AttributeのValueの追加、編集、削除

1.  Editor1を選択
2.  Termモードにする
3.  `Select Label [Q]`ボタンをクリックする
4.  `score`タブを選択
5.  `Add new value`ボタンをクリックする
6.  `range`欄に`[0.6`を入力する
7.  `label`欄を入力する
8.  `color`欄を入力する
9.  `OK`ボタンを押す
10. パレットに追加したValueが表示されること
11. 削除ボタンが有効であること
12. 新しくscore attributeを作る
13. ラベルがMiddleであること
14. 背景色が緑であること
15. Objectを0.6にする
16. ラベルが入力した値であること
17. 背景色が入力した値であること
18. 追加したValueの`Edit this value`ボタンをクリックする
19. `range`欄に`[0.7`を入力する
20. パレットのValueの値が更新されるここと
21. score attributeのラベルがMiddleに更新されること
22. score attributeの背景色が緑に更新されること
23. 追加したValueの`Remove this value.`ボタンがクリックする
24. 追加したValueが削除されること
25. すべてもどす
26. すべてやり直す

## Spanの耳をひっぱてちぢめる

### 背景

1.  パラグラフの端にあるSpanをパラグラフの外から縮められません
2.  v4.4.0から、Spanの端からSpanの内側へテキストを選択した時に、Spanを縮める

### -- 手段 --

#### 一番先頭のSpanを左からちぢめる

1.  Termモードにする
2.  一番先頭の単語を含む複数語をSpanにする
3.  作ったSpanを左からちぢめる

#### 一番最後のSpanを右からちぢめる

1.  Termモードにする
2.  一番最後のピリオドを含む複数語をSpanにする
3.  作ったSpanを右からちぢめる

#### Span選択時は選択しているSpanを縮める

1.  Termモードにする
2.  子が一語の親子Spanを作る
3.  親Spanを選択する
4.  子Spanの端をマウスダウン、子Spanの途中でマウスアップ
5.  親Spanが縮まること

#### 左端の単語をダブルクリックするとSpanが縮まる

1.  Termモードにする
2.  複数語をSpanにする
3.  左端の単語をダブルクリックする
4.  ダブルクリックした単語分、Spanが短くなること

## Spanの編集制限

### 背景

1.  v4.4.0から、Spanの端からSpanの内側へテキストを選択した時に、Spanを縮める

### 子を親の外までのばす

1.  子を親の外までのばす
2.  テキストの選択が解除されること

### 子を選択して親の外までのばす

1.  子を選択する
2.  子を親の外までのばす
3.  alertが表示されること
4.  テキストの選択が解除されること

### 親を子をかぶってちぢめる

1.  子が複数単語の親子Spanを作る
2.  選択を解除する
3.  親を子の単語の途中まで縮める
4.  文字列として選択できないこと

### 親を選択して、子をかぶってちぢめる

1.  子が複数単語の親子Spanを作る
2.  親を選択する
3.  親を子の単語の途中まで縮める
4.  alertが表示されること

### 重複したSpanは作れない

1.  Spanを選択する
2.  Spanになっている単語をマウスオーバーで選択する
3.  Spanが削除されること

## 兄弟Spanを親Spanにする

### 背景

1.  5.2.1, 5.2.2で並んだ兄弟Spanの片方を拡張して、端を共有する親子Spanにする操作を便利にしました
2.  以前は、一度両側がはみ出た大きな親Spanにしてから、はみ出た部分を縮める操作が必要でした
3.  5.2.1で、親にしたいSpanを選択して、伸ばして子にしたいSpanの上でmouse upして、端を共有する親Spanにできるようになりました
4.  5.2.2で、親にしたいSpanを選択して、伸ばして子にしたいSpanの上にブラウザのセレクションが有る状態で、テキスト間の空白領域でmouse upして、端を共有する親Spanにできるようになりました

#### -- 手段 --

##### 兄弟Spanを親Spanにする

1.  Termモードにする
2.  Spanを作る
3.  兄弟になるSpanを作る
4.  片方のSpanをもう片方のSpanを覆う範囲に広げる
5.  親子Spanになること

##### 兄弟Spanを端を共有する親Spanにする（Span上でmouse up）

1.  Termモードにする
2.  Spanを作る
3.  兄弟になるSpanを作る
4.  片方のSpanを選択する
5.  選択したSpanをもう片方のSpanの反対側の端と同じ範囲まで広げる（span上でmouse upすること）
6.  親子Spanになること

##### 兄弟Spanを端を共有する親Spanにする（行間上でmouse up）

1.  Termモードにする
2.  Spanを作る
3.  兄弟になるSpanを作る
4.  片方のSpanを選択する
5.  選択したSpanをもう片方のSpanの反対側の端と同じ範囲まで広げる（テキストとテキストの行間の空白領域でmouse upすること）
6.  親子Spanになること

## Spanのばす/縮める処理のロジック変更

### 背景

1.  5.0.0の開発中に、Attributeの描画に対応するために、Spanを伸ばす/縮めるロジックを変えました。
2.  それまで、モデル上でSpan,Entity,Modificationを消して作り直していました。
3.  モデル上のSpanのみを削除して追加しなおし、EntityはSpanへの参照を新しいSpanに変更するロジックに変更しました。
4.  DOM上では、Spanの削除に連動してSpanとGridを削除し、Spanの追加に連動してSpanとGridを追加するロジックに変更しました。

### Block Spanをのばす/縮めたときに通常Spanにならないこと

#### 背景

5.  SpanのDOMをレンダリングする時に、SpanがBlock Spanかどうかはモデル上のentityをなめて対象のspanを参照するBlock Entityがあるかどうかで判定しています。
6.  モデル上のEntityのSpan ID更新をSpanのレンダリングのあとに行ったため、SpanがBlock Spanかどうかの判定に失敗しました。
7.  モデル上のEntityのSpan ID更新をSpanのレンダリングの前に行って対応しました。

#### -- 手段 --

1.  Block Spanをのばす
2.  ピンク色のままであること

### Spanをのばす/縮めたときにGridのDOM要素が重複しない

#### 背景

5.  モデル上のSpan追加時に、SpanがEntityを持っていて、Type DOMがレンダリングされていない場合に、EntityのDOMをレンダリングします。
6.  Spanのレンダリングの前に、モデル上のEntityのSpan ID更新を行うと、DOM上のGridは古いSpan IDを持つため、GridのDOMが既にあるかの判定に失敗し、Spanに対するGridのDOM要素を追加して作成していました。
7.  `span.move`イベントのタイミングで、GridとTypeのDOMのidを旧Span IDから、新Span IDに書き換えて、Gridの幅をSpan
    に合わせて調整する処理をしていたため、重複した両方のGridが更新されて、正しく動いているように見えていました。
8.  Spanの削除に連動したGridを削除処理を追加して、旧GridのDOMを削除、GridのDOMが重複しないようにしました。

### -- 手段 --

1.  Spanを作る
2.  のばす
3.  戻す
4.  戻す
5.  Redo
6.  Redo
7.  戻す
8.  Gridが2つ表示されないこと

## 親子Span編集

### 親子Spanを作る

#### 背景

1.  5.0.0の開発中にAttributeを含めたGridの位置計算が上手く行かず、Gridが重なりあうことがありました。

#### -- 手段 --

1.  Termモードにする
2.  Spanを作る
3.  親Spanを作る
4.  Gridが重なりあわないこと
5.  Simpleモードにする
6.  Gridが重なりあわないこと

### Typeを２つ持つSpanに親を作る

#### 背景

1.  Gridの高さを子のSpanのTypeにかぶらないように上にずらしています

#### -- 手段 --

1.  Typeを二つ持つSpanに親を作る
2.  親のTypeが二つのTypeの上に表示されること

### 入れ子Spanを編集

1.  子のSpanを親の範囲内でのばす
2.  親のSpanを子にかぶらないようにちぢめる
3.  戻す

### 同じサイズに

1.  親を子と同じサイズに縮める
2.  消える

### 選択したSpanをのばす、ちぢめる

1.  親のSpanを選択
2.  子の上からのばす
3.  子のSpanを選択
4.  親の範囲外からちぢめる
5.  戻す

### 親子Spanを入れ替える

1.  親Spanと子Spanの片側をあわせる
2.  親Spanの合っていない側を子Spanの内側に寄せる
3.  親と子のTypeの位置が入れ替わること

## String AttributeのValueの編集

### 背景

1.  5.2.0 からEntityパレットでString AttributeのValueが編集出来るようになりました。

### String AttributeのValueの追加、編集、削除

1.  Editor1を選択
2.  Termモードにする
3.  `Select Label [Q]`ボタンをクリックする
4.  `free_text_predicate`タブを選択
5.  `Add new value`ボタンをクリックする
6.  `pattern`欄に`abc`を入力する
7.  `label`欄を入力する
8.  `color`欄を入力する
9.  `OK`ボタンを押す
10. パレットに追加したValueが表示されること
11. 削除ボタンが有効であること
12. 新しくfree_text_predicate attributeを作る
13. ラベルがDown the Rabbit Holeであること
14. 背景色が水色であること
15. 追加したValueの`Edit this value`ボタンをクリックする
16. `pattern`欄に`a`を入力する
17. パレットのValueの値が更新されるここと
18. free_text_predicate attributeのラベルと色が更新されるここと
19. 追加したValueの`Remove this value.`ボタンがクリックする
20. 追加したValueが削除されること
21. free_text_predicate attributeのラベルがDown the Rabbit Holeになること
22. free_text_predicate attributeの背景色が水色になること
23. すべてもどす
24. すべてやり直す

## Selection AttributeのValueの編集

### 背景

1.  5.2.0 からEntityパレットでSelection AttributeのValueが編集出来るようになりました。

### Selection AttributeのValueの追加、編集、削除

1.  Editor1を選択
2.  Termモードにする
3.  `Select Label [Q]`ボタンをクリックする
4.  `denote`タブを選択
5.  `Add new value`ボタンをクリックする
6.  `id`欄を入力する
7.  `default`欄にチェックを入れる
8.  `label`欄を入力する
9.  `color`欄を入力する
10. `OK`ボタンを押す
11. パレットに追加したValueが表示されること
12. 削除ボタンが有効であること
13. 新しくdenote attributeを作る
14. Valueが入力した値であること
15. ラベルが入力した値であること
16. 背景色が入力した値であること
17. 追加したValueの`Remove this value.`ボタンが無効になること
18. 追加したValueの`Edit this value`ボタンをクリックする
19. `label`欄を変更する
20. `color`欄を変更する
21. `OK`ボタンを押す
22. パレットのValueの値が更新されるここと
23. denote attributeのラベルと色が更新されるここと
24. denote attributeをもつEntityを削除する
25. 追加したValueの`Remove this value.`ボタンが有効になること
26. 追加したValueの`Remove this value.`ボタンがクリックする
27. 追加したValueが削除されること
28. すべてもどす
29. すべてやり直す

## Type定義の編集

### 背景

1.  5.0.0でTypeの編集機能にラベル変更とカラー変更を追加しました

### config上にType定義がないTypeの編集

#### 背景

1.  パレットにはconfig上にType定義がなくても、インスタンスのTypeを表示します
2.  ユーザーの操作としては、既存のType定義の編集にみえますが、TypeDefinition上は新しいType定義の追加操作です
3.  これを勘違いして常に既存Type定義の編集として実装し、エラーが起きていました

#### -- 手段 ---

1.  Editor1を選択
2.  Termモードにする
3.  `Select Label [Q]`ボタンをクリックする
4.  `http://exapmle.com/first-directory/last-directory/`を編集する
5.  `OK`ボタンを押下した時にエラーが起きないこと

### EntityのType定義を追加

1.  Termモードにする
2.  `Select Label [Q]`ボタンをクリックする
3.  `Add new type`ボタンをクリックする
4.  `Id`欄を入力する
5.  `Label`欄を入力する
6.  `Color`欄を変更する
7.  `Default Type`を選択する
8.  `OK`ボタンを押す
9.  パレットの`Upload`ボタンに星マークがつくこと
10. パレットに追加したTypeが表示されること
11. Typeの使用数が0であること
12. 削除ボタンが有効であること
13. 新しくSpanを作る
14. Entityのラベルが`Label`欄の文字列になること
15. すべてもどす
16. 追加したTypeが消えること
17. `Upload`ボタンの星マークが消えること

### EntityのType定義を変更

1.  Termモードにする
2.  `Select Label [Q]`ボタンをクリックする
3.  `Edit this type`ボタンをクリックする
4.  `Id`欄を変更する
5.  `Label`欄を変更する
6.  `Color`欄を変更する
7.  `Default Type`を選択する
8.  `OK`ボタンを押す
9.  パレットの`Upload`ボタンに星マークがつくこと
10. コントロールバーの`Upload`ボタンに星マークがつくこと
11. Entityのラベルが`Label`欄の文字列になること
12. 新しくSpanを作る
13. Entityのラベルが`Label`欄の文字列になること
14. すべてもどす
15. 変更したTypeがもとにもどること
16. パレットの`Upload`ボタンの星マークが消えること

### EntityのType定義を削除

1.  Termモードにする
2.  `Select Label [Q]`ボタンをクリックする
3.  `Remove this type`ボタンをクリックする
4.  Typeが行ごと消えること
5.  パレットの`Upload`ボタンに星マークがつくこと
6.  コントロールバーの`Upload`ボタンに星マークがつかないこと
7.  すべてもどす
8.  変更したTypeがもとにもどること
9.  パレットの`Upload`ボタンの星マークが消えること

### RelationのType定義を追加

1.  Relationモードにする
2.  `Select Label [Q]`ボタンをクリックする
3.  `Add new type`ボタンをクリックする
4.  `Id`欄を入力する
5.  `Label`欄を入力する
6.  `Color`欄を変更する
7.  `Default Type`を選択する
8.  `OK`ボタンを押す
9.  パレットの`Upload`ボタンに星マークがつくこと
10. パレットに追加したTypeが表示されること
11. Typeの使用数が0であること
12. 削除ボタンが有効であること
13. 新しくRelationを作る
14. RelationのラベルがRelation IDと`Id`欄の文字列になること
15. すべてもどす
16. 追加したTypeが消えること
17. `Upload`ボタンの星マークが消えること

### RelationのType定義を変更

1.  Relationモードにする
2.  `Select Label [Q]`ボタンをクリックする
3.  `Edit this type`ボタンをクリックする
4.  `Id`欄を変更する
5.  `Label`欄を変更する
6.  `Color`欄を変更する
7.  `Default Type`を選択する
8.  `OK`ボタンを押す
9.  パレットの`Upload`ボタンに星マークがつくこと
10. コントロールバーの`Upload`ボタンに星マークがつくこと
11. RelationのラベルがRelation IDと`Id`欄の文字列になること
12. 新しくRelationを作る
13. RelationのラベルがRelation IDと`Id`欄の文字列になること
14. すべてもどす
15. 変更したTypeがもとにもどること
16. パレットの`Upload`ボタンの星マークが消えること

### RelationのType定義を削除

1.  Relationモードにする
2.  `Select Label [Q]`ボタンをクリックする
3.  `Add new type`ボタンをクリックする
4.  `Id`欄を入力する
5.  `Label`欄を入力する
6.  `Color`欄を変更する
7.  `Default Type`を選択する
8.  `OK`ボタンを押す
9.  追加したTypeの`Remove this type`ボタンをクリックする
10. Typeが行ごと消えること
11. すべてもどす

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

## configのautocompletion_ws属性

### 背景

1.  5.2.0でconfigでオートコンプリートのURLを指定できるようになりました

### -- 手段 --

#### configのautocompletion_ws属性でURLを指定すると、オートコンプリートの候補を指定URLから取得する

##### Typeのラベル変更

1.  configのautocompletion_ws属性が指定されたエディタを選択（Editor3）
2.  Spanを作成する
3.  `Change Label[W]`ボタンを押す
4.  既存のidを消す
5.  `SPA`を入力
6.  候補に`http://www.amazon.com/Learning-SPARQL-Bob-DuCharme/dp/1449371434/ref=sr_1_1?ie=UTF8&qid=1452147643&sr=8-1&keywords=sparql`が右寄せで表示されること

##### EntityのType定義の追加

1.  configのautocompletion_ws属性が指定されたエディタを選択（Editor3）
2.  Termモードにする
3.  `Select Label [Q]`ボタンをクリックする
4.  `Add new type`ボタンをクリックする
5.  `Id`欄に`SPA`を入力する
6.  候補に`http://www.amazon.com/Learning-SPARQL-Bob-DuCharme/dp/1449371434/ref=sr_1_1?ie=UTF8&qid=1452147643&sr=8-1&keywords=sparql`が右寄せで表示されること

##### EntityのType定義の変更

1.  configのautocompletion_ws属性が指定されたエディタを選択（Editor3）
2.  Termモードにする
3.  `Select Label [Q]`ボタンをクリックする
4.  `Edit this type`ボタンをクリックする
5.  `Id`欄に`Lig`を入力する
6.  候補に`http://www.yahoo.co.jp`が右寄せで表示されること

##### RelationのType定義の追加

1.  configのautocompletion_ws属性が指定されたエディタを選択（Editor3）
2.  Relationモードにする
3.  `Select Label [Q]`ボタンをクリックする
4.  `Add new type`ボタンをクリックする
5.  `Id`欄に`SPA`を入力する
6.  候補に`http://www.amazon.com/Learning-SPARQL-Bob-DuCharme/dp/1449371434/ref=sr_1_1?ie=UTF8&qid=1452147643&sr=8-1&keywords=sparql`が右寄せで表示されること

##### RelationのType定義の変更

1.  configのautocompletion_ws属性が指定されたエディタを選択（Editor3）
2.  Relationモードにする
3.  `Select Label [Q]`ボタンをクリックする
4.  `Edit this type`ボタンをクリックする
5.  `Id`欄に`Lig`を入力する
6.  候補に`http://www.yahoo.co.jp`が右寄せで表示されること

#### htmlのautocompletion_ws属性はconfigのautocompletion_ws属性にまさる

1.  htmlのautocompletion_ws属性が指定されたエディタを選択（Editor1）
2.  Entityを選択する
3.  `Change Label[W]`ボタンを押す
4.  既存のidを消す
5.  `par`を入力
6.  候補に`parent@http://dbpedia.org/ontology/parent`が右寄せで表示されること

## ステータスバーの表示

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

## Relationをホバーする

1.  Relationモードにする
2.  Relationのラベルをホバーする
3.  Relationのラベルが濃くなること
4.  Relationの線が太くなること
5.  Relationの矢印が大きくなること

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

## Type定義編集をannotationファイルに保存

### Entity

1.  Editor1を選択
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

1.  Editor1を選択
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
2.  invalid
    .jsonを読み込む
3.  `Upload`ボタンに星マークがつくこと
4.  Termモードに変更する
5.  `Upload`ボタンに星マークがついたままであること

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

## 外部JavaScriptでURLパラメータから属性に設定した値が反映されること

### 背景

1.  4.5.0でURLパラメータを読むのをやめました
2.  外部のJavaScriptでtextae-editorに設定した属性は読みます
3.  外部のJavaScriptでtextae-editorにURLパラメータの値を設定するサンプルの動作確認をします

### -- 手段 --

1.  <http://localhost:8000/dist/editor.html?mode=edit&source=%2Fdev%2F1_annotations.json> を開く
2.  1_annotationsが表示されること
3.  Editor1を選択
4.  Editモードであること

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

## ファイル読み込み時の認証情報入力

### 背景

1.  4.1.19からBasic認証付きのanntation.jsonの読み込みに対応しました。

### -- 手段 --

1.  <http://127.0.0.1:8000/dev/private.json> を読み込む
2.  認証ダイアログが開くこと
3.  ユーザーに`Jin-Dong Kim`、パスワードに`passpass`を設定してログインボタンを押す
4.  annotations.jsonを読み込めること
5.  一度認証に成功するとブラウザがユーザーとパスワードを記憶します。もう一度試す場合はブラウザを再起動すること

## line-height変更

### 背景

1.  4.1.8でtext−boxの下の隙間を小さくした
2.  4.1.16の開発中にモジュール読み込み構文の修正漏れでエラーを起こしていました。

### -- 手段 --

1.  Setingダイアログを開く
2.  line-heightを変更する
3.  高さが再計算されること
4.  下側の隙間が狭いこと

## 別のannotatianを開いて高さが再計算されること

### 背景

1.  annotationによって行数が変わるので高さを再計算しなくてはいけません。

### -- 手段 --

1.  1_annotations.jsonを開く
2.  multi_tracks.jsonを開く
3.  高さが再計算されること
4.  下側の隙間が狭いこと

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

## 非multi trackファイル読み込み

### 背景

1.  非multi tracksでもtrack idを表示しようとして、取得できずundefinedを表示していました。

### -- 手段 --

1.  Editモードにする
2.  通常のjsonを読み込む(1_annotations.json)
3.  トーストが表示されないこと
4.  Relationに`undefined`が表示されないこと(idとTypeを表示)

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
3.  `null`のEntityのDOM要素の`id`属性が`editor0__EE1ab`であること
4.  `null`のEntityのDOM要素の`title`属性が`E1:a:b`であること
5.  `parent`のEntityをクリックできること
6.  `parent`のEntityのDOM要素の`id`属性が`editor0__ET1ab`であること
7.  `parent`のEntityのDOM要素の`title`属性が`T1.a.b`であること

## SpanのEntityを同じものに変更してもEntityが消えない

### 背景

1.  4.2.2でSpanのEntityを同じものに変えると消えました
2.  Typeを同じものに変更した場合は、実行しません

### -- 手段 --

1.  Entityを一つ選択する
2.  `w`キーを押す
3.  変更せずに`OK`ボタンを押す
4.  Entityが消えないこと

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

## 重複してコピーしない

1.  SpanとそのEntityを選択してコピーする
2.  貼付けたときに重複しないこと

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

## パスに日本語を含むURLからannotationsファイルを読み込んだときにステータスバーにデコードしたURLを表示する

### 背景

1.  5.0.0の開発中にステータスバーにパスが表示されないURLを発見しました。
2.  パスに日本語を含むURLをURLエンコードしたままステータスバーに表示すると、URLが長くなりすぎます
3.  Firefoxでは一定長で切られ、ChromeとSafariでは改行されて、見えなくなります
4.  長過ぎるURLを省略して表示するで統一してもいいのですが、人間が見たいのはデコードしたURLなので、ステータスバーに表示する
    URLをデコードします

### -- 手段 --

1.  <http://pubannotation.org/projects/%E6%96%B0%E7%9D%80%E8%AB%96%E6%96%87%E3%83%AC%E3%83%93%E3%83%A5%E3%83%BC/docs/sourcedb/FirstAuthor/sourceid/10005/divs/0/annotations.json> を読み込む
2.  ステータスバーに表示されるURLがデコードされていて、日本語になっていること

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

## 起動直後

### 背景

1.  `4.4.0`からデフォルト文字列を表示します
2.  annotationがない場合も、Editorはサイズがありクリックできます
3.  起動時に一番上のEditorを選択する機能を消します

### -- 手段 --

1.  Editorが選択されていないこと（背景色が白い）
2.  Editorをクリック
3.  Editorが選択されること（背景色がベージュ）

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

## 新しく作ったRelationをラベルを使って複数選択

1.  新規にRelationを作る
2.  他のRelationを選択
3.  Ctrlを押しながら新しく作ったRelationのラベルをクリック
4.  両方のRelationが選択されること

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
