# 受け入れテスト

共通確認項目

1.  ブラウザの開発ツールを起動して実行して、エラーが出ないこと

## Type定義の編集

### 背景

1.  5.0.0でTypeの編集機能にラベル変更とカラー変更を追加しました

### config上にType定義がないTypeの編集

#### 背景

1.  パレットにはconfig上にType定義がなくても、インスタンスのTypeを表示します
2.  ユーザーの操作としては、既存のType定義の編集にみえますが、TypeDefinition上は新しいType定義の追加操作です
3.  これを勘違いして常に既存Type定義の編集として実装し、エラーが起きていました

#### -- 手段 ---

1.  Editor1を選択
2.  Termモードにする
3.  `Select Label [Q]`ボタンをクリックする
4.  `http://exapmle.com/first-directory/last-directory/`を編集する
5.  `OK`ボタンを押下した時にエラーが起きないこと

### オートコンプリートからTypeを追加更新したときのundo

#### 背景

1.  オートコンプリートで選択したTypeをconfigに保存します
2.  undo/redoが可能です

#### EntityのTypeを追加

1.  Editor1を選択
2.  Termモードにする
3.  `Select Label [Q]`ボタンをクリックする
4.  パレットに`http://dbpedia.org/ontology/parent`があること
5.  `http://dbpedia.org/ontology/parent`のラベルが空であること
6.  Entityを選択する
7.  `Change Label[W]`ボタンを押す
8.  `par`を入力
9.  `parent@http://dbpedia.org/ontology/parent`を選択する
10. `OK`ボタンを押す
11. `Select Label [Q]`ボタンをクリックする
12. パレットに`http://dbpedia.org/ontology/parent`があること
13. `http://dbpedia.org/ontology/parent`のラベルが`parent`であること
14. パレットの`Upload`ボタンに星マークがつくこと
15. `Undo [Z]`ボタンをクリックする
16. Entityのラベルが変更前に戻ること
17. `Select Label [Q]`ボタンをクリックする
18. パレットに`http://dbpedia.org/ontology/parent`があること
19. `http://dbpedia.org/ontology/parent`のラベルが空であること
20. `Upload`ボタンの星マークが消えること

#### RelationのTypeを追加

1.  Editor1を選択
2.  Termモードにする
3.  `Select Label [Q]`ボタンをクリックする
4.  パレットに`http://dbpedia.org/ontology/parent`がないこと
5.  Relationを選択する
6.  `Change Label[W]`ボタンを押す
7.  `par`を入力
8.  `parent@http://dbpedia.org/ontology/parent`を選択する
9.  `OK`ボタンを押す
10. `Select Label [Q]`ボタンをクリックする
11. パレットに`http://dbpedia.org/ontology/parent`があること
12. `http://dbpedia.org/ontology/parent`のラベルが`parent`であること
13. パレットの`Upload`ボタンに星マークがつくこと
14. `Undo [Z]`ボタンをクリックする
15. Relationのラベルが変更前に戻ること
16. `Select Label [Q]`ボタンをクリックする
17. パレットに`http://dbpedia.org/ontology/parent`がないこと
18. `Upload`ボタンの星マークが消えること

### EntityのTypeを追加

1.  Termモードにする
2.  `Select Label [Q]`ボタンをクリックする
3.  `Add new type`ボタンをクリックする
4.  `Id`欄を入力する
5.  `Label`欄を入力する
6.  `Color`欄を変更する
7.  `Default Type`を選択する
8.  `OK`ボタンを押す
9.  パレットの`Upload`ボタンに星マークがつくこと
10. パレットに追加したTypeが表示されること
11. Typeの使用数が0であること
12. 削除ボタンが有効であること
13. 新しくSpanを作る
14. Entityのラベルが`Label`欄の文字列になること
15. すべてもどす
16. 追加したTypeが消えること
17. `Upload`ボタンの星マークが消えること

### EntityのTypeを変更

1.  Termモードにする
2.  `Select Label [Q]`ボタンをクリックする
3.  `Edit this type`ボタンをクリックする
4.  `Id`欄を変更する
5.  `Label`欄を変更する
6.  `Color`欄を変更する
7.  `Default Type`を選択する
8.  `OK`ボタンを押す
9.  パレットの`Upload`ボタンに星マークがつくこと
10. コントロールバーの`Upload`ボタンに星マークがつくこと
11. Entityのラベルが`Label`欄の文字列になること
12. 新しくSpanを作る
13. Entityのラベルが`Label`欄の文字列になること
14. すべてもどす
15. 変更したTypeがもとにもどること
16. パレットの`Upload`ボタンの星マークが消えること

