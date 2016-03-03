# 受け入れテスト

共通確認項目
- ブラウザの開発ツールを起動して実行して、エラーが出ないこと

## annotationなし
### 背景
1. 開発中はannotationなしで開きません。エラーの見落としが多いです。
1. `4.3.3`から、annotationがない時はデフォルト文字列を表示します。

### -- 手段 --
#### Viewモード
1. `http://localhost:8000/dev/development.html?config=1_config.json&mode=view` を開く
1. editor中に`Currently, the document is empty. Use the "import" button or press the key "i" to open a document with annotation.`が表示されること
1. controlバーのアイコンが有効になる
    1. Import
    1. Help
1. editorをクリックする
1. controlバーのアイコンが有効になる
    1. View Mode
    1. Term Edit Mode
    1. Relation Edit Mode
    1. Simple View
    1. Setting

#### Editモード

1. `http://localhost:8000/dev/development.html?config=1_config.json` を開く
1. editor中に`Currently, the document is empty. Use the "import" button or press the key "i" to open a document with annotation.`が表示されること
1. controlバーのアイコンが有効になる
    1. Import
    1. Help
1. editorをクリックする
1. controlバーのアイコンが有効になる
    1. View Mode
    1. Term Edit Mode
    1. Relation Edit Mode
    1. Simple View
    1. Adjust LineHeight
    1. Auto replicate
    1. Boundary Detection
    1. Setting

#### distribution版
1. `open "http://localhost:8000/dist/demo/bionlp-st-ge/demo-empty.html"`
1. editor中に`Currently, the document is empty. Use the "import" button or press the key "i" to open a document with annotation.`が表示されること
1. controlバーのアイコンが有効になる
    1. Import
    1. Help
1. editorをクリックする
1. controlバーのアイコンが有効になる
    1. View Mode
    1. Term Edit Mode
    1. Relation Edit Mode
    1. Simple View
    1. Setting
1. editモードの場合は次のアイコンも有効になる
    1. Auto replicate
    1. Boundary Detection
    1. Adjust LineHeight

## モード切り替えボタン
### 背景
1. モード切り替えが分かりずらい
1. 4.1.16でモード切り替え用のボタンを追加しました

### Viewボタン
1. Viewモードで開く
1. Viewボタンをが押下状態であること

### モード切り替えシナリオ
1. Termモードになるannotationを編集モードで開く（devではeditor1）
1. Termボタンを押す
1. Termモードに既になっていて、変わらないこと
1. Viewボタンを押す
1. Readonly-Termモードになること
1. Termボタンを押す
1. Termモードになること
1. Relationボタンを押す
1. Relationモードになること
1. Simpleボタンが無効になること
1. Viewボタンを押す
1. Readonly-Termモードになること
1. Relationボタンを押す
1. Relationモードになること
1. Termボタンを押す
1. Termモードになること
1. Simpleボタンを押す
1. Simpleモードになること
1. Viewボタンを押す
1. Readonly-Simpleモードになること
1. Termボタンを押す
1. Simpleモードになること
1. Relationボタンを押す
1. Relationモードになること
1. Viewボタンを押す
1. Readonly-Termモードになること
1. Simpleボタンを押す
1. View-Simpleモードになること

### Viewモードにすると`Upload`ボタンが無効になる
1. 編集モードで開く
1. `invalid.json`を開く
1. 不正なデータを検出してダイアログを表示すること
1. `Upload`ボタンが有効になること
1. `View Mode`ボタンを押す
1. `Upload`ボタンが無効になること

## Simpleモード
### 動作確認
1. 編集モードで開く
1. Simpleボタンをおして、Simpleモードに切り替える
1. SettingダイアログのtypeGapの背景色がグレーになり変更できないこと
1. editor上にintstanceが表示されないこと
1. editor上にrelationが表示されないこと

## Termモード
### 背景
1. 4.1.18でtextをrelationより前に表示するようにしました。

### -- 手段 --
1. 編集モードで開く
1. Termボタンをおして(Simpleボタンは押し下げない)、Termモードに切り替える
1. textがrelationとrelationのラベルの手前に表示されること

