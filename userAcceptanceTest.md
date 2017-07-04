# 受け入れテスト

共通確認項目

-   ブラウザの開発ツールを起動して実行して、エラーが出ないこと

## Span作成、Relation作成をredoしてもキーボードショートカットが有効
### 背景
1. Span作成時、Spanを選択してSpanをfocusする
1. Relation作成時は、Spanを選択解除して、Spanをblurする
1. 手動でRelationを作る時はeditorをfocusしていた
1. RedoでRelationを作る時は、editorをfocusしておらず、focusがbodyに移った
1. キーボードイベントが取得できなくなった
1. 4.5.6でRedoでRelationを作成時もeditorをfocusするようにした

### 手段
1. Spanを２つ作る
1. Relationモードにする
1. Relationを作る
1. `z`キーを3回押して、1-3の操作をUNDOする
1. `y`キーを3回押して、1−3の操作をREDOする
1. `Hキー`を押してキーボードヘルプが表示されること

## 削除してundoしてもキーボードショートカットが有効

### 背景

1.  4.3.4からキーボードイベントをbody全体からeditor単位でとるように変更
2.  editorかその子要素（spanかentity type）がフォーカスを持っていないとキーイベントが拾えない
3.  通常の作成時は新要素を自動選択する
4.  削除のundo時は、作成を実行するが、自動選択しない
5.  undoの時は自動でeditorを選択するようにした

### -- 手段 --

#### Termモード

1.  Termモードにする
2.  Spanを削除する
3.  右のSpanが選択されること
4.  undoする
5.  Spanが作成されること
6.  `Hキー`を押してキーボードヘルプが表示されること

#### Relationモード

1.  Relationモードにする
2.  Relationを削除する
3.  undoする
4.  Relationが作成されること
5.  `Hキー`を押してキーボードヘルプが表示されること


## Relation描画は非同期

### 高速にRelationのあるSpanを削除して戻す

#### 背景

1.  Relationの移動時にRelationのカーブを修正しています
2.  RelationのカーブはEntityの位置から決めます
3.  Relationの移動が非同期です
4.  Relationを作ってから移動するまでの間にEntityが削除されることがある
5.  RelationはModelからは削除されない（？）
6.  removedフラグをチエックする必要があります

#### -- 手段 --

1.  RelationのあるSpanを削除する
2.  `z`と`y`をできる限り高速に連打する
3.  30回、undo/redoを繰り返しても、エラーがでないこと

### 高速にRelationを作ってRelationを作る

#### 背景

1.  Relation描画は非同期です
2.  Relationを追加後、Relation描画開始前にデータを削除するとエラーが起きます
3.  Undo/Redo時は一連の処理が終わるまでRelationのレンダリングをスキップしています

#### -- 手段 --

1.  Relationを作る
2.  Relationを作る
3.  z, z, y, yを10回なるべく高速に繰り返す

### 高速にRelationを作ってModificationを作る

#### 背景

1.  Modificationの描画はRelation描画後に行います
2.  Relation描画は非同期です
3.  RelationにModificationを追加後、Modification描画開始前にデータを削除するとエラーが起きます
4.  Undo/Redo時は一連の処理が終わるまでRelationのModificationのレンダリングをスキップしています

#### -- 手段 --

1.  Relationを作る
2.  Modificationを足す
3.  z, z, y, yを10回なるべく高速に繰り返す

### RelationのあるSpanを連続してサイズ変更

#### 背景

1.  Relation描画は非同期です
2.  Relation描画開始前にEntityを削除するとエラーが起きます
3.  Undo/Redo時は一連の処理が終わるまでRelationのレンダリングをスキップしています

#### -- 手段 --

1.  Relationモードにする
2.  RelationのあるSpanを4回サイズ変更する
3.  z4回,y４回を繰り返す

## Relationを作った時にエディタが選択解除されない

### 背景

1.  4.4.0からエディタのfocus out時に、エディタを選択解除します
2.  Relationを作った時は、エディタを選択解除されたくないので、focusし直します

### -- 手段 --