### EntityのTypeを削除

1.  Termモードにする
2.  `Select Label [Q]`ボタンをクリックする
3.  `Remove this type`ボタンをクリックする
4.  Typeが行ごと消えること
5.  パレットの`Upload`ボタンに星マークがつくこと
6.  コントロールバーの`Upload`ボタンに星マークがつかないこと
7.  すべてもどす
8.  変更したTypeがもとにもどること
9.  パレットの`Upload`ボタンの星マークが消えること

### RelationのTypeを追加

1.  Relationモードにする
2.  `Select Label [Q]`ボタンをクリックする
3.  `Add new type`ボタンをクリックする
4.  `Id`欄を入力する
5.  `Label`欄を入力する
6.  `Color`欄を変更する
7.  `Default Type`を選択する
8.  `OK`ボタンを押す
9.  パレットの`Upload`ボタンに星マークがつくこと
10. パレットに追加したTypeが表示されること
11. Typeの使用数が0であること
12. 削除ボタンが有効であること
13. 新しくRelationを作る
14. RelationのラベルがRelation IDと`Id`欄の文字列になること
15. すべてもどす
16. 追加したTypeが消えること
17. `Upload`ボタンの星マークが消えること

### RelationのTypeを変更

1.  Relationモードにする
2.  `Select Label [Q]`ボタンをクリックする
3.  `Edit this type`ボタンをクリックする
4.  `Id`欄を変更する
5.  `Label`欄を変更する
6.  `Color`欄を変更する
7.  `Default Type`を選択する
8.  `OK`ボタンを押す
9.  パレットの`Upload`ボタンに星マークがつくこと
10. コントロールバーの`Upload`ボタンに星マークがつくこと
11. RelationのラベルがRelation IDと`Id`欄の文字列になること
12. 新しくRelationを作る
13. RelationのラベルがRelation IDと`Id`欄の文字列になること
14. すべてもどす
15. 変更したTypeがもとにもどること
16. パレットの`Upload`ボタンの星マークが消えること

### RelationのTypeを削除

1.  Relationモードにする
2.  `Select Label [Q]`ボタンをクリックする
3.  `Add new type`ボタンをクリックする
4.  `Id`欄を入力する
5.  `Label`欄を入力する
6.  `Color`欄を変更する
7.  `Default Type`を選択する
8.  `OK`ボタンを押す
9.  追加したTypeの`Remove this type`ボタンをクリックする
10. Typeが行ごと消えること
11. すべてもどす

## ファイル読み込み時の認証情報入力

### 背景

1.  4.1.19からBasic認証付きのanntation.jsonの読み込みに対応しました。

### -- 手段 --

1.  <http://127.0.0.1:8000/dev/private.json> を読み込む
2.  認証ダイアログが開くこと
3.  ユーザーに`Jin-Dong Kim`、パスワードに`passpass`を設定してログインボタンを押す
4.  annotations.jsonを読み込めること
5.  一度認証に成功するとブラウザがユーザーとパスワードを記憶します。もう一度試す場合はブラウザを再起動すること

## Firefox用

### パレットのアイコン

#### 背景

1.  5.0.0でType定義の編集機能を追加しました
2.  編集機能用のアイコンのボタンのデフォルトスタイルが、Firefoxで異なるため、パレットのレイアウトが崩れていました。

#### -- 手段 --

1.  Editor1を選択
2.  Termモードにする
3.  `Select Label [Q]`ボタンをクリックする
4.  パレットの操作アイコンが1行で表示されること

### コンテキストメニュー

#### 背景

1.  5.0.0の開発中にFirefoxで、マウスの右ボタンを押下するとコンテキストメニューが開き、放すと閉じるバグがありました。
2.  Firefoxではマウスの右クリックでclickイベントが発火します。
3.  MouseEventのFirefoxの独自プロパティ`which`を使って、クリックしたボタンを判別し、右クリックの時はコンテキストメニューを閉じません。

#### -- 手段 --

1.  FirefoxでEditorを開く
2.  マウスの右ボタンを押下する
3.  コンテキストメニューが表示されること
4.  マウスの右ボタンを放す
5.  コンテキストメニューが表示されたままであること

