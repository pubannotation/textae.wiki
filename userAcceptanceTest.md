# 受け入れテスト

共通確認項目
- ブラウザの開発ツールを起動して実行して、エラーが出ないこと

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

## Spanを選んで上キーを押すと表示順で一番上のtypeを選択
1. Spanを作る
1. Spanに`Protein`を追加する
1. Spanに`Gene_expression`を追加する
1. `Protein`を`Regulation`に変更する
1. labelが`Gene_expression`, `Regulation`の順に並ぶこと
1. Spanを選択する
1. `上キー`を押す
1. `Gene_expression`が選択されること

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
