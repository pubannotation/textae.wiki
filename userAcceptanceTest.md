# 受け入れテスト

共通確認項目

1.  `npm run dist`を実行します
2.  `npm run watch`を実行します
3.  <http://localhost:8000/dist/demo/development.html> を開きます
4.  ブラウザの開発ツールを起動します。
5.  以下のテストを実行して、エラーが出ないこと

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

1.  空のEditorを開く(<http://localhost:8000/dist/demo/bionlp-st-ge/demo-empty.html>)
2.  configありのannotationを開く(1_annotation.json)
3.  configなしのannotationを開く(2_annotation.json)
4.  Termモードにする
5.  Spanを作る
6.  Typeが`something`であること
7.  パレットを開く
8.  Typeが`something`だけであること

### configなし

1.  空のEditorを開く(<http://localhost:8000/dist/demo/bionlp-st-ge/demo-empty.html>)
2.  configなしのannotationを開く(2_annotation.json)
3.  Termモードにする
4.  Spanを作る
5.  Typeが`something`であること
6.  パレットを開く
7.  Typeが`something`だけであること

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

## ダイアログの二重表示禁止

### 背景

1.  ショートカットキーでダイアログが開けます
2.  ダイアログ表示中にショートカットキーの動作を止めないとダイアログが多重に開きます
3.  ダイアログ開いた時に、ダイアログ中の要素にフォーカスを移すことで、エディタへのキー入力を無効化します
4.  5.0.0でラベル編集、Attribute編集、Type編集のダイアログの対応を追加しました

### -- 手段 --

#### Entity Type and Attribute編集ダイアログ

1.  Termモードにする
2.  Entityを選択する
3.  `Change Label[W]`ボタンを押す
4.  Type and Attribute編集ダイアログを開く
5.  `i`,`u`,`h`を入力する
6.  `×`ボタンを一回だけ押してダイアログが閉じれること

#### Relationラベル編集ダイアログ

1.  Relationモードにする
2.  Relationを選択する
3.  `Change Label[W]`ボタンを押す
4.  ラベル編集ダイアログを開く
5.  `i`,`u`,`h`を入力する
6.  `×`ボタンを一回だけ押してダイアログが閉じれること

#### アノテーション読込みダイアログ

1.  アノテーション読込みダイアログを開く
2.  `i`,`u`,`h`を入力する
3.  `×`ボタンを一回だけ押してダイアログが閉じれること

#### アノテーション保存ダイアログ

1.  アノテーション保存ダイアログを開く
2.  `i`,`u`,`h`を入力する
3.  `×`ボタンを一回だけ押してダイアログが閉じれること

#### 設定ダイアログ

1.  設定ダイアログを開く
2.  `i`,`u`,`h`を入力する
3.  `×`ボタンを一回だけ押してダイアログが閉じれること

#### ヘルプダイアログ

1.  ヘルプダイアログを開く
2.  `i`,`u`,`h`を入力する
3.  `×`ボタンを一回だけ押してダイアログが閉じれること

#### Type定義編集ダイアログ

1.  `Select Label [Q]`ボタンをクリックする
2.  Type定義編集ダイアログを開く
3.  `i`,`u`,`h`を入力する
4.  `×`ボタンを一回だけ押してダイアログが閉じれること

#### コンフィグレーション読込みダイアログ

1.  `Select Label [Q]`ボタンをクリックする
2.  コンフィグレーション読込みダイアログを開く
3.  `i`,`u`,`h`を入力する
4.  `×`ボタンを一回だけ押してダイアログが閉じれること

#### コンフィグレーション保存ダイアログ

1.  `Select Label [Q]`ボタンをクリックする
2.  コンフィグレーション保存ダイアログを開く
3.  `i`,`u`,`h`を入力する
4.  `×`ボタンを一回だけ押してダイアログが閉じれること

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

## WindowsのChromeまたはEdgeで最大化ボタンを押した時にGridの位置がズレる

### 背景

1.  4.4.3で発見
2.  リサイズに合わせてGridが移動したあとにSpanが移動しているようにみえる
3.  リサイズ時のGridの移動を二回行うことで解消
4.  本当はキューとかで管理して、最後のGrid移動の後に一回だけ追加したい
5.  5.0.0の開発中に不要な処理であることを確認して削除した

### -- 手段 --

1.  development.htmlを編集してeditorを一つにする
2.  <http://pubannotation.org/projects/ICD10/docs/sourcedb/PubMed/sourceid/10024669/annotations.json> を開く
3.  最大化ボタンを何度か押す
4.  GridとSpanの位置がずれないこと
