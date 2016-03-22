# たまにやるテスト

## typeの編集
### 編集ダイアログ
#### Change Label[W]ボタン
1. Termモードにする
1. Entityを選択する
1. `Change Label[W]`ボタンを押す
1. 編集ダイアログが開くこと
1. ダイアログのタイトルが`Please enter new id`であること
1. 選択したEntityのtypeのidが表示されること

#### Wキー
1. Termモードにする
1. Entityを選択する
1. `W`キーを押す
1. 編集ダイアログが開くこと

### Relationモード
1. Relationモードにする
1. Relationを選択する
1. `W`キーを押す
1. 編集ダイアログが開くこと
1. 選択したRelationのtypeのidが表示されること

### 編集確定
#### OKボタン
1. Termモードにする
1. Entityを選択する
1. `W`キーを押す
1. 編集ダイアログが開くこと
1. 文字を変更する
1. `OK`ボタンを押す
1. Entityのidが変わること

#### Enterキー
1. Termモードにする
1. Entityを選択する
1. `W`キーを押す
1. 編集ダイアログが開くこと
1. 文字を変更する
1. `Enter`キーを押す
1. Entityのidが変わること

### 編集キャンセル
#### 閉じるボタン
1. Termモードにする
1. Entityを選択する
1. `W`キーを押す
1. 編集ダイアログが開くこと
1. 文字を変更する
1. `X`ボタンを押す
1. Entityのidが変わらないこと

#### Escキー
1. Termモードにする
1. Entityを選択する
1. `W`キーを押す
1. 編集ダイアログが開くこと
1. 文字を変更する
1. `Esc`キーを押す
1. Entityのidが変わらないこと

### 複数Entity選択時は元の文字列は表示されない
#### 背景
1. どの要素のtypeを表示すればいいのかわからないので

#### -- 手段 --
1. Termモードにする
1. 複数Entityを選択する
1. typeを編集する
1. 空文字が表示されること
1. Relationモードにする
1. 複数Relationを選択する
1. typeを編集する
1. 空文字が表示されること

### 編集後も選択状態を保持
1. Simpleモードにする
1. typeを選択する
1. typeを編集する
1. type編集後もラベルが選択されていること

## editorを選択して、editor外inputをクリックすると、editorが選択解除される
1. 4.3.3からエディタのfocus out時に、エディタを選択解除します

### -- 手段 --
1. エディタをクリックする
1. エディタが選択されていること（背景色がベージュ）
1. 一番上のinputをクリックする
1. エディタが選択されること（背景色が白）

### パレットを開いて、エディタを選択解除するとパレットが閉じる
1. エディタをクリックする
1. エディタが選択されていること（背景色がベージュ）
1. Termモードにする
1. Entityを選択する
1. `Select Label [Q]`ボタンをクリックする
1. パレットがボタンの近くに開くこと
1. 一番上のinputをクリックする
1. エディタが選択されること（背景色が白）
1. パレットが閉じること

## パレット
### パレットを開く
1. Termモードにする
1. Entityを選択する
1. `Select Label [Q]`ボタンをクリックする
1. パレットがボタンの近くに開くこと
1. `Q`キーを押す
1. パレットがマウスカーソルの近くに開くこと

### パレットは画面サイズに合わせて縮小する
1. ブラウザのウインドウサイズをパレットより小さくする
1. Termモードにする
1. Entityを選択する
1. `Q`キーを押す
1. パレットが画面からはみ出ないこと
1. パレットの上下に1pxずつ隙間ができること

### パレットは画面の下からはみ出ない
1. Termモードにする
1. 一番下の行のEntityを選択する
1. `Q`キーを押す
1. パレットが画面からはみ出ないこと

### モードに応じて表示するtypeを変更
#### Termモード
1. Termモードにする
1. パレットを開く
1. Entityのtypeが表示されること

#### Simpleモード
1. Simpleモードにする
1. パレットを開く
1. Entityのtypeが表示されること

#### Relationモード
1. Relationモードにする
1. パレットを開く
1. Relationのtypeが表示されること

#### Readonly-Termモード
1. Readonly-Termモードにする
1. パレットが開けないこと

### パレットの表示項目
1. config入りannotationを指定してエディタをひらく(1_annotation.json)
1. Termモードにする
1. パレットを開く
1. 全行にtypeのidが表示されること
1. idが`http://wwww.yahoo.co.jp`のtypeのlabelに`Regulation`が表示されること
1. idがURLのtypeの右端にアイコンが表示される
1. Relationモードにする
1. パレットを開く
1. 全行にtypeのidが表示されること

### typeの変更
1. config入りannotationを指定してエディタをひらく(1_annotation.json)
1. Termモードにする
1. Entityを選択する
1. パレットを開く
1. idが`http://wwww.yahoo.co.jp`のtypeを選択する
1. Entityのラベルが`Regulation`になること
1. Vアイコンを押してReadonly-Termモードに切り替える
1. typeのラベルがリンクになること
1. リンクをクリックすると`http://www.yahoo.co.jp`が開くこと

### default typeの変更
1. config入りannotationを指定してエディタをひらく(1_annotation.json)
1. Termモードにする
1. Entityを選択する
1. パレットを開く
1. idが`Gene_expression`のtypeのラジオボタンを選択する
1. 新しくSpanを作る
1. SpanのEntityのtypeが`Gene_expression`であること
1. パレットを開く
1. idが`Gene_expression`のtypeのラジオボタンが選択されていること

## Spanを選んで上キーを押すと表示順で一番上のtypeを選択
1. Spanを作る
1. Spanに`Protein`を追加する
1. Spanに`Gene_expression`を追加する
1. `Protein`を`Regulation`に変更する
1. labelが`Gene_expression`, `Regulation`の順に並ぶこと
1. Spanを選択する
1. `上キー`を押す
1. `Gene_expression`が選択されること

## Relationの編集
### 作る、変える、消す
1. Spanを２つ作る
1. Relationモードにする
1. Relationを作る
1. 作ったRelationが選択される
1. Relationのpredicateを変更する
1. Relationの線が細くならないこと
1. modificationを追加する
1. 作ったRelationを消す
1. Entityを片方消す
1. Spanが残っていたらSpanを消す（SpanのEntityがゼロ個になると、Spanは自動的に削除されます）
1. 全て戻す

## 選択時の見た目の変化
1. Entityを選択すると
  1. modificationが太字になる
  1. Entity自信は真ん中が黄色になる
1. TermモードでEntityを選択するとcontrolバーのアイコンが有効になる
  1. label変更
  1. label入力
  1. negation
  1. speculation
  1. delete
  1. copy
1. RelationモードでRelationを選択すると
  1. modificationが太字になる
  1. Relationは線が太くなる、矢印が大きくなる、ラベルが太字になる
  1. Relationを選択したときに、speculationが隠れないこと
  1. controlバーのアイコンが有効になる
    1. label変更
    1. label入力
    1. negation
    1. speculation
    1. delete

## Spanは必ずEntityを持つ
### Entityを自動作成
#### 背景
1. 4.1.8でEntityにつけるidのprefixを`E`から`T`に変えました。

#### -- 手段 --
1. Termモードにする
1. Spanを作成する
1. defaultのtypeのEntityができること
1. Entityのidが`T`で始まること

## 選択中に削除すると右の要素を選択する
### Span
1. Spanを選択する
1. Spanを削除する
1. 右のSpanが選択されること

### Entity label
1. Entity labelを選択する
1. Entity labelを削除する
1. 右のEntity labelが選択されること

### Entity
1. Entityを選択する
1. Entityを削除する
1. 右のEntityが選択されること

### Relationは選択解除
1. Relationを選択する
1. Relationを削除する
1. 選択解除されること

## 上キーでSpanとEntityの選択を切り替える
1. Spanを選択する
1. `上キー`を押す
1. Spanの一番先頭のtypeのlabelが選択されること
1. 複数Entityがあるtypeのlabelを選択する
1. `上キー`を押す
1. typeの一番先頭のEntityが選択されること

## shiftを押してSpanを選択
### 背景
1. Spanのidを文字列順ソートして、正しい並び順を取得できなかったことがあります

### -- 手段 --
1. idが100を跨いぐSpanを含む範囲を、後ろから選択する
1. 範囲内のSpanを全て選択できること

## shiftでSpanを選んで編集
### コピー
1. shiftで複数のSpanをえらぶ
1. コピーする
1. 貼り付けする
1. 選択してるSpanの全てのEntityがコピーされること

### 削除
1. shiftで複数のSpanをえらぶ
1. 削除する
1. 貼り付けする
1. 選択してるSpanが全て削除されること

