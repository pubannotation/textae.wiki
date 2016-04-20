# 受け入れテスト
共通確認項目
- ブラウザの開発ツールを起動して実行して、エラーが出ないこと

## undo
### タイプ変更
1. タイプを変更する
  1. Entity
  2. Relation

2. 戻す
3. 選択されないこと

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

#### distribution版
1. `open "http://localhost:8000/dist/demo/bionlp-st-ge/demo-empty.html"`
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

6. editモードの場合は次のアイコンも有効になる
  1. Auto replicate
  2. Boundary Detection
  3. Adjust LineHeight

## Termモード
### 背景
1. 4.1.18でtextをRelationより前に表示するようにしました。

### -- 手段 --
1. 編集モードで開く
2. Termボタンをおして(Simpleボタンは押し下げない)、Termモードに切り替える
3. textがRelationとRelationのラベルの手前に表示されること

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
14. パレットに`http://dbpedia.org/ontology/parent`がないこと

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
14. パレットに`http://dbpedia.org/ontology/parent`があること
15. `http://dbpedia.org/ontology/parent`のラベルが空であること

## 行の高さのスタイル指定
### ステータスバーにline-heightが反映されない
#### 背景
1. 4.4.2でtextae-editorに`line-height`指定したときに、ステータスバーに継承されデザインが崩れました。

#### -- 手段 --
1. editor1のステータスバーの文字が隠れていないこと

### パレットにline-heightが反映されない
#### 背景
1. 4.4.2でtextae-editorに`line-height`指定したときにパレットに継承されデザインが崩れました。

#### -- 手段 --
1. パレットを開く
1. 行の`height`がデフォルト値(Chromeでは11px、Firefoxの日本語版では14px、Firefoxの英語版では12.6px、Safariで12px)であること

### 他のdivに影響を与えない
#### 背景
1. `text-editor`に`line-height`を指定すると`text-editor__Entity-pane`に継承されます
2. `text-editor`の`line-height`を48px以上にするとSpanを覆います
3. Spanが選択できません
4. 4.1.13で`text-editor__Entity-pane`の`line-height`の初期値を`normal`にしました。

#### -- 手段 --
1. editor2に新しいEntityを追加する
2. Termモードに切り替える
3. Spanを選択できること

### line-heightを指定しない時の最低値は41px
#### 背景
1. 4.1.12でtextae-editorの`line-height`スタイルで、デフォルトの行の高さを指定できるようになりました。
2. 4.4.2でFirefoxでも、最低値が守られるようになりました。

#### -- 手段 --
1. editor2の`textae-editor__body__text-box`の`line-height`が48pxであること
2. editor3の`textae-editor__body__text-box`の`line-height`が41pxであること
3. editor3でSpanを複数行に作ると、EntityがSpanにかぶさらないこと
4. editor2でSpanを作って、行の高さを手動調整すると71pxになること
5. editor3でSpanを作って、行の高さを手動調整すると71pxになること

## モード切り替えボタン
### 背景
1. モード切り替えが分かりずらい
2. 4.1.16でモード切り替え用のボタンを追加しました

### Viewボタン
1. Viewモードで開く
2. Viewボタンをが押下状態であること

### モード切り替えシナリオ
1. Termモードになるannotationを編集モードで開く（devではeditor1）
2. Termボタンを押す
3. Termモードに既になっていて、変わらないこと
4. Viewボタンを押す
5. Readonly-Termモードになること
6. Termボタンを押す
7. Termモードになること
8. Relationボタンを押す
9. Relationモードになること
10. Simpleボタンが無効になること
11. Viewボタンを押す
12. Readonly-Termモードになること
13. Relationボタンを押す
14. Relationモードになること
15. Termボタンを押す
16. Termモードになること
17. Simpleボタンを押す
18. Simpleモードになること
19. Viewボタンを押す
20. Readonly-Simpleモードになること
21. Termボタンを押す
22. Simpleモードになること
23. Relationボタンを押す
24. Relationモードになること
25. Viewボタンを押す
26. Readonly-Termモードになること
27. Simpleボタンを押す
28. View-Simpleモードになること

### Viewモードにすると`Upload`ボタンが無効になる
1. 編集モードで開く
2. `invalid.json`を開く
3. 不正なデータを検出してダイアログを表示すること
4. `Upload`ボタンが有効になること
5. `View Mode`ボタンを押す
6. `Upload`ボタンが無効になること

## ブラウザ対応
1. Safariで  [http://localhost:8000/dev/development.html?config=1_config.json&target=1_annotations.json](http://localhost:8000/dev/development.html?config=1_config.json&target=1_annotations.json) を開く
2. Firefox
3. [http://localhost:8000/dev/development.html?config=1_config.json&target=1_annotations.json](http://localhost:8000/dev/development.html?config=1_config.json&target=1_annotations.json) で開く

## type編集時のオートコンプリート
### 背景
- 4.3.0でオートコンプリートを導入
- ラベルでconfigとsource serverを検索します
