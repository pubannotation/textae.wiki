# 受け入れテスト

共通確認項目

1.  `npm run dist`を実行します
2.  `npm run dev:server`を実行します
3.  <http://localhost:8000/dist/demo/development.html> を開きます
4.  ブラウザの開発ツールを起動します。
5.  以下のテストを実行して、エラーが出ないこと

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
15. 追加したValueの`Edit this value.`ボタンをクリックする
16. `pattern`欄に`a`を入力する
17. パレットのValueの値が更新されるここと
18. free_text_predicate attributeのラベルと色が更新されるここと
19. 追加したValueの`Remove this value.`ボタンがクリックする
20. 追加したValueが削除されること
21. free_text_predicate attributeのラベルがDown the Rabbit Holeになること
22. free_text_predicate attributeの背景色が水色になること
23. すべてもどす
24. すべてやり直す

## RelationのType定義の編集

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

## EntityのType定義の編集

### 背景

1.  5.0.0でTypeの編集機能にラベル変更とカラー変更を追加しました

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

## Selection AttributeのValueの編集

### Selection AttributeのValueが唯一のときは、削除不可

#### 背景

1.  Selection AttributeのValueをすべて消そうとするとエラーが起きます
2.  6.1.57 で対応しました。

### Selection AttributeのValueがannotation上で使われているときは、削除不可

1.  Editor1を選択
2.  Termモードにする
3.  `Select Label [Q]`ボタンをクリックする
4.  `selection`タブを選択
5.  `default`の`Remove this value.`ボタンが無効なこと
6.  `Add new value`ボタンをクリックする
7.  `id`欄を入力する
8.  `OK`ボタンを押す
9.  `default`の`Remove this value.`ボタンが有効になること
10. 追加したValueの`Remove this value.`ボタンがクリックする
11. `default`の`Remove this value.`ボタンが無効になること

#### 背景

1.  5.2.0 からEntityパレットでSelection AttributeのValueが編集出来るようになりました。
2.  Selection Attribute定義のvalueがannotation上で使われているときは、削除不可になります。
3.  削除ボタンは見た目上無効になっているだけで、押せば動きました。
4.  6.0.6 で対応しました。

#### -- 手段 --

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
13. Entityを選択肢、denote attributeを追加する
14. Valueが入力した値であること
15. ラベルが入力した値であること
16. 背景色が入力した値であること
17. 追加したValueの`Remove this value.`ボタンが無効になること
18. 実際に`Remove this value.`ボタンを押しても無反応であること
19. denote attributeをもつEntityを削除する
20. 追加したValueの`Remove this value.`ボタンが有効になること
21. 追加したValueの`Remove this value.`ボタンがクリックする
22. 追加したValueが削除されること
23. すべてもどす
24. すべてやり直す

### Selection AttributeのValueのid変更

#### 背景

1.  5.2.0 からEntityパレットでSelection AttributeのValueが編集出来るようになりました。
2.  Selection Attribute定義のvalueのidを変更したときに、annotation上のAttributeのobjの値を更新していなかったため、Attribute定義とannotation上のAttributeの情報が乖離するバグがありました。
3.  6.0.6 で対応しました。

#### -- 手段 --

1.  Editor1を選択
2.  パレットを開く
3.  `denote`タブを選択
4.  `Cell`のEdit Valueボタンをクリック
5.  `id`を変更して`OK`をクリック
6.  エンティティ`E1:a:b`のAttributeの値が変更されること
7.  すべてもどす
8.  すべてやり直す

### Selection AttributeのValueのlabel、color変更

#### 背景

1.  5.2.0 からEntityパレットでSelection AttributeのValueが編集出来るようになりました。

#### -- 手段 --

1.  Editor1を選択
2.  Termモードにする
3.  `Select Label [Q]`ボタンをクリックする
4.  `denote`タブを選択
5.  `Cell`の`Edit this value`ボタンをクリックする
6.  `label`欄を変更する
7.  `color`欄を変更する
8.  `OK`ボタンを押す
9.  パレットのValueの値が更新されるここと
10. エンティティ`E1:a:b`のAttributeのラベルと色が更新されるここと
11. すべてもどす
12. すべてやり直す