## 下キーでSpanとEntityの選択を切り替える
1. 複数Entityがあるtypeの一つのEntityを選択する
1. `下キー`を押す
1. typeのlabelが選択されること
1. 複数Entityがあるtypeのlabelを選択する
1. `下キー`を押す
1. typeのSpanが選択されること

## Relationの作成
### ctrl
1. Relationモードにする
1. ctrlを押しながらRelationを作る
1. 選んでいたEntityと作ったRelationが選択される

### shift
1. Relationモードにする
1. shiftを押しながらRelationを作る
1. あとに選んだEntityと作ったRelationが選択される

## Relation付きのSpanを移動
1. Termモードにする
1. Relation付きのSpanを移動
1. Relationが選択されないこと

## エディタを選択解除してもSpanとEntityとRelationは選択解除しない
1. 4.3.3の開発中に、エディタのfocus out時に、要素の選択解除をしたら、Entityクリック時にEntityが選択できなくなりました
1. イベントの発生順序がmouse up, focus out, focus inのため、Entity選択後に、選択解除されます

### -- 手段 --
#### Span
1. エディタをクリックする
1. エディタが選択されていること（背景色がベージュ）
1. Termモードにする
1. Spanを選択する
1. 一番上のinputをクリックする
1. エディタが選択されること（背景色が白）
1. Entityが選択されたままであることこと

#### Entity
1. エディタをクリックする
1. エディタが選択されていること（背景色がベージュ）
1. Termモードにする
1. Entityを選択する
1. 一番上のinputをクリックする
1. エディタが選択されること（背景色が白）
1. Entityが選択されたままであることこと

#### Relation
1. エディタをクリックする
1. エディタが選択されていること（背景色がベージュ）
1. Relationモードにする
1. Relationを選択する
1. 一番上のinputをクリックする
1. エディタが選択されること（背景色が白）
1. Entityが選択されたままであることこと

## 起動直後
### 背景
1. `4.3.3`からデフォルト文字列を表示します。
1. annotationがない場合も、エディタはサイズがありクリックできます。
1. 起動時に一番上のエディタを選択する機能を消します。

### -- 手段 --
1. エディタが選択されていないこと（背景色が白い）
1. エディタをクリック
1. エディタが選択されること（背景色がベージュ）

## undo
### タイプ変更
1. タイプを変更する
  1. Entity
  1. Relation
1. 戻す
1. 選択されないこと

## modification
### 見た目
1. Entityにnegationだけならx
1. Entityにspeculationだけなら?
1. Entityにnegationてspeculationがついたらxの上に?

### ボタン
1. 選択したEntity/Relationが全てnegation/speculationを持つと押下状態になる

### 編集
1. Entity/Relationを選択し
1. negation/speculationボタンを押下状態にするとx/?がつく
1. negation/speculationボタンを押下状態を解除するとx/?が外れる

### revert
1. RelationモードでEntityのmodification編集を戻す
1. RelationモードでRelationのmodification編集を戻す

## コピーしたEntityを削除してから貼付ける
1. Entityを選択する
1. コピーする
1. 削除する
1. 別のSpanを選択する
1. 貼付ける

## 重複してコピーしない
1. SpanとそのEntityを選択してコピーする
1. 貼付けたときに重複しないこと

## ホバー
### 連動
1. EntityをホバーするとRelationも強調する
1. RelationのラベルをホバーするとRelationも強調する

### 見た目の変化
1. ホバーするとmodificationにシャドウ
    1. Entity自身にもシャドウ
    1. Relationはラベルのテキストにもシャドウ

## 新しく作ったRelationをラベルを使って複数選択
1. 新規にRelationを作る
1. 他のRelationを選択
1. Ctrlを押しながら新しく作ったRelationのラベルをクリック
1. 両方のRelationが選択されること

## annotationなし
### 背景
1. 開発中はannotationなしで開きません。エラーの見落としが多いです。
1. `4.3.3`から、annotationがない時はデフォルト文字列を表示します。

### -- 手段 --
#### Viewモード
1. `http://localhost:8000/dev/development.html?config=1_config.json&mode=view` を開く
1. エディタ中に`Currently, the document is empty. Use the "import" button or press the key "i" to open a document with annotation.`が表示されること
1. controlバーのアイコンが有効になる
    1. Import
    1. Help
1. エディタをクリックする
1. controlバーのアイコンが有効になる
    1. View Mode
    1. Term Edit Mode
    1. Relation Edit Mode
    1. Simple View
    1. Setting

#### Editモード

1. `http://localhost:8000/dev/development.html?config=1_config.json` を開く
1. エディタ中に`Currently, the document is empty. Use the "import" button or press the key "i" to open a document with annotation.`が表示されること
1. controlバーのアイコンが有効になる
    1. Import
    1. Help
1. エディタをクリックする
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
1. エディタ中に`Currently, the document is empty. Use the "import" button or press the key "i" to open a document with annotation.`が表示されること
1. controlバーのアイコンが有効になる
    1. Import
    1. Help
1. エディタをクリックする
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

## Simpleモード
### 動作確認
1. 編集モードで開く
1. Simpleボタンをおして、Simpleモードに切り替える
1. SettingダイアログのtypeGapの背景色がグレーになり変更できないこと
1. エディタ上にintstanceが表示されないこと
1. エディタ上にRelationが表示されないこと

## Termモード
### 背景
1. 4.1.18でtextをRelationより前に表示するようにしました。

### -- 手段 --
1. 編集モードで開く
1. Termボタンをおして(Simpleボタンは押し下げない)、Termモードに切り替える
1. textがRelationとRelationのラベルの手前に表示されること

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
    1. Span
    1. type
    1. Entity
    1. Relation
1. Typeラベルがリンクになる
1. saveできる（`u`キーを押したときのみ）
1. loadできる
1. モードを変更できる
1. TypeGapを変更できる
1. LineHeightを変更できる
1. EntityをホバーするとRelationも強調される

### annotationファイルの自動修正時に`Upload`ボタンが有効にならない
1. Viewモードで開く
1. invalid.jsonを読み込む
1. `Upload`ボタンが有効にならないこと
1. Termモードに変更する
1. `Upload`ボタンが有効になること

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

## ブラウザ対応
### development
1. Safariで  http://localhost:8000/dev/development.html?config=1_config.json&target=1_annotations.json を開く
1. Firefox
http://localhost:8000/dev/development.html?config=1_config.json&target=1_annotations.json で開く

### distribute
1. Safariで http://localhost:8000/dist/demo/bionlp-st-ge/demo-cdn.html?mode=edit を開く
1. Firefoxで http://localhost:8000/dist/demo/bionlp-st-ge/demo-cdn.html?mode=edit を開く

## type編集時のオートコンプリート
### 背景
- 4.3.0でオートコンプリートを導入
- ラベルでconfigとsource serverを検索します

### 手段
#### Entity
1. Termモードにする
1. Entityを選択する
1. `Change Label[W]`ボタンを押す
1. 既存のidを消す
1. `pa`を入力
1. 候補に`parent@http://dbpedia.org/ontology/parent`と`productionCompany@http://dbpedia.org/ontology/productionCompany`が表示されること
1. `parent@http://dbpedia.org/ontology/parent`を選択する
1. labelが`parent`になること
1. idが`http://dbpedia.org/ontology/parent`になること
1. `OK`ボタンを押す
1. Entityのラベルが`parent`になること

#### Relation
1. Relationモードにする
1. Relationを選択する
1. `Change Label[W]`ボタンを押す
1. 既存のidを消す
1. `pa`を入力
1. 候補に`parent@http://dbpedia.org/ontology/parent`と`productionCompany@http://dbpedia.org/ontology/productionCompany`が表示されること
1. `parent@http://dbpedia.org/ontology/parent`を選択する
1. labelが`parent`になること
1. idが`http://dbpedia.org/ontology/parent`になること
1. `OK`ボタンを押す
1. RelationのラベルがRelation IDと`http://dbpedia.org/ontology/parent`になること

#### configを優先して表示＠distribute
1.  http://localhost:8000/dist/demo/bionlp-st-ge/demo-multi.html?autocompletion_ws=%2Fdev%2Fautocomplete&mode=edit を開く
1. 二つ目のエディタを選択する
1. Entityを選択する
1. `Change Label[W]`ボタンを押す
1. 既存のidを消す
1. `pr`を入力
1. 候補に`production company@http://dbpedia.org/ontology/productionCompany`が表示されること

## typeのconfigのundo/redo
### 背景
- オートコンプリートで選択したtypeをconfigに保存します
- undo/redoが可能です

