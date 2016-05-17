# 受け入れテスト

共通確認項目

- ブラウザの開発ツールを起動して実行して、エラーが出ないこと

## multi tracks

### Viewモード

#### 背景

1. 4.1.13からViewモードでは、トーストを表示しません。
2. 4.1.13からViewモードでは、`Upload`ボタンを有効にしません。

#### -- 手段 --

1. Viewモードにする
2. `multi_tracks.json`を開く
3. 読み込んだ時にトーストが表示されないこと
4. `Upload`ボタンが無効なこと

### Editモード

#### 背景

1. multi tracksでもjson上のannotation.textの位置は変わりません。
2. JSON validatorの導入時にannotation.textをtrack内から取ろうとするバグがありました。
3. 4.1.10でalertからトーストに表示方法を変更しました

#### -- 手段 --

1. Editモードにする
2. multi_tracks.jsonが読み込めること
3. 読み込んだ時にトーストが表示されること
4. 文面は`track annotations have been merged to root annotations.`
5. Relationにtrack idが表示されること
6. `Upload`ボタンが有効なこと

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

## idなしdenotationへのid自動採番

### idなしdenotationの読み込み

#### 背景

1. annotation.jsonに記載するdenotationはidが必須でした
2. idがない場合に、自動でidを振る機能を4.1.8で追加しました

#### -- 手段 --

1. idがないdenotiationとTxxなidを持つdenotationをもつannotation.jsonを開く(1_annotations.json)
2. `no id`エンティティをホバーしたらTxxなidが表示されること
3. idがないRelationにidが表示されること（1_annotations.jsonの場合はR13）
4. annotationをソース表示する
5. idがないModificationにidが設定されていること（1_annotations.jsonの場合はM12）

### idなしdenotation入りのmultitrack読み込み

#### 背景

1. multitrackのannotation.jsonでもidを自動採番します
2. multitrackでは読み込み時にIDの重複を避けるために`trackX_`なプレフィックスをつけて読み込みます
3. Entity追加時には`Txx`形式で、trackを無視した連番で自動採番します
4. idなしdenotationは後者と同じ方式で`Txx`形式で自動採番します

#### -- 手段 --

1. idがないdenotiationを持つmultitrackなannotation.jsonを開く(multi_track.json)
2. `no id t2`エンティティをホバーしたら`T2`が表示されること
3. `no id t1`エンティティをホバーしたら`T1`が表示されること
4. idがないRelationにid`R1`が表示されること
5. annotationをソース表示する
6. idがないModificationにid`M1`が設定されていること

## Term/Simple 自動切り替え

### Termモードになるannotationの初期表示

1. 編集モードで開く
2. Relationのあるannotationを読み込む
3. （devではeditor1、distでは1_annotations.jsonを読み込む）
4. Termボタンが押下状態であること
5. Simpleボタンが押下状態でないこと

### Simpleモードになるannotaionの初期表示

1. Relationがなく同一typeのEntityを複数もつSpanがないannotationを読み込む
2. （devではeditor2、distでは2_annotations.jsonを読み込む）
3. Termボタンが押下状態であること
4. Simpleボタンが押下状態であること

## RelationモードからTerm/Simpleへの自動切り替え

### Termモードになる場合

1. Relationがあるannotationを読み込む
2. （devではeditor1、distでは1_annotations.jsonを読み込む）
3. Relationボタンを押す
4. Relationモードになること
5. Termボタンを押す
6. Termモードになること

### Simpleモードになる場合

1. Relationがなく同一typeのEntityを複数もつSpanがないannotationを読み込む
2. （devではeditor2、distでは2_annotations.jsonを読み込む）
3. Relationボタンを押す
4. Relationモードになること
5. Termボタンを押す
6. Simpleモードになること

## DOMのidからidの`:`または`.`を削除

### 背景

1. annotation.jsonのidからEntityのDOMのidを生成している
2. idに`:`または`.`が含まれていると、擬似クラス、クラスセレクタと見なされidとして指定できなくなる
3. 4.1.14で対応しました。
4. DOMのidからidの`:`または`.`を削除します。

