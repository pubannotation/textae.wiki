# 受け入れテスト

共通確認項目

- ブラウザの開発ツールを起動して実行して、エラーが出ないこと

## パレットの操作
### typeの変更
1. config入りannotationを指定してエディタをひらく(1_annotation.json)
2. Termモードにする
3. Entityを選択する
4. パレットを開く
5. idが`http://wwww.yahoo.co.jp`のtypeを選択する
6. Entityのラベルが`Regulation`になること
7. Vアイコンを押してReadonly-Termモードに切り替える
8. typeのラベルがリンクになること
9. リンクをクリックすると`http://www.yahoo.co.jp`が新しいタブで開くこと

### default typeの変更
1. config入りannotationを指定してエディタをひらく(1_annotation.json)
2. Termモードにする
3. Entityを選択する
4. パレットを開く
5. idが`Gene_expression`のtypeのラジオボタンを選択する
6. 新しくSpanを作る
7. SpanのEntityのtypeが`Gene_expression`であること
8. パレットを開く
9. idが`Gene_expression`のtypeのラジオボタンが選択されていること

## Relationを作った時にエディタが選択解除されない
### 背景
1. 4.4.0からエディタのfocus out時に、エディタを選択解除します
2. Relationを作った時は、エディタを選択解除されたくないので、focusし直します
3. -- 手段 --
4. Relationボタンを押す
5. Entityを選択する
6. 異なるEntityを選択する
7. Relationができること
8. エディタが選択されていること（背景色がピンク）

## パレットの表示項目
### Termモード
1. config入りannotationを指定してエディタをひらく(1_annotation.json)
2. Termモードにする
3. パレットを開く
4. 全行にtypeのidが表示されること
5. idが`http://wwww.yahoo.co.jp`のtypeのlabelに`Regulation`が表示されること
6. idがURLのtypeの右端にアイコンが表示される

### Relationモード
1. config入りannotationを指定してエディタをひらく(1_annotation.json)
2. Relationモードにする
3. パレットを開く
4. 全行にtypeのidが表示されること

## ブラウザをリサイズして、カーソルがぐるぐる中にエディタをクリックした
### 背景
1. 4.3.4開発中のできごと
2. ぐるぐる表示中は、操作禁止にするためエディタのbefore擬似要素をz−index最大で表示しています
3. before擬似要素の表示位置はwindowサイズ100%です
4. before擬似要素のfocusイベントも親要素のfocusイベントとして発火します
5. z−indexが同じ要素html上後の要素の方が上に描画されます
6. ぐるぐる表示中はどのエディタをクリックしても、一番したのエディタのfocusイベントが発火します
7. ぐるぐる表示をbefore擬似要素から、divに変更します。また、divはtoolが管理して一つだけ持ちます。

### -- 手段 --
1. Termモードにする
2. ブラウザをリサイズする
3. ぐるぐるが出ている間にエディタをクリックする
4. 一番下のエディタが選択されずに、クリックしたエディタが選択されること

## Relationモード
### 背景色
1. 背景が薄ピンク色になること

### コピーボタンが有効にならない
1. Entityを選択する
2. コピーボタンが有効にならないこと

## 重たい操作にカーソルがぐるぐるになる
1. 次のときリレーションの配置完了までカーソルがぐるぐるになり要素がクリック不能になること
  1. 初回読み込み
  2. annotationデータ読込み時
  3. リサイズ時
  4. Simpleモードとその他のモード切り替え時

## パレットの表示位置
### パレットを開く
1. Termモードにする
2. Entityを選択する
3. `Select Label [Q]`ボタンをクリックする
4. パレットがボタンの近くに開くこと
5. `Q`キーを押す
6. パレットがマウスカーソルの近くに開くこと

### パレットは画面サイズに合わせて縮小する
#### 上下
1. ブラウザの上下のサイズをパレットより小さくする
2. Termモードにする
3. Entityを選択する
4. `Q`キーを押す
5. パレットが画面からはみ出ないこと
6. パレットの上下に1pxずつ隙間ができること
7. スクロールして、画面外のtypeを選択できること

#### 左右
1. ブラウザの左右のサイズをパレットより小さくする
2. Termモードにする
3. Entityを選択する
4. `Q`キーを押す
5. パレットが画面からはみ出ないこと
6. パレットの左右に1pxずつ隙間ができること

### パレットは画面からはみ出ない
#### 下
1. Termモードにする
2. 一番下の行のEntityを選択する
3. `Q`キーを押す
4. パレットが画面からはみ出ないこと

#### 右
1. Termモードにする
2. 右端ギリギリのEntityを選択する
3. `Q`キーを押す
4. パレットが画面からはみ出ないこと