### Entity 追加
1. Termモードにする
1. Entityを選択する
1. `Change Label[W]`ボタンを押す
1. 既存のidを消す
1. `pa`を入力
1. `parent@http://dbpedia.org/ontology/parent`を選択する
1. `OK`ボタンを押す
1. `Select Label [Q]`ボタンをクリックする
1. パレットに`http://dbpedia.org/ontology/parent`があること
1. `http://dbpedia.org/ontology/parent`のラベルが`parent`であること
1. `Unod [Z]`ボタンをクリックする
1. Entityのラベルが変更前に戻ること
1. `Select Label [Q]`ボタンをクリックする
1. パレットに`http://dbpedia.org/ontology/parent`があること
1. `http://dbpedia.org/ontology/parent`のラベルが空であること

### Relation 追加
1. Termモードにする
1. Relationを選択する
1. `Change Label[W]`ボタンを押す
1. 既存のidを消す
1. `pa`を入力
1. `parent@http://dbpedia.org/ontology/parent`を選択する
1. `OK`ボタンを押す
1. `Select Label [Q]`ボタンをクリックする
1. パレットに`http://dbpedia.org/ontology/parent`があること
1. `http://dbpedia.org/ontology/parent`のラベルが`parent`であること
1. `Unod [Z]`ボタンをクリックする
1. Relationのラベルが変更前に戻ること
1. `Select Label [Q]`ボタンをクリックする
1. パレットに`http://dbpedia.org/ontology/parent`があること
1. `http://dbpedia.org/ontology/parent`のラベルが空であること

## block Spanを選んで上下キー
### block Spanに変更して、上キーを押しても選択が切り替わらない
#### 背景
1. type変更時に表示するtypeがなくなったときは、typeだけ消してgridを残していた
1. block Spanかどうかの判定をgridがあるかどうかで判定(4.2.1で追加)
1. typeがないのにlabelを取得しようとしてエラーを起こした
1. typeが0個のときはgridも消すことにした

#### 手段
1. Spanのtypeを全て`Sentence`に変更する
1. Spanがblock Spanになること
1. typeが表示されていないこと
1. Spanを選択する
1. `上キー`を押す
1. block Spanが選択されたままであること

## RelationモードからTerm/Simpleへの自動切り替え
### Termモードになる場合
1. Relationがあるannotationを読み込む
（devではeditor1、distでは1_annotations.jsonを読み込む）
1. Relationボタンを押す
1. Relationモードになること
1. Termボタンを押す
1. Termモードになること

### Simpleモードになる場合
1. Relationがなく同一typeのEntityを複数もつSpanがないannotationを読み込む
（devではeditor2、distでは2_annotations.jsonを読み込む）
1. Relationボタンを押す
1. Relationモードになること
1. Termボタンを押す
1. Simpleモードになること

## コントロールバー
### TextAE
1. TextAEをクリックすると新しいタブで`http://textae.pubannotation.org/`が開くこと

### アイコンの並び順
#### 背景
1. 以前は`i`がありました。削除しました
1. 4.1.12で高さ調整アイコンを追加しました
1. 4.1.13で`setting`アイコンをギアに変更しました
1. 4.1.17でアイコンの並び順を変更しました

#### -- 手段 --
1. 一番右に`i`アイコンが表示されないこと
1. 左から次の順でアイコンが並ぶこと
  1. Import
  1. Upload
  1. View Mode
  1. Term Edit Mode
  1. Relation Edit Mode
  1. Simple View
  1. Adjust LineHeight
1. 一番右にキーボードヘルプアイコンが表示されること
1. 右から2番目にギアのアイコンが表示されること

## configのlabel属性
### 背景
1. 4.3.0からconfigにlabelを設定できるようになりました

### -- 手段 --
1. config入りannotationを指定してエディタをひらく(1_annotation.json)
1. Entityを選択する
1. `w`キーを押して、typeを`http://www.yahoo.co.jp`に変更します
1. typeの表示が`Regulation`になること
1. Vアイコンを押してReadonly-Termモードに切り替える
1. typeのラベルがリンクになること
1. リンクをクリックすると`http://www.yahoo.co.jp`が開くこと

