# 受け入れテスト
共通確認項目
- ブラウザの開発ツールを起動して実行して、エラーが出ないこと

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
### development
1. Safariで  [http://localhost:8000/dev/development.html?config=1_config.json&target=1_annotations.json](http://localhost:8000/dev/development.html?config=1_config.json&target=1_annotations.json) を開く
2. Firefox
3. [http://localhost:8000/dev/development.html?config=1_config.json&target=1_annotations.json](http://localhost:8000/dev/development.html?config=1_config.json&target=1_annotations.json) で開く

### distribute
1. Safariで [http://localhost:8000/dist/demo/bionlp-st-ge/demo-cdn.html?mode=edit](http://localhost:8000/dist/demo/bionlp-st-ge/demo-cdn.html?mode=edit) を開く
2. Firefoxで [http://localhost:8000/dist/demo/bionlp-st-ge/demo-cdn.html?mode=edit](http://localhost:8000/dist/demo/bionlp-st-ge/demo-cdn.html?mode=edit) を開く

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
14. パレットに`http://dbpedia.org/ontology/parent`があること
15. `http://dbpedia.org/ontology/parent`のラベルが空であること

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

## Block Spanを選んで上下キー
### Block Spanに変更して、上キーを押しても選択が切り替わらない
#### 背景
1. type変更時に表示するtypeがなくなったときは、typeだけ消してgridを残していた
2. Block Spanかどうかの判定をgridがあるかどうかで判定(4.2.1で追加)
3. typeがないのにlabelを取得しようとしてエラーを起こした
4. typeが0個のときはgridも消すことにした

#### 手段
1. Spanのtypeを全て`Sentence`に変更する
2. SpanがBlock Spanになること
3. typeが表示されていないこと
4. Spanを選択する
5. `上キー`を押す
6. Block Spanが選択されたままであること

## コントロールバー
### TextAE
1. TextAEをクリックすると新しいタブで`http://textae.pubannotation.org/`が開くこと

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

## configのlabel属性
### 背景
1. 4.3.0からconfigにlabelを設定できるようになりました

### -- 手段 --
1. config入りannotationを指定してエディタをひらく(1_annotation.json)
2. Entityを選択する
3. `w`キーを押して、typeを`http://www.yahoo.co.jp`に変更します
4. typeの表示が`Regulation`になること
5. Vアイコンを押してReadonly-Termモードに切り替える
6. typeのラベルがリンクになること
7. リンクをクリックすると`http://www.yahoo.co.jp`が開くこと

## 複数エディタを切り替えた時に、オートコンプリートのsourceとtargetも切り替わる
### distribute
#### Entity
1. [http://localhost:8000/dist/demo/bionlp-st-ge/demo-multi.html?autocompletion_ws=%2Fdev%2Fautocomplete&mode=edit](http://localhost:8000/dist/demo/bionlp-st-ge/demo-multi.html?autocompletion_ws=%2Fdev%2Fautocomplete&mode=edit) を開く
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

#### Relation
1. [http://localhost:8000/dist/demo/bionlp-st-ge/demo-multi.html?autocompletion_ws=%2Fdev%2Fautocomplete&mode=edit](http://localhost:8000/dist/demo/bionlp-st-ge/demo-multi.html?autocompletion_ws=%2Fdev%2Fautocomplete&mode=edit) を開く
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

## namespace
### 背景
1. 4.1.11からannotations.jsonにnamespaceを書けるようになりました。
2. prefixが_baseだとhttpで始まらない全てのtypeに反映されます。
3. uriで指定した値とtypeが結合して、uriになります。
4. prefixが_http以外はprefixと一致した部分が置きかわります。

### -- 手段 --
1. Readonlyモードでprefix.jsonを開く `open http://localhost:8000/dev/development.html?config=1_config.json&target=prefix.json&mode=View`
2. 最初のSpanのtypeがpubannotation.orgへのリンクになっていること
3. 第二のSpanのtypeが「googleでproteinを検索した結果画面」へのリンクになっていること
4. 第三のSpanのtypeがabc.comへのリンクになっていること(abc.comを開くとabc.go.comへ自動的に遷移します)

### namespaceを更新しない
1. prefix.jsonを開く
2. ソースを表示する
3. namespace に id を追加していないこと

## editorを選択して、editor外をクリックすると、editorが選択解除される
1. フォーカスされない要素をclickしても、エディタを選択解除していませんでした
1. 4.4.2からエディタ外をclick時に、エディタを選択解除します

### -- 手段 --
1. エディタをクリックする
2. エディタが選択されていること（背景色がベージュ）
3. 一番上のinputの横の`Wellcome!`をクリックする
4. エディタが選択解除されること（背景色が白）
5. コントロールバーの`View Mode`アイコンが無効であること
6. コントロールバーの`Term Edit Mode`アイコンが無効であること
7. コントロールバーの`Relation Edit Mode`アイコンが無効であること
8. コントロールバーの`Simple View`アイコンが無効であること
9. コントロールバーの`Setting`アイコンが無効であること

## editorを選択して、editor外inputをクリックすると、editorが選択解除される
1. 4.4.0からエディタのfocus out時に、エディタを選択解除します

### -- 手段 --
1. エディタをクリックする
2. エディタが選択されていること（背景色がベージュ）
3. 一番上のinputをクリックする
4. エディタが選択解除されること（背景色が白）
5. コントロールバーの`View Mode`アイコンが無効であること
6. コントロールバーの`Term Edit Mode`アイコンが無効であること
7. コントロールバーの`Relation Edit Mode`アイコンが無効であること
8. コントロールバーの`Simple View`アイコンが無効であること
9. コントロールバーの`Setting`アイコンが無効であること

### パレットを開いて、エディタを選択解除するとパレットが閉じる
1. エディタをクリックする
2. エディタが選択されていること（背景色がベージュ）
3. Termモードにする
4. Entityを選択する
5. `Select Label [Q]`ボタンをクリックする
6. パレットがボタンの近くに開くこと
7. 一番上のinputをクリックする
8. エディタが選択解除されること（背景色が白）
9. パレットが閉じること

## エディタの下の要素をクリックできる
### 背景
1. テキストの余白が上に大きく、下は少ないようにみせています
2. 実際のテキストはパラグラフの中央にあります
3. エディタの下に透明のパラグラフがはみ出しています
4. はみ出たパラグラフの下の要素がクリックできません
5. 4.4.0でエディタの`over-flow`スタイルに`hidden`属性を設定。はみ出たパラグラフを非表示にしました

### -- 手段 --
1. エディタ1の下のinputをクリックする
2. inputにフォーカスがうつること
3. inputに文字が入力できること

## config指定
### configなし
1. 空のエディタを開く([http://localhost:8000/dist/demo/bionlp-st-ge/demo-empty.html](http://localhost:8000/dist/demo/bionlp-st-ge/demo-empty.html))
2. configなしのannotationを開く(2_annotation.json)
3. Termモードにする
4. Spanを作る
5. typeが`something`であること
6. パレットを開く
7. typeが`something`だけであること

### urlでconfigを指定
1. urlでconfigを指定して、空のエディタを開く([http://localhost:8000/dist/demo/bionlp-st-ge/demo-empty.html?config=/dev/1_config.json](http://localhost:8000/dist/demo/bionlp-st-ge/demo-empty.html?config=/dev/1_config.json))
2. configなしのannotationを開く(2_annotation.json)
3. Termモードにする
4. Spanを作る
5. urlのconfigが使用され、Proteinが青であること

### urlより属性を優先
1. urlでconfigを指定して、configありのエディタを開く([http://localhost:8000/dist/demo/bionlp-st-ge/demo-cdn.html?autocompletion_ws=%2Fdev%2Fautocomplete&?config=/dev/1_config.json](http://localhost:8000/dist/demo/bionlp-st-ge/demo-cdn.html?autocompletion_ws=%2Fdev%2Fautocomplete&?config=/dev/1_config.json))
2. Termモードにする
3. Spanを作る
4. typeが`something`であること

### urlよりannotationファイル内を優先
1. urlでconfigを指定して、空のエディタを開く([http://localhost:8000/dist/demo/bionlp-st-ge/demo-empty.html?config=/dev/1_config.json](http://localhost:8000/dist/demo/bionlp-st-ge/demo-empty.html?config=/dev/1_config.json))
2. config入りannotationを指定してエディタをひらく(1_annotation.json)
3. Termモードにする
4. Spanを作る
5. annotation内のconfigが使用され、Proteinがピンクであること

### 属性よりannotationファイル内をを優先
1. urlでconfigを指定して、configありのエディタを開く([http://localhost:8000/dist/demo/bionlp-st-ge/demo-cdn.html?autocompletion_ws=%2Fdev%2Fautocomplete&?config=/dev/1_config.json](http://localhost:8000/dist/demo/bionlp-st-ge/demo-cdn.html?autocompletion_ws=%2Fdev%2Fautocomplete&?config=/dev/1_config.json))
2. config入りannotationを指定してエディタをひらく(1_annotation.json)
3. Termモードにする
4. Spanを作る
5. annotation内のconfigが使用され、Proteinがピンクであること

## 下キーでSpanとEntityの選択を切り替える
### Safari対応
#### 背景
- SafariにはElement.prototype.closestがない。エラーが起きていた
- 4.3.0でpolyfillを入れて対応

#### 手段
1. Spanを選択
2. 上キーでEntityを選択
3. 下キーでSpanを選択