## パレットを開きながらモードを変更したときに選択解除

### 背景

1.  Bodyクリック時は選択解除するときにパレットが開いていると選択解除しません。
2.  モード変更時も、パレットが開いていると選択解除していませんでした。
3.  モード変更時は、パレットを閉じるのと、選択解除を両方実行するようにしました。
4.  6.1.61 で対応しました。

### -- 手段 --

1.  Entityを選択する
2.  パレットを開く
3.  モードを変更する
4.  Entityが選択解除されること
5.  パレットが閉じること

## Bodyクリックでパレットが閉じる

### 背景

1.  6.1.30 でBodyクリックでtext-boxクリックイベントを分けたときに、text-boxクリックイベントをわけました。
2.  Bodyクリックイベントは、コントロールバーの右の領域で発火し、その他の行間ではtext-boxクリックイベントが発火します。
3.  text-boxクリックイベントにパレットを閉じる処理を移動しなかったため、パレットが閉じなくなりましt。
4.  6.1.60 でBodyクリックイベントとtext-boxクリックイベントの両方でパレットを閉じるようにしました。

### -- 手段 --

### Termモード

1.  Termモードにする
2.  `Select Label [Q]`ボタンをクリックする
3.  パレットが開くこと
4.  行間をクリックする
5.  パレットが閉じること

### Relationモード

1.  Relationモードにする
2.  `Select Label [Q]`ボタンをクリックする
3.  パレットが開くこと
4.  行間をクリックする
5.  パレットが閉じること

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

## Type定義の編集

### パレットに表示している、インスタンスの情報から取得した型のラベルを変更

#### 背景

1.  パレットにはconfig上にType定義がなくても、インスタンスのTypeを表示します
2.  ユーザーの操作としては、既存のType定義の編集にみえますが、TypeDefinition上は新しいType定義の追加操作です
3.  これを勘違いして常に既存Type定義の編集として実装し、エラーが起きていました
4.  6.1.51で、変更後のIDを変更前のID上書きしないために、IDのマージをなくす修正をしました。
5.  ラベル変更時に、新しく追加する型情報にIDがないと、Mapのkeyがundefinedになりエラーが起きました。
6.  6.2.5で、IDはマージするが上書きしない対応をしました。

#### -- 手段 --

1.  Editor0を選択
2.  Relationモードにする
3.  `Select Label [Q]`ボタンをクリックする
4.  `Edit this type`ボタンをクリックする
5.  `Label`欄を変更する
6.  `OK`ボタンを押す
7.  エラーがおきないこと

### パレットに表示している、インスタンスの情報から取得した型のIDを変更

#### 背景

1.  5.0.0でパレットにインスタンスの情報から取得した型を表示している
2.  この種の型のIDを変更したときに、追加される型のIDが変更前の値であるバグがありました
3.  同時にインスタンスのIDは変更しているため、パレット上には型が増えたように見えていました
4.  6.1.51で対応

#### -- 手段 --

1.  Editor0を選択
2.  Relationモードにする
3.  `Select Label [Q]`ボタンをクリックする
4.  `Edit this type`ボタンをクリックする
5.  `Id`欄を変更する
6.  `OK`ボタンを押す
7.  既存の型定義のidが更新されれるだけで、新しい型定義が増えないこと

## Type定義編集パレットの表示

### パレットの表示項目

#### 背景

1.  5.1.0 からEntityのパレットにAttributeタブを表示します。
2.  5.3.6 からAttributeタブにショートカットキーの番号を表示します。

#### Termモード

1.  Editor1を選択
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
12. Attributeタブが表示されること
13. 1〜9番目までのAttributeタブにショートカットキーが表示されること

#### Relationモード

1.  Editor1を選択
2.  Relationモードにする
3.  パレットを開く
4.  全行にTypeのidが表示されること
5.  idがURLのTypeの右端にアイコンが表示される
6.  Typeの使用数が表示されること
7.  全選択ボタンが表示されること
8.  編集ボタンが表示されること
9.  削除ボタンが表示されること

#### Lock Edit Config