## Viewモード
### 背景
1. 4.1.6開発中にurlにmodeパラメーターをつけるとViewモードにならなくなりました。

### 設定方法
1. htmlでもurlでも`mode="edit"`が指定されてない（editor4）
1. htmlで`mode="edit"`が指定されているが、urlで`mode="view"`が指定されている

### 振る舞い
1. Viewモードで開く
1. Viewボタンが押下状態であること
1. 要素を選択できない
    1. span
    1. type
    1. entity
    1. relation
1. Typeラベルがリンクになる
1. saveできる（`u`キーを押したときのみ）
1. loadできる
1. モードを変更できる
1. TypeGapを変更できる
1. LineHeightを変更できる
1. entityをホバーするとrelationも強調される

### annotationファイルの自動修正時に`Upload`ボタンが有効にならない
1. Viewモードで開く
1. invalid.jsonを読み込む
1. `Upload`ボタンが有効にならないこと
1. Termモードに変更する
1. `Upload`ボタンが有効になること

## spanは必ずentityを持つ
### entityを自動作成
#### 背景
1. 4.1.8でEntityにつけるidのprefixを`E`から`T`に変えました。

#### -- 手段 --
1. Relationモードにする
1. spanを作成する
1. defaultのtypeのentityができること
1. entityのidが`T`で始まること

## 選択中に削除すると右の要素を選択する
### span
1. spanを選択する
1. spanを削除する
1. 右のspanが選択されること

### entity label
1. entity labelを選択する
1. entity labelを削除する
1. 右のentity labelが選択されること

### entity
1. entityを選択する
1. entityを削除する
1. 右のentityが選択されること

### relationは選択解除
1. relationを選択する
1. relationを削除する
1. 選択解除されること

## spanを選んで上キーを押すと表示順で一番上のtypeを選択
1. spanを作る
1. spanに`Protein`を追加する
1. spanに`Gene_expression`を追加する
1. `Protein`を`Regulation`に変更する
1. labelが`Gene_expression`, `Regulation`の順に並ぶこと
1. spanを選択する
1. `上キー`を押す
1. `Gene_expression`が選択されること

## 上キーでspanとentityの選択を切り替える
1. spanを選択する
1. `上キー`を押す
1. spanの一番先頭のtypeのlabelが選択されること
1. 複数entityがあるtypeのlabelを選択する
1. `上キー`を押す
1. typeの一番先頭のentityが選択されること

## shiftを押してspanを選択
### 背景
1. spanのidを文字列順ソートして、正しい並び順を取得できなかったことがあります

### -- 手段 --
1. idが100を跨いぐspanを含む範囲を、後ろから選択する
1. 範囲内のspanを全て選択できること

## shiftでspanを選んで編集
### コピー
1. shiftで複数のspanをえらぶ
1. コピーする
1. 貼り付けする
1. 選択してるspanの全てのentityがコピーされること

### 削除
1. shiftで複数のspanをえらぶ
1. 削除する
1. 貼り付けする
1. 選択してるspanが全て削除されること

## 下キーでspanとentityの選択を切り替える
1. 複数entityがあるtypeの一つのentityを選択する
1. `下キー`を押す
1. typeのlabelが選択されること
1. 複数entityがあるtypeのlabelを選択する
1. `下キー`を押す
1. typeのspanが選択されること

## パレット
### パレットを開く
1. Termモードにする
1. entityを選択する
1. `Select Label [Q]`ボタンをクリックする
1. パレットがボタンの近くに開くこと
1. `Q`キーを押す
1. パレットがマウスカーソルの近くに開くこと

### パレットは画面サイズに合わせて縮小する
1. ブラウザのウインドウサイズをパレットより小さくする
1. Termモードにする
1. entityを選択する
1. `Q`キーを押す
1. パレットが画面からはみ出ないこと
1. パレットの上下に1pxずつ隙間ができること

### パレットは画面の下からはみ出ない
1. Termモードにする
1. 一番下の行のentityを選択する
1. `Q`キーを押す
1. パレットが画面からはみ出ないこと

### モードに応じて表示するtypeを変更
#### Termモード
1. Termモードにする
1. パレットを開く
1. entityのtypeが表示されること

