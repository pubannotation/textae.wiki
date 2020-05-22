# 受け入れテスト

共通確認項目

1.  `npm run dist`を実行します
2.  `npm run watch`を実行します
3.  <http://localhost:8000/dist/demo/development.html> を開きます
4.  ブラウザの開発ツールを起動します。
5.  以下のテストを実行して、エラーが出ないこと

## 重たい操作にカーソルがぐるぐるになる

1.  次のときリレーションの配置完了までカーソルがぐるぐるになり要素がクリック不能になること
2.  初回読み込み
3.  annotationデータ<http://pubannotation.org/docs/sourcedb/PMC/sourceid/1315279/divs/10/annotations.json>読込み時
4.  リサイズ時
5.  Simpleモードとその他のモード切り替え時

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

## Entity/RelationのTypeを変更

### 背景

1.  5.0.0 からAttributeが追加されました。
2.  Typeは`Predicate`が`type`になりました。
3.  Typeの`id`は`Value`に呼び方が変りました。

### 編集ダイアログ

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

### Relationモード

1.  Relationモードにする
2.  Relationを選択する
3.  `W`キーを押す
4.  編集ダイアログが開くこと
5.  選択したRelationのTypeのidが表示されること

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

### 複数Relation選択時はは元の文字列は表示されない

#### 背景

1.  どの要素のTypeを表示すればいいのかわからないので

#### -- 手段 --

1.  Relationモードにする
2.  複数Relationを選択する
3.  Typeを編集する
4.  空文字が表示されること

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

### 編集後も選択状態を保持

1.  Simpleモードにする
2.  Typeを選択する
3.  Typeを編集する
4.  Type編集後もラベルが選択されていること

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

## 1つのEntityは同一のPredicateのAttributeをひとつまでしか持てない

### 背景

1.  5.0.0で、エディタ上でのAttributeの追加・編集機能を追加しました。Annotationファイルの読み込み時はチェックしていませんでした。
2.  5.3.2から、Annotationファイルの読み込み時に1つのEntityにPredicateが等しいAttributeが複数ついているかチェックします。
3.  5.3.5から、アラートをpred単位で分けました。

### Annotationファイルの読み込み時に1つのEntityにPredicateが等しいAttributeが複数ついているかチェックする

1.  Editor1を選択
2.  アノテーション読み込みダイアログを開く
3.  `duplicated_attributes.json`を読み込む
4.  右上に`Predicate "remark" of denotation "E2" has duplicated attributes "A3","A4","A5".`と`Predicate "precision" of denotation "E1" has duplicated attributes "A1","A2".`の2つの赤色のトースト表示がされること

### ショートカットキー

1.  Editor1を選択
2.  Termモードにする
3.  Entityを選択する
4.  1キーを押す
5.  Attributeが追加されること
6.  1キーを押す
7.  パレットが開いてdenoteタブが選択されていること
8.  Attributeが追加されないこと

#### パレット

1.  Editor1を選択
2.  Termモードにする
3.  Entityを選択する
4.  パレットを開く
5.  denoteタブを選ぶ
6.  `Add to selected entity`ボタンを押す
7.  Attributeが追加されること
8.  `Add to selected entity`ボタンが`Remove from selected entity`ボタンに変わること
9.  Entityの選択を解除する
10. `Add to selected entity`ボタンが表示されること


### 背景

1.  5.3.0で、ConfigurationにAttribute定義がないときにAttributeをふくむAnnotationファイルを開けるように、AnnotationファイルのAttributeの情報からAttribute定義を生成する機能を、導入しました

### -- 手段 --

1.  Editor1を選択
2.  パレットを開く
3.  自動生成されたAttribute定義`success`があること
4.  `success`がflag attributeであること
5.  自動生成されたAttribute定義`precision`があること
6.  `precision`がnumeric attributeであること
7.  `precision`のminが1.1であること
8.  `precision`のmaxが100.002であること
9.  `precision`のstepが0.001であること
10. `precision`のdefaultが10であること
11. `remark`がstring attributeであること
12. `remark`のdefaultがsuspiciousであること