1.  Editor1を選択
2.  Termモードにする
3.  設定ダイアログをひらく`Lock Edit Config`にチェックを入れること
4.  パレットを開く
5.  全選択ボタンが表示されないこと
6.  編集ボタンが表示されないこと
7.  削除ボタンが表示されないこと
8.  Attirbute追加タブが表示されないこと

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

## Configurationの自動更新

### 背景

1.  5.3.0で、ConfigurationにAttribute定義がないときにAttributeをふくむAnnotationファイルを開けるように、AnnotationファイルのAttributeの情報からAttribute定義を生成する機能を、導入しました
2.  5.3.5 から、config中のSelectionAttribute定義のvaluesプロパティにdefault値が無いときに、自動生成するようになりました。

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

## 1つのEntityは同一のPredicateのAttributeをひとつまでしか持てない

### 背景

1.  5.0.0で、エディタ上でのAttributeの追加・編集機能を追加しました。Annotationファイルの読み込み時はチェックしていませんでした。
2.  5.3.2から、Annotationファイルの読み込み時に1つのEntityにPredicateが等しいAttributeが複数ついているかチェックします。
3.  5.3.5から、アラートをpred単位で分けました。
4.  6.1.8から、重複したAttributeを無視し、Validation Dialogに表示します。

### Annotationファイルの読み込み時に1つのEntityにPredicateが等しいAttributeが複数ついているかチェックする

1.  Editor1を選択
2.  アノテーション読み込みダイアログを開く
3.  `invlaid.json`を読み込む
4.  Validation Dialogの`Dupulicated attributes.`に`A2`がされること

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

## Entity編集後も選択状態を保持

1.  Simpleモードにする
2.  Typeを選択する
3.  Typeを編集する
4.  Type編集後もラベルが選択されていること

## エンティティを選択中かつShiftキーを押している間に、Spanをマウスクリックするとエラーが起きないこと

### 背景

1.  エンティティを選択中かつShiftキーを押している間に、Spanをマウスクリックするとエラーが起きます
2.  6.0.0で対応しました。

### -- 手段 --

1.  エンティティを選択する
2.  Shiftキーを押しながら、Spanをマウスクリック
3.  エラーが起きないこと

## typesettings

### 背景

1.  6.0.0でTypesetの表示に対応
2.  6.0.5でアノテーションファイル上のTypesetのプロパティ名を`type stes`から`typesettings`に変更
3.  6.1.0で、アノテーションファイルを読み直したときに、typesettingsの情報をリセットしていないバグに対応
4.  6.1.9で、ObjectSpanと完全一致するStyleSpanが表示されないバグがおきた
5.  6.1.11で対応
6.  6.1.16で、StyleSpanと完全一致するObjectSpanを作れないバグに対応

### -- 手段 --

#### StyleSpanと完全一致するObjectSpanを作成

1.  Editor1を選択
2.  太字で斜体の`CpG`をSpanにできること

#### リセット

1.  Editor1を選択
2.  `1_annotations.json`以外のアノテーションファイルを読み込む
3.  太字、字下げ、字上げが表示されないこと

#### レンダリング

1.  Editor1を選択
2.  1行目の`Down-regulation`が斜体で表示されていること
3.  1行目の`regulatory fact`が太字で表示されていること
4.  2行目の`gene`が字下げして表示されていること
5.  2行目の`euk`が字上げして表示されていること

#### Span作成

1.  Editor1を選択
2.  Style Spanを子とする親Spanが作れること
3.  Style Spanを親とする子Spanが作れること
4.  Style SpanとクロスしたSpanが作れないこと

## Entity選択時のEntityの見た目の変化

1.  Entityを選択する
2.  Entityの真ん中が赤色になること

## 隣の単語と単語の一部がSpanになっているときに残りをSpanにする

### Boundary Detection有効時の動作

1.  Editor1を選択
2.  隣の単語と単語の一部までがSpanになっている単語（例：`oter met`）の、残りの部分を選択する
3.  Spanができないこと
4.  テキストの選択が解除されること

### Boundary Detection無効時の動作

1.  Editor5を選択
2.  隣の単語と単語の一部までがSpanになっている単語（例：`oter met`）の、残りの部分を選択する
3.  Spanができること

## pubannotation認証

### 背景

