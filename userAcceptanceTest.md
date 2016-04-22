# 受け入れテスト
共通確認項目
- ブラウザの開発ツールを起動して実行して、エラーが出ないこと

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

## annotation.json以外のファイルを読み込んだらエラーメッセージを表示する
### 背景
1. コンソールにエラーを表示して、ぐるぐるが出たままでした。
2. 継続して使うことができませんでした。
3. 4.4.3で導入

### -- 手段 --
1. 読込みダイアログを表示
1. URLに`development.html`を入力
1. `Open`ボタンをクリック
2. 赤いトーストが表示されること
3. `This is not a json file of anntations.`が表示されること

## 選択時の見た目の変化
### Entity自身
1. Entityを選択する
2. Entityの真ん中が黄色になること

### コントロールバー
1. Termモードにする
2. Entityを選択する
3. コントロールバーの`label変更`アイコンが有効になること
4. コントロールバーの`label入力`アイコンが有効になること
5. コントロールバーの`negation`アイコンが有効になること
6. コントロールバーの`speculation`アイコンが有効になること
7. コントロールバーの`delete`アイコンが有効になること
8. コントロールバーの`copy`アイコンが有効になること

### Relation
1. Relationモードにする
2. Relationを選択する
3. Modificationが太字になること
4. Relationは線が太くなる、矢印が大きくなる、ラベルが太字になること
5. Relationを選択したときに、speculationが隠れないこと
6. コントロールバーの`label変更`アイコンが有効になること
7. コントロールバーの`label入力`アイコンが有効になること
8. コントロールバーの`negation`アイコンが有効になること
9. コントロールバーの`speculation`アイコンが有効になること
10. コントロールバーの`delete`アイコンが有効になること

## Spanを選んで上キーを押すと表示順で一番上のtypeを選択
1. Spanを作る
2. Spanに`Protein`を追加する
3. Spanに`Gene_expression`を追加する
4. `Protein`を`Regulation`に変更する
5. labelが`Gene_expression`, `Regulation`の順に並ぶこと
6. Spanを選択する
7. `上キー`を押す
8. `Gene_expression`が選択されること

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