## Simpleモード

### 動作確認

1.  Simpleモードにする
2.  SettingダイアログのTypeGapの背景色がグレーになり変更できないこと
3.  Editor上にInstanceが表示されないこと
4.  Editor上にAttributeが表示されること
5.  Editor上にRelationが表示されないこと

## Rockなannotationを開く

### 一般的な

1.  Multi tracks（レンダリングに時間がかかる） <http://pubannotation.org/docs/sourcedb/PMC/sourceid/1315279/divs/10/annotations.json>
2.  行がたくさん(不正データあり) <http://pubannotation.org/projects/BLAH2015_Annotations_test_5/docs/sourcedb/PMC/sourceid/4300004/divs/16/annotations.json>
3.  cross Spanがたくさん <http://pubannotation.org/projects/BLAH2015_Annotations_test_5/docs/sourcedb/PMC/sourceid/4300004/divs/1/annotations.json>
4.  Spanがたくさん <http://pubannotation.org/projects/genia-medco-coref/docs/sourcedb/PubMed/sourceid/10022882/annotations.json>

## 重たい操作にカーソルがぐるぐるになる

1.  次のときリレーションの配置完了までカーソルがぐるぐるになり要素がクリック不能になること
2.  初回読み込み
3.  annotationデータ<http://pubannotation.org/docs/sourcedb/PMC/sourceid/1315279/divs/10/annotations.json>読込み時
4.  リサイズ時
5.  Simpleモードとその他のモード切り替え時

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

## Entity/RelationのTypeを変更

### 背景

1.  5.0.0 からAttributeが追加されました。
2.  Typeは`Predicate`が`type`になりました。
3.  Typeの`id`は`Value`に呼び方が変りました。

### 編集ダイアログ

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

### Relationモード

1.  Relationモードにする
2.  Relationを選択する
3.  `W`キーを押す
4.  編集ダイアログが開くこと
5.  選択したRelationのTypeのidが表示されること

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

### 複数Relation選択時はは元の文字列は表示されない

#### 背景

1.  どの要素のTypeを表示すればいいのかわからないので

#### -- 手段 --

1.  Relationモードにする
2.  複数Relationを選択する
3.  Typeを編集する
4.  空文字が表示されること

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

### 編集後も選択状態を保持

1.  Simpleモードにする
2.  Typeを選択する
3.  Typeを編集する
4.  Type編集後もラベルが選択されていること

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

## 1つのEntityは同一のPredicateのAttributeをひとつまでしか持てない

### 背景

1.  5.0.0で、エディタ上でのAttributeの追加・編集機能を追加しました。Annotationファイルの読み込み時はチェックしていませんでした。
2.  5.3.2から、Annotationファイルの読み込み時に1つのEntityにPredicateが等しいAttributeが複数ついているかチェックします。
3.  5.3.5から、アラートをpred単位で分けました。

### Annotationファイルの読み込み時に1つのEntityにPredicateが等しいAttributeが複数ついているかチェックする

1.  Editor1を選択
2.  アノテーション読み込みダイアログを開く
3.  `duplicated_attributes.json`を読み込む
4.  右上に`Predicate "remark" of denotation "E2" has duplicated attributes "A3","A4","A5".`と`Predicate "precision" of denotation "E1" has duplicated attributes "A1","A2".`の2つの赤色のトースト表示がされること

### ショートカットキー

1.  Editor1を選択
2.  Termモードにする
3.  Entityを選択する
4.  1キーを押す
5.  Attributeが追加されること
6.  1キーを押す
7.  パレットが開いてdenoteタブが選択されていること
8.  Attributeが追加されないこと

#### パレット

1.  Editor1を選択
2.  Termモードにする
3.  Entityを選択する
4.  パレットを開く
5.  denoteタブを選ぶ
6.  `Add to selected entity`ボタンを押す
7.  Attributeが追加されること
8.  `Add to selected entity`ボタンが`Remove from selected entity`ボタンに変わること
9.  Entityの選択を解除する
10. `Add to selected entity`ボタンが表示されること