#### Simpleモード
1. Simpleモードにする
1. パレットを開く
1. entityのtypeが表示されること

#### Relationモード
1. Relationモードにする
1. パレットを開く
1. relationのtypeが表示されること

#### Readonly-Termモード
1. Readonly-Termモードにする
1. パレットが開けないこと

### パレットの表示項目
1. config入りannotationを指定してEditorをひらく(1_annotation.json)
1. Termモードにする
1. パレットを開く
1. 全行にtypeのidが表示されること
1. idが`http://wwww.yahoo.co.jp`のtypeのlabelに`Regulation`が表示されること
1. idがURLのtypeの右端にアイコンが表示される
1. Relationモードにする
1. パレットを開く
1. 全行にtypeのidが表示されること

### typeの変更
1. config入りannotationを指定してEditorをひらく(1_annotation.json)
1. Termモードにする
1. entityを選択する
1. パレットを開く
1. idが`http://wwww.yahoo.co.jp`のtypeを選択する
1. entityのラベルが`Regulation`になること
1. Vアイコンを押してReadonly-Termモードに切り替える
1. typeのラベルがリンクになること
1. リンクをクリックすると`http://www.yahoo.co.jp`が開くこと

### default typeの変更
1. config入りannotationを指定してEditorをひらく(1_annotation.json)
1. Termモードにする
1. entityを選択する
1. パレットを開く
1. idが`Gene_expression`のtypeのラジオボタンを選択する
1. 新しくspanを作る
1. spanのentityのtypeが`Gene_expression`であること
1. パレットを開く
1. idが`Gene_expression`のtypeのラジオボタンが選択されていること

## typeの編集
### 編集ダイアログ
#### Change Label[W]ボタン
1. Termモードにする
1. entityを選択する
1. `Change Label[W]`ボタンを押す
1. 編集ダイアログが開くこと
1. ダイアログのタイトルが`Please enter new id`であること
1. 選択したentityのtypeのidが表示されること

#### Wキー
1. Termモードにする
1. entityを選択する
1. `W`キーを押す
1. 編集ダイアログが開くこと

### Relationモード
1. Relationモードにする
1. relationを選択する
1. `W`キーを押す
1. 編集ダイアログが開くこと
1. 選択したrelationのtypeのidが表示されること

### 編集確定
#### OKボタン
1. Termモードにする
1. entityを選択する
1. `W`キーを押す
1. 編集ダイアログが開くこと
1. 文字を変更する
1. `OK`ボタンを押す
1. entityのidが変わること

#### Enterキー
1. Termモードにする
1. entityを選択する
1. `W`キーを押す
1. 編集ダイアログが開くこと
1. 文字を変更する
1. `Enter`キーを押す
1. entityのidが変わること

### 編集キャンセル
#### 閉じるボタン
1. Termモードにする
1. entityを選択する
1. `W`キーを押す
1. 編集ダイアログが開くこと
1. 文字を変更する
1. `X`ボタンを押す
1. entityのidが変わらないこと

#### Escキー
1. Termモードにする
1. entityを選択する
1. `W`キーを押す
1. 編集ダイアログが開くこと
1. 文字を変更する
1. `Esc`キーを押す
1. entityのidが変わらないこと

### 複数entity選択時は元の文字列は表示されない
#### 背景
1. どの要素のtypeを表示すればいいのかわからないので

#### -- 手段 --
1. Termモードにする
1. 複数entityを選択する
1. typeを編集する
1. 空文字が表示されること
1. Relationモードにする
1. 複数relationを選択する
1. typeを編集する
1. 空文字が表示されること

### 編集後も選択状態を保持
1. Simpleモードにする
1. typeを選択する
1. typeを編集する
1. type編集後もラベルが選択されていること

## Relationの編集
### ctrl
1. ctrlを押しながらrelationを作る
1. 選んでいたentityと作ったrelationが選択される

### shift
1. shiftを押しながらrelationを作る
1. あとに選んだentityと作ったrelationが選択される

### relation付きのspanを移動
1. relation付きのspanを移動
1. relationが選択されないこと
