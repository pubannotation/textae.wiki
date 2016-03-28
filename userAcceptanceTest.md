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
9. リンクをクリックすると`http://www.yahoo.co.jp`が開くこと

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

## 保存
## 読み込みを網羅する組み合わせ
### URL
1. 変更する
2. 保存ダイアログを開く
3. URLに保存する
4. 指定したファイル名`.dev_data.json`のファイルができていること
5. 指定したファイル名`.dev_data.json`のファイルに変更内容が反映されていること

### Local
1. 変更する
2. 保存ダイアログを開く
3. Localに保存する
4. 指定したファイル名のファイルがダウンロードできること (Safariではダウンロードさずに遷移する)
5. ダウンロードしたファイルに変更内容が反映されていること

### Clipboard
1. 変更する
2. 保存ダイアログを開く
3. `Click to see the json source in a new window`をクリックする
4. 新しいタブが開いてannotation.jsonが表示されること
5. 表示したjsonに変更内容が反映されていること

### saveボタン制御
1. 保存ダイアログを開く
2. URLを空にする
3. Saveボタンが無効になること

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

## パレットの表示項目
#### Termモード
1. config入りannotationを指定してエディタをひらく(1_annotation.json)
2. Termモードにする
3. パレットを開く
4. 全行にtypeのidが表示されること
5. idが`http://wwww.yahoo.co.jp`のtypeのlabelに`Regulation`が表示されること
6. idがURLのtypeの右端にアイコンが表示される

#### Relationモード
1. config入りannotationを指定してエディタをひらく(1_annotation.json)
7. Relationモードにする
8. パレットを開く
9. 全行にtypeのidが表示されること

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

## Relationの選択状態
### メイン
1. Relationモードに変更
2. Relationをホーバーしながら選択
3. 選択を解除
4. 大きい矢印が残らないこと

### Relationを選択してTermモードに切り替える
1. Relationを選択
2. Termモードに切り替える
3. Relationモードに切り替える
4. 同じRelationを選択できること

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

### 高速にRelationを作ってmodificationを作る
#### 背景
1. Modificationの描画はRelation描画後に行います
2. Relation描画は非同期です
3. RelationにModificationを追加後、Modification描画開始前にデータを削除するとエラーが起きます
4. Undo/Redo時は一連の処理が終わるまでRelationのmodificationのレンダリングをスキップしています

#### -- 手段 --
1. Relationを作る
2. modificationを足す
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

## 最後から2番目のentityと最後のentityを消したときに削除ボタンが有効にならない
### 背景
- entity削除時の自動選択で選択モデル内にゴミデータが入っていました
- 最後のentityを消しても、選択モデルないのゴミがあるため、ボタンの有効無効がentity選択時と同じになっていました
- 4.3.3でゴミデータが入らないよう修正しました

### -- 手段 --
1. Termモードにする
2. 最後から2番目のEntityを選択する
3. 削除ボタンを押す
4. 最後のEntityが選択されること
5. 削除ボタンを押す
6. 削除ボタンが無効になること

## editorを選択して、Entityをクリックすると、Entityが選択される
### 背景
1. 4.3.3の開発中に、エディタのfocus out時に、要素の選択解除をしたら、Entityクリック時にEntityが選択できなくなりました
2. イベントの発生順序がmouse up, focus out, focus inのため、Entity選択後に、選択解除されます

### -- 手段 --
1. Termボタンを押す
2. エディタをクリックする
3. Entityをクリックする
4. Entityの真ん中が赤くなること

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
  1. simple-view
  2. instance-Relation
  3. Relation-edit

### Ctrl/Cmdを押して複数選択して編集
1. 複数選択した要素を編集できる
  1. SpanのEntityをコピー
  2. Spanへの貼付け
  3. Entityのコピー
  4. Entityのtype変更
  5. Entityのmodification追加・削除
  6. Entityの削除
  7. Relationのtype変更
  8. Relationのmodification追加・削除
  9. Relationの削除

## Relationを作った時にエディタが選択解除されない
### 背景
1. 4.3.3からエディタのfocus out時に、エディタを選択解除します
2. Relationを作った時は、エディタを選択解除されたくないので、focusし直します
3. -- 手段 --
4. Relationボタンを押す
5. Entityを選択する
6. 異なるEntityを選択する
7. Relationができること
8. エディタが選択されていること（背景色がベージュ）
