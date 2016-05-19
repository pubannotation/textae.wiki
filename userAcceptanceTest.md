# 受け入れテスト

共通確認項目

- ブラウザの開発ツールを起動して実行して、エラーが出ないこと

## DOMのidから`:`または`.`を削除

### 背景

1. annotation.jsonのidからEntityのDOMのidを生成している
2. idに`:`または`.`が含まれていると、擬似クラス、クラスセレクタと見なされidとして指定できなくなる
3. 4.1.14で対応しました。
4. DOMのidからidの`:`または`.`を削除します。

### -- 手段 --

1. Editor1で1_annotations.jsonを読みこむ
2. `null`のEntityをクリックできること
3. `null`のEntityのidが`editor0__EE1ab`であること
4. `null`のEntityのtitleが`E1:a:b`であること
5. `parent`のEntityをクリックできること
6. `parent`のEntityのidが`editor0__ET1ab`であること
7. `parent`のEntityのtitleが`T1.a.b`であること

## annotationなし

### 背景

1. 開発中はannotationなしで開きません。エラーの見落としが多いです。
2. `4.4.0`から、annotationがない時はデフォルト文字列を表示します。

### -- 手段 --

#### Viewモード

1. `http://localhost:8000/dist/demo/bionlp-st-ge/demo-empty.html` を開く
2. エディタ中に`Currently, the document is empty. Use the "import" button or press the key "i" to open a document with annotation.`が表示されること
3. コントロールバーのアイコンが有効になる

  1. Import
  1. View Mode
  2. Term Edit Mode
  3. Relation Edit Mode
  4. Simple View
  5. Setting
  2. Help

4. `View Mode`ボタンが押下状態であること
4. `Simple View`ボタンが押下状態であること

## 左右キーで端っこより先に選択を変更できない

### Termモード

1. 先頭のSpanを選択する
2. `左キー`を押す
3. 選択するSpanが変わらないこと
4. 先頭のEntityを選択する
5. `左キー`を押す
6. 選択するEntityが変わらないこと
7. 最後のSpanを選択する
8. `右キー`を押す
9. 選択するSpanが変わらないこと
10. 最後のEntityを選択する
11. `右キー`を押す
12. 選択するEntityが変わらないこと

### Simpleモード

1. 先頭のSpanを選択する
2. `左キー`を押す
3. 選択するSpanが変わらないこと
4. 先頭のEntity labelを選択する
5. `左キー`を押す
6. 選択するEntity labelが変わらないこと
7. 最後のSpanを選択する
8. `右キー`を押す
9. 選択するSpanが変わらないこと
10. 最後のEntity labelを選択する
11. `右キー`を押す
12. 選択するEntityが変わらないこと

### Relationモード

1. 先頭のEntityを選択する
2. `左キー`を押す
3. 選択するEntityが変わらないこと
4. 最後のEntityを選択する
5. `右キー`を押す
6. 選択するEntityが変わらないこと

## 左右キーに連動してスクロールすること

### Span

1. Spanを選択する
2. `左キー`を何回も押して、表示領域外のSpanを選択する
3. 選択したSpanが表示される位置に表示されること
4. `右キー`を何回も押して、表示領域外のSpanを選択する
5. 選択したSpanが表示される位置に表示されること

### TermモードのEntity

1. Termモードにする
2. Entityを選択する
3. `左キー`を何回も押して、表示領域外のEntityを選択する
4. 選択したEntityが表示される位置に表示されること
5. `右キー`を何回も押して、表示領域外のEntityを選択する
6. 選択したEntityが表示される位置に表示されること

### SimpleモードのEntity

#### 背景

1. SimpleモードではEntityが非表示のためfocusが当たらない
2. Entityを選んだ時はlabelをfocusを当てて対応した

#### 手段

1. Simpleモードにする
2. Entityを選択する
3. `左キー`を何回も押して、表示領域外のEntityを選択する
4. 選択したEntityが表示される位置に表示されること
5. `右キー`を何回も押して、表示領域外のEntityを選択する
6. 選択したEntityが表示される位置に表示されること

## Entityが無いSpanは削除する

### 背景

