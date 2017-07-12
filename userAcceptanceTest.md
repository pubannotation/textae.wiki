# 受け入れテスト

共通確認項目

-   ブラウザの開発ツールを起動して実行して、エラーが出ないこと

## オートコンプリートの候補を選択できる
### 背景
- 4.5.5でjQuery UIをtextae.jsに同梱した時に発生
- jQuery UIのcore部分とjQuery UIのオートコンプリート機能のバージョン不一致
- オートコンプリートの候補を選択したときにエラーが起きた

### -- 手段 --
1.  Termモードにする
2.  Entityを選択する
3.  `Change Label[W]`ボタンを押す
4.  既存のidを消す
5.  `pa`を入力
6.  候補に`parent@http://dbpedia.org/ontology/parent`と`productionCompany@http://dbpedia.org/ontology/productionCompany`が表示されること
7.  `parent@http://dbpedia.org/ontology/parent`を選択する
8.  labelが`parent`になること

## オートコンプリートで検索するときにラベルをクリアする

### Entity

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
12. `Change Label[W]`ボタンを押す
13. 既存のidに1を追加する
14. `OK`ボタンを押す
15. Entityのラベルが`parent1`になること

### Relation

1.  Termモードにする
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
12. `Change Label[W]`ボタンを押す
13. 既存のidの末尾を1文字消す
14. `OK`ボタンを押す
15. RelationのラベルがRelation IDと`http://dbpedia.org/ontology/paren`になること

## ラベル編集時にオートコンプリートを表示して、ダイアログをクリックすると、次からオートコンプリートがダイアログの下に表示されないこと

### 背景

1.  4.4.2で対応
2.  ラベル編集時にオートコンプリートの候補を表示して、ダイアログをクリックしたとき
3.  ダイアログのz-indexがインクリメントされ、オートコンプリートの候補のz-indexより大きくなります
4.  以降、オートコンプリートの候補を表示した際にダイアログの裏に表示されます

### -- 手段 --

1.  Termモードにする
2.  Termモードにする
3.  Entityを選択する
4.  `Change Label[W]`ボタンを押す
5.  既存のidを消す
6.  `pa`を入力
7.  候補に`parent@http://dbpedia.org/ontology/parent`と`productionCompany@http://dbpedia.org/ontology/productionCompany`が表示されること
8.  編集ダイアログのinput要素の無いところをクリックする
9.  候補が消えること
10. `pa`を入力
11. 候補がダイアログの手前に表示されること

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

### 左端の単語をダブルクリックするとspanが縮まる

1.  Termモードにする
2.  複数語をspanにする
3.  左端の単語をダブルクリックする
4.  ダブルクリックした単語分、spanが短くなること

## multi tracks

### Viewモード

#### 背景

1.  4.1.13からViewモードでは、トーストを表示しません。
2.  4.1.13からViewモードでは、`Upload`ボタンを有効にしません。

#### -- 手段 --

1.  Editor4で`i`キーを押して、`multi_tracks.json`を開く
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

## 外部JavaScriptでURLパラメータから属性に設定した値が反映されること

### 背景

1.  4.5.0でURLパラメータを読むのをやめました
2.  外部のJavaScriptでtextae-editorに設定した属性は読みます
3.  外部のJavaScriptでtextae-editorにURLパラメータの値を設定するサンプルの動作確認をします

### -- 手段 --

1.  <http://localhost:8000/dist/editor.html?mode=edit&source=%2Fdev%2F1_annotations.json> を開く
2.  1_annotationsが表示されること
3.  Editor1を選択する
4.  Editモードであること

## 行の高さ調整アイコン

### 背景

1.  4.1.12で行の高さ調整アイコンを追加しました。
2.  4.1.16の開発中にモジュール読み込み構文の修正漏れでエラーを起こしていました。

### -- 手段 --

1.  もっとも高いGridを削除する
2.  `Adjust LineHeight`アイコンをクリックする
3.  高さが調整されること
4.  もっとも高いGridより高いGridを作る
5.  `Adjust LineHeight`アイコンをクリックする
6.  高さが調整されること

## inline annotationのコントロールバーが初期化されること

1. Editor5を選択する
2. コントロールバーのアイコンが有効になる
  3. View Mode
  4. Term Edit Mode
  5. Relation Edit Mode
  6. Simple View
  7. Setting
  8. Adjust LineHeight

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
6.  `pro`を入力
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

### -- 手段 --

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

## 起動パラメータsource

### 背景

1.  annotation.jsonを指定するパラメータをtargetからsourceに変えました
2.  後方互換性を考慮してtargetも使えます
3.  両方指定された場合はsourceを優先します
4.  厳密な優先順位は
5.  htmlの属性のsource
6.  htmlの属性のtarget

### -- 手段 --

1.  `target`を使ってannotationが読み込めること(editor1)
2.  htmlの属性で、`source`と`target`を両方指定したら`source`に指定したannotation.jsonが読み込まれること(editor2)

## メッセージをtoastrで表示

### SimpleモードでのEntity追加

#### 背景

1.  SimpleモードではEntityを追加しても反応がありません
2.  4.1.8で追加時にトースト表示することにしました

#### -- 手段 --

1.  Simpleモードにする
2.  既存のSpanを選択する
3.  `E`キーを連打する
4.  トーストメッセージが表示されること
5.  戻してやり直す
6.  トーストメッセージが表示されないこと

### 保存時メッセージ

#### 背景

1.  ステータスバーにメッセージを表示していました。
2.  エディタが大きいと隠れていた
3.  トーストを使って表示します

#### -- 手段 --