1.  6.1.14 からPubAnnotationの認証に対応しました。
2.  textaeはPubAnnotationのエディタとして利用可能です。
3.  PubAnnotationでは、ログインしていないユーザからの保存リクエストにはログインを促します。
4.  PubAnnotationでは、ダイジェスト認証とGoogle OAuth2認証を選択可能にするためにログインページを開きます。
5.  PubAnnotationは、401レスポンスに独自のヘッダー（WWW-AuthenticateにServerPageを指定し、Locationヘッダーでログイン画面の場所を指示）を返却します。

### 手段

1.  保存ダイアログを開く
2.  URLに`/dev/server_auth`を入力して、Saveボタンを押す
3.  ポップアップウインドウが開き`This is a dummy atuth page!`と表示されること
4.  ポップアップウインドウをとじる
5.  右上に`could not save`と赤色のトースト表示がされること

## アノテーション保存

### 保存ファイル名は、読み込んだアノテーションのファイル名

#### 背景

1.  アノテーション保存ダイアログの保存ファイルの初期値は、最後に読み込んだアノテーションのファイル名です
2.  6.1.4 で対応しました

#### -- 手段 --

1.  editor0を選択
2.  アノテーション読込ダイアログを開く
3.  ローカルファイルから`1_annotations.json`を読み込む
4.  アノテーション保存ダイアログを開く
5.  Local欄に`1_annotations.json`が表示されていること

### Clipboard

#### 背景

1.  5.3.4で、JSONフォーマットを2回stringfyして壊れていまた
2.  6.1.2で対応

#### -- 手段 --

1.  アノテーション保存ダイアログを開く
2.  `Click to see the json source in a new window`をクリックする
3.  新しいタブが開いてannotation.jsonが表示されること
4.  `{\"target\"`の用にエスケープ用のバックスラッシュが入っていないこと
5.  表示したjsonに変更内容が反映されていること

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

### URLが指定されていなければsaveボタンを押せない

1.  アノテーション保存ダイアログを開く
2.  URL欄を空にする
3.  保存ダイアログ上のSaveボタンが無効になること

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

## ファイル読み込み時の認証情報入力

### 背景

1.  4.1.19からBasic認証付きのanntation.jsonの読み込みに対応しました。

### -- 手段 --

1.  <http://127.0.0.1:8000/dev/private.json> を読み込む
2.  認証ダイアログが開くこと
3.  ユーザーに`Jin-Dong Kim`、パスワードに`passpass`を設定してログインボタンを押す
4.  annotations.jsonを読み込めること
5.  一度認証に成功するとブラウザがユーザーとパスワードを記憶します。もう一度試す場合はブラウザを再起動すること

## 自動保存

### 背景

1.  6.0.0で自動保存機能を追加しました。

### -- 手段 --

#### サーバーからアノテーションファイルを読み込んだとき自動保存機能が有効になること

1.  Editor5を選択
2.  自動保存機能ボタンが無効であること
3.  URLから`1_annotations.json`を読み込む
4.  自動保存機能ボタンが有効になること

#### 自動保存機能を有効にしてアノテーションを編集すると、一定時間後保存されること

1.  Editor1を選択
2.  自動保存機能ボタンを押下する
3.  アノテーションを編集する
4.  5秒後に`annotation saved`とトースト表示されること

#### アノテーションファイルを読み込むと自動保存機能が停止になること

1.  Editor1を選択
2.  自動保存機能ボタンを押下する
3.  アノテーションを読み込む
4.  自動保存機能ボタンの押下が戻っていること

#### 保存に失敗すると自動保存機能が停止になること

1.  Editor0を選択
2.  自動保存機能ボタンを押下する
3.  アノテーションを編集する
4.  5秒後に認証ダイアログが表示されたらキャンセルする
5.  `could not save`とトースト表示されること
6.  自動保存機能ボタンの押下が戻っていること

## SimpleモードでのEntity追加したらメッセージをalertify.jsで表示しない

### 背景

1.  SimpleモードではEntityを追加しても反応がありません
2.  4.1.8で追加時にトースト表示することにしました
3.  6.1.1で一つのdenotationを一つのエンティティに表示することしました。
4.  Entityの追加がみえるようになったのでトーストの表示をやめました。