1. Entityを一つずつ消して行く場合は正常に動いていました
2. Entityを複数選択してまとめて消してSpanのEntityがなくなったときに、Spanが残るバグがありました。
3. 4.1.8で対応しました
4. 4.2.1の開発中に、Span削除時にunfocusするためのdomが取得できずにエラーが起きました

### -- 手段 --

1. Spanに複数のEntityを作る
2. Spanを選択解除する
3. すべてのEntityを選択し、削除
4. Spanが削除されること

## 読み込み

### openボタン制御

1. URLが空の時はOKボタンは無効
2. Localのファイルが選択されていない時はOKボタンは無効

## Spanを作成して戻す

### 背景

1. UNDO時のrevert処理をfactory（モジュール外に公開する参照用オブジェクト）から取得していました
2. 削除処理を変更するとrevert処理にまで影響が出ていました
3. revert処理は個々のcommandの情報だけで作れる
4. 4.1.8でfactoryを参照せずにロジカルに生成するようにしました
5. 4.2.1の開発中に、Span削除時にunfocusするためのdomが取得できずにエラーが起きました

### -- 手段 --

1. Spanを作る
2. 戻す

## 左右キーで選択Spanを変更

1. Spanを選択する
2. `左キー`を押す
3. 左隣のSpanが選択されること
4. `右キー`を押す
5. 右隣のSpanが選択されること

## 行の高さ調整アイコン

### 背景

1. 4.1.12で行の高さ調整アイコンを追加しました。
2. 4.1.16の開発中にモジュール読み込み構文の修正漏れでエラーを起こしていました。

### -- 手段 --

1. もっとも高いGridを削除する
2. リフレッシュアイコンをクリックする
3. 高さが調整されること
4. もっとも高いGridより高いGridを作る
5. リフレッシュアイコンをクリックする
6. 高さが調整されること

## 非multi trackファイル読み込み

### 背景

1. 非multi tracksでもtrack idを表示しようとして、取得できずundefinedを表示していました。

### -- 手段 --

1. Editモードにする
2. 通常のjsonを読み込む(1_annotations.json)
3. トーストが表示されないこと
4. Relationに`undefined`が表示されないこと(idとtypeを表示)

## Firefox用

### 背景

1. Firefoxでは大量のSpanからoffsetTop/offsetLeftを取得すると意図しない値が取れることがあります
2. 代わりにgetBoundingClientRect()を使います

### -- 手段 --

1. Multi tracks
2. <http://pubannotation.org/docs/sourcedb/PMC/sourceid/1315279/divs/10/annotations.json>
3. Gridの位置がずれないこと

## 別のannotatianを開いて高さが再計算されること

### 背景

1. annotationによって行数が変わるので高さを再計算しなくてはいけません。

### -- 手段 --

1. 1_annotations.jsonを開く
2. multi_tracks.jsonを開く
3. 高さが再計算されること
4. 下側の隙間が狭いこと

## line-height変更

### 背景

1. 4.1.8でtext−boxの下の隙間を小さくした
2. 4.1.16の開発中にモジュール読み込み構文の修正漏れでエラーを起こしていました。

### -- 手段 --

1. Setingダイアログを開く
2. line-heightを変更する
3. 高さが再計算されること
4. 下側の隙間が狭いこと

## ファイル読み込み時の認証情報入力

### 背景

1. 4.1.19からBasic認証付きのanntation.jsonの読み込みに対応しました。

### -- 手段 --

1. <http://127.0.0.1:8000/dev/private.json> を読み込む
2. 認証ダイアログが開くこと
3. ユーザーに`Jin-Dong Kim`、パスワードに`passpass`を設定してログインボタンを押す
4. annotations.jsonを読み込めること
5. 一度認証に成功するとブラウザがユーザーとパスワードを記憶します。もう一度試す場合はブラウザを再起動すること

## Spanを削除して左右キー選択を変更

### 背景

1. 4.2.1の開発中に判明。Span削除時にSpanTreeを更新しておらず、
2. 左右Spanが削除後のSpanを参照していた。

### -- 手段 --