## config指定
### configなし
1. 空のエディタを開く(http://localhost:8000/dist/demo/bionlp-st-ge/demo-empty.html)
1. configなしのannotationを開く(2_annotation.json)
1. Termモードにする
1. Spanを作る
1. typeが`something`であること
1. パレットを開く
1. typeが`something`だけであること

### urlでconfigを指定
1. urlでconfigを指定して、空のエディタを開く(http://localhost:8000/dist/demo/bionlp-st-ge/demo-empty.html?config=/dev/1_config.json)
1. configなしのannotationを開く(2_annotation.json)
1. Termモードにする
1. Spanを作る
1. urlのconfigが使用され、Proteinが青であること

### urlより属性を優先
1. urlでconfigを指定して、configありのエディタを開く(http://localhost:8000/dist/demo/bionlp-st-ge/demo-cdn.html?autocompletion_ws=%2Fdev%2Fautocomplete&?config=/dev/1_config.json)
1. Termモードにする
1. Spanを作る
1. typeが`something`であること

### urlよりannotationファイル内を優先
1. urlでconfigを指定して、空のエディタを開く(http://localhost:8000/dist/demo/bionlp-st-ge/demo-empty.html?config=/dev/1_config.json)
1. config入りannotationを指定してエディタをひらく(1_annotation.json)
1. Termモードにする
1. Spanを作る
1. annotation内のconfigが使用され、Proteinがピンクであること

### 属性よりannotationファイル内をを優先
1. urlでconfigを指定して、configありのエディタを開く(http://localhost:8000/dist/demo/bionlp-st-ge/demo-cdn.html?autocompletion_ws=%2Fdev%2Fautocomplete&?config=/dev/1_config.json)
1. config入りannotationを指定してエディタをひらく(1_annotation.json)
1. Termモードにする
1. Spanを作る
1. annotation内のconfigが使用され、Proteinがピンクであること

## 下キーでSpanとEntityの選択を切り替える
### Safari対応
#### 背景
- SafariにはElement.prototype.closestがない。エラーが起きていた
- 4.3.0でpolyfillを入れて対応

#### 手段
1. Spanを選択
1. 上キーでEntityを選択
1. 下キーでSpanを選択

## Block Span
### Block Spanを通常のSpanに戻したら、Entityが表示されること
#### 背景
1. 4.2.1から発生
1. 上キーの移動可能チェックにGridのDOMの有無を使うことにした
1. Entityがなくなったpaneとgridを消す
1. Entityのtypeを変更時に、新しいEntityを作って、古いEntityを消す順に変更
1. Entityの削除で、同じtitleのDOMの一つ目だけが取れていたため、通常Spanでは上手く動いた
1. Block Spanは古いEntityがないため、新しいEntityを削除した
1. 処理順を、古いEntityを削除、新しいEntityを作成、Entityがなくなったpaneとgridを消すの3段階に変更して、対応

#### 手段
1. Termモードにする
1. 通常のSpanを作る
1. typeをSentenceに変える
1. Block Spanに変わる
1. typeをProteinに変える
1. SpanにtypeとEntityが表示されること

### Block Spanに他のtypeをつけたら折り返しをやめる
#### 背景
block SpanにSentence以外のtypeを作ると上手く表示できない。
1. gridはdivなので折り返せない。位置がズレる
1. block Spanでなくなった時にgrid位置が再計算しないとズレたままになる
1. block SpanにSentence以外のtypeをつけたら、通常Spanになって正しい位置に表示されることを確認

#### -- 手段 --
1. 行を越えるSpanを作る
1. 折り返さないこと
1. typeをSentenceに変える
1. Block Spanに変わる
1. 折り返すこと
1. 他のtypeを追加する
1. 折り返しをやめること
1. 追加したtypeの高さがBlock Spanの真上であること
1. 追加したtypeの幅がBlock Spanと同じであること
1. 追加したtypeの左端がBlock Spanと同じであること
1. 色はピンクのままであること

## オートコンプリートで検索するときにラベルをクリアする
### Entity
1. Termモードにする
1. Entityを選択する
1. `Change Label[W]`ボタンを押す
1. 既存のidを消す
1. `pa`を入力
1. 候補に`parent@http://dbpedia.org/ontology/parent`と`productionCompany@http://dbpedia.org/ontology/productionCompany`が表示されること
1. `parent@http://dbpedia.org/ontology/parent`を選択する
1. labelが`parent`になること
1. idが`http://dbpedia.org/ontology/parent`になること
1. `OK`ボタンを押す
1. Entityのラベルが`parent`になること
1. `Change Label[W]`ボタンを押す
1. 既存のidに1を追加する
1. `OK`ボタンを押す
1. Entityのラベルが`parent1`になること

### Relation
1. Termモードにする
1. Relationを選択する
1. `Change Label[W]`ボタンを押す
1. 既存のidを消す
1. `pa`を入力
1. 候補に`parent@http://dbpedia.org/ontology/parent`と`productionCompany@http://dbpedia.org/ontology/productionCompany`が表示されること
1. `parent@http://dbpedia.org/ontology/parent`を選択する
1. labelが`parent`になること
1. idが`http://dbpedia.org/ontology/parent`になること
1. `OK`ボタンを押す
1. RelationのラベルがRelation IDと`http://dbpedia.org/ontology/parent`になること
1. `Change Label[W]`ボタンを押す
1. 既存のidの末尾を1文字消す
1. `OK`ボタンを押す
1. RelationのラベルがRelation IDと`http://dbpedia.org/ontology/paren`になること


## type編集をannotationファイルに保存
### Entity
1. Termモードにする
1. Entityを選択する
1. `Change Label[W]`ボタンを押す
1. 既存のidを消す
1. `pr`を入力
1. `productionCompany@http://dbpedia.org/ontology/productionCompany`を選択
1. `Upload [U]`ボタンを押す
1. `Click to see the json source in a new window.`をクリック
1. `config.Entity types`に`{"id":"http://dbpedia.org/ontology/productionCompany","label":"productionCompany"}`が含まれていること

### Relation
1. Relationモードにする
1. Relationを選択する
1. `Change Label[W]`ボタンを押す
1. 既存のidを消す
1. `pr`を入力
1. `productionCompany@http://dbpedia.org/ontology/productionCompany`を選択
1. `Upload [U]`ボタンを押す
1. `Click to see the json source in a new window.`をクリック
1. `config.Relation types`に`{"id":"http://dbpedia.org/ontology/productionCompany","label":"productionCompany"}`が含まれていること

## 複数エディタを切り替えた時に、オートコンプリートのsourceとtargetも切り替わる
### distribute
#### Entity
1.  http://localhost:8000/dist/demo/bionlp-st-ge/demo-multi.html?autocompletion_ws=%2Fdev%2Fautocomplete&mode=edit を開く
1. 一つ目のエディタを選択する
1. Entityを選択する
1. `Change Label[W]`ボタンを押す
1. 既存のidを消す
1. `pr`を入力
1. `productionCompany@http://dbpedia.org/ontology/productionCompany`を選択
1. EntityのラベルがproductionCompanyになること
1. 二つ目のエディタを選択する
1. Entityを選択する
1. `Change Label[W]`ボタンを押す
1. 既存のidを消す
1. `Ya`を入力
1. `Yahoo!@http://www.yahoo.co.jp`を選択
1. EntityのラベルがYahoo!になること

#### Relation
1.  http://localhost:8000/dist/demo/bionlp-st-ge/demo-multi.html?autocompletion_ws=%2Fdev%2Fautocomplete&mode=edit を開く
1. 一つ目のエディタを選択する
1. Relationを選択する
1. `Change Label[W]`ボタンを押す
1. 既存のidを消す
1. `pr`を入力
1. `productionCompany@http://dbpedia.org/ontology/productionCompany`を選択
1. Relationのラベルがrelatian IDとURLになること
1. 二つ目のエディタを選択する
1. Relationを選択する
1. `Change Label[W]`ボタンを押す
1. 既存のidを消す
1. `Yahoo!`を入力
1. `OK`をクリック
1. Relationのラベルがrelatian IDと`Yahoo!`になること

## block Spanを選択して、上下キーを押しても選択が切り替わらない
### 背景
1. 4.2.1の開発中
1. selectionModel中ではblock SpanのEntityも選択する
1. 選択EntityをselectionModelから取得したら、選択できていることになった
1. 選択EntityをDOMから取得することにした

### 手段
1. block Spanを選択する
1. `上キー`を押す
1. block Spanが選択されたままであること
1. block Spanを選択する
1. `下キー`を押す
1. block Spanが選択されたままであること

## Spanを選択して削除
### 背景
1. 4.2.1の開発中に、Span削除時にunfocusするためのdomが取得できずにエラーが起きました

### -- 手段 --
1. Spanを選択する
1. `Dキー`を押す
1. 選択したSpanが削除されること
1. Spanを選択する
1. `Deleteボタン`（ゴミ箱アイコン）を押す
1. 選択したSpanが削除されること

## EntityとRelationを同時に選択した時のtype編集はRelationのtypeを表示
### 背景
1. selectionModelはidだけを保持しています
1. idは外部（anntation.js）から指定されることがあります
1. idだけでは何を選択しているかわかりません
1. selectionModelはEntityとRelationに分かれています
1. 編集モードに応じて参照するselectionModelを切り替えます

### -- 手段 --
1. Relationモードにする
1. Entityを選択する
1. Ctrlを押しながらRelationを選択する
1. typeを編集する
1. Relationの元の文字列が表示されること

## SpanのEntityを同じものに変更してもEntityが消えない
### 背景
1. 4.2.2でSpanのEntityを同じものに変えると消えました
1. typeを同じものに変更した場合は、実行しません

### -- 手段 --
1. Entityを一つ選択する
1. `w`キーを押す
1. 変更せずに`OK`ボタンを押す
1. Entityが消えないこと

## SpanにEntityが一つの時、Entityのtypeを変えても消えない
### 背景
1. 4.2.1で、SpanにEntityが一つの時、Entityのtypeを変えると消えました
1. Entity変更時の処理順が古いEntity削除、新しいEntity追加でした
1. Entityを削除して、Entityが0個になるとgridを削除します
（block Span選択時の上キー押下時に上レイヤーが選択可能か判定を簡単にするため）
1. 新しいEntityを追加する時に、gridを追加します。
1. gridの配置を設定しないためgridが表示領域外にあり、Entityが消えたように見えます
1. 処理順を新しいEntity追加、古いEntity削除に変えて、Entity数が0にならないようにしました

#### -- 手段 --
1. Relationがあるannotationを読み込む
（devではeditor1、distでは1_annotations.jsonを読み込む）
1. `T1.a.b`のtypeを変更
1. 表示されていること

## コピー&ペースト
1. 選択してコピーする
    1. Span
    1. type
    1. Entity
1. 貼付ける
    1. 選択したSpanの全てのEntityが張り付く
    1. 選択したtypeの全てのEntityが張り付く
    1. 選択したEntityが全て張り付く
    1. Relation、modificationはコピーされない

## ダイアログがjQuery UI ダイアログで統一されていること
1. Load ダイアログ
1. Save ダイアログ
1. Change label ダイアログ
1. Setting ダイアログ
1. Keyboard help ダイアログ

## Block Span
### 作る
1. Termモードにする
1. 通常のSpanを作る
1. typeをSentenceに変える
1. Block Spanに変わる

### 表示
1. Block Spanがピンク色のSpanで表示されること
1. Block Spanが改行されること（一語は改行しない）

### 編集
1. のびる
1. ちぢむ
1. コピーできる
1. 貼付けできる
1. 削除できる
1. typeを変えられる

### 選択
1. ctrl（Macの場合はCmd）を押してSpanを複数選択できる
1. shiftを押してSpanを範囲選択できる

## `F`と`M`キーでの切り替え
### Fキー
1.
1. Relationがなく同一typeのEntityを複数もつSpanがないannotationを読み込む
（devではeditor2、distでは2_annotations.jsonを読み込む）

1. Fキーを押す
1. Simpleモードのままであること
1. Simpleボタンを押す
1. Termモードになること
1. Fキーを押す
1. Relationモードになること
1. Fキーを押す
1. simpleモードになること

### Mキー
1. Relationがなく同一typeのEntityを複数もつSpanがないannotationを読み込む
（devではeditor2、distでは2_annotations.jsonを読み込む）
1. Mキーを押す
1. Simpleモードのままであること
1. Simpleボタンを押す
1. Termモードになること
1. Mキーを押す
1. Relationモードになること
1. Mキーを押す
1. simpleモードになること

## Term/Simple 自動切り替え
### Termモードになるannotationの初期表示
1. 編集モードで開く
1. Relationのあるannotationを読み込む
（devではeditor1、distでは1_annotations.jsonを読み込む）
1. Termボタンが押下状態であること
1. Simpleボタンが押下状態でないこと

### Simpleモードになるannotaionの初期表示
1. Relationがなく同一typeのEntityを複数もつSpanがないannotationを読み込む
（devではeditor2、distでは2_annotations.jsonを読み込む）
1. Termボタンが押下状態であること
1. Simpleボタンが押下状態であること

## namespace
### 背景
1. 4.1.11からannotations.jsonにnamespaceを書けるようになりました。
1. prefixが_baseだとhttpで始まらない全てのtypeに反映されます。
1. uriで指定した値とtypeが結合して、uriになります。
1. prefixが_http以外はprefixと一致した部分が置きかわります。

### -- 手段 --
1. Readonlyモードでprefix.jsonを開く `open http://localhost:8000/dev/development.html?config=1_config.json&target=prefix.json&mode=view`
1. 最初のSpanのtypeがpubannotation.orgへのリンクになっていること
1. 第二のSpanのtypeがgoogleへのリンクになっていること
1. 第三のSpanのtypeがabc.comへのリンクになっていること(abc.comを開くとabc.go.comへ自動的に遷移します)

### namespaceを更新しない
1. prefix.jsonを開く
1. ソースを表示する
1. namespace に id を追加していないこと

## 特殊なtype文字列
### ドメインな文字列
#### 背景
1. typeにurlを指定した場合は短縮してラベルに表示します
1. typeが`http://pubmed.org/`のときにディレクトリ名を取得しようとして空文字を取得していた
1. ラベルが空だと正しくレンダリングできません
1. 4.1.8で対応しました

#### -- 手段 --
1. typeが`http://pubmed.org/`を含むannotation.jsonを開く(1_annotation.json)
1. typeの表示が`pubmed.org`になること

### ドメインがlocalhost
1. 既存のEntityを選択する
1. typeを`http://localhost:8000/abc`に変更する
1. typeの表示がabcになること

### httpで始まるURLではない文字列
1. 既存のEntityを選択する
1. typeを`http://hoge`に変更する
1. typeの表示が`http://hoge`になること

## text-boxの下側の空白が狭い
### 背景
1. line-heightで行の高さを設定すると上下に伸びる
1. 上だけに伸びているように見せたい
1. 上はpadding-topで隙間を開けることができる
1. 下の隙間を減らしたい
1. 4.1.8でpadding-topを無視して高さを設定しなおす事で実現

### -- 手段 --
#### 初期表示
1. annotationを開く
1. 下側の隙間が狭いこと

#### typeGap変更
1. Setingダイアログを開く
1. typeGapを変更する
1. 高さが再計算されること
1. 下側の隙間が狭いこと

### リサイズ時に高さが再計算されること
#### 背景
1. リサイズすると行数が変わるので、高さを再計算します。
1. 4.1.11で対応しました。

#### -- 手段 --
1. 1_annotation.jsonを開く
1. リサイズする
1. 下側の隙間が狭いこと

## Rockなannotationを開く
### 一般的な
1. Basic認証（Jin-Dong Kim:passpass）
http://pubannotation.org/projects/private-test/docs/sourcedb/PubMed/sourceid/1394444/annotations.json
1. idにコロンを含む
http://pubannotation.org/projects/%E6%96%B0%E7%9D%80%E8%AB%96%E6%96%87%E3%83%AC%E3%83%93%E3%83%A5%E3%83%BC/docs/sourcedb/FirstAuthor/sourceid/10005/divs/0/annotations.json
1. 行がたくさん(不正データあり)
http://pubannotation.org/projects/BLAH2015_Annotations_test_5/docs/sourcedb/PMC/sourceid/4300004/divs/16/annotations.json
1. cross Spanがたくさん http://pubannotation.org/projects/BLAH2015_Annotations_test_5/docs/sourcedb/PMC/sourceid/4300004/divs/1/annotations.json
1. Multi tracks（よく行がズレる。行の高さ調整アイコンをクリックすると正しい表示になる）
http://pubannotation.org/docs/sourcedb/PMC/sourceid/1315279/divs/10/annotations.json
1. Relationがたくさん
http://pubannotation.org/projects/pubmed-enju-pas/docs/sourcedb/PubMed/sourceid/10022882/Spans/536-710/annotations.json
1. Spanがたくさん
http://pubannotation.org/projects/genia-medco-coref/docs/sourcedb/PubMed/sourceid/10022882/annotations.json

## 左右キーで端っこより先に選択を変更できない
### Termモード
1. 先頭のSpanを選択する
1. `左キー`を押す
1. 選択するSpanが変わらないこと
1. 先頭のEntityを選択する
1. `左キー`を押す
1. 選択するEntityが変わらないこと
1. 最後のSpanを選択する
1. `右キー`を押す
1. 選択するSpanが変わらないこと
1. 最後のEntityを選択する
1. `右キー`を押す
1. 選択するEntityが変わらないこと

### Simpleモード
1. 先頭のSpanを選択する
1. `左キー`を押す
1. 選択するSpanが変わらないこと
1. 先頭のEntity labelを選択する
1. `左キー`を押す
1. 選択するEntity labelが変わらないこと
1. 最後のSpanを選択する
1. `右キー`を押す
1. 選択するSpanが変わらないこと
1. 最後のEntity labelを選択する
1. `右キー`を押す
1. 選択するEntityが変わらないこと

### Relationモード
1. 先頭のEntityを選択する
1. `左キー`を押す
1. 選択するEntityが変わらないこと
1. 最後のEntityを選択する
1. `右キー`を押す
1. 選択するEntityが変わらないこと

## 左右キーに連動してスクロールすること
### Span
1. Spanを選択する
1. `左キー`を何回も押して、表示領域外のSpanを選択する
1. 選択したSpanが表示される位置に表示されること
1. `右キー`を何回も押して、表示領域外のSpanを選択する
1. 選択したSpanが表示される位置に表示されること

### TermモードのEntity
1. Termモードにする
1. Entityを選択する
1. `左キー`を何回も押して、表示領域外のEntityを選択する
1. 選択したEntityが表示される位置に表示されること
1. `右キー`を何回も押して、表示領域外のEntityを選択する
1. 選択したEntityが表示される位置に表示されること

### SimpleモードのEntity
#### 背景
1. SimpleモードではEntityが非表示のためfocusが当たらない
1. Entityを選んだ時はlabelをfocusを当てて対応した

#### 手段
1. Simpleモードにする
1. Entityを選択する
1. `左キー`を何回も押して、表示領域外のEntityを選択する
1. 選択したEntityが表示される位置に表示されること
1. `右キー`を何回も押して、表示領域外のEntityを選択する
1. 選択したEntityが表示される位置に表示されること

## Entityが無いSpanは削除する
### 背景
1. Entityを一つずつ消して行く場合は正常に動いていました
1. Entityを複数選択してまとめて消してSpanのEntityがなくなったときに、Spanが残るバグがありました。
1. 4.1.8で対応しました
1. 4.2.1の開発中に、Span削除時にunfocusするためのdomが取得できずにエラーが起きました

### -- 手段 --
1. Spanに複数のEntityを作る
1. Spanを選択解除する
1. すべてのEntityを選択し、削除
1. Spanが削除されること

## 読み込み
### openボタン制御
1. URLが空の時はOKボタンは無効
1. Localのファイルが選択されていない時はOKボタンは無効

## Spanを作成して戻す
### 背景
1. UNDO時のrevert処理をfactory（モジュール外に公開する参照用オブジェクト）から取得していました
1. 削除処理を変更するとrevert処理にまで影響が出ていました
1. revert処理は個々のcommandの情報だけで作れる
1. 4.1.8でfactoryを参照せずにロジカルに生成するようにしました
1. 4.2.1の開発中に、Span削除時にunfocusするためのdomが取得できずにエラーが起きました

### -- 手段 --
1. Spanを作る
1. 戻す

## 左右キーで選択Entityを変更
### 通常
1. Entityを選択する
1. `左キー`を押す
1. 左隣のEntityが選択されること
1. `右キー`を押す
1. 右隣のEntityが選択されること

### 左右キーで選択Entityを変更するときblock Spanを飛ばす
1. block Spanの右隣のSpanのEntityを選択する
1. `左キー`を押す
1. 左隣のEntityが選択されること
1. block Spanの左隣のSpanのEntityを選択する
1. `右キー`を押す
1. 右隣のEntityが選択されること

## 左右キーで選択Spanを変更
1. Spanを選択する
1. `左キー`を押す
1. 左隣のSpanが選択されること
1. `右キー`を押す
1. 右隣のSpanが選択されること

## Setting Dialog
### 設定項目
#### 背景
1. 4.1.16でinstance/Simpleモードの切り替えチェックボックスを消しました。

#### -- 手段 --
1. Setting Dialogを開く
1. Type Gapがあること
1. Line Heightがあること

### Line Heightをpxで指定
#### 背景
1. 4.1.12でLine Heightの単位をpxに変えました
1. 4.1.11までは指定値x16pxを行の高さに設定していました

#### -- 手段 --
1. Setting Dialogを開く
1. Line Heightを増やす
1. 行の高さがpx単位で変更できること
1. 最大500pxまで選べること

## 行の高さ調整アイコン
### 背景
1. 4.1.12で行の高さ調整アイコンを追加しました。
1. 4.1.16の開発中にモジュール読み込み構文の修正漏れでエラーを起こしていました。

### -- 手段 --
1. もっとも高いgridを削除する
1. リフレッシュアイコンをクリックする
1. 高さが調整されること
1. もっとも高いgridより高いgridを作る
1. リフレッシュアイコンをクリックする
1. 高さが調整されること

## コントロールバーのアイコンのtooltip
### 背景
1. 4.1.8で`Edit Relation`を`Relation Edit Mode`に修正しました
1. 4.1.12で高さ調整アイコンを追加しました
1. 4.1.17で`Simple Mode`を`Simple View`に修正しました
1. 4.1.17で`Auto Adjust LineHeight`を`Adjust LineHeight`に修正しました

### -- 手段 --
1. Relation Edit Modeをホバーする
1. tooltipが`Relation Edit Mode`であること
1. Simple Viewをホバーする
1. tooltipが`Simple View`であること
1. リフレッシュアイコンをホバーする
1. tooltipが`Adjust LineHeight`であること

## 非multi trackファイル読み込み
### 背景
1. 非multi tracksでもtrack idを表示しようとして、取得できずundefinedを表示していました。

### -- 手段 --
1. Editモードにする
1. 通常のjsonを読み込む(1_annotations.json)
1. トーストが表示されないこと
1. Relationに`undefined`が表示されないこと(idとtypeを表示)

## ファイル読み込み時のGridを再配置
### 背景

ファイル読み込み時のGridを再配置の契機が不自然だったので変更しました。
1. 前：typeGapを-1以外に設定した時
1. 今：anntationDataが`all.change`イベントを出した時

### -- 手段 --
1. 読込みダイアログを表示
1. URLからannotationを読み込む
1. Gridが正しい位置に表示されること
1. ローカルファイルからannotationを読み込む
1. Gridが正しい位置に表示されること

## ファイル読み込み時の認証情報入力
### 背景
1. 4.1.19からBasic認証付きのanntation.jsonの読み込みに対応しました。

### -- 手段 --
1. http://127.0.0.1:8000/dev/private.json を読み込む
1. 認証ダイアログが開くこと
1. ユーザーに`Jin-Dong Kim`、パスワードに`passpass`を設定してログインボタンを押す
1. annotations.jsonを読み込めること
1. 一度認証に成功するとブラウザがユーザーとパスワードを記憶します。もう一度試す場合はブラウザを再起動すること

## Firefox用
### 背景
1. Firefoxでは大量のSpanからoffsetTop/offsetLeftを取得すると意図しない値が取れることがあります
1. 代わりにgetBoundingClientRect()を使います

### -- 手段 --
1. Multi tracks
http://pubannotation.org/docs/sourcedb/PMC/sourceid/1315279/divs/10/annotations.json
1. Gridの位置がずれないこと

## Spanを削除して左右キー選択を変更
### 背景
1. 4.2.1の開発中に判明。Span削除時にSpanTreeを更新しておらず、
左右Spanが削除後のSpanを参照していた。

### -- 手段 --
1. Spanを選択する
1. `Dキー`を押す
1. 選択したSpanが削除されること
1. 削除したSpanの左隣のSpanを選択する
1. `右キー`を押す
1. 右隣のSpanが選択されること

## 別のannotatianを開いて高さが再計算されること
### 背景
1. annotationによって行数が変わるので高さを再計算しなくてはいけません。

### -- 手段 --
1. 1_annotation.jsonを開く
1. multi_tracks.jsonを開く
1. 高さが再計算されること
1. 下側の隙間が狭いこと

## Setting Dialog
### タイトル
#### 背景
1. タイトルを変更しました。

#### -- 手段 --
1. Setting Dialogを開く
1. Setting Dialogのタイトルが`Setting`であること

## multi tracks
### Viewモード
#### 背景
1. 4.1.13からViewモードでは、トーストを表示しません。
1. 4.1.13からViewモードでは、`Upload`ボタンを有効にしません。

#### -- 手段 --
1. Viewモードにする
1. `multi_tracks.json`を開く
1. 読み込んだ時にトーストが表示されないこと
1. `Upload`ボタンが無効なこと

### Editモード
#### 背景

1. multi tracksでもjson上のannotation.textの位置は変わりません。
1. JSON validatorの導入時にannotation.textをtrack内から取ろうとするバグがありました。
1. 4.1.10でalertからトーストに表示方法を変更しました

#### -- 手段 --
1. Editモードにする
1. multi_tracks.jsonが読み込めること
1. 読み込んだ時にトーストが表示されること
1. 文面は`track annotations have been merged to root annotations.`
1. Relationにtrack idが表示されること
1. `Upload`ボタンが有効なこと

## line-height変更
### 背景
1. 4.1.8でtext−boxの下の隙間を小さくした
1. 4.1.16の開発中にモジュール読み込み構文の修正漏れでエラーを起こしていました。

### -- 手段 --
1. Setingダイアログを開く
1. line-heightを変更する
1. 高さが再計算されること
1. 下側の隙間が狭いこと

## ショートカットキー
### 動作確認
#### 背景
1. ショートカットキーを見直したので動作確認

#### -- 手段 --
1. 図が正しくでること
1. 図の通りに動作すること

### New Entity
#### 背景
1. EntityをEntryと間違えて書いた

#### -- 手段 --
1. ショートカットキー図を表示する
1. `E`の説明が`New Entity`であること

### Switch edit mode
#### 背景
1. `Switch view mode` を `Switch edit mode` に変えた
1. 4.1.16でアイコンを変更した

#### -- 手段 --
1. ショートカットキー図を表示する
1. `F`と`M`の説明が`Switch edit mode`であること
1. `F`と`M`のアイコンが`T/R`アイコンであること

## annotations validator
### 不正データの表示
#### 背景

1. annotation.jsonに不正なデータが入っていた場合にエラーがおきていました
1. 4.1.8でannotation.jsonのデータチェック機能を追加しました
1. 元のデータを修正しているので、`Upload`ボタンを有効にします
1. 4.1.12でクロスするSpanの検出機能を追加しました
1. 4.1.15でダイアログタイトルのミススペルを修正しました

#### -- 手段 --
1. invalid.jsonを読みこむ
1. 不正なデータを検出してダイアログを表示すること
1. ダイアログのタイトルが`The following erroneous annotations ignored`であること
1. `Spans with boundary-cross.`に`T5`が表示されること

### Editモード
#### 背景
1. 4.1.13からEditモードでのみ`Upload`ボタンを有効にします

#### ｰｰ 手段 --
1. Editモードにする
1. invalid.jsonを読みこむ
1. `Upload`ボタンが有効になること
1. 編集して戻す
1. `Upload`ボタンが有効なままであること
1. 保存する
1. `Upload`ボタンが無効になること

### Viewモード
#### 背景
1. 4.1.13からViewモードでは`Upload`ボタンを無効のままにします

#### ｰｰ 手段 --
1. Viewモードにする
1. invalid.jsonを読みこむ
1. `Upload`ボタンが無効であること

### 表示内容の更新
#### 背景
1. 4.1.8に一度不正内容を表示すると、別の不正ファイルを読んでも内容が変わらないバグがありました。
1. 4.1.10で修正しました。

#### -- 手段 --
1. invalid.jsonを読む
1. invalid_multi.jsonを読む
1. invalid_multiの不正内容(Track 1 annotations.以下)が表示されること

## Entityを作成すると自動選択
### 背景
1. 新規EntityのIDをanntotian.jsonのdennotationのidから連番で降っています
1. TではじまるIDを生成したIDとして扱っていました
1. annotation.jsonにidがTではじまって数字以外を含むdennotation（たとえばT1.a.b）を入れると新規IDが常にTNaNになります
1. Entityを何個作ってもTNaNが振られます
1. 作成後IDでDOMを選択する際に、最初の一個が選択されます
1. 4.1.14で対応しました
1. 生成したIDをT数字のみに制限しました

### -- 手段 --
1. Editモードで実施
1. Spanを作る
1. Entityを追加する
1. 二つの作ったEntityが選択されること
1. Spanを作る
1. 後に作ったSpanのEntityだけが選択されること(前に作ったSpanのEntityが選択されないこと)

## 読み込み失敗メッセージ
### 背景
1. 読み込み失敗時のメッセージが素っ気なかった
1. 4.1.12から優しくなりました

### -- 手段 --
1. 存在しないファイルを読み込む
1. 赤いトーストが表示されること
1. `Could not load the target.`が表示されること

## 行の高さのスタイル指定
### 他のdivに影響を与えない
#### 背景
1. `text-editor`に`line-height`を指定すると`text-editor__Entity-pane`に継承されます
1. `text-editor`の`line-height`を48px以上にするとSpanを覆います
1. Spanが選択できません
1. 4.1.13で`text-editor__Entity-pane`の`line-height`の初期値を`normal`にしました。

#### -- 手段 --
1. editor2に新しいEntityを追加する
1. Termモードに切り替える
1. Spanを選択できること

### grunt distしたら

1. `open "http://localhost:8000/dist/demo/bionlp-st-ge/demo-cdn.html?mode=edit"`
1. `2_annotation.json`を開く
1. 新しいEntityを追加する
1. Termモードに切り替える
1. Spanを選択できること

### line-heightを指定しない時の最低値は41px
#### 背景
1. 4.1.12でtextae-editorの`line-height`スタイルで、デフォルトの行の高さを指定できるようになりました。

#### -- 手段 --
1. editor2の`textae-editor__body__text-box`の`line-height`が48pxであること
1. editor3の`textae-editor__body__text-box`の`line-height`が41pxであること
1. editor3でSpanを複数行に作ると、EntityがSpanにかぶさらないこと
1. editor2でSpanを作って、行の高さを手動調整すると71pxになること
1. editor3でSpanを作って、行の高さを手動調整すると71pxになること

### grunt distしたら

1. `open "http://localhost:8000/dist/demo/bionlp-st-ge/demo-empty.html"`
1. `2_annotation.json`を開く
1. `textae-editor__body__text-box`の`line-height`が41pxであること

## DOMのidからidの`:`または`.`を削除
### 背景
1. annotation.jsonのidからEntityのDOMのidを生成している
1. idに`:`または`.`が含まれていると、擬似クラス、クラスセレクタと見なされidとして指定できなくなる
1. 4.1.14で対応しました。
1. DOMのidからidの`:`または`.`を削除します。

### -- 手段 --
1. Editモードで実施
1. 1_annotation.jsonを読みこむ
1. `null`のEntityをクリックできること
1. `null`のEntityのidが`editor1__EE1ab`であること
1. `null`のEntityのtitleが`E1:a:b`であること
1. `parent`のEntityをクリックできること
1. `parent`のEntityのidが`editor1__ET1ab`であること
1. `parent`のEntityのtitleが`T1.a.b`であること

## Ctrl/Cmdを押して複数選択
1. 要素を複数選択する
    1. Span
    1. Entity
    1. Relation
1. SpanとEntityは同時に選択できる
1. EntityとRelationは同時に選択できる(Entity -> Relationの順のみ)

## modificationのあるオブジェクトを削除
### 背景
1. modificationのあるオブジェクトを削除するとエラーが起きるバグがありました
1. renderModificationを抽出する際に、buttonStateHelperの渡し漏れです
1. 4.1.8の開発中に発生して修正しました

### -- 手段 --
1. 1_annotation.jsonを開く
1. modificationを持つEntityを削除します
1. modificationを持つRelationを削除します

## リサイズするとGridを移動する
### 背景
1. 4.1.10の修正中に、リサイズしても、二段目より上のtypeが横に移動するだけで縦に移動しなくなりました。

### -- 手段 --
1. ウインドウをリサイズする
1. gridがSpanに追従して移動すること

### 親Spanを消したあともGridが移動する
#### 背景
1. gridの位置変更はSpanの親子をたどって計算しています
1. 親Spanを消した時に子から親の参照を消しを忘れるバグがありました
1. 親を持つSpanは位置変更が掛からなくなっていました

#### -- 手段 --
1. Spanを覆うSpanを作る
1. 作ったSpanを削除する
1. リサイズするとgridが移動すること

### Relationを選択してリサイズする
1. Relationモードにする
1. Relationを選択
1. リサイズして選択したRelationを移動する
1. 矢印が小さくならないこと
1. ホバーしても、線が細くならないこと

## メッセージをtoastrで表示
### SimpleモードでのEntity追加
#### 背景
1. SimpleモードではEntityを追加しても反応がありません
1. 4.1.8で追加時にトースト表示することにしました

#### -- 手段 --
1. Simpleモードにする
1. 既存のSpanを選択する
1. `E`キーを連打する
1. トーストメッセージが表示されること
1. 戻してやり直す
1. トーストメッセージが表示されないこと

### 保存時メッセージ
#### 背景
1. ステータスバーにメッセージを表示していました。
1. エディタが大きいと隠れていた
1. トーストを使って表示します

#### -- 手段 --
1. annotationを保存する
1. 右上に`annotation saved`と緑色のトースト表示がされること
1. サーバを落とす
1. サーバにannotationを保存する
1. 右上に`could not save`と赤色のトースト表示がされること

## idなしdenotationへのid自動採番
### idなしdenotationの読み込み
#### 背景

1. annotation.jsonに記載するdenotationはidが必須でした
1. idがない場合に、自動でidを振る機能を4.1.8で追加しました

#### -- 手段 --

1. idがないdenotiationとTxxなidを持つdenotationをもつannotation.jsonを開く(1_annotation.json)
1. `no id`エンティティをホバーしたらTxxなidが表示されること
1. idがないRelationにidが表示されること（1_annotation.jsonの場合はR13）
1. annotationをソース表示する
1. idがないmodificationにidが設定されていること（1_annotation.jsonの場合はM12）

### idなしdenotation入りのmultitrack読み込み

#### 背景

1. multitrackのannotation.jsonでもidを自動採番します
1. multitrackでは読み込み時にIDの重複を避けるために`trackX_`なプレフィックスをつけて読み込みます
1. Entity追加時には`Txx`形式で、trackを無視した連番で自動採番します
1. idなしdenotationは後者と同じ方式で`Txx`形式で自動採番します

#### -- 手段 --

1. idがないdenotiationを持つmultitrackなannotation.jsonを開く(multi_track.json)
1. `no id t2`エンティティをホバーしたら`T2`が表示されること
1. `no id t1`エンティティをホバーしたら`T1`が表示されること
1. idがないRelationにid`R1`が表示されること
1. annotationをソース表示する
1. idがないmodificationにid`M1`が設定されていること

## ダイアログ表示時のベールが欠けない
### 背景
1. jQuery UI 1.10.4のcssを使うとベールが欠けていました。

### -- 手段 --
1. `open 'http://localhost:8000/dist/demo/bionlp-st-ge/demo-cdn.html'`
1. Settingダイアログを開く
1. ベールが欠けないこと

## TypeGap
### TypeGapのデフォルト値
1. Settingダイアログを開く
1. Relationモードが2

### TypeGapを変更したらLineHeightを自動計算する
1. TypeGapを変更したらLineHeightを自動計算する
1. Setting DialogのLineHeightの値が更新されること
1. Gridが正しい位置に表示されること

### TypeGapの値が保存されている

#### 背景
1. typeGapの値を保存しなくなっていた。
1. 4.1.8で修正

#### -- 手段 --
1. Relationモードにする
1. TypeGapを3にする
1. Simpleモードにする
1. TypeGapが0になること
1. Relationモードにする
1. TypeGapが3になること

## レプリケーション機能
### 手動replicate
#### Boundary Detection有効時の動作
1. Spanを選択する
1. `Replicate`ボタンを押下する
1. 単語単位でreplcationが作られること

#### Boundary Detection無効時の動作
1. Spanを選択する
1. `Replicate`ボタンを押下する
1. 文字単位でreplcationが作られること

### 自動replicate
#### Boundary Detection有効時の動作
1. `Auto replicate`ボタンを押下状態にする
1. 単語の一部を選択する
1. 単語単位でreplcationが作られること

#### Boundary Detection無効時の動作
1. `Auto replicate`ボタンを押下状態にする
1. 単語の一部を選択する
1. 文字単位でreplcationが作られること

## バウンダリー
### 動作確認
#### 背景
1. テキストをドラッグするとdelimiter characterまで自動的に調整してくれる機能があります
1. 4.1.7で、この機能を`Boundary Detection`ボタンでOn/Offできるようになりました
1. ショートカットキーは`b`です

### -- 手段 --
1. `Boundary Detection`ボタンを押下状態にする
1. 単語の一部を選択する
1. 単語全体がSpanになること
1. `Boundary Detection`ボタンを押上状態にする
1. 単語の一部を選択する
1. 単語の選択部分がSpanになること

### Spanを延ばす縮める
#### Boundary Detection有効時の動作
1. Spanをのばす
1. 右に
1. 左に
1. Spanをちぢめる
1. 戻す
1. 単語単位で変更されること

#### Boundary Detection無効時の動作
1. Spanをのばす
1. 右に
1. 左に
1. Spanをちぢめる
1. 戻す
1. 文字単位で変更されること

### Boundary Detection有効時に先頭の文字を含み区切り文字を含まないSpanを縮める
#### 背景
1. 前の文字が無い場合の境界判定に失敗して無限ループになるバグがありました。
1. 4.1.8で対応しました。

#### -- 手段 --
1. 最初の単語を区切り文字を含めずにSpanにする
1. 後ろから前に縮める
1. 無限ループになって固まらないこと
1. Spanが削除されること

### 単語の一部がSpanになっているときに残りをSpanにする
#### Boundary Detection有効時の動作
1. 隣の単語から単語の一部までがSpanになっている単語（causative）の、残りの部分を選択する
1. 選択できないこと
1. Spanができないこと

#### Boundary Detection無効時の動作
1. 隣の単語から単語の一部までがSpanになっている単語（causative）の、残りの部分を選択する
1. 選択できること
1. Spanができること

### Boundary Detectionの境界検出
#### 背景
1. 前の文字が無い場合の境界判定に失敗して無限ループになったことがある
1. paragraphの境界判定に失敗するバグがあった気がする
1. 続く文字が無い場合の境界判定に失敗して無限ループになったことがある

#### -- 手段 --
1. `Boundary Detection`ボタンを押下状態にする
1. 最初の単語をSpanにする
1. paragraphの最後の単語をSpanにする
1. 最後の単語（ピリオドなどがあれば含む）をSpanにする
1. 全て戻す

## 親子Span編集
### typeを２つ持つSpanに親を作る
#### 背景
1. gridの高さを計算しています
1. gridの高さは子のSpanのtypeにかぶらないように上にずらしています
1. 正しく計算できているか確認します

#### 手順
1. typeを２つ持つSpanに親を作る

### 入れ子Span
1. 子のSpanを親の範囲内でのばす
1. 親のSpanを子にかぶらないようにちぢめる
1. 戻す

### 同じサイズに
1. 親を子と同じサイズに縮める
1. 消える

### 選択したSpanをのばす、ちぢめる
1. 親のSpanを選択
1. 子の上からのばす
1. 子のSpanを選択
1. 親の範囲外からちぢめる
1. 戻す

### 親子Spanを入れ替える
1. 親Spanと子Spanの片側をあわせる
1. 親Spanの合っていない側を子Spanの内側に寄せる

## 保存と読み込み
### ざっくりとした流れ
#### 背景
1. 保存していない変更があるか状態を持っています
1. 変更があるときにloadしようとすると確認ダイアログを表示します
1. 一度保存すると変更状態をリセットします
1. 確認ダイアログを表示しなくなります
1. 正しく制御できているか確かめます

#### 手順
1. 変更する
1. 読込みする
1. 確認ダイアログが出る
1. キャンセルする
1. 保存する
1. 読込みする
1. 保存する
1. 前回の保存内容と差があること

## ステータスバーの表示非表示
### 動作確認
#### 背景
1. 4.1.6でステータスバーのデフォルト非表示になりました
1. status_barオプションで切り替えます
1. 値はonとoffの２つです

#### -- 手段 --
1. 属性のstatus_barにonを指定するとステータスバーが表示されること（editor1）
1. 属性のstatus_barを指定しないとステータスバーが表示されないこと（editor2）
1. 属性のstatus_barを指定しなくてもURLでonを指定するとステータスバーが表示されること（editor2）
1. 属性のstatus_barにoffを指定するとURLでonを指定してもステータスバーが表示されないこと（editor4）

## paragraph
### paragraphをまたいでSpanを作成できない
1. paragraphをまたいでテキストを選択する
1. Alertが表示されること

## ステータスバーの表示
### annotationsファイルをURLで読み込んだとき
1. 相対URLパスで読み込んだとき、ファイルの絶対パスが表示されること（editor1）
1. 絶対URLパスで読み込んだとき、ファイルの絶対パスが表示されること（editor2）
1. 相対URLパスで読み込んだとき、リンクが開けること（editor1）
1. 絶対URLパスで読み込んだとき、リンクが開けること（editor2）

### annotationsファイルをローカルファイルから読み込んだとき
1. annotationsファイルのファイル名と`(local)`が表示されること

### annotationsをinlineで指定したとき
1. inlineでannotationsファイルを読み込んだ場合は`inline`が表示されること（editor4）

## Relationのラベル
1. RelationのラベルをクリックするとRelationが選択される
1. RelationのラベルをホバーするとRelationがホバーされる

## 既存の要素を消す
### メイン
1. Relationを消す
1. Entityを消す
1. Spanを消す
1. RelationのあるSpanを消す
1. RelationのあるEntityを消す
1. 全て戻す
1. 選択されないこと
1. やり直す
1. 全て戻してからやり直すのを4回繰り返す

## ダイアログの二重表示禁止
### 背景
1. ショートカットキーでダイアログが開けます
1. ダイアログ表示中にショートカットキーの動作を止めないとダイアログが多重に開きます

### -- 手段 --
#### 保存ダイアログ
1. 保存ダイアログを開く
1. `i`,`u`,`h`を入力する
1. `×`ボタンを一回だけ押してダイアログが閉じれること

#### 読込みダイアログ
1. 読込みダイアログを開く
1. `i`,`u`,`h`を入力する
1. `×`ボタンを一回だけ押してダイアログが閉じれること

#### 設定ダイアログ
1. 設定ダイアログを開く
1. `i`,`u`,`h`を入力する
1. `×`ボタンを一回だけ押してダイアログが閉じれること

#### ヘルプダイアログ
1. ヘルプダイアログを開く
1. `i`,`u`,`h`を入力する
1. `×`ボタンを一回だけ押してダイアログが閉じれること

#### 情報ダイアログ
1. 情報ダイアログを開く
1. `i`,`u`,`h`を入力する
1. `×`ボタンを一回だけ押してダイアログが閉じれること

## Spanの編集制限
### 子を親の外までのばす
1. 子を親の外までのばす
1. alertが表示されること
1. 変更するSpanを選んでいる
1. 変更するSpanを選んでいない

### 親を子をかぶってちぢめる
1. 親を子をかぶってちぢめる
1. alertが表示されること
1. 変更するSpanを選んでいる
1. 変更するSpanを選んでいない

### となりのSpanの途中までのばす
1. となりのSpanの途中までのばす
1. となりのSpanが1語で、`Boundary Detection`が有効なら、選択範囲が隣の語全体まで伸びて、のばせる

### 重複したSpanは作れない
1. Spanになっている単語をマウスオーバーで選択する
1. 文字列として選択できないこと
1. Spanができないこと

## 保存
### 動作確認
1. URL
1. devで相対パスを指定すると、指定した名前に`.dev_data`を追加したファイル名で保存します
1. Local
1. Safariではダウンロードされずに遷移する
1. Clipboard

### saveボタン制御
1. 保存ダイアログを開く
1. URLを空にする
1. Saveボタンが無効になること

## source
### 背景
1. targetからsourceに変えました
1. 後方互換性を考慮してtargetも使えます
1. 両方指定された場合はsourceを優先します
1. 厳密な優先順位は
1. 属性のsource
1. 属性のtarget
1. URLパラメーターのsource
1. URLパラメーターのtarget

### -- 手段 --
1. targetを使ってannotationが読み込めること(editor1)
1. sourceとtargetを両方していしたらsourceが読み込まれること(editor2)

## grunt dev
### 背景
1. ubuntuでgrunt-browserifyの一部のバージョンでモジュールを解決できないエラーが出ました

### -- 手段 --
1. ubuntuで`grunt dev`できること

## shiftを押してSpanを選択
1. Spanを1つ選ぶ
1. 2つ以上のSpanを選んでいると、最後に選んだSpanだけが選択される
1. shiftを押しながら２つ以上離れたSpanを選ぶ
1. 両端を含む、間のSpanが選択される
1. Spanの他にEntityを選択していても選ばれる
1. パラグラフが違っても選ばれる

## Firofoxでのみ起こるバグ
### 背景
1. Firofoxでのみ起こるバグがありました。

### -- 手段 --
1. FirefoxでRelationを作る
1. Firefoxでinline anntationを開く(editor4)
1. controlバーのアイコンに無効のものがあること

## Entityのmodificationの削除
### 背景
1. modificationの表示だけ消してモデルから消さないと。同じIDのEntityを作った時に最初からmodificationがついてしまいます。

### 手順
1. Entityを作る
1. modificationを作る
1. Entityを消す
1. Entityを作る
1. modificationがつかないこと

## Relationのmodificationの削除
### 背景
1. modificationの表示だけ消してモデルから消さないと。同じIDのRelationを作った時に最初からmodificationがついてしまいます。

### -- 手段 --
1. Relationを作る
1. modificationを作る
1. Relationを消す
1. Relationを作る
1. modificationがつかないこと

## 保存と読み込みを網羅する組み合わせ
安定している時は1pathに省略する。

1. saveする
    1. URL
    1. Local
        1. Safariではダウンロードされずに遷移する
    1. Clipboard
1. 変更する
1. saveする
    1. URL
    1. Local
    1. Clipboard
1. 変更されていること
    1. URLはsublimeTextが確認しやすい
    1. Localはdiffが確認しやすい