### Gridの位置

#### 背景

1.  Firefoxでは大量のSpanからoffsetTop/offsetLeftを取得すると意図しない値が取れることがあります
2.  代わりにgetBoundingClientRect()を使います

#### -- 手段 --

1.  Multi tracks
2.  <http://pubannotation.org/docs/sourcedb/PMC/sourceid/1315279/divs/10/annotations.json>
3.  Gridの位置がずれないこと

* * *

## ラベル編集時にオートコンプリートを表示して、ダイアログをクリックすると、次からオートコンプリートがダイアログの下に表示されないこと

#### 背景

1.  4.4.2で対応
2.  ラベル編集時にオートコンプリートの候補を表示して、ダイアログをクリックしたとき
3.  ダイアログのz-indexがインクリメントされ、オートコンプリートの候補のz-indexより大きくなります
4.  以降、オートコンプリートの候補を表示した際にダイアログの裏に表示されます
5.  5.0.0の開発中に、ことなる再現手順があることを発見しました

#### -- 手段 --

1.  Editor1を選択する
2.  Termモードにする
3.  Entityを選択する
4.  `Change Label[W]`ボタンを押す
5.  既存のidを消す
6.  `par`を入力
7.  候補に`parent@http://dbpedia.org/ontology/parent`が表示されること
8.  編集ダイアログのinput要素をクリックする
9.  候補がダイアログの手前に表示されつづけること

## コピー&ペースト

### 選択してコピーする

1.  Spanを選択してコピーする
2.  Typeを選択してコピーする
3.  Entityを選択してコピーする

### 貼付ける

1.  選択したSpanの全てのEntityとAttributeが、対象Spanに張り付く
2.  選択したTypeの全てのEntityとAttributeが、対象Spanに張り付く
3.  選択した全てのEntityとそのAttribute、対象Spanに張り付く
4.  Relation、Modificationはコピーされない

## オートコンプリートの候補はconfigを優先して表示＠distribute

1.  <http://localhost:8000/dist/demo/bionlp-st-ge/demo-multi.html?autocompletion_ws=%2Fdev%2Fautocomplete&mode=edit> を開く
2.  二つ目のEditorを選択する
3.  Entityを選択する
4.  `Change Label[W]`ボタンを押す
5.  既存のidを消す
6.  `pro`を入力
7.  候補に`production company@http://dbpedia.org/ontology/productionCompany`が表示されること

## 複数Editorを切り替えた時に、オートコンプリートのsourceが切り替わる＠distribute

1.  <http://localhost:8000/dist/demo/bionlp-st-ge/demo-multi.html> を開く
2.  Editor1を選択する
3.  Entityを選択する
4.  `Change Label[W]`ボタンを押す
5.  既存のValueを消す
6.  `pro`を入力
7.  `productionCompany@http://dbpedia.org/ontology/productionCompany`を選択
8.  Entityのラベルが`productionCompany`になること
9.  二つ目のEditorを選択する
10. 1_annotations.jsonを読み込む
11. Entityを選択する
12. `Change Label[W]`ボタンを押す
13. 既存のValueを消す
14. `pro`を入力
15. `production coompany@http://dbpedia.org/ontology/productionCompany`を選択
16. Entityのラベルが`production coompany`になること

## 対象Denotationの削除に連動してAttributeが消えること

### Attributeを持つSpanを消したら、Attributeも消えること

#### 背景

1.  5.0.0の開発中に、Spanを消しても、そのEntityのAttributeがデータ上から消えずのこることがありました。

#### -- 手段 --

1.  Termモードにする
2.  Spanを作る
3.  Entityを2つ作る
4.  Attributeを追加する
5.  Spanを削除する
6.  新しいSpanを作る。Attributeが勝手につかないこと

### Attributeを持つEntityを消したら、Attributeも消えること

#### 背景

1.  5.0.0の開発中に、Entityを消しても、そのAttributeが画面上から消えずのこることがありました。

#### -- 手段 --

1.  Termモードにする
2.  Spanを作る
3.  Entityを2つ作る
4.  Attributeを追加する
5.  先頭のEntityを選択する
6.  削除する
7.  Attributeが削除されること。EntityをホバーしてもAttributeが表示されないこと

