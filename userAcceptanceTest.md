# 受け入れテスト

共通確認項目

- ブラウザの開発ツールを起動して実行して、エラーが出ないこと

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

## パレットの表示項目

### Termモード

1. config入りannotationを指定してエディタをひらく(1_annotations.json)
2. Termモードにする
3. パレットを開く
4. 全行にtypeのidが表示されること
5. idが`http://wwww.yahoo.co.jp`のtypeのlabelに`Regulation`が表示されること
6. idがURLのtypeの右端にアイコンが表示される

### Relationモード

1. config入りannotationを指定してエディタをひらく(1_annotations.json)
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

## Viewモード

### 背景

1. 4.1.6開発中にurlにmodeパラメーターをつけるとViewモードにならなくなりました。

### 設定方法

1. htmlでもurlでも`mode="edit"`が指定されてない（editor4）
2. htmlで`mode="edit"`が指定されているが、urlで`mode="View"`が指定されている

### 振る舞い

1. Viewモードで開く
2. Viewボタンが押下状態であること
3. 要素を選択できない

  1. Span
  2. type
  3. Entity
  4. Relation

4. Typeラベルがリンクになる

5. saveできる（`u`キーを押したときのみ）

6. loadできる

7. モードを変更できる

8. TypeGapを変更できる

9. LineHeightを変更できる
10. EntityをホバーするとRelationも強調される

### annotationファイルの自動修正時に`Upload`ボタンが有効にならない

1. Viewモードで開く
2. invalid.jsonを読み込む
3. `Upload`ボタンが有効にならないこと
4. Termモードに変更する
5. `Upload`ボタンが有効になること

## モードに応じてパレットに表示するtypeを変更

### Termモード

1. Termモードにする
2. パレットを開く
3. Entityのtypeが表示されること

### Simpleモード

1. Simpleモードにする
2. パレットを開く
3. Entityのtypeが表示されること

### Relationモード

1. Relationモードにする
2. パレットを開く
3. Relationのtypeが表示されること

### Readonly-Termモード

1. Readonly-Termモードにする
2. パレットが開けないこと

## 新しく作ったRelationをラベルを使って複数選択

1. 新規にRelationを作る
2. 他のRelationを選択
3. Ctrlを押しながら新しく作ったRelationのラベルをクリック
4. 両方のRelationが選択されること

## 外部JavaScriptでエディタを初期フォーカスできること

1. <http://localhost:8000/dist/textae.html?mode=edit&source=%2Fdev%2F1_annotations.json> を開く
2. Editor1が選択されていること（背景色がベージュ）

## typeの編集

### 編集ダイアログ

#### Change Label[W]ボタン

1. Termモードにする
2. Entityを選択する
3. `Change Label[W]`ボタンを押す
4. 編集ダイアログが開くこと
5. ダイアログのタイトルが`Please enter new id`であること
6. 選択したEntityのtypeのidが表示されること

#### Wキー

1. Termモードにする
2. Entityを選択する
3. `W`キーを押す
4. 編集ダイアログが開くこと

### Relationモード

1. Relationモードにする
2. Relationを選択する
3. `W`キーを押す
4. 編集ダイアログが開くこと
5. 選択したRelationのtypeのidが表示されること

### 編集確定

#### OKボタン

1. Termモードにする
2. Entityを選択する
3. `W`キーを押す
4. 編集ダイアログが開くこと
5. 文字を変更する
6. `OK`ボタンを押す
7. Entityのidが変わること

#### Enterキー

1. Termモードにする
2. Entityを選択する
3. `W`キーを押す
4. 編集ダイアログが開くこと
5. 文字を変更する
6. `Enter`キーを押す
7. Entityのidが変わること

### 編集キャンセル

#### 閉じるボタン

1. Termモードにする
2. Entityを選択する
3. `W`キーを押す
4. 編集ダイアログが開くこと
5. 文字を変更する
6. `X`ボタンを押す
7. Entityのidが変わらないこと

#### Escキー

1. Termモードにする
2. Entityを選択する
3. `W`キーを押す
4. 編集ダイアログが開くこと
5. 文字を変更する
6. `Esc`キーを押す
7. Entityのidが変わらないこと

### 複数Entity選択時は元の文字列は表示されない

#### 背景

1. どの要素のtypeを表示すればいいのかわからないので

#### -- 手段 --

1. Termモードにする
2. 複数Entityを選択する
3. typeを編集する
4. 空文字が表示されること
5. Relationモードにする
6. 複数Relationを選択する
7. typeを編集する
8. 空文字が表示されること

### 編集後も選択状態を保持

1. Simpleモードにする
2. typeを選択する
3. typeを編集する
4. type編集後もラベルが選択されていること
