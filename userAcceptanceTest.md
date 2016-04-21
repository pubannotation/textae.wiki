# 受け入れテスト
共通確認項目
- ブラウザの開発ツールを起動して実行して、エラーが出ないこと

## Spanを選んで上キーを押すと表示順で一番上のtypeを選択
1. Spanを作る
2. Spanに`Protein`を追加する
3. Spanに`Gene_expression`を追加する
4. `Protein`を`Regulation`に変更する
5. labelが`Gene_expression`, `Regulation`の順に並ぶこと
6. Spanを選択する
7. `上キー`を押す
8. `Gene_expression`が選択されること

## 選択時の見た目の変化
1. Entityを選択すると
  1. Modificationが太字になる
  2. Entity自信は真ん中が黄色になる

2. TermモードでEntityを選択するとcontrolバーのアイコンが有効になる
  1. label変更
  2. label入力
  3. negation
  4. speculation
  5. delete
  6. copy

3. RelationモードでRelationを選択すると
  1. Modificationが太字になる
  2. Relationは線が太くなる、矢印が大きくなる、ラベルが太字になる
  3. Relationを選択したときに、speculationが隠れないこと
  4. controlバーのアイコンが有効になる
    1. label変更
    2. label入力
    3. negation
    4. speculation
    5. delete

## Spanは必ずEntityを持つ
### Entityを自動作成
#### 背景
1. 4.1.8でEntityにつけるidのprefixを`E`から`T`に変えました。

#### -- 手段 --
1. Termモードにする
2. Spanを作成する
3. defaultのtypeのEntityができること
4. Entityのidが`T`で始まること

## 上キーでSpanとEntityの選択を切り替える
1. Spanを選択する
2. `上キー`を押す
3. Spanの一番先頭のtypeのlabelが選択されること
4. 複数Entityがあるtypeのlabelを選択する
5. `上キー`を押す
6. typeの一番先頭のEntityが選択されること

## shiftを押してSpanを選択
### 背景
1. Spanのidを文字列順ソートして、正しい並び順を取得できなかったことがあります

### -- 手段 --
1. idが100を跨いぐSpanを含む範囲を、後ろから選択する
2. 範囲内のSpanを全て選択できること

## shiftでSpanを選んで編集
### コピー
1. shiftで複数のSpanをえらぶ
2. コピーする
3. 貼り付けする
4. 選択してるSpanの全てのEntityがコピーされること

### 削除
1. shiftで複数のSpanをえらぶ
2. 削除する
3. 貼り付けする
4. 選択してるSpanが全て削除されること

## 下キーでSpanとEntityの選択を切り替える
1. 複数Entityがあるtypeの一つのEntityを選択する
2. `下キー`を押す
3. typeのlabelが選択されること
4. 複数Entityがあるtypeのlabelを選択する
5. `下キー`を押す
6. typeのSpanが選択されること

## Relationの作成
### ctrl
1. Relationモードにする
2. ctrlを押しながらRelationを作る
3. 選んでいたEntityと作ったRelationが選択される

### shift
1. Relationモードにする
2. shiftを押しながらRelationを作る
3. あとに選んだEntityと作ったRelationが選択される

## エディタを選択解除してもSpanとEntityとRelationは選択解除しない
1. 4.4.0の開発中に、エディタのfocus out時に、要素の選択解除をしたら、Entityクリック時にEntityが選択できなくなりました
2. イベントの発生順序がmouse up, focus out, focus inのため、Entity選択後に、選択解除されます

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

## 起動直後
### 背景
1. `4.4.0`からデフォルト文字列を表示します。
2. annotationがない場合も、エディタはサイズがありクリックできます。
3. 起動時に一番上のエディタを選択する機能を消します。

### -- 手段 --
1. エディタが選択されていないこと（背景色が白い）
2. エディタをクリック
3. エディタが選択されること（背景色がベージュ）

## typeのconfigのundo/redo
### 背景
- オートコンプリートで選択したtypeをconfigに保存します
- undo/redoが可能です

### Entity 追加
1. Termモードにする
2. Entityを選択する
3. `Change Label[W]`ボタンを押す
4. 既存のidを消す
5. `pa`を入力
6. `parent@http://dbpedia.org/ontology/parent`を選択する
7. `OK`ボタンを押す
8. `Select Label [Q]`ボタンをクリックする
9. パレットに`http://dbpedia.org/ontology/parent`があること
10. `http://dbpedia.org/ontology/parent`のラベルが`parent`であること
11. `Unod [Z]`ボタンをクリックする
12. Entityのラベルが変更前に戻ること
13. `Select Label [Q]`ボタンをクリックする
14. パレットに`http://dbpedia.org/ontology/parent`があること
15. `http://dbpedia.org/ontology/parent`のラベルが空であること