4.  Relationボタンを押す
5.  Entityを選択する
6.  異なるEntityを選択する
7.  Relationができること
8.  エディタが選択されていること（背景色がピンク）

## 行の高さ調整アイコン

### 背景

1.  4.1.12で行の高さ調整アイコンを追加しました。
2.  4.1.16の開発中にモジュール読み込み構文の修正漏れでエラーを起こしていました。

### -- 手段 --

1.  もっとも高いGridを削除する
2.  リフレッシュアイコンをクリックする
3.  高さが調整されること
4.  もっとも高いGridより高いGridを作る
5.  リフレッシュアイコンをクリックする
6.  高さが調整されること

## 非multi trackファイル読み込み

### 背景

1.  非multi tracksでもtrack idを表示しようとして、取得できずundefinedを表示していました。

### -- 手段 --

1.  Editモードにする
2.  通常のjsonを読み込む(1_annotations.json)
3.  トーストが表示されないこと
4.  Relationに`undefined`が表示されないこと(idとtypeを表示)

## Firefox用

### 背景

1.  Firefoxでは大量のSpanからoffsetTop/offsetLeftを取得すると意図しない値が取れることがあります
2.  代わりにgetBoundingClientRect()を使います

### -- 手段 --

1.  Multi tracks
2.  <http://pubannotation.org/docs/sourcedb/PMC/sourceid/1315279/divs/10/annotations.json>
3.  Gridの位置がずれないこと

## 別のannotatianを開いて高さが再計算されること

### 背景

1.  annotationによって行数が変わるので高さを再計算しなくてはいけません。

### -- 手段 --

1.  1_annotations.jsonを開く
2.  multi_tracks.jsonを開く
3.  高さが再計算されること
4.  下側の隙間が狭いこと

## line-height変更

### 背景

1.  4.1.8でtext−boxの下の隙間を小さくした
2.  4.1.16の開発中にモジュール読み込み構文の修正漏れでエラーを起こしていました。

### -- 手段 --

1.  Setingダイアログを開く
2.  line-heightを変更する
3.  高さが再計算されること
4.  下側の隙間が狭いこと

## ファイル読み込み時の認証情報入力

### 背景

1.  4.1.19からBasic認証付きのanntation.jsonの読み込みに対応しました。

### -- 手段 --

1.  <http://127.0.0.1:8000/dev/private.json> を読み込む
2.  認証ダイアログが開くこと
3.  ユーザーに`Jin-Dong Kim`、パスワードに`passpass`を設定してログインボタンを押す
4.  annotations.jsonを読み込めること
5.  一度認証に成功するとブラウザがユーザーとパスワードを記憶します。もう一度試す場合はブラウザを再起動すること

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

## inline annotationのコントロールバーが初期化されること

1.  Editor5を選択する
2.  コントロールバーのアイコンが有効になる

3.  View Mode
4.  Term Edit Mode
5.  Relation Edit Mode
6.  Simple View
7.  Setting

## 外部JavaScriptでURLパラメータから属性に設定した値が反映されること

### 背景

1.  4.5.0でURLパラメータを読むのをやめました
2.  外部のJavaScriptでtextae-editorに設定した属性は読みます
3.  外部のJavaScriptでtextae-editorにURLパラメータの値を設定するサンプルの動作確認をします

### -- 手段 --

1.  <http://localhost:8000/dist/edit.html?mode=edit&source=%2Fdev%2F1_annotations.json> を開く
2.  1_annotationsが表示されること
3.  Editor1を選択する
4.  Editモードであること

## multi tracks

### Viewモード

#### 背景

1.  4.1.13からViewモードでは、トーストを表示しません。
2.  4.1.13からViewモードでは、`Upload`ボタンを有効にしません。

#### -- 手段 --

1.  Editor4で`multi_tracks.json`を開く
2.  読み込んだ時にトーストが表示されないこと
3.  `Upload`ボタンが無効なこと

### Editモード

#### 背景