### -- 手段 --

1. Editモードで実施
2. 1_annotations.jsonを読みこむ
3. `null`のEntityをクリックできること
4. `null`のEntityのidが`editor1__EE1ab`であること
5. `null`のEntityのtitleが`E1:a:b`であること
6. `parent`のEntityをクリックできること
7. `parent`のEntityのidが`editor1__ET1ab`であること
8. `parent`のEntityのtitleが`T1.a.b`であること

## Ctrl/Cmdを押して複数選択

1. 要素を複数選択する

  1. Span
  2. Entity
  3. Relation

2. SpanとEntityは同時に選択できる

3. EntityとRelationは同時に選択できる(Entity -> Relationの順のみ)

## Modificationのあるオブジェクトを削除

### 背景

1. Modificationのあるオブジェクトを削除するとエラーが起きるバグがありました
2. renderModificationを抽出する際に、buttonStateHelperの渡し漏れです
3. 4.1.8の開発中に発生して修正しました

### -- 手段 --

1. 1_annotations.jsonを開く
2. Modificationを持つEntityを削除します
3. Modificationを持つRelationを削除します

## ダイアログを閉じたときにエディタが選択されている

### 背景

1. jQueryダイアログの閉じるボタンをクリックしたときに、エディタ外をクリックしたと判定してエディタの選択を解除していました
2. 4.5.0でjQueryダイアログ上のクリックイベントを無視するようにしました

### -- 手段 --

1. 一つ目のエディタを選択する
2. `Hキー`を押す
3. キーボードヘルプが表示されること
4. 右上のXボタンをクリックする
5. 一つ目のエディタを選択されたままであること（背景色がベージュ）

## JavaScriptでURLパラメータから属性に設定した値が反映されること

### 背景

1. 4.5.0でURLパラメータを読むのをやめました
2. 外部のJavaScriptでtextae-editorに設定した属性は読みます

### -- 手段 --

1. <http://localhost:8000/dist/textae.html?mode=edit&source=%2Fdev%2F1_annotations.json> を開く
2. 1_annotationsが表示されること
3. 一つ目のエディタを選択する
4. Editモードであること

## 複数エディタを切り替えた時に、オートコンプリートのsourceとtargetも切り替わる

### Entity

1. <http://localhost:8000/dist/demo/bionlp-st-ge/demo-multi.html> を開く
2. 一つ目のエディタを選択する
3. Entityを選択する
4. `Change Label[W]`ボタンを押す
5. 既存のidを消す
6. `pr`を入力
7. `productionCompany@http://dbpedia.org/ontology/productionCompany`を選択
8. EntityのラベルがproductionCompanyになること
9. 二つ目のエディタを選択する
10. Entityを選択する
11. `Change Label[W]`ボタンを押す
12. 既存のidを消す
13. `Ya`を入力
14. `Yahoo!@http://www.yahoo.co.jp`を選択
15. EntityのラベルがYahoo!になること

### Relation

1. <http://localhost:8000/dist/demo/bionlp-st-ge/demo-multi.html> を開く
2. 一つ目のエディタを選択する
3. Relationを選択する
4. `Change Label[W]`ボタンを押す
5. 既存のidを消す
6. `pr`を入力
7. `productionCompany@http://dbpedia.org/ontology/productionCompany`を選択
8. Relationのラベルがrelatian IDとURLになること
9. 二つ目のエディタを選択する
10. Relationを選択する
11. `Change Label[W]`ボタンを押す
12. 既存のidを消す
13. `Yahoo!`を入力
14. `OK`をクリック
15. Relationのラベルがrelatian IDと`Yahoo!`になること

## config指定

### configなし

