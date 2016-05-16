# 受け入れテスト

共通確認項目

- ブラウザの開発ツールを起動して実行して、エラーが出ないこと

## 複数エディタを切り替えた時に、オートコンプリートのsourceとtargetも切り替わる
### Entity
1. [http://localhost:8000/dist/demo/bionlp-st-ge/demo-multi.html](http://localhost:8000/dist/demo/bionlp-st-ge/demo-multi.html) を開く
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
1. [http://localhost:8000/dist/demo/bionlp-st-ge/demo-multi.html](http://localhost:8000/dist/demo/bionlp-st-ge/demo-multi.html) を開く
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

## Rockなannotationを開く
### 一般的な
1. Basic認証（Jin-Dong Kim:passpass）
2. [http://pubannotation.org/projects/private-test/docs/sourcedb/PubMed/sourceid/1394444/annotations.json](http://pubannotation.org/projects/private-test/docs/sourcedb/PubMed/sourceid/1394444/annotations.json)
3. idにコロンを含む
4. [http://pubannotation.org/projects/%E6%96%B0%E7%9D%80%E8%AB%96%E6%96%87%E3%83%AC%E3%83%93%E3%83%A5%E3%83%BC/docs/sourcedb/FirstAuthor/sourceid/10005/divs/0/annotations.json](http://pubannotation.org/projects/%E6%96%B0%E7%9D%80%E8%AB%96%E6%96%87%E3%83%AC%E3%83%93%E3%83%A5%E3%83%BC/docs/sourcedb/FirstAuthor/sourceid/10005/divs/0/annotations.json)
5. 行がたくさん(不正データあり)
6. [http://pubannotation.org/projects/BLAH2015_Annotations_test_5/docs/sourcedb/PMC/sourceid/4300004/divs/16/annotations.json](http://pubannotation.org/projects/BLAH2015_Annotations_test_5/docs/sourcedb/PMC/sourceid/4300004/divs/16/annotations.json)
7. cross Spanがたくさん [http://pubannotation.org/projects/BLAH2015_Annotations_test_5/docs/sourcedb/PMC/sourceid/4300004/divs/1/annotations.json](http://pubannotation.org/projects/BLAH2015_Annotations_test_5/docs/sourcedb/PMC/sourceid/4300004/divs/1/annotations.json)
8. Multi tracks（よく行がズレる。行の高さ調整アイコンをクリックすると正しい表示になる）
9. [http://pubannotation.org/docs/sourcedb/PMC/sourceid/1315279/divs/10/annotations.json](http://pubannotation.org/docs/sourcedb/PMC/sourceid/1315279/divs/10/annotations.json)
10. Spanがたくさん
11. [http://pubannotation.org/projects/genia-medco-coref/docs/sourcedb/PubMed/sourceid/10022882/annotations.json](http://pubannotation.org/projects/genia-medco-coref/docs/sourcedb/PubMed/sourceid/10022882/annotations.json)

## config指定
### configなし
1. 空のエディタを開く([http://localhost:8000/dist/demo/bionlp-st-ge/demo-empty.html](http://localhost:8000/dist/demo/bionlp-st-ge/demo-empty.html))
2. configなしのannotationを開く(2_annotation.json)
3. Termモードにする
4. Spanを作る
5. typeが`something`であること
6. パレットを開く
7. typeが`something`だけであること

### 属性よりannotationファイル内をを優先
1. urlでconfigを指定して、configありのエディタを開く([http://localhost:8000/dist/demo/bionlp-st-ge/demo-cdn.html](http://localhost:8000/dist/demo/bionlp-st-ge/demo-cdn.html))
2. config入りannotationを指定してエディタをひらく(1_annotation.json)
3. Termモードにする
4. Spanを作る
5. annotation内のconfigが使用され、Proteinがピンクであること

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
1. [http://localhost:8000/dist/demo/bionlp-st-ge/demo-multi.html?autocompletion_ws=%2Fdev%2Fautocomplete&mode=edit](http://localhost:8000/dist/demo/bionlp-st-ge/demo-multi.html?autocompletion_ws=%2Fdev%2Fautocomplete&mode=edit) を開く
2. 二つ目のエディタを選択する
3. Entityを選択する
4. `Change Label[W]`ボタンを押す
5. 既存のidを消す
6. `pr`を入力
7. 候補に`production company@http://dbpedia.org/ontology/productionCompany`が表示されること

## ブラウザ対応
1. Safariで [http://localhost:8000/dev/development.html](http://localhost:8000/dev/development.html) を開く
2. Firefoxで [http://localhost:8000/dev/development.html](http://localhost:8000/dev/development.html) を開く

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

#### Editモード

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
  5. Adjust LineHeight
  6. Auto replicate
  7. Boundary Detection
  8. Setting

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
1. 4.5.0からコントロールはエディタ毎に表示します

#### 手段
1. 各エディタの最上部にコントロールバーが表示されないこと
1. 編集可能なエディタを選択する（devではeditor1）
1. エディタの上部にコントロールバーが表示されること
1. エディタをスクロールしたときにコントロールバーがエディタの最上部にいつづけること
1. エディタがスクロールして画面外に出た時は、コントロールバーも一緒に画面外に出ること
1. Viewモードにする
1. コントロールバーが表示されたままであること
1. control属性が`visible`のエディタは選択しなくてもコントロールバーが表示されていること（devではeditor2）
1. control属性が`hidden`のエディタを選択する
1. コントロールバーが表示されないこと（devではeditor3）
1. 編集不可能なエディタを選択する（devではeditor4）
1. コントロールバーが表示されないこと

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

## text-boxの下側の空白が狭い
### 背景
1. line-heightで行の高さを設定すると上下に伸びる
2. 上だけに伸びているように見せたい
3. 上はpadding-topで隙間を開けることができる
4. 下の隙間を減らしたい
5. 4.1.8でpadding-topを無視して高さを設定しなおす事で実現

### -- 手段 --
#### 初期表示
1. annotationを開く
2. 下側の隙間が狭いこと

#### typeGap変更
1. Setingダイアログを開く
2. typeGapを変更する
3. 高さが再計算されること
4. 下側の隙間が狭いこと

### リサイズ時に高さが再計算されること
#### 背景
1. リサイズすると行数が変わるので、高さを再計算します。
2. 4.1.11で対応しました。

#### -- 手段 --
1. 1_annotation.jsonを開く
2. リサイズする
3. 下側の隙間が狭いこと

## Spanの編集制限
### 子を親の外までのばす
1. 子を親の外までのばす
2. テキストの選択が解除されること

### 子を選択して親の外までのばす
1. 子を選択する
2. 子を親の外までのばす
3. alertが表示されること
4. テキストの選択が解除されること

### 親を子をかぶってちぢめる
1. 子が複数単語の親子spanを作る
2. 選択を解除する
3. 親を子の単語の途中まで縮める

### 親を選択して、子をかぶってちぢめる
1. 子が複数単語の親子spanを作る
2. 親を選択する
3. 親を子の単語の途中まで縮める
4. alertが表示されること

### 重複したSpanは作れない
1. Spanになっている単語をマウスオーバーで選択する
2. 文字列として選択できないこと
3. Spanができないこと

## 最後のspanを耳をひっぱて縮めて消す
### 背景
1. 4.4.1 の開発中
2. spanを耳をひっぱて縮めたときに、右のspanを選択する機能を追加
3. 最後のspanは右にspanがいない。しかし選択しようとしてエラーを起こした

### 手段
1. 一番最後のspanを耳をひっぱって縮めて消す
2. エラーが起きないこと

## TypeGap
### TypeGapのデフォルト値
1. Settingダイアログを開く
2. Relationモードが2

### TypeGapを変更したらLineHeightを自動計算する
1. TypeGapを変更したらLineHeightを自動計算する
2. Setting DialogのLineHeightの値が更新されること
3. Gridが正しい位置に表示されること

### TypeGapの値が保存されている
#### 背景
1. typeGapの値を保存しなくなっていた。
2. 4.1.8で修正

#### -- 手段 --
1. Relationモードにする
2. TypeGapを3にする
3. Simpleモードにする
4. TypeGapが0になること
5. Relationモードにする
6. TypeGapが3になること

## 手動Replicate時に元spanのtypeをコピーすること
### 背景
1. 4.4.1でspanをレプリケーションする際につけるtypeをdefaultから、元spanについているtypeに変更しました

### 手段
1. Termモードにする
2. 文字列`gene`のspanにtypeを二種類以上作る
3. spanを一つだけ選択する
4. `Replicate`ボタンを押下する
5. レプリカが作られること
6. レプリカに、選択していたspanのtypeのentityが一つずつ作られること

## レプリケーション機能
### 手動Replicate
#### Boundary Detection有効時の動作
1. Spanを選択する
2. `Replicate`ボタンを押下する
3. 単語単位でレプリカが作られること

#### Boundary Detection無効時の動作
1. Spanを選択する
2. `Replicate`ボタンを押下する
3. 文字単位でレプリカが作られること

### 自動Replicate
#### Boundary Detection有効時の動作
1. `Auto Replicate`ボタンを押下状態にする
2. 単語の一部を選択する
3. 単語単位でレプリカが作られること

#### Boundary Detection無効時の動作
1. `Auto Replicate`ボタンを押下状態にする
2. 単語の一部を選択する
3. 文字単位でレプリカが作られること

## 削除ボタンが有効になる
### 背景
1. 4.4.1開発中のバグ
2. 選択モデル中のリファクタリング中に、関数を呼ぶべきところを()をつけずに呼んでいました

### Termモード
1. Termモードにする
2. Entityを選択する
3. 削除ボタンが有効になること
4. Spanを選択する
5. 削除ボタンが有効になること
6. 選択解除する
7. 削除ボタンが無効になること

### Relation-editモード
1. Relation-editモードにする
2. Relationを選択する
3. 削除ボタンが有効になること
4. 選択解除する
5. 削除ボタンが無効になること

## 選択中に削除すると右の要素を選択する
### Span
1. Spanを選択する
2. Spanを削除する
3. 右のSpanが選択されること

### Entity label
1. Entity labelを選択する
2. Entity labelを削除する
3. 右のEntity labelが選択されること

### Entity
1. Entityを選択する
2. Entityを削除する
3. 右のEntityが選択されること

### Relationは選択解除
1. Relationを選択する
2. Relationを削除する
3. 選択解除されること

## spanを縮めて消した時に、次のspanを選択
### 背景
1. 4.4.1で対応
2. ボタンか`d`キーでspanを削除した時は、右のspanを選択していたが、spanを縮めて削除した時は選択していなかった

## Boundary Detection有効時
### spanの耳をひっぱてちぢめる
1. Termモードにする
2. `Boundary Detection`ボタンを押下状態にする
3. spanを選択せずに右から縮めてspanを消す
4. 右のspanが選択されること
5. spanを選択せずに左から縮めてspanを消す
6. 右のspanが選択されること
7. spanを選択して右から縮めてspanを消す
8. 右のspanが選択されること
9. spanを選択して左から縮めてspanを消す
10. 右のspanが選択されること

### spanをまたいでちぢめる
1. Termモードにする
2. `Boundary Detection`ボタンを押下状態にする
3. spanを選択せずに右から縮めてspanを消す
4. 右のspanが選択されること
5. spanを選択せずに左から縮めてspanを消す
6. 右のspanが選択されること
7. spanを選択して右から縮めてspanを消す
8. 右のspanが選択されること
9. spanを選択して左から縮めてspanを消す
10. 右のspanが選択されること

## Boundary Detection無効時
### spanの耳をひっぱてちぢめる
1. Termモードにする
2. `Boundary Detection`ボタンを押上状態にする
3. spanを選択せずに右から縮めてspanを消す
4. 右のspanが選択されること
5. spanを選択せずに左から縮めてspanを消す
6. 右のspanが選択されること
7. spanを選択して右から縮めてspanを消す
8. 右のspanが選択されること
9. spanを選択して左から縮めてspanを消す
10. 右のspanが選択されること

### spanをまたいでちぢめる
1. Termモードにする
2. `Boundary Detection`ボタンを押上状態にする
3. spanを選択せずに右から縮めてspanを消す
4. 右のspanが選択されること
5. spanを選択せずに左から縮めてspanを消す
6. 右のspanが選択されること
7. spanを選択して右から縮めてspanを消す
8. 右のspanが選択されること
9. spanを選択して左から縮めてspanを消す
10. 右のspanが選択されること

### アイコンの並び順
#### 背景
1. 以前は`i`がありました。削除しました
2. 4.1.12で高さ調整アイコンを追加しました
3. 4.1.13で`setting`アイコンをギアに変更しました
4. 4.1.17でアイコンの並び順を変更しました

#### -- 手段 --
1. 一番右に`i`アイコンが表示されないこと
2. 左から次の順でアイコンが並ぶこと
  1. Import
  2. Upload
  3. View Mode
  4. Term Edit Mode
  5. Relation Edit Mode
  6. Simple View
  7. Adjust LineHeight

3. 一番右にキーボードヘルプアイコンが表示されること
4. 右から2番目にギアのアイコンが表示されること

## モード切り替えボタン
### 背景
1. モード切り替えが分かりずらい
2. 4.1.16でモード切り替え用のボタンを追加しました