1.  multi tracksでもjson上のannotation.textの位置は変わりません。
2.  JSON validatorの導入時にannotation.textをtrack内から取ろうとするバグがありました。
3.  4.1.10でalertからトーストに表示方法を変更しました

#### -- 手段 --

1.  multi_tracks.jsonが読み込めること
2.  読み込んだ時にトーストが表示されること
3.  文面は`track annotations have been merged to root annotations.`
4.  Relationにtrack idが表示されること
5.  `Upload`ボタンが有効なこと

## Entityを作成すると自動選択

### 背景

1.  新規EntityのIDをanntotian.jsonのdennotationのidから連番で降っています
2.  TではじまるIDを生成したIDとして扱っていました
3.  annotation.jsonにidがTではじまって数字以外を含むdennotation（たとえばT1.a.b）を入れると新規IDが常にTNaNになります
4.  Entityを何個作ってもTNaNが振られます
5.  作成後IDでDOMを選択する際に、最初の一個が選択されます
6.  4.1.14で対応しました
7.  生成したIDをT数字のみに制限しました

### -- 手段 --

1.  Editモードで実施
2.  Spanを作る
3.  Entityを追加する
4.  二つの作ったEntityが選択されること
5.  Spanを作る
6.  後に作ったSpanのEntityだけが選択されること(前に作ったSpanのEntityが選択されないこと)

## 読み込み失敗メッセージ

### 背景

1.  読み込み失敗時のメッセージが素っ気なかった
2.  4.1.12から優しくなりました

### -- 手段 --

1.  存在しないファイルを読み込む
2.  赤いトーストが表示されること
3.  `Could not load the target.`が表示されること

## spanの耳をひっぱてちぢめる

### 背景

1.  パラグラフの端にあるspanをパラグラフの外から縮められません
2.  4.4.0から、spanの端からspanの内側へテキストを選択した時に、spanを縮めます

### 一番先頭のspanを左からちぢめる

1.  Termモードにする
2.  一番先頭の単語を含む複数語をspanにする
3.  作ったspanを左からちぢめる

### 一番最後のspanを右からちぢめる

1.  Termモードにする
2.  一番最後のピリオドを含む複数語をspanにする
3.  作ったspanを右からちぢめる

### span選択時は選択しているspanを縮める

1.  Termモードにする
2.  親子spanを作る
3.  親spanを選択する
4.  子spanの端をマウスダウン、子spanの途中でマウスアップ
5.  親spanが縮まること

### 端の単語をダブルクリックするとspanが縮まる

1.  Termモードにする
2.  複数語をspanにする
3.  左端の単語をダブルクリックする
4.  ダブルクリックした単語分、spanが短くなること

## idなしdenotationへのid自動採番

### idなしdenotationの読み込み

#### 背景

1.  annotation.jsonに記載するdenotationはidが必須でした
2.  idがない場合に、自動でidを振る機能を4.1.8で追加しました

#### -- 手段 --

1.  idがないdenotiationとTxxなidを持つdenotationをもつannotation.jsonを開く(1_annotations.json)
2.  `no id`エンティティをホバーしたらTxxなidが表示されること
3.  idがないRelationにidが表示されること（1_annotations.jsonの場合はR13）
4.  annotationをソース表示する
5.  idがないModificationにidが設定されていること（1_annotations.jsonの場合はM12）

### idなしdenotation入りのmultitrack読み込み

#### 背景

1.  multitrackのannotation.jsonでもidを自動採番します
2.  multitrackでは読み込み時にIDの重複を避けるために`trackX_`なプレフィックスをつけて読み込みます
3.  Entity追加時には`Txx`形式で、trackを無視した連番で自動採番します
4.  idなしdenotationは後者と同じ方式で`Txx`形式で自動採番します

#### -- 手段 --

1.  idがないdenotiationを持つmultitrackなannotation.jsonを開く(multi_track.json)
2.  `no id t2`エンティティをホバーしたら`T2`が表示されること
3.  `no id t1`エンティティをホバーしたら`T1`が表示されること
4.  idがないRelationにid`R1`が表示されること
5.  annotationをソース表示する
6.  idがないModificationにid`M1`が設定されていること

