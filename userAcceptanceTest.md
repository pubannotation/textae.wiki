# 受け入れテスト

共通確認項目

1.  ブラウザの開発ツールを起動して実行して、エラーが出ないこと

## Spanを削除して左右キー選択を変更

### 背景

1.  4.2.1の開発中に判明。Span削除時にSpanTreeを更新しておらず、
2.  左右Spanが削除後のSpanを参照していた。

### -- 手段 --

1.  Spanを選択する
2.  `Dキー`を押す
3.  選択したSpanが削除されること
4.  削除したSpanの左隣のSpanを選択する
5.  `右キー`を押す
6.  右隣のSpanが選択されること

## 左右キーで選択Spanを変更

1.  Spanを選択する
2.  `左キー`を押す
3.  左隣のSpanが選択されること
4.  `右キー`を押す
5.  右隣のSpanが選択されること

## 左右キーで端っこより先に選択を変更できない

### Termモード

1.  先頭のSpanを選択する
2.  `左キー`を押す
3.  選択するSpanが変わらないこと
4.  先頭のEntityを選択する
5.  `左キー`を押す
6.  選択するEntityが変わらないこと
7.  最後のSpanを選択する
8.  `右キー`を押す
9.  選択するSpanが変わらないこと
10. 最後のEntityを選択する
11. `右キー`を押す
12. 選択するEntityが変わらないこと

### Simpleモード

1.  先頭のSpanを選択する
2.  `左キー`を押す
3.  選択するSpanが変わらないこと
4.  先頭のEntity labelを選択する
5.  `左キー`を押す
6.  選択するEntity labelが変わらないこと
7.  最後のSpanを選択する
8.  `右キー`を押す
9.  選択するSpanが変わらないこと
10. 最後のEntity labelを選択する
11. `右キー`を押す
12. 選択するEntityが変わらないこと

### Relationモード

1.  先頭のEntityを選択する
2.  `左キー`を押す
3.  選択するEntityが変わらないこと
4.  最後のEntityを選択する
5.  `右キー`を押す
6.  選択するEntityが変わらないこと

## Block Spanの左に作ったEntityに左右キーで移動できる

### 背景

1.  4.2.1から発生
2.  左右キーで移動するEntityの順序をDOMの順序から取得します
3.  Gridを作るときは右のSpanのGridの前に挿入します
4.  Block SpanはGridが無いので、新規Gridの挿入に失敗し最後に追加していました
5.  4.4.2で修正
6.  すぐ右のSpanにGridがなかったときは次のSpanのGridを辿ります。

### -- 手段 --

1.  Block Spanを作る
2.  Block Spanのすぐ左に新しいSpanを作る
3.  新しく作ったSpanのEntityを選択する
4.  `右キー`を押す
5.  右隣のEntityが選択されること
6.  `左キー`を押す
7.  左隣のEntityが選択されること

## 下キーでSpanとEntityの選択を切り替える

### Safari対応

#### 背景

-   SafariにはElement.protoType.closestがない。エラーが起きていた
-   4.3.0でpolyfillを入れて対応

#### 手段

1.  Spanを選択
2.  上キーでEntityを選択
3.  下キーでSpanを選択

## 下キーでSpanとEntityの選択を切り替える

1.  複数EntityがあるTypeの一つのEntityを選択する
2.  `下キー`を押す
3.  Typeのlabelが選択されること
4.  複数EntityがあるTypeのlabelを選択する
5.  `下キー`を押す
6.  TypeのSpanが選択されること

## Spanを選んで上キーを押すと表示順で一番上のTypeを選択

1.  Spanを作る
2.  Spanに`Protein`を追加する
3.  Spanに`Gene_expression`を追加する
4.  `Protein`を`Regulation`に変更する
5.  labelが`Gene_expression`, `Regulation`の順に並ぶこと
6.  Spanを選択する
7.  `上キー`を押す
8.  `Gene_expression`が選択されること

## 上キーでSpanとEntityの選択を切り替える

1.  Spanを選択する
2.  `上キー`を押す
3.  Spanの一番先頭のTypeのlabelが選択されること
4.  複数EntityがあるTypeのlabelを選択する
5.  `上キー`を押す
6.  Typeの一番先頭のEntityが選択されること

## Block Spanを選択して、上下キーを押しても選択が切り替わらない

### 背景

1.  4.2.1の開発中
2.  selectionModel中ではBlock SpanのEntityも選択する
3.  選択EntityをselectionModelから取得したら、選択できていることになった
4.  選択EntityをDOMから取得することにした

### -- 手段 --

1.  Block Spanを選択する
2.  `上キー`を押す
3.  Block Spanが選択されたままであること
4.  Block Spanを選択する
5.  `下キー`を押す
6.  Block Spanが選択されたままであること