1. 空のエディタを開く(<http://localhost:8000/dist/demo/bionlp-st-ge/demo-empty.html>)
2. configなしのannotationを開く(2_annotation.json)
3. Termモードにする
4. Spanを作る
5. typeが`something`であること
6. パレットを開く
7. typeが`something`だけであること

### 属性よりannotationファイル内をを優先

1. configありのエディタを開く(<http://localhost:8000/dist/demo/bionlp-st-ge/demo-cdn.html>)
2. config入りannotationを指定してエディタをひらく(1_annotations.json)
3. Termモードにする
4. Spanを作る
5. annotation内のconfigが使用され、Proteinがピンクであること

## annotationなし

### 背景

1. 開発中はannotationなしで開きません。エラーの見落としが多いです。
2. `4.4.0`から、annotationがない時はデフォルト文字列を表示します。

### -- 手段 --

#### Viewモード

1. `http://localhost:8000/dist/demo/bionlp-st-ge/demo-empty.html` を開く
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

## Rockなannotationを開く

### 一般的な

1. Basic認証（Jin-Dong Kim:passpass）
2. <http://pubannotation.org/projects/private-test/docs/sourcedb/PubMed/sourceid/1394444/annotations.json>
3. idにコロンを含む
4. <http://pubannotation.org/projects/%E6%96%B0%E7%9D%80%E8%AB%96%E6%96%87%E3%83%AC%E3%83%93%E3%83%A5%E3%83%BC/docs/sourcedb/FirstAuthor/sourceid/10005/divs/0/annotations.json>
5. 行がたくさん(不正データあり)
6. <http://pubannotation.org/projects/BLAH2015_Annotations_test_5/docs/sourcedb/PMC/sourceid/4300004/divs/16/annotations.json>
7. cross Spanがたくさん <http://pubannotation.org/projects/BLAH2015_Annotations_test_5/docs/sourcedb/PMC/sourceid/4300004/divs/1/annotations.json>
8. Multi tracks（よく行がズレる。行の高さ調整アイコンをクリックすると正しい表示になる）
9. <http://pubannotation.org/docs/sourcedb/PMC/sourceid/1315279/divs/10/annotations.json>
10. Spanがたくさん
11. <http://pubannotation.org/projects/genia-medco-coref/docs/sourcedb/PubMed/sourceid/10022882/annotations.json>

## type編集時のオートコンプリート

### 背景

- 4.3.0でオートコンプリートを導入
- ラベルでconfigとsource serverを検索します

### 手段

#### Entity

1. Termモードにする
2. Entityを選択する
3. `Change Label[W]`ボタンを押す
4. 既存のidを消す
5. `pa`を入力
6. 候補に`parent@http://dbpedia.org/ontology/parent`と`productionCompany@http://dbpedia.org/ontology/productionCompany`が表示されること
7. `parent@http://dbpedia.org/ontology/parent`を選択する
8. labelが`parent`になること
9. idが`http://dbpedia.org/ontology/parent`になること
10. `OK`ボタンを押す
11. Entityのラベルが`parent`になること

#### Relation

1. Relationモードにする
2. Relationを選択する
3. `Change Label[W]`ボタンを押す
4. 既存のidを消す
5. `pa`を入力
6. 候補に`parent@http://dbpedia.org/ontology/parent`と`productionCompany@http://dbpedia.org/ontology/productionCompany`が表示されること
7. `parent@http://dbpedia.org/ontology/parent`を選択する
8. labelが`parent`になること
9. idが`http://dbpedia.org/ontology/parent`になること
10. `OK`ボタンを押す
11. RelationのラベルがRelation IDと`http://dbpedia.org/ontology/parent`になること

#### configを優先して表示＠distribute

1. <http://localhost:8000/dist/demo/bionlp-st-ge/demo-multi.html?autocompletion_ws=%2Fdev%2Fautocomplete&mode=edit> を開く
2. 二つ目のエディタを選択する
3. Entityを選択する
4. `Change Label[W]`ボタンを押す
5. 既存のidを消す
6. `pr`を入力
7. 候補に`production company@http://dbpedia.org/ontology/productionCompany`が表示されること

## ブラウザ対応

1. Safariで <http://localhost:8000/dev/development.html> を開く
2. Firefoxで <http://localhost:8000/dev/development.html> を開く

## 起動パラメータsource

### 背景

1. annotation.jsonを指定するパラメータをtargetからsourceに変えました
2. 後方互換性を考慮してtargetも使えます
3. 両方指定された場合はsourceを優先します
4. 厳密な優先順位は
5. htmlの属性のsource
6. htmlの属性のtarget

### -- 手段 --

1. `target`を使ってannotationが読み込めること(editor1)
2. htmlの属性で、`source`と`target`を両方指定したら`source`に指定したannotation.jsonが読み込まれること(editor2)

## コントロールバー

### エディタ毎に表示

#### 背景

1. 4.4.3まで複数エディタがあってもコントロールを一つ表示していました
2. 4.5.0からコントロールはエディタ毎に表示します

#### 手段

1. 各エディタの最上部にコントロールバーが表示されないこと
2. 編集可能なエディタを選択する（devではeditor1）
3. エディタの上部にコントロールバーが表示されること
4. エディタをスクロールしたときにコントロールバーがエディタの最上部にいつづけること
5. エディタがスクロールして画面外に出た時は、コントロールバーも一緒に画面外に出ること
6. Viewモードにする
7. コントロールバーが表示されたままであること
8. control属性が`visible`のエディタは選択しなくてもコントロールバーが表示されていること（devではeditor2）
9. control属性が`hidden`のエディタを選択する
10. コントロールバーが表示されないこと（devではeditor3）
11. 編集不可能なエディタを選択する（devではeditor4）
12. コントロールバーが表示されないこと

### TextAE

1. TextAEをクリックすると新しいタブで`http://textae.pubannotation.org/`が開くこと

## メッセージをtoastrで表示

### SimpleモードでのEntity追加

#### 背景

1. SimpleモードではEntityを追加しても反応がありません
2. 4.1.8で追加時にトースト表示することにしました

#### -- 手段 --

1. Simpleモードにする
2. 既存のSpanを選択する
3. `E`キーを連打する
4. トーストメッセージが表示されること
5. 戻してやり直す
6. トーストメッセージが表示されないこと

### 保存時メッセージ

#### 背景

1. ステータスバーにメッセージを表示していました。
2. エディタが大きいと隠れていた
3. トーストを使って表示します

#### -- 手段 --

1. annotationを保存する
2. 右上に`annotation saved`と緑色のトースト表示がされること
3. サーバを落とす
4. サーバにannotationを保存する
5. 右上に`could not save`と赤色のトースト表示がされること

## 保存

### URL

1. 変更する
2. 保存ダイアログを開く
3. URLに保存する
4. 指定したファイル名`.dev_data.json`のファイルができていること
5. 指定したファイル名`.dev_data.json`のファイルに変更内容が反映されていること

### Local

1. 変更する
2. 保存ダイアログを開く
3. Localに保存する
4. 指定したファイル名のファイルがダウンロードできること (Safariではダウンロードさずに遷移する)
5. ダウンロードしたファイルに変更内容が反映されていること

### Clipboard

1. 変更する
2. 保存ダイアログを開く
3. `Click to see the json source in a new window`をクリックする
4. 新しいタブが開いてannotation.jsonが表示されること
5. 表示したjsonに変更内容が反映されていること

### saveボタン制御

1. 保存ダイアログを開く
2. URLを空にする
3. Saveボタンが無効になること

## Simpleモード

### 動作確認

1. 編集モードで開く
2. Simpleボタンをおして、Simpleモードに切り替える
3. SettingダイアログのtypeGapの背景色がグレーになり変更できないこと
4. エディタ上にintstanceが表示されないこと
5. エディタ上にRelationが表示されないこと

## ダイアログがjQuery UI ダイアログで統一されていること

1. Load ダイアログ
2. Save ダイアログ
3. Change label ダイアログ
4. Setting ダイアログ
5. Keyboard help ダイアログ