### -- 手段 --

1.  Simpleモードにする
2.  既存のSpanを選択する
3.  `E`キーを連打する
4.  トーストメッセージが表示されないこと
5.  戻してやり直す
6.  トーストメッセージが表示されないこと

## Spanをのばす/縮めたときにGridのDOM要素が重複しない

### 背景

1.  5.0.0の開発中に、Attributeの描画に対応するために、Spanを伸ばす/縮めるロジックを変えました。
2.  それまで、モデル上でSpan,Entity,Modificationを消して作り直していました。
3.  モデル上のSpanのみを削除して追加しなおし、EntityはSpanへの参照を新しいSpanに変更するロジックに変更しました。
4.  DOM上では、Spanの削除に連動してSpanとGridを削除し、Spanの追加に連動してSpanとGridを追加するロジックに変更しました。
5.  モデル上のSpan追加時に、SpanがEntityを持っていて、EntityのDOMがレンダリングされていない場合に、EntityのDOMをレンダリングします。
6.  Spanのレンダリングの前に、モデル上のEntityのSpan ID更新を行うと、DOM上のGridは古いSpan IDを持つため、GridのDOMが既にあるかの判定に失敗し、Spanに対するGridのDOM要素を追加して作成していました。
7.  `span.move`イベントのタイミングで、GridとEntityのDOMのidを旧Span IDから、新Span IDに書き換えて、Gridの幅をSpan
    に合わせて調整する処理をしていたため、重複した両方のGridが更新されて、正しく動いているように見えていました。
8.  Spanの削除に連動したGridを削除処理を追加して、旧GridのDOMを削除、GridのDOMが重複しないようにしました。
9.  6.1.1で一つのdenotationを一つのエンティティに表示することしました。

### -- 手段 --

1.  Spanを作る
2.  のばす
3.  戻す
4.  戻す
5.  Redo
6.  Redo
7.  戻す
8.  Gridが2つ表示されないこと

## コピー&ペースト

### 背景

1.  6.0.0でModificationを廃止しました。
2.  6.1.1で一つのdenotationを一つのエンティティに表示することしました。

### span

1.  Spanを選択してコピーする
2.  他のSpanを選択して貼り付ける
3.  選択したSpanの全てのEntityとAttributeが、対象Spanに張り付く
4.  Relationはコピーされない

### Entity

1.  Entityを選択してコピーする
2.  他のSpanを選択して貼り付ける
3.  選択した全てのEntityとそのAttribute、対象Spanに張り付く
4.  Relationはコピーされない

## 上下キーでSpanとEntityの選択を切り替える

### 背景

1.  6.1.1で一つのdenotationを一つのエンティティに表示することしました。
2.  TypeとEntityの選択状態が区別されなくなりました。

### 上キーでSpanとEntityの選択を切り替える

1.  Termモードにする
2.  Spanを選択する
3.  `上キー`を押す
4.  Spanの一番先頭のEntityが選択されること

### 下キーでSpanとEntityの選択を切り替える

1.  Termモードにする
2.  Entityを選択する
3.  `下キー`を押す
4.  EntityのSpanが選択されること

## カット&ペースト

### 背景

1.  6.0.0でカット&ペースト機能を導入しました。
2.  6.0.3でカットをキャンセルできるようにしました。
3.  6.0.0から複数のSpanを選択してペーストするとエラーが起きていました。
4.  6.1.12で、対応しました。

### 複数Spanを選択してペースト

1.  Spanを選択して`x`キーを押す
2.  Entityとラベルが半透明になること
3.  複数のSpanを選択して貼り付ける
4.  何も起きないこと

### カット状態のキャンセル

1.  Spanを選択して`x`キーを押す
2.  Entityとラベルが半透明になること
3.  同じSpanを選択したまま`x`キーを押す
4.  Entityとラベルが半透明でなくなること

### カット&ペースト

1.  Spanを選択して`x`キーを押す
2.  Entityとラベルが半透明になること
3.  他のSpanを選択して貼り付ける
4.  選択したSpanの全てのEntityとAttributeが、対象Spanに張り付く
5.  Relationも張り付く
6.  元々あったEntityとラベルはなくなる