## 左右キーで選択Entityを変更

### 通常

1.  Entityを選択する
2.  `左キー`を押す
3.  左隣のEntityが選択されること
4.  `右キー`を押す
5.  右隣のEntityが選択されること

### 左右キーで選択Entityを変更するときBlock Spanを飛ばす

1.  Block Spanの右隣のSpanのEntityを選択する
2.  `左キー`を押す
3.  左隣のEntityが選択されること
4.  Block Spanの左隣のSpanのEntityを選択する
5.  `右キー`を押す
6.  右隣のEntityが選択されること

## SpanのEntityが一つの時、EntityのTypeを変えてもEntityが消えない

### 背景

1.  4.2.1で、SpanにEntityが一つの時、EntityのTypeを変えると消えました
2.  Entity変更時の処理順が古いEntity削除、新しいEntity追加でした
3.  Entityを削除して、Entityが0個になるとGridを削除します
4.  （Block Span選択時の上キー押下時に上レイヤーが選択可能か判定を簡単にするため）
5.  新しいEntityを追加する時に、Gridを追加します。
6.  Gridの位置を設定しないためGridが表示領域外にあり、Entityが消えたように見えます
7.  処理順を新しいEntity追加、古いEntity削除に変え、Entity数が0にならないようにしました

### -- 手段 --

1.  Relationがあるannotationを読み込む
2.  （devではeditor1、distでは1_annotations.jsonを読み込む）
3.  `T1.a.b`のTypeを変更
4.  表示されていること

## 左右キーに連動してスクロールすること

### 背景

1.  5.0.0 でAttributeを追加した際に、TypeのDOM構造を変更しました
2.  DOMの取得にpreviousElementSibling, nextElementSiblingを使っているところをElement.closestまたはElement.querySelectorにおきかえました。
3. 機能が壊れていないか確認します。

### TermモードのEntity

1.  Termモードにする
2.  Entityを選択する
3.  `左キー`を何回も押して、表示領域外のEntityを選択する
4.  選択したEntityが表示される位置に表示されること
5.  `右キー`を何回も押して、表示領域外のEntityを選択する
6.  選択したEntityが表示される位置に表示されること

### SimpleモードのEntity

#### 背景

1.  SimpleモードではEntityが非表示のためfocusが当たらない
2.  Entityを選んだ時はlabelをfocusを当てて対応した

#### -- 手段 --

1.  Simpleモードにする
2.  Entityを選択する
3.  `左キー`を何回も押して、表示領域外のEntityを選択する
4.  選択したEntityが表示される位置に表示されること
5.  `右キー`を何回も押して、表示領域外のEntityを選択する
6.  選択したEntityが表示される位置に表示されること

### Span

1.  Spanを選択する
2.  `左キー`を何回も押して、表示領域外のSpanを選択する
3.  選択したSpanが表示される位置に表示されること
4.  `右キー`を何回も押して、表示領域外のSpanを選択する
5.  選択したSpanが表示される位置に表示されること

## Block Span
### 作る

1.  Termモードにする
2.  通常のSpanを作る
3.  TypeをSentenceに変える
4.  Block Spanに変わる

### 表示

1.  Block Spanがピンク色のSpanで表示されること
2.  Block Spanが改行されること（一語は改行しない）

### 編集

1.  のびる
2.  ちぢむ
3.  コピーできる
4.  貼付けできる
5.  削除できる
6.  Typeを変えられる

### 選択

1.  ctrl（Macの場合はCmd）を押してSpanを複数選択できる
2.  shiftを押してSpanを範囲選択できる

### Block Spanを通常のSpanに戻したら、Entityが表示されること

#### 背景

1.  4.2.1から発生
2.  上キーの移動可能チェックにGridのDOMの有無を使うことにした
3.  EntityがなくなったpaneとGridを消す
4.  EntityのTypeを変更時に、新しいEntityを作って、古いEntityを消す順に変更
5.  Entityの削除で、同じtitleのDOMの一つ目だけが取れていたため、通常Spanでは上手く動いた
6.  Block Spanは古いEntityがないため、新しいEntityを削除した
7.  処理順を、古いEntityを削除、新しいEntityを作成、EntityがなくなったpaneとGridを消すの3段階に変更して、対応

#### 手段

1.  Termモードにする
2.  通常のSpanを作る
3.  TypeをSentenceに変える
4.  Block Spanに変わる
5.  TypeをProteinに変える
6.  SpanにTypeとEntityが表示されること

### Block Spanに他のTypeをつけたら折り返しをやめる

#### 背景

Block SpanにSentence以外のTypeを作ると上手く表示できない。

1.  Gridはdivなので折り返せない。位置がズレる
2.  Block Spanでなくなった時にGrid位置が再計算しないとズレたままになる
3.  Block SpanにSentence以外のTypeをつけたら、通常Spanになって正しい位置に表示されることを確認

