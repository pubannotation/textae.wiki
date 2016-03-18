# 受け入れテスト

共通確認項目
- ブラウザの開発ツールを起動して実行して、エラーが出ないこと

## 削除してundoしてもキーボードショートカットが有効
### 背景
1. 4.3.4からキーボードイベントをbody全体からeditor単位でとるように変更
1. editorかその子要素（spanかentity type）がフォーカスを持っていないとキーイベントが拾えない
1. 通常の作成時は新要素を自動選択する
1. 削除のundo時は、作成を実行するが、自動選択しない
1. undoの時は自動でeditorを選択するようにした

### -- 手段 --
#### Termモード
1. Termモードにする
1. Spanを削除する
1. 右のSpanが選択されること
1. undoする
1. Spanが作成されること
1. `Hキー`を押してキーボードヘルプが表示されること

#### Relationモード
1. Relationモードにする
1. Relationを削除する
1. undoする
1. Relationが作成されること
1. `Hキー`を押してキーボードヘルプが表示されること

## 作ってundoしてもキーボードショートカットが有効
### 背景
1. 4.3.4からキーボードイベントをbody全体からeditor単位でとるように変更
1. editorかその子要素（spanかentity type）がフォーカスを持っていないとキーイベントが拾えない
1. 通常の削除時は右要素を自動選択する
1. 作成のundo時は、削除を実行するが、自動選択しない
1. Focus対象がなくなった時に自動でeditorを選択するようにした

### -- 手段 --
#### Termモード
1. Termモードにする
1. Spanを作成する
1. Spanが選択されること
1. undoする
1. Spanが削除されること
1. `Hキー`を押してキーボードヘルプが表示されること

#### Relationモード
1. Relationモードにする
1. Relationを作成する
1. undoする
1. Relationが削除されること
1. `Hキー`を押してキーボードヘルプが表示されること

## Relation描画は非同期
### 高速にRelationのあるSpanを削除して戻す
#### 背景
1. Relationの移動時にRelationのカーブを修正しています
1. RelationのカーブはEntityの位置から決めます
1. Relationの移動が非同期です
1. Relationを作ってから移動するまでの間にEntityが削除されることがある
1. RelationはModelからは削除されない（？）
1. removedフラグをチエックする必要があります

#### -- 手段 --
1. RelationのあるSpanを削除する
1. `z`と`y`をできる限り高速に連打する
1. 30回、undo/redoを繰り返しても、エラーがでないこと

### 高速にRelationを作ってRelationを作る
#### 背景
1. Relation描画は非同期です
1. Relationを追加後、Relation描画開始前にデータを削除するとエラーが起きます
1. Undo/Redo時は一連の処理が終わるまでRelationのレンダリングをスキップしています

#### -- 手段 --
1. Relationを作る
1. Relationを作る
1. z, z, y, yを10回なるべく高速に繰り返す

### 高速にRelationを作ってmodificationを作る
#### 背景
1. Modificationの描画はRelation描画後に行います
1. Relation描画は非同期です
1. RelationにModificationを追加後、Modification描画開始前にデータを削除するとエラーが起きます
1. Undo/Redo時は一連の処理が終わるまでRelationのmodificationのレンダリングをスキップしています

#### -- 手段 --
1. Relationを作る
1. modificationを足す
1. z, z, y, yを10回なるべく高速に繰り返す

### RelationのあるSpanを連続してサイズ変更
#### 背景
1. Relation描画は非同期です
1. Relation描画開始前にEntityを削除するとエラーが起きます
1. Undo/Redo時は一連の処理が終わるまでRelationのレンダリングをスキップしています

#### -- 手段 --
1. Relationモードにする
1. RelationのあるSpanを4回サイズ変更する
1. z4回,y４回を繰り返す

## 最後から2番目のentityと最後のentityを消したときに削除ボタンが有効にならない
### 背景
- entity削除時の自動選択で選択モデル内にゴミデータが入っていました
- 最後のentityを消しても、選択モデルないのゴミがあるため、ボタンの有効無効がentity選択時と同じになっていました
- 4.3.3でゴミデータが入らないよう修正しました

### -- 手段 --
1. Termモードにする
1. 最後から2番目のEntityを選択する
1. 削除ボタンを押す
1. 最後のEntityが選択されること
1. 削除ボタンを押す
1. 削除ボタンが無効になること

## editorを選択して、Entityをクリックすると、Entityが選択される
### 背景
1. 4.3.3の開発中に、エディタのfocus out時に、要素の選択解除をしたら、Entityクリック時にEntityが選択できなくなりました
1. イベントの発生順序がmouse up, focus out, focus inのため、Entity選択後に、選択解除されます

### -- 手段 --
1. Termボタンを押す
1. エディタをクリックする
1. Entityをクリックする
1. Entityの真ん中が赤くなること

## 選択
### 連動
1. 全てのEntityを選択するとラベルも選択(赤い枠を表示)される
1. ラベルを選択すると全てのEntityが選択される

### モード変更時は選択を解除
#### 背景
1. 4.1.16の開発中にRelationモードに切り替えた際にラベルのシャドウがクリアされなくなるバグが出ました。

#### -- 手段 --
1. Termモードにする
1. typeの全てのEntityを選択する
1. ラベルに赤いシャドウがつくこと
1. Relationモードにする
1. ラベルの赤いシャドウが消えること

### Bodyクリックで選択解除
1. 要素を選択する
    1. Span
    1. Entity
    1. Relation
1. Bodyをクリックする
1. 選択が解除される
1. 各ビューで実施（安定している時は1モードに省略する）
    1. simple-view
    1. instance-Relation
    1. Relation-edit

### Ctrl/Cmdを押して複数選択して編集
1. 複数選択した要素を編集できる
    1. SpanのEntityをコピー
    1. Spanへの貼付け
    1. Entityのコピー
    1. Entityのtype変更
    1. Entityのmodification追加・削除
    1. Entityの削除
    1. Relationのtype変更
    1. Relationのmodification追加・削除
    1. Relationの削除

## Relationを作った時にエディタが選択解除されない
### 背景
1. 4.3.3からエディタのfocus out時に、エディタを選択解除します
1. Relationを作った時は、エディタを選択解除されたくないので、focusし直します
### -- 手段 --
1. Relationボタンを押す
1. Entityを選択する
1. 異なるEntityを選択する
1. Relationができること
1. エディタが選択されていること（背景色がベージュ）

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