## 外部JavaScriptでEditorを初期フォーカスできること

1.  <http://localhost:8000/dist/editor.html> を開く
2.  Editor1が選択されていること（背景色がベージュ）

## リサイズするとGridを移動する

### 背景

1.  4.1.10の修正中に、リサイズしても、二段目より上のTypeが横に移動するだけで縦に移動しなくなりました。
2.  4.4.3の修正中に、Gridだけ移動して、Relationが移動しなくなりました

### -- 手段 --

1.  ウインドウをリサイズする
2.  GridがSpanに追従して移動すること
3.  RelationがGridに追従して移動すること

### Relationを選択してリサイズする

1.  Relationモードにする
2.  Relationを選択
3.  リサイズして選択したRelationを移動する
4.  矢印が小さくならないこと
5.  ホバーしても、線が細くならないこと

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

1.  Editor7が選択されていないこと（背景色が白い）
2.  Editor7をクリック
3.  Editor7が選択されること（背景色がベージュ）

## コピーしたEntityを削除してから貼付ける

1.  Entityを選択する
2.  コピーする
3.  削除する
4.  別のSpanを選択する
5.  貼付ける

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

## 特殊なType文字列

### ドメインな文字列

#### 背景

1.  TypeのValueにurlを指定した場合は短縮してラベルに表示します
2.  Typeが`http://pubmed.org/`のときにディレクトリ名を取得しようとして空文字を取得していた
3.  ラベルが空だと正しくレンダリングできません
4.  4.1.8で対応しました

#### -- 手段 --

1.  Editor1を選択
2.  Type `http://pubmed.org/`の表示が`pubmed.org`になること

### ドメインがlocalhost

1.  既存のEntityを選択する
2.  TypeのValueを`http://localhost:8000/abc`に変更する
3.  Typeの表示がabcになること

### httpで始まるURLではない文字列

1.  既存のEntityを選択する
2.  TypeのValueを`http://hoge`に変更する
3.  Typeの表示が`http://hoge`になること

## DOMのidから`:`または`.`を削除

### 背景

1.  annotation.jsonのidからEntityのDOMのidを生成している
2.  idに`:`または`.`が含まれていると、擬似クラス、クラスセレクタと見なされidとして指定できなくなる
3.  4.1.14で対応しました。
4.  DOMのidからidの`:`または`.`を削除します。

### -- 手段 --

1.  Editor1を開く
2.  `null`のEntityをクリックできること
3.  `null`のEntityのDOM要素の`id`属性が`editor0__EE1ab`であること
4.  `null`のEntityのDOM要素の`title`属性が`E1:a:b`であること
5.  `parent`のEntityをクリックできること
6.  `parent`のEntityのDOM要素の`id`属性が`editor0__ET1ab`であること
7.  `parent`のEntityのDOM要素の`title`属性が`T1.a.b`であること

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

## コンフィグレーション保存

### 背景

1.  5.0.0 でコンフィグレーションの保存機能を追加しました

### 保存ファイル名は、読み込んだコンフィグレーションのファイル名

#### 背景

1.  コンフィグレーション保存ダイアログの保存ファイルの初期値は、最後に読み込んだコンフィグレーションのファイル名です
2.  6.1.4 で対応しました

#### -- 手段 --

1.  editor0を選択
2.  `Select Label [Q]`ボタンをクリックする
3.  コンフィグレーション読込ダイアログを開く
4.  ローカルファイルから`1_config.json`を読み込む
5.  `Select Label [Q]`ボタンをクリックする
6.  コンフィグレーション保存ダイアログを開く
7.  Local欄に`1_config.json`が表示されていること

### 保存先URLは、読み込んだコンフィグレーションのURL

#### 背景

1.  コンフィグレーション保存ダイアログの保存先URLの初期値は、最後に読み込んだコンフィグレーションのURLです
2.  読み込んだアノテーションファイルにコンフィグレーションが含まれず、textaeのHTML属性でコンフィグレーションのURLが指定されているときは、指定URLからコンフィグレーションを読み込みます。このときは読み込んだURLを保存していませんでした。
3.  コンフィグレーション読込ダイアログから、不正なコンフィグレーションを読み込んだときに、コンフィグレーションを適用しません。そのURLを保存していました。
4.  6.1.3 で対応しました