1. Spanを選択する
2. `Dキー`を押す
3. 選択したSpanが削除されること
4. 削除したSpanの左隣のSpanを選択する
5. `右キー`を押す
6. 右隣のSpanが選択されること

## inline annotationのコントロールバーが初期化されること
1. Editor5を選択する
5. コントロールバーのアイコンが有効になる

  1. View Mode
  2. Term Edit Mode
  3. Relation Edit Mode
  4. Simple View
  5. Setting

## 外部JavaScriptでエディタを初期フォーカスできること

1. <http://localhost:8000/dist/textae.html?mode=edit&source=%2Fdev%2F1_annotations.json> を開く
2. Editor1が選択されていること（背景色がベージュ）

## 外部JavaScriptでURLパラメータから属性に設定した値が反映されること

### 背景

1. 4.5.0でURLパラメータを読むのをやめました
2. 外部のJavaScriptでtextae-editorに設定した属性は読みます

### -- 手段 --

1. <http://localhost:8000/dist/textae.html?mode=edit&source=%2Fdev%2F1_annotations.json> を開く
2. 1_annotationsが表示されること
3. Editor1を選択する
4. Editモードであること

## multi tracks

### Viewモード

#### 背景

1. 4.1.13からViewモードでは、トーストを表示しません。
2. 4.1.13からViewモードでは、`Upload`ボタンを有効にしません。

#### -- 手段 --

1. Editor4で`multi_tracks.json`を開く
2. 読み込んだ時にトーストが表示されないこと
3. `Upload`ボタンが無効なこと

### Editモード

#### 背景

1. multi tracksでもjson上のannotation.textの位置は変わりません。
2. JSON validatorの導入時にannotation.textをtrack内から取ろうとするバグがありました。
3. 4.1.10でalertからトーストに表示方法を変更しました

#### -- 手段 --

1. multi_tracks.jsonが読み込めること
2. 読み込んだ時にトーストが表示されること
3. 文面は`track annotations have been merged to root annotations.`
4. Relationにtrack idが表示されること
5. `Upload`ボタンが有効なこと

## Entityを作成すると自動選択

### 背景

1. 新規EntityのIDをanntotian.jsonのdennotationのidから連番で降っています
2. TではじまるIDを生成したIDとして扱っていました
3. annotation.jsonにidがTではじまって数字以外を含むdennotation（たとえばT1.a.b）を入れると新規IDが常にTNaNになります
4. Entityを何個作ってもTNaNが振られます
5. 作成後IDでDOMを選択する際に、最初の一個が選択されます
6. 4.1.14で対応しました
7. 生成したIDをT数字のみに制限しました

### -- 手段 --

1. Editモードで実施
2. Spanを作る
3. Entityを追加する
4. 二つの作ったEntityが選択されること
5. Spanを作る
6. 後に作ったSpanのEntityだけが選択されること(前に作ったSpanのEntityが選択されないこと)

## 読み込み失敗メッセージ

### 背景

1. 読み込み失敗時のメッセージが素っ気なかった
2. 4.1.12から優しくなりました

### -- 手段 --

1. 存在しないファイルを読み込む
2. 赤いトーストが表示されること
3. `Could not load the target.`が表示されること

## spanの耳をひっぱてちぢめる

### 背景

1. パラグラフの端にあるspanをパラグラフの外から縮められません
2. 4.4.0から、spanの端からspanの内側へテキストを選択した時に、spanを縮めます

### 一番先頭のspanを左からちぢめる

1. Termモードにする
2. 一番先頭の単語を含む複数語をspanにする
3. 作ったspanを左からちぢめる

### 一番最後のspanを右からちぢめる

1. Termモードにする
2. 一番最後のピリオドを含む複数語をspanにする
3. 作ったspanを右からちぢめる

### span選択時は選択しているspanを縮める

1. Termモードにする
2. 親子spanを作る
3. 親spanを選択する
4. 子spanの端をマウスダウン、子spanの途中でマウスアップ
5. 親spanが縮まること

### 端の単語をダブルクリックするとspanが縮まる

1. Termモードにする
2. 複数語をspanにする
3. 左端の単語をダブルクリックする
4. ダブルクリックした単語分、spanが短くなること