## Term/Simple 自動切り替え

### Termモードになるannotationの初期表示

1.  編集モードで開く
2.  Relationのあるannotationを読み込む
3.  （devではeditor1、distでは1_annotations.jsonを読み込む）
4.  Termボタンが押下状態であること
5.  Simpleボタンが押下状態でないこと

### Simpleモードになるannotaionの初期表示

1.  Relationがなく同一typeのEntityを複数もつSpanがないannotationを読み込む
2.  （devではeditor2、distでは2_annotations.jsonを読み込む）
3.  Termボタンが押下状態であること
4.  Simpleボタンが押下状態であること

## RelationモードからTerm/Simpleへの自動切り替え

### Termモードになる場合

1.  Relationがあるannotationを読み込む
2.  （devではeditor1、distでは1_annotations.jsonを読み込む）
3.  Relationボタンを押す
4.  Relationモードになること
5.  Termボタンを押す
6.  Termモードになること

### Simpleモードになる場合

1.  Relationがなく同一typeのEntityを複数もつSpanがないannotationを読み込む
2.  （devではeditor2、distでは2_annotations.jsonを読み込む）
3.  Relationボタンを押す
4.  Relationモードになること
5.  Termボタンを押す
6.  Simpleモードになること

## Ctrl/Cmdを押して複数選択

1.  要素を複数選択する

2.  Span
3.  Entity
4.  Relation

5.  SpanとEntityは同時に選択できる

6.  EntityとRelationは同時に選択できる(Entity -> Relationの順のみ)

## Modificationのあるオブジェクトを削除

### 背景

1.  Modificationのあるオブジェクトを削除するとエラーが起きるバグがありました
2.  renderModificationを抽出する際に、buttonStateHelperの渡し漏れです
3.  4.1.8の開発中に発生して修正しました

### -- 手段 --

1.  1_annotations.jsonを開く
2.  Modificationを持つEntityを削除します
3.  Modificationを持つRelationを削除します

## ダイアログを閉じたときにエディタが選択されている

### 背景

1.  jQueryダイアログの閉じるボタンをクリックしたときに、エディタ外をクリックしたと判定してエディタの選択を解除していました
2.  4.5.0でjQueryダイアログ上のクリックイベントを無視するようにしました

### -- 手段 --

1.  Editor1を選択する
2.  `Hキー`を押す
3.  キーボードヘルプが表示されること
4.  右上のXボタンをクリックする
5.  Editor1を選択されたままであること（背景色がベージュ）

## 複数エディタを切り替えた時に、オートコンプリートのsourceとtargetも切り替わる

### Entity

1.  <http://localhost:8000/dist/demo/bionlp-st-ge/demo-multi.html> を開く
2.  Editor1を選択する
3.  Entityを選択する
4.  `Change Label[W]`ボタンを押す
5.  既存のidを消す
6.  `pr`を入力
7.  `productionCompany@http://dbpedia.org/ontology/productionCompany`を選択
8.  EntityのラベルがproductionCompanyになること
9.  二つ目のエディタを選択する
10. Entityを選択する
11. `Change Label[W]`ボタンを押す
12. 既存のidを消す
13. `Ya`を入力
14. `Yahoo!@http://www.yahoo.co.jp`を選択
15. EntityのラベルがYahoo!になること

### Relation

1.  <http://localhost:8000/dist/demo/bionlp-st-ge/demo-multi.html> を開く
2.  Editor1を選択する
3.  Relationを選択する
4.  `Change Label[W]`ボタンを押す
5.  既存のidを消す
6.  `pr`を入力
7.  `productionCompany@http://dbpedia.org/ontology/productionCompany`を選択
8.  Relationのラベルがrelatian IDとURLになること
9.  二つ目のエディタを選択する
10. Relationを選択する
11. `Change Label[W]`ボタンを押す
12. 既存のidを消す
13. `Yahoo!`を入力
14. `OK`をクリック
15. Relationのラベルがrelatian IDと`Yahoo!`になること

## config指定

### configなし