#### -- 手段 --

1.  行を越えるSpanを作る
2.  折り返さないこと
3.  TypeをSentenceに変える
4.  Block Spanに変わる
5.  折り返すこと
6.  他のTypeを追加する
7.  折り返しをやめること
8.  追加したTypeの高さがBlock Spanの真上であること
9.  追加したTypeの幅がBlock Spanと同じであること
10. 追加したTypeの左端がBlock Spanと同じであること
11. 色はピンクのままであること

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

## Type定義の編集

### 背景

1.  5.0.0でTypeの編集機能にラベル変更とカラー変更を追加しました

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

## オートコンプリート

### 背景

1.  4.3.0でオートコンプリートを導入
2.  ラベルでconfigとsource server(オートコンプリートの問い合わせ先サーバー。HTML上のautocompletion_ws属性で設定します)を検索します
3.  4.5.5でjQuery UIをtextae.jsに同梱した時、オートコンプリートの候補が選択できなくなりました
4.  jQuery UIのcore部分とjQuery UIのオートコンプリート機能のバージョン不一致で、オートコンプリートの候補を選択したときにエラーが起きた
5.  5.0.0でtypeの編集機能を追加した際に、オートコンプリートで検索結果のラベルを`Value:`の右に、idを
    Value欄に表示するように変更しました

### -- 手段 --

#### Entity

1.  Editor1を選択
2.  Termモードにする
3.  Entityを選択する
4.  `Change Label[W]`ボタンを押す
5.  既存のidを消す
6.  `par`を入力
7.  候補に`parent@http://dbpedia.org/ontology/parent`が表示されること
8.  `parent@http://dbpedia.org/ontology/parent`を選択する
9.  Valueの右に`parent`が表示されること
10. Valueの値が`http://dbpedia.org/ontology/parent`になること
11. `OK`ボタンを押す
12. Entityのラベルが`parent`になること

#### Relation

1.  Editor1を選択
2.  Relationモードにする
3.  Relationを選択する
4.  `Change Label[W]`ボタンを押す
5.  既存のidを消す
6.  `par`を入力
7.  候補に`parent@http://dbpedia.org/ontology/parent`が表示されること
8.  `parent@http://dbpedia.org/ontology/parent`を選択する
9.  Valueの右に`parent`が表示されること
10. Valueの値が`http://dbpedia.org/ontology/parent`になること
11. `OK`ボタンを押す
12. RelationのラベルがRelation IDと`http://dbpedia.org/ontology/parent`になること

### ラベル編集時にオートコンプリートを表示して、ダイアログをクリックすると、次からオートコンプリートがダイアログの下に表示されないこと

#### 背景

1.  4.4.2で対応
2.  ラベル編集時にオートコンプリートの候補を表示して、ダイアログをクリックしたとき
3.  ダイアログのz-indexがインクリメントされ、オートコンプリートの候補のz-indexより大きくなります
4.  以降、オートコンプリートの候補を表示した際にダイアログの裏に表示されます

#### -- 手段 --

1.  Editor1を選択する
2.  Termモードにする
3.  Entityを選択する
4.  `Change Label[W]`ボタンを押す
5.  既存のidを消す
6.  `par`を入力
7.  候補に`parent@http://dbpedia.org/ontology/parent`が表示されること
8.  編集ダイアログのinput要素の無いところをクリックする
9.  候補が消えること
10. 再度`par`を入力
11. 候補がダイアログの手前に表示されること

### configを優先して表示＠distribute

1.  <http://localhost:8000/dist/demo/bionlp-st-ge/demo-multi.html?autocompletion_ws=%2Fdev%2Fautocomplete&mode=edit> を開く
2.  二つ目のEditorを選択する
3.  Entityを選択する
4.  `Change Label[W]`ボタンを押す
5.  既存のidを消す
6.  `pro`を入力
7.  候補に`production company@http://dbpedia.org/ontology/productionCompany`が表示されること

### 複数Editorを切り替えた時に、オートコンプリートのsourceが切り替わる＠distribute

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

## Simpleモードで上のTypeにAttributeがあるときにAttributeが下のTypeの背後に隠れないこと

### 背景

1.  5.0.0からAttributeを追加しました
2.  最下段以外のTypeの高さを決定するロジックからAttributeの高さを抜きました
3.  Simpleモードでは意図したようには表示されませんでした

### -- 手段 --

1.  Termモードにする
2.  Spanを作る
3.  Typeを2つ以上作る
4.  最下段以外のTypeにAttributeを追加する
5.  Simpleモードでにする
6.  最下段以外のTypeのAttributeが、その下のTypeの背後に隠れないこと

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
