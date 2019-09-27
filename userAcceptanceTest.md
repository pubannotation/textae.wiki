# 受け入れテスト

共通確認項目

1.  `npm run dist`を実行します
2.  `npm run watch`を実行します
3.  <http://localhost:8000/dist/demo/development.html> を開きます
4.  ブラウザの開発ツールを起動します。
5.  以下のテストを実行して、エラーが出ないこと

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

## config指定

### 属性よりannotationファイル内をを優先

#### 背景

1.  config属性が指定されている場合、初期化時にconfigを読み込みます
2.  config読み込みの完了がアノテーションよりあとになることがあるため、初期表示ではconfigが優先されることがあります
3.  手動でアノテーションを読み込んだ際は、属性よりannotationファイル内をを優先します

#### -- 手段 --

1.  configありのEditorを開く(<http://localhost:8000/dist/demo/bionlp-st-ge/demo-cdn.html>)
2.  Termモードにする
3.  Spanを作る
4.  config属性のconfigが使用され、Proteinが青であること
5.  config入りannotationを指定してEditorをひらく(1_annotations.json)
6.  Termモードにする
7.  Spanを作る
8.  annotation内のconfigが使用され、Proteinがピンクであること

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

1.  Editor4で`i`キーを押して、`multi_tracks.json`を開く（View-SimpleモードでないとTermモードに自動遷移します）
2.  読み込んだ時にトーストが表示されること
3.  文面は`track annotations have been merged to root annotations.`
4.  `Upload`ボタンに星マークがつくこと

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

* * *

## 重たい操作にカーソルがぐるぐるになる

1.  次のときリレーションの配置完了までカーソルがぐるぐるになり要素がクリック不能になること
2.  初回読み込み
3.  annotationデータ<http://pubannotation.org/docs/sourcedb/PMC/sourceid/1315279/divs/10/annotations.json>読込み時
4.  リサイズ時
5.  Simpleモードとその他のモード切り替え時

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

## WindowsのChromeまたはEdgeで最大化ボタンを押した時にGridの位置がズレる

### 背景

1.  4.4.3で発見
2.  リサイズに合わせてGridが移動したあとにSpanが移動しているようにみえる
3.  リサイズ時のGridの移動を二回行うことで解消
4.  本当はキューとかで管理して、最後のGrid移動の後に一回だけ追加したい
5.  5.0.0の開発中に不要な処理であることを確認した

### -- 手段 --

1.  development.htmlを編集してeditorを一つにする
2.  <http://pubannotation.org/projects/ICD10/docs/sourcedb/PubMed/sourceid/10024669/annotations.json> を開く
3.  最大化ボタンを何度か押す
4.  GridとSpanの位置がずれないこと