1.  空のエディタを開く(<http://localhost:8000/dist/demo/bionlp-st-ge/demo-empty.html>)
2.  configなしのannotationを開く(2_annotation.json)
3.  Termモードにする
4.  Spanを作る
5.  typeが`something`であること
6.  パレットを開く
7.  typeが`something`だけであること

### 属性よりannotationファイル内をを優先

1.  configありのエディタを開く(<http://localhost:8000/dist/demo/bionlp-st-ge/demo-cdn.html>)
2.  config入りannotationを指定してエディタをひらく(1_annotations.json)
3.  Termモードにする
4.  Spanを作る
5.  annotation内のconfigが使用され、Proteinがピンクであること

## Rockなannotationを開く

### 一般的な

1.  Basic認証（Jin-Dong Kim:passpass）
2.  <http://pubannotation.org/projects/private-test/docs/sourcedb/PubMed/sourceid/1394444/annotations.json>
3.  idにコロンを含む
4.  <http://pubannotation.org/projects/%E6%96%B0%E7%9D%80%E8%AB%96%E6%96%87%E3%83%AC%E3%83%93%E3%83%A5%E3%83%BC/docs/sourcedb/FirstAuthor/sourceid/10005/divs/0/annotations.json>
5.  行がたくさん(不正データあり)
6.  <http://pubannotation.org/projects/BLAH2015_Annotations_test_5/docs/sourcedb/PMC/sourceid/4300004/divs/16/annotations.json>
7.  cross Spanがたくさん <http://pubannotation.org/projects/BLAH2015_Annotations_test_5/docs/sourcedb/PMC/sourceid/4300004/divs/1/annotations.json>
8.  Multi tracks（よく行がズレる。行の高さ調整アイコンをクリックすると正しい表示になる）
9.  <http://pubannotation.org/docs/sourcedb/PMC/sourceid/1315279/divs/10/annotations.json>
10. Spanがたくさん
11. <http://pubannotation.org/projects/genia-medco-coref/docs/sourcedb/PubMed/sourceid/10022882/annotations.json>

## type編集時のオートコンプリート

### 背景

-   4.3.0でオートコンプリートを導入
-   ラベルでconfigとsource serverを検索します

### 手段

#### Entity

1.  Termモードにする
2.  Entityを選択する
3.  `Change Label[W]`ボタンを押す
4.  既存のidを消す
5.  `pa`を入力
6.  候補に`parent@http://dbpedia.org/ontology/parent`と`productionCompany@http://dbpedia.org/ontology/productionCompany`が表示されること
7.  `parent@http://dbpedia.org/ontology/parent`を選択する
8.  labelが`parent`になること
9.  idが`http://dbpedia.org/ontology/parent`になること
10. `OK`ボタンを押す
11. Entityのラベルが`parent`になること

#### Relation

1.  Relationモードにする
2.  Relationを選択する
3.  `Change Label[W]`ボタンを押す
4.  既存のidを消す
5.  `pa`を入力
6.  候補に`parent@http://dbpedia.org/ontology/parent`と`productionCompany@http://dbpedia.org/ontology/productionCompany`が表示されること
7.  `parent@http://dbpedia.org/ontology/parent`を選択する
8.  labelが`parent`になること
9.  idが`http://dbpedia.org/ontology/parent`になること
10. `OK`ボタンを押す
11. RelationのラベルがRelation IDと`http://dbpedia.org/ontology/parent`になること

#### configを優先して表示＠distribute

1.  <http://localhost:8000/dist/demo/bionlp-st-ge/demo-multi.html?autocompletion_ws=%2Fdev%2Fautocomplete&mode=edit> を開く
2.  二つ目のエディタを選択する
3.  Entityを選択する
4.  `Change Label[W]`ボタンを押す
5.  既存のidを消す
6.  `pr`を入力
7.  候補に`production company@http://dbpedia.org/ontology/productionCompany`が表示されること

## ブラウザ対応

1.  Safariで <http://localhost:8000/dev/development.html> を開く
2.  Firefoxで <http://localhost:8000/dev/development.html> を開く
