# 受け入れテスト

共通確認項目

1.  ブラウザの開発ツールを起動して実行して、エラーが出ないこと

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

1.  Firefoxでエディタを開く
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

## Firofoxでのみ起こるバグ

### 背景

1.  Firofoxでのみ起こるバグがありました。

### -- 手段 --

1.  FirefoxでRelationを作る
2.  Firefoxでinline annotationを開く(editor4)
3.  コントロールバーのアイコンに無効のものがあること

## config指定

### configなし

1.  空のエディタを開く(<http://localhost:8000/dist/demo/bionlp-st-ge/demo-empty.html>)
2.  configなしのannotationを開く(2_annotation.json)
3.  Termモードにする
4.  Spanを作る
5.  Typeが`something`であること
6.  パレットを開く
7.  Typeが`something`だけであること

### 属性よりannotationファイル内をを優先

1.  configありのエディタを開く(<http://localhost:8000/dist/demo/bionlp-st-ge/demo-cdn.html>)
2.  config入りannotationを指定してエディタをひらく(1_annotations.json)
3.  Termモードにする
4.  Spanを作る
5.  annotation内のconfigが使用され、Proteinがピンクであること

## Entity/RelationのTypeを変更

### 背景

1.  5.0.0 からAttributeが追加されました。
2.  Typeは`Predicate`が`type`になりました。
3.  Typeの`id`は`Value`に呼び方が変りました。

### 編集ダイアログ

#### Change Label[W]ボタン

1.  Termモードにする
2.  Entityを選択する
3.  `Change Label[W]`ボタンを押す
4.  編集ダイアログが開くこと
5.  ダイアログのタイトルが`Please enter new values`であること
6.  `Predicate`欄に`type`が表示されること
7.  `Value`欄に選択したEntityのTypeのidが表示されること

#### Wキー

1.  Termモードにする
2.  Entityを選択する
3.  `W`キーを押す
4.  編集ダイアログが開くこと

#### コンテキストメニュー

1.  Termモードにする
2.  Entityを選択する
3.  右クリックする
4.  コンテキストメニューが開くこと
5.  コンテキストメニューの
6.  `Change Label[W]`ボタンを押す
7.  編集ダイアログが開くこと

### Relationモード

1.  Relationモードにする
2.  Relationを選択する
3.  `W`キーを押す
4.  編集ダイアログが開くこと
5.  選択したRelationのTypeのidが表示されること

### 編集確定

#### OKボタン

1.  Termモードにする
2.  Entityを選択する
3.  `W`キーを押す
4.  編集ダイアログが開くこと
5.  文字を変更する
6.  `OK`ボタンを押す
7.  Entityのidが変わること

#### Enterキー

1.  Termモードにする
2.  Entityを選択する
3.  `W`キーを押す
4.  編集ダイアログが開くこと
5.  文字を変更する
6.  `Enter`キーを押す
7.  Entityのidが変わること

### 編集キャンセル

#### 閉じるボタン

1.  Termモードにする
2.  Entityを選択する
3.  `W`キーを押す
4.  編集ダイアログが開くこと
5.  文字を変更する
6.  `X`ボタンを押す
7.  Entityのidが変わらないこと

#### Escキー

1.  Termモードにする
2.  Entityを選択する
3.  `W`キーを押す
4.  編集ダイアログが開くこと
5.  文字を変更する
6.  `Esc`キーを押す
7.  Entityのidが変わらないこと

### 複数Entity選択時は元の文字列は表示されない

#### 背景

1.  どの要素のTypeを表示すればいいのかわからないので

#### -- 手段 --

1.  Termモードにする
2.  複数Entityを選択する
3.  Typeを編集する
4.  空文字が表示されること
5.  Relationモードにする
6.  複数Relationを選択する
7.  Typeを編集する
8.  空文字が表示されること

### 編集後も選択状態を保持

1.  Simpleモードにする
2.  Typeを選択する
3.  Typeを編集する
4.  Type編集後もラベルが選択されていること

## Type定義の編集

### 背景

1.  5.0.0でTypeの編集機能にラベル変更とカラー変更を追加しました

### パレットの表示項目

#### Termモード

1.  config入りannotationを指定してエディタをひらく(1_annotations.json)
2.  Termモードにする
3.  パレットを開く
4.  全行にTypeのidが表示されること
5.  idが`http://wwww.yahoo.co.jp`のTypeのlabelに`Regulation`が表示されること
6.  idがURLのTypeの右端にアイコンが表示される
7.  Typeの使用数が表示されること
8.  全選択ボタンが表示されること
9.  編集ボタンが表示されること
10. 削除ボタンが表示されること

#### Relationモード

1.  config入りannotationを指定してエディタをひらく(1_annotations.json)
2.  Relationモードにする
3.  パレットを開く
4.  全行にTypeのidが表示されること
5.  idがURLのTypeの右端にアイコンが表示される
6.  Typeの使用数が表示されること
7.  全選択ボタンが表示されること
8.  編集ボタンが表示されること
9.  削除ボタンが表示されること

#### Lock Edit Config

1.  config入りannotationを指定してエディタをひらく(1_annotations.json)
2.  Termモードにする
3.  設定ダイアログをひらく`Lock Edit Config`にチェックを入れること
4.  パレットを開く
5.  全選択ボタンが表示されないこと
6.  編集ボタンが表示されないこと
7.  削除ボタンが表示されないこと

### モードに応じてパレットに表示するTypeを変更

#### Termモード

1.  Termモードにする
2.  パレットを開く
3.  EntityのTypeが表示されること

#### Simpleモード

1.  Simpleモードにする
2.  パレットを開く
3.  EntityのTypeが表示されること

#### Relationモード

1.  Relationモードにする
2.  パレットを開く
3.  RelationのTypeが表示されること

#### Readonly-Termモード

1.  Readonly-Termモードにする
2.  パレットが開けないこと

### パレットの表示位置

1.  Termモードにする
2.  Entityを選択する
3.  `Select Label [Q]`ボタンをクリックする
4.  パレットがボタンの近くに開くこと
5.  `Q`キーを押す
6.  パレットがマウスカーソルの近くに開くこと

### パレットは画面サイズに合わせて縮小する

#### 上下

1.  ブラウザの上下のサイズをパレットより小さくする
2.  Termモードにする
3.  Entityを選択する
4.  `Q`キーを押す
5.  パレットが画面からはみ出ないこと
6.  パレットの上下に1pxずつ隙間ができること
7.  スクロールして、画面外のTypeを選択できること

#### 左右

1.  ブラウザの左右のサイズをパレットより小さくする
2.  Termモードにする
3.  Entityを選択する
4.  `Q`キーを押す
5.  パレットが画面からはみ出ないこと
6.  パレットの左右に1pxずつ隙間ができること

### パレットは画面からはみ出ない

#### 下

1.  Termモードにする
2.  一番下の行のEntityを選択する
3.  `Q`キーを押す
4.  パレットが画面からはみ出ないこと

#### 右

1.  Termモードにする
2.  右端ギリギリのEntityを選択する
3.  `Q`キーを押す
4.  パレットが画面からはみ出ないこと

### パレットはドラッグできる

1.  Termモードにする
2.  Entityを選択する
3.  `Q`キーを押す
4.  パレットがドラッグアンドドロップで移動できること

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
10. 新しくSpanを作る
11. Entityのラベルが`Label`欄の文字列になること
12. すべてもどす
13. 追加したTypeが消えること
14. `Upload`ボタンの星マークが消えること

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
10. 新しくRelationを作る
11. RelationのラベルがRelation IDと`Id`欄の文字列になること
12. すべてもどす
13. 追加したTypeが消えること
14. `Upload`ボタンの星マークが消えること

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
16. `Upload`ボタンの星マークが消えること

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
16. `Upload`ボタンの星マークが消えること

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

## editorを選択して、editor外をクリックすると、editorが選択解除される

1.  フォーカスされない要素をclickしても、エディタを選択解除していませんでした
2.  4.4.2からエディタ外をclick時に、エディタを選択解除します

### -- 手段 --

1.  エディタをクリックする
2.  エディタが選択されていること（背景色がベージュ）
3.  一番上のinputの横の`Wellcome!`をクリックする
4.  エディタが選択解除されること（背景色が白）

### パレットを開いて、エディタを選択解除するとパレットが閉じる

1.  エディタをクリックする
2.  エディタが選択されていること（背景色がベージュ）
3.  Termモードにする
4.  Entityを選択する
5.  `Select Label [Q]`ボタンをクリックする
6.  パレットがボタンの近くに開くこと
7.  一番上のinputをクリックする
8.  エディタが選択解除されること（背景色が白）
9.  パレットが閉じること

## 選択時の見た目の変化

### 背景

1.  5.0.0になるときに、labelの編集機能を追加しました。
2.  `label変更`アイコンで開くパレットで、labelを編集します。
3.  変更対象を選んでいるかどうかによらず、`label変更`は常に有効です。

### Relation

1.  Relationモードにする
2.  Relationを選択する
3.  Modificationが太字になること
4.  Relationは線が太くなる、矢印が大きくなる、ラベルが太字になること
5.  Relationを選択したときに、speculationが隠れないこと
6.  コントロールバーの`label入力`アイコンが有効になること
7.  コントロールバーの`negation`アイコンが有効になること
8.  コントロールバーの`speculation`アイコンが有効になること
9.  コントロールバーの`delete`アイコンが有効になること

### Entity自身

1.  Entityを選択する
2.  Entityの真ん中が黄色になること

### コントロールバー

1.  Termモードにする
2.  Entityを選択する
3.  コントロールバーの`label入力`アイコンが有効になること
4.  コントロールバーの`negation`アイコンが有効になること
5.  コントロールバーの`speculation`アイコンが有効になること
6.  コントロールバーの`delete`アイコンが有効になること
7.  コントロールバーの`copy`アイコンが有効になること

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
2.  二つ目のエディタを選択する
3.  Entityを選択する
4.  `Change Label[W]`ボタンを押す
5.  既存のidを消す
6.  `pro`を入力
7.  候補に`production company@http://dbpedia.org/ontology/productionCompany`が表示されること

### 複数エディタを切り替えた時に、オートコンプリートのsourceが切り替わる＠distribute

1.  <http://localhost:8000/dist/demo/bionlp-st-ge/demo-multi.html> を開く
2.  Editor1を選択する
3.  Entityを選択する
4.  `Change Label[W]`ボタンを押す
5.  既存のValueを消す
6.  `pro`を入力
7.  `productionCompany@http://dbpedia.org/ontology/productionCompany`を選択
8.  Entityのラベルが`productionCompany`になること
9.  二つ目のエディタを選択する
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
2.  annotationのtexteに、連続した空白が含まれていた場合、エディタ上に表示する文字列ので、１つの空白にまとめられていた
3.  `textae-editor`クラスと、`textae-editor__body__text-box__paragraph-margin`クラスに、`white-space: pre`スタイルを指定が必要
4.  v4.5.7で対応

### -- 手段 --

1.  editor8を開く
2.  `stomach`のSpanがズレていないこと