## 特定のURLからannotationsファイルを読み込んだときにステータスバーにファイルの絶対パスが表示されること

### 背景

1.  5.0.0の開発中にステータスバーにパスが表示されないURLを発見しました。

### 手段

1.  日本語text(ChromeとSafariでステータスバーの表示がおかしい) <http://pubannotation.org/projects/%E6%96%B0%E7%9D%80%E8%AB%96%E6%96%87%E3%83%AC%E3%83%93%E3%83%A5%E3%83%BC/docs/sourcedb/FirstAuthor/sourceid/10005/divs/0/annotations.json>

## 手動Replicate時に元SpanのTypeのAttributeをコピーすること

### 背景

1.  5.0.0.でAttributeを追加しました。Replicateの対象にしました。

### -- 手段 --

1.  Termモードにする
2.  文字列`suppressor`のSpanにTypeを作る
3.  Attributeを追加する
4.  上記Spanだけを選択する
5.  `Replicate Span annotation [R]`ボタンを押下する
6.  レプリカが作られること
7.  レプリカに、選択していたSpanのTypeのAttributeが作られること

## inlineで連続した空白を含むannotationを開けること

### 背景

1.  inlineのannotationのtextに、連続した空白が含まれていた場合、埋め込んだ時点で、１つの空白にまとめられていた
2.  annotationのtexteに、連続した空白が含まれていた場合、Editor上に表示する文字列ので、１つの空白にまとめられていた
3.  `textae-editor`クラスと、`textae-editor__body__text-box__paragraph-margin`クラスに、`white-space: pre`スタイルを指定が必要
4.  v4.5.7で対応

### -- 手段 --

1.  editor8を開く
2.  `stomach`のSpanがズレていないこと

## config指定

### configなし

1.  空のEditorを開く(<http://localhost:8000/dist/demo/bionlp-st-ge/demo-empty.html>)
2.  configなしのannotationを開く(2_annotation.json)
3.  Termモードにする
4.  Spanを作る
5.  Typeが`something`であること
6.  パレットを開く
7.  Typeが`something`だけであること

### 属性よりannotationファイル内をを優先

1.  configありのEditorを開く(<http://localhost:8000/dist/demo/bionlp-st-ge/demo-cdn.html>)
2.  config入りannotationを指定してEditorをひらく(1_annotations.json)
3.  Termモードにする
4.  Spanを作る
5.  annotation内のconfigが使用され、Proteinがピンクであること

## 意図しないスクロールが起きないこと

### 背景

1.  Editorを選択切り替えの検知にブラウザのfocusイベントを監視し、focusメソッドでfocusイベントを発生させていました
2.  Editorのfocusメソッドを呼ぶと、ブラウザによってEditorがスクロールします（SafariではEditorの最上部がスクロールイン、ChromeではEditorの最下部がスクロールイン）
3.  5.0.0 で、意図しないスクロールを防止するため、Editor選択をブラウザのfocusイベントからEditor内のカスタムイベントに置き換えました

### Editor内のGrid, Relation, Spanをクリックしたときにeditorを選択すること

1.  Editorを選択解除する
2.  Editor内のGridをクリックする
3.  Editorが選択されること
4.  Editorを選択解除する
5.  Editor内のSpanをクリックする
6.  Editorが選択されること
7.  Editorを選択解除する
8.  Editor内のRelationをクリックする
9.  Editorが選択されること

### Gridをクリックして意図しないスクロールしないこと

1.  ChromeまたはSafariでEditorを開く
2.  Editorをスクロールして、上部をスクロールアウトさせること
3.  Gridをクリックする
4.  Editorがスクロールしないこと

### Relationを作成して意図しないスクロールしないこと

1.  ChromeまたはSafariでEditorを開く
2.  Editorをスクロールして、上部をスクロールアウトさせること
3.  Relationを作成する
4.  Editorがスクロールしないこと

## Relationを作った時にEditorが選択解除されない

### 背景

1.  4.4.0からEditorのfocus out時に、Editorを選択解除します
2.  Relationを作った時は、Editorを選択解除されたくないので、focusし直します
3.  5.0.0でEditor選択をfocusイベントから、カスタムイベントに変更しました

### -- 手段 --

1.  Relationボタンを押す
2.  Entityを選択する
3.  異なるEntityを選択する
4.  Relationができること
5.  Editorが選択されていること（背景色がピンク）