## 削除してundoしてもキーボードショートカットが有効
### 背景
1. 4.3.4からキーボードイベントをbody全体からeditor単位でとるように変更
2. editorかその子要素（spanかentity type）がフォーカスを持っていないとキーイベントが拾えない
3. 通常の作成時は新要素を自動選択する
4. 削除のundo時は、作成を実行するが、自動選択しない
5. undoの時は自動でeditorを選択するようにした

### -- 手段 --
#### Termモード
1. Termモードにする
2. Spanを削除する
3. 右のSpanが選択されること
4. undoする
5. Spanが作成されること
6. `Hキー`を押してキーボードヘルプが表示されること

#### Relationモード
1. Relationモードにする
2. Relationを削除する
3. undoする
4. Relationが作成されること
5. `Hキー`を押してキーボードヘルプが表示されること

## 作ってundoしてもキーボードショートカットが有効
### 背景
1. 4.3.4からキーボードイベントをbody全体からeditor単位でとるように変更
2. editorかその子要素（spanかentity type）がフォーカスを持っていないとキーイベントが拾えない
3. 通常の削除時は右要素を自動選択する
4. 作成のundo時は、削除を実行するが、自動選択しない
5. Focus対象がなくなった時に自動でeditorを選択するようにした

### -- 手段 --
#### Termモード
1. Termモードにする
2. Spanを作成する
3. Spanが選択されること
4. undoする
5. Spanが削除されること
6. `Hキー`を押してキーボードヘルプが表示されること

#### Relationモード
1. Relationモードにする
2. Relationを作成する
3. undoする
4. Relationが削除されること
5. `Hキー`を押してキーボードヘルプが表示されること

## 最後から2番目のentityと最後のentityを消したときに削除ボタンが有効にならない
### 背景
- entity削除時の自動選択で選択モデル内にゴミデータが入っていました
- 最後のentityを消しても、選択モデルないのゴミがあるため、ボタンの有効無効がentity選択時と同じになっていました
- 4.4.0でゴミデータが入らないよう修正しました

### -- 手段 --
1. Termモードにする
2. 最後から2番目のEntityを選択する
3. 削除ボタンを押す
4. 最後のEntityが選択されること
5. 削除ボタンを押す
6. 削除ボタンが無効になること

## 選択
### 連動
1. 全てのEntityを選択するとラベルも選択(赤い枠を表示)される
2. ラベルを選択すると全てのEntityが選択される

### モード変更時は選択を解除
#### 背景
1. 4.1.16の開発中にRelationモードに切り替えた際にラベルのシャドウがクリアされなくなるバグが出ました。

#### -- 手段 --
1. Termモードにする
2. typeの全てのEntityを選択する
3. ラベルに赤いシャドウがつくこと
4. Relationモードにする
5. ラベルの赤いシャドウが消えること

### Bodyクリックで選択解除
- 要素を選択する
  1. Span
  2. Entity
  3. Relation

- Bodyをクリックする
- 選択が解除される
- 各ビューで実施（安定している時は1モードに省略する）
  1. simple-View
  2. instance-Relation
  3. Relation-edit

### Ctrl/Cmdを押して複数選択して編集
1. 複数選択した要素を編集できる
  1. SpanのEntityをコピー
  2. Spanへの貼付け
  3. Entityのコピー
  4. Entityのtype変更
  5. EntityのModification追加・削除
  6. Entityの削除
  7. Relationのtype変更
  8. RelationのModification追加・削除
  9. Relationの削除

## editorを選択して、Entityをクリックすると、Entityが選択される

### 背景

1. 4.4.0の開発中に、エディタのfocus out時に、要素の選択解除をしたら、Entityクリック時にEntityが選択できなくなりました
2. イベントの発生順序がmouse up, focus out, focus inのため、Entity選択後に、選択解除されます

### -- 手段 --

1. Termモードにする
2. エディタをクリックする
3. Entityをクリックする
4. Entityの真ん中が赤くなること

## ファイル読み込み時のGridを再配置

### 背景

ファイル読み込み時のGridを再配置の契機が不自然だったので変更しました。

1. 前：typeGapを-1以外に設定した時
2. 今：annotationDataが`all.change`イベントを出した時

### -- 手段 --

1. 読込みダイアログを表示
2. URLからannotationを読み込む
3. Gridが正しい位置に表示されること
4. ローカルファイルからannotationを読み込む
5. Gridが正しい位置に表示されること

## 行の高さを変更してannotationを読み直すと行が再計算されること

### 背景

1. ファイルを読み直したときに行の高さを再計算していませんでした
2. 4.4.3で再計算することにしました