### Relation 追加
1. Termモードにする
2. Relationを選択する
3. `Change Label[W]`ボタンを押す
4. 既存のidを消す
5. `pa`を入力
6. `parent@http://dbpedia.org/ontology/parent`を選択する
7. `OK`ボタンを押す
8. `Select Label [Q]`ボタンをクリックする
9. パレットに`http://dbpedia.org/ontology/parent`があること
10. `http://dbpedia.org/ontology/parent`のラベルが`parent`であること
11. `Unod [Z]`ボタンをクリックする
12. Relationのラベルが変更前に戻ること
13. `Select Label [Q]`ボタンをクリックする
14. パレットに`http://dbpedia.org/ontology/parent`がないこと

## undo
### タイプ変更
- タイプを変更する
  1. Entity
  2. Relation

- 戻す
1. 選択されないこと

## Modification
### 見た目
1. Entityにnegationだけならx
2. Entityにspeculationだけなら?
3. Entityにnegationてspeculationがついたらxの上に?

### ボタン
1. 選択したEntity/Relationが全てnegation/speculationを持つと押下状態になる

### 編集
1. Entity/Relationを選択し
2. negation/speculationボタンを押下状態にするとx/?がつく
3. negation/speculationボタンを押下状態を解除するとx/?が外れる

### revert
1. RelationモードでEntityのModification編集を戻す
2. RelationモードでRelationのModification編集を戻す

## コピーしたEntityを削除してから貼付ける
1. Entityを選択する
2. コピーする
3. 削除する
4. 別のSpanを選択する
5. 貼付ける

## 重複してコピーしない
1. SpanとそのEntityを選択してコピーする
2. 貼付けたときに重複しないこと

## ホバー
### 連動
1. EntityをホバーするとRelationも強調する
2. RelationのラベルをホバーするとRelationも強調する

### 見た目の変化
1. ホバーするとModificationにシャドウ
  1. Entity自身にもシャドウ
  2. Relationはラベルのテキストにもシャドウ

## 新しく作ったRelationをラベルを使って複数選択
1. 新規にRelationを作る
2. 他のRelationを選択
3. Ctrlを押しながら新しく作ったRelationのラベルをクリック
4. 両方のRelationが選択されること

## annotationなし
### 背景
1. 開発中はannotationなしで開きません。エラーの見落としが多いです。
2. `4.4.0`から、annotationがない時はデフォルト文字列を表示します。

### -- 手段 --
#### Viewモード
1. `http://localhost:8000/dev/development.html?config=1_config.json&mode=View` を開く
2. エディタ中に`Currently, the document is empty. Use the "import" button or press the key "i" to open a document with annotation.`が表示されること
- controlバーのアイコンが有効になる
  1. Import
  2. Help

- エディタをクリックする
3. controlバーのアイコンが有効になる
  1. View Mode
  2. Term Edit Mode
  3. Relation Edit Mode
  4. Simple View
  5. Setting

#### Editモード
1. `http://localhost:8000/dev/development.html?config=1_config.json` を開く
2. エディタ中に`Currently, the document is empty. Use the "import" button or press the key "i" to open a document with annotation.`が表示されること
- controlバーのアイコンが有効になる
  1. Import
  2. Help

- エディタをクリックする
3. controlバーのアイコンが有効になる
  1. View Mode
  2. Term Edit Mode
  3. Relation Edit Mode
  4. Simple View
  5. Adjust LineHeight
  6. Auto replicate
  7. Boundary Detection
  8. Setting

#### distribution版
1. `open "http://localhost:8000/dist/demo/bionlp-st-ge/demo-empty.html"`
2. エディタ中に`Currently, the document is empty. Use the "import" button or press the key "i" to open a document with annotation.`が表示されること
- controlバーのアイコンが有効になる
  1. Import
  2. Help

- エディタをクリックする
- controlバーのアイコンが有効になる
  1. View Mode
  2. Term Edit Mode
  3. Relation Edit Mode
  4. Simple View
  5. Setting

- editモードの場合は次のアイコンも有効になる
  1. Auto replicate
  2. Boundary Detection
  3. Adjust LineHeight