1.  annotationを保存する
2.  右上に`annotation saved`と緑色のトースト表示がされること
3.  サーバを落とす
4.  サーバにannotationを保存する
5.  右上に`could not save`と赤色のトースト表示がされること

## 保存

### URL

1.  変更する
2.  保存ダイアログを開く
3.  URLに保存する
4.  指定したファイル名`.dev_data.json`のファイルができていること
5.  指定したファイル名`.dev_data.json`のファイルに変更内容が反映されていること

### Local

1.  変更する
2.  保存ダイアログを開く
3.  Localに保存する
4.  指定したファイル名のファイルがダウンロードできること (Safariではダウンロードさずに遷移する)
5.  ダウンロードしたファイルに変更内容が反映されていること

### Clipboard

1.  変更する
2.  保存ダイアログを開く
3.  `Click to see the json source in a new window`をクリックする
4.  新しいタブが開いてannotation.jsonが表示されること
5.  表示したjsonに変更内容が反映されていること

### saveボタン制御

1.  保存ダイアログを開く
2.  URLを空にする
3.  Saveボタンが無効になること

## Simpleモード

### 動作確認

1.  編集モードで開く
2.  Simpleボタンをおして、Simpleモードに切り替える
3.  SettingダイアログのtypeGapの背景色がグレーになり変更できないこと
4.  エディタ上にintstanceが表示されないこと
5.  エディタ上にRelationが表示されないこと

## ダイアログがjQuery UI ダイアログで統一されていること

1.  Load ダイアログ
2.  Save ダイアログ
3.  Change label ダイアログ
4.  Setting ダイアログ
5.  Keyboard help ダイアログ

## text-boxの下側の空白が狭い

### 背景

1.  line-heightで行の高さを設定すると上下に伸びる
2.  上だけに伸びているように見せたい
3.  上はpadding-topで隙間を開けることができる
4.  下の隙間を減らしたい
5.  4.1.8でpadding-topを無視して高さを設定しなおす事で実現

### -- 手段 --

#### 初期表示

1.  annotationを開く
2.  下側の隙間が狭いこと

#### typeGap変更

1.  Setingダイアログを開く
2.  typeGapを変更する
3.  高さが再計算されること
4.  下側の隙間が狭いこと

### リサイズ時に高さが再計算されること

#### 背景

1.  リサイズすると行数が変わるので、高さを再計算します。
2.  4.1.11で対応しました。

#### -- 手段 --

1.  1_annotations.jsonを開く
2.  リサイズする
3.  下側の隙間が狭いこと

## Spanの編集制限

### 子を親の外までのばす

1.  子を親の外までのばす
2.  テキストの選択が解除されること

### 子を選択して親の外までのばす

1.  子を選択する
2.  子を親の外までのばす
3.  alertが表示されること
4.  テキストの選択が解除されること

### 親を子をかぶってちぢめる

1.  子が複数単語の親子spanを作る
2.  選択を解除する
3.  親を子の単語の途中まで縮める

### 親を選択して、子をかぶってちぢめる

1.  子が複数単語の親子spanを作る
2.  親を選択する
3.  親を子の単語の途中まで縮める
4.  alertが表示されること

### 重複したSpanは作れない

1.  Spanになっている単語をマウスオーバーで選択する
2.  文字列として選択できないこと
3.  Spanができないこと

## 最後のspanを耳をひっぱて縮めて消す

### 背景

1.  4.4.1 の開発中
2.  spanを耳をひっぱて縮めたときに、右のspanを選択する機能を追加
3.  最後のspanは右にspanがいない。しかし選択しようとしてエラーを起こした

### -- 手段 --

1.  一番最後のspanを耳をひっぱって縮めて消す
2.  エラーが起きないこと

## TypeGap

### TypeGapのデフォルト値

1.  Settingダイアログを開く
2.  Relationモードが2

### TypeGapを変更したらLineHeightを自動計算する

1.  TypeGapを変更したらLineHeightを自動計算する
2.  Setting DialogのLineHeightの値が更新されること
3.  Gridが正しい位置に表示されること

### TypeGapの値が保存されている

#### 背景

1.  typeGapの値を保存しなくなっていた。
2.  4.1.8で修正

#### -- 手段 --

1.  Relationモードにする
2.  TypeGapを3にする
3.  Simpleモードにする
4.  TypeGapが0になること
5.  Relationモードにする
6.  TypeGapが3になること

## 手動Replicate時に元spanのtypeをコピーすること

### 背景

1.  4.4.1でspanをレプリケーションする際につけるtypeをdefaultから、元spanについているtypeに変更しました

### -- 手段 --

1.  Termモードにする
2.  文字列`gene`のspanにtypeを二種類以上作る
3.  spanを一つだけ選択する
4.  `Replicate`ボタンを押下する
5.  レプリカが作られること
6.  レプリカに、選択していたspanのtypeのentityが一つずつ作られること

## レプリケーション機能

### 手動Replicate

#### Boundary Detection有効時の動作

1.  Spanを選択する
2.  `Replicate`ボタンを押下する
3.  単語単位でレプリカが作られること

#### Boundary Detection無効時の動作

1.  Spanを選択する
2.  `Replicate`ボタンを押下する
3.  文字単位でレプリカが作られること

### 自動Replicate

#### Boundary Detection有効時の動作

1.  `Auto Replicate`ボタンを押下状態にする
2.  単語の一部を選択する
3.  単語単位でレプリカが作られること

#### Boundary Detection無効時の動作

1.  `Auto Replicate`ボタンを押下状態にする
2.  単語の一部を選択する
3.  文字単位でレプリカが作られること