### -- 手段 --

1. Settingダイアログで行の高さを変更する
2. 行の高さが変わること
3. Gridの位置が変わること
4. 読込みダイアログを表示
5. URLからannotationを読み込む
6. 行の高さが再計算されること

## Termになるannotationを初期表示するときに行の高さが自動調整されること

### 背景

1. 4.4.2で、annotationsを読み込み時にEditモードにするかViewにするかを、現在のモードで判断していたのをmodeパラメータから判断することにした
2. 初期化時にもmodeパラメータに応じてtermかterm-viewかにモード遷移することで、1を実現していた
3. Termになるannotationsを読み込んだときに、モードが遷移せず行が再計算されなかった
4. 4.4.3で、初期化時はInitモードのままにし、読み込み時にmodeパラメータを元に判断するように修正

### -- 手段 --

1. [http://localhost:8000/dev/development.html?config=1_config.json%3Faaa⌖=http://pubannotation.org/projects/ICD10/docs/sourcedb/PubMed/sourceid/10024669/annotations.json](http://localhost:8000/dev/development.html?config=1_config.json%3Faaa&target=http://pubannotation.org/projects/ICD10/docs/sourcedb/PubMed/sourceid/10024669/annotations.json) を開く
2. typeが上の行にかぶらないこと

## Setting Dialog

### 設定項目

#### 背景

1. 4.1.16でinstance/Simpleモードの切り替えチェックボックスを消しました。

#### -- 手段 --

1. Setting Dialogを開く
2. Type Gapがあること
3. Line Heightがあること

### Line Heightをpxで指定

#### 背景

1. 4.1.12でLine Heightの単位をpxに変えました
2. 4.1.11までは指定値x16pxを行の高さに設定していました
3. 4.2.1で、LineHeightを変更してもGridが移動しなくなっていました

#### -- 手段 --

1. Setting Dialogを開く
2. Line Heightを増やす
3. 行の高さがpx単位で変更できること
4. 最大500pxまで選べること
5. 設定した値に応じて行の高さが変わること
6. 行の高さに合わせてGridが移動すること

## リサイズするとGridを移動する

### 背景

1. 4.1.10の修正中に、リサイズしても、二段目より上のtypeが横に移動するだけで縦に移動しなくなりました。
2. 4.4.3の修正中に、Gridだけ移動して、Relationが移動しなくなりました

### -- 手段 --

1. ウインドウをリサイズする
2. GridがSpanに追従して移動すること
3. RelationがGridに追従して移動すること

### 親Spanを消したあともGridが移動する

#### 背景

1. Gridの位置変更はSpanの親子をたどって計算しています
2. 親Spanを消した時に子から親の参照を消しを忘れるバグがありました
3. 親を持つSpanは位置変更が掛からなくなっていました

#### -- 手段 --

1. Spanを覆うSpanを作る
2. 作ったSpanを削除する
3. リサイズするとGridが移動すること

### Relationを選択してリサイズする

1. Relationモードにする
2. Relationを選択
3. リサイズして選択したRelationを移動する
4. 矢印が小さくならないこと
5. ホバーしても、線が細くならないこと

## Relation描画は非同期

### 高速にRelationのあるSpanを削除して戻す

#### 背景

1. Relationの移動時にRelationのカーブを修正しています
2. RelationのカーブはEntityの位置から決めます
3. Relationの移動が非同期です
4. Relationを作ってから移動するまでの間にEntityが削除されることがある
5. RelationはModelからは削除されない（？）
6. removedフラグをチエックする必要があります

#### -- 手段 --

1. RelationのあるSpanを削除する
2. `z`と`y`をできる限り高速に連打する
3. 30回、undo/redoを繰り返しても、エラーがでないこと

### 高速にRelationを作ってRelationを作る

#### 背景

1. Relation描画は非同期です
2. Relationを追加後、Relation描画開始前にデータを削除するとエラーが起きます
3. Undo/Redo時は一連の処理が終わるまでRelationのレンダリングをスキップしています

#### -- 手段 --

1. Relationを作る
2. Relationを作る
3. z, z, y, yを10回なるべく高速に繰り返す

### 高速にRelationを作ってModificationを作る

#### 背景

1. Modificationの描画はRelation描画後に行います
2. Relation描画は非同期です
3. RelationにModificationを追加後、Modification描画開始前にデータを削除するとエラーが起きます
4. Undo/Redo時は一連の処理が終わるまでRelationのModificationのレンダリングをスキップしています

#### -- 手段 --

1. Relationを作る
2. Modificationを足す
3. z, z, y, yを10回なるべく高速に繰り返す

### RelationのあるSpanを連続してサイズ変更

#### 背景

1. Relation描画は非同期です
2. Relation描画開始前にEntityを削除するとエラーが起きます
3. Undo/Redo時は一連の処理が終わるまでRelationのレンダリングをスキップしています

#### -- 手段 --

1. Relationモードにする
2. RelationのあるSpanを4回サイズ変更する
3. z4回,y４回を繰り返す

## Relationの選択状態

### Relationを選択解除したときに矢印だけだ大きくなったままにならない

1. Relationモードに変更
2. Relationをホーバーしながら選択
3. 選択を解除
4. 大きい矢印が残らないこと

### Relationを選択してTermモードに切り替える

1. Relationを選択
2. Termモードに切り替える
3. Relationモードに切り替える
4. 同じRelationを選択できること

## 既存の要素を消す

### メイン

1. Relationを消す
2. Entityを消す
3. Spanを消す
4. RelationのあるSpanを消す
5. RelationのあるEntityを消す
6. 全て戻す
7. 選択されないこと
8. やり直す
9. 全て戻してからやり直すのを4回繰り返す

## Relationのラベル

1. Relationモードにする
2. Relationのラベルをクリックする
3. Relationが選択されること
4. Relationのラベルをホバーする
5. Relationがホバーされること

## Relation付きのSpanを伸ばす/縮める

1. Termモードにする
2. Relation付きのSpanを伸ばす/縮める
3. Relationが選択されないこと

## Relationの編集

### 作る、変える、消す

1. Spanを２つ作る
2. Relationモードにする
3. Relationを作る
4. 作ったRelationが選択される
5. Relationのpredicateを変更する
6. Relationの線が細くならないこと
7. Modificationを追加する
8. 作ったRelationを消す
9. Entityを片方消す
10. Spanが残っていたらSpanを消す（SpanのEntityがゼロ個になると、Spanは自動的に削除されます）
11. 全て戻す

## annotationなし

### 背景

1. 開発中はannotationなしで開きません。エラーの見落としが多いです。
2. `4.4.0`から、annotationがない時はデフォルト文字列を表示します。

### -- 手段 --

#### Viewモード

1. `http://localhost:8000/dev/development.html?config=1_config.json&mode=View` を開く
2. エディタ中に`Currently, the document is empty. Use the "import" button or press the key "i" to open a document with annotation.`が表示されること
3. controlバーのアイコンが有効になる

  1. Import
  2. Help

4. エディタをクリックする

5. controlバーのアイコンが有効になる

  1. View Mode
  2. Term Edit Mode
  3. Relation Edit Mode
  4. Simple View
  5. Setting

#### Editモード

1. `http://localhost:8000/dev/development.html?config=1_config.json` を開く
2. エディタ中に`Currently, the document is empty. Use the "import" button or press the key "i" to open a document with annotation.`が表示されること
3. controlバーのアイコンが有効になる

  1. Import
  2. Help

4. エディタをクリックする

5. controlバーのアイコンが有効になる

  1. View Mode
  2. Term Edit Mode
  3. Relation Edit Mode
  4. Simple View
  5. Adjust LineHeight
  6. Auto replicate
  7. Boundary Detection
  8. Setting

## ホバー

### 連動

1. EntityをホバーするとRelationも強調する
2. RelationのラベルをホバーするとRelationも強調する

### 見た目の変化

1. ホバーするとModificationにシャドウ

  1. Entity自身にもシャドウ
  2. Relationはラベルのテキストにもシャドウ

## Relationの作成

### ctrl

1. Relationモードにする
2. ctrlを押しながらRelationを作る
3. 選んでいたEntityと作ったRelationが選択される

### shift

1. Relationモードにする
2. shiftを押しながらRelationを作る
3. あとに選んだEntityと作ったRelationが選択される

### -- 手段 --

#### Span

1. エディタをクリックする
2. エディタが選択されていること（背景色がベージュ）
3. Termモードにする
4. Spanを選択する
5. 一番上のinputをクリックする
6. エディタが選択されること（背景色が白）
7. Entityが選択されたままであることこと

#### Entity

1. エディタをクリックする
2. エディタが選択されていること（背景色がベージュ）
3. Termモードにする
4. Entityを選択する
5. 一番上のinputをクリックする
6. エディタが選択されること（背景色が白）
7. Entityが選択されたままであることこと

#### Relation

1. エディタをクリックする
2. エディタが選択されていること（背景色がベージュ）
3. Relationモードにする
4. Relationを選択する
5. 一番上のinputをクリックする
6. エディタが選択されること（背景色が白）
7. Entityが選択されたままであることこと