#### -- 手段 --

1.  editor1を選択
2.  アノテーション読込ダイアログを開く
3.  `/dev/2_annotations.json`を読み込む
4.  `Select Label [Q]`ボタンをクリックする
5.  コンフィグレーション保存ダイアログを開く
6.  URL欄に`../../dev/1_config.json?aaa`が表示されていること
7.  コンフィグレーション読込ダイアログを開く
8.  URL欄に`/dev/invalid_attributes_config.json`を入力して`open`ボタンをクリック
9.  コンフィグレーション保存ダイアログを開く
10. URL欄に`../../dev/1_config.json?aaa`が表示されていること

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

## コンフィグレーション保存のDiff

### 背景

1.  5.0.0 でコンフィグレーションの保存機能を追加しました
2.  6.1.6 でコンフィグレーション保存ダイアログの高さ制限をなくして、Diffの表示領域の縦スクロールバーの表示をやめました
3.  6.1.6 でDiffから変更のない項目を非表示にしました
4.  6.1.6 でリストの順序を変更したときに、移動を検知してDiffの量を小さくしました。

### -- 手段 --

1.  editor1を選択
2.  `Select Label [Q]`ボタンをクリックする
3.  Type定義を編集する
4.  コンフィグレーション保存ダイアログを開く
5.  `Configuration differences`にdiffが表示されること
6.  diff表示領域に縦スクロールバーが表示されないこと
7.  変更のないEntityの定義がDiffに表示されていないこと
8.  Downloadボタンを押して保存する
9.  Entity Proteinのidを変更する
10. コンフィグレーション保存ダイアログを開く
11. diffにEntity Proteinの変更のみ表示されていること

## パスに日本語を含むURLからannotationsファイルを読み込んだときにステータスバーにデコードしたURLを表示する

### 背景

1.  5.0.0の開発中にステータスバーにパスが表示されないURLを発見しました。
2.  パスに日本語を含むURLをURLエンコードしたままステータスバーに表示すると、URLが長くなりすぎます
3.  Firefoxでは一定長で切られ、ChromeとSafariでは改行されて、見えなくなります
4.  長過ぎるURLを省略して表示するで統一してもいいのですが、人間が見たいのはデコードしたURLなので、ステータスバーに表示する
    URLをデコードします

### -- 手段 --

1.  <http://pubannotation.org/projects/%E6%96%B0%E7%9D%80%E8%AB%96%E6%96%87%E3%83%AC%E3%83%93%E3%83%A5%E3%83%BC/docs/sourcedb/FirstAuthor/sourceid/10005/divs/0/annotations.json> を読み込む（現在このファイルはありません。）
2.  ステータスバーに表示されるURLがデコードされていて、日本語になっていること

## Simpleモード

### 動作確認

1.  Simpleモードにする
2.  SettingダイアログのTypeGapの背景色がグレーになり変更できないこと
3.  Editor上にEndPointが表示されないこと
4.  Editor上にAttributeが表示されること
5.  Editor上にRelationが表示されないこと

## Firefox用

### Spanを縮めて消したときに右のSpanを選択

#### 背景

1.  spanのmouseupイベントで、Spanを縮める、Spanを消した際は右のSpanを選択しています。
2.  Firefoxでは、spanのmouseupイベントの後で、text-boxのclickイベントを発火します。
3.  パラグラフでspanのmouseupイベントに起因する、clickイベントを止めて、パラグラフマージンで、行間へのクリックを別々に拾っていまいさt。
4.  6.0.0でパラグラフのレンダリングを消した際に、clickイベントをtext-boxだけで拾うことにしました。
5.  これによって、テキスト上をクリックした際に、選択を解除できるようになりました。
6.  一方でFilefoxでは、Spanを縮めて消したときに、選択した右のSpanを、選択解除するようになっていました。
7.  6.1.30で、spanのmouseupイベント発生時に一瞬だけフラグを立てて、text-boxのclickイベントをフィルターして、対応しました。

#### -- 手段 --

1.  Editor0を選択
2.  最初のSpanを縮めて消す
3.  右のSpanが選択されること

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
