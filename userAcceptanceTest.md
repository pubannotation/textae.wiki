# 受け入れテスト

共通確認項目
- ブラウザの開発ツールを起動して実行して、エラーが出ないこと

## パレット
### パレットは画面サイズに合わせて縮小する
1. ブラウザのウインドウサイズをパレットより小さい頃する
1. Termモードにする
1. entityを選択する
1. `Q`キーを押す
1. パレットが画面からはみ出ないこと
1. パレットの上下に1pxずつ隙間ができること

### パレットは画面の下からはみ出ない
1. Termモードにする
1. 一番下の行のentityを選択する
1. `Q`キーを押す
1. パレットが画面からはみ出ないこと

### パレットを開く
1. Termモードにする
1. entityを選択する
1. `Select Label [Q]`ボタンをクリックする
1. パレットがボタンの近くに開くこと
1. `Q`キーを押す
1. パレットがマウスカーソルの近くに開くこと

### モードに応じて表示するtypeを変更
#### Termモード
1. Termモードにする
1. パレットを開く
1. entityのtypeが表示されること

#### Simpleモード
1. Simpleモードにする
1. パレットを開く
1. entityのtypeが表示されること

#### Relationモード
1. Relationモードにする
1. パレットを開く
1. relationのtypeが表示されること

#### Readonly-Termモード
1. Readonly-Termモードにする
1. パレットが開けないこと

### パレットの表示項目
1. config入りannotationを指定してEditorをひらく(1_annotation.json)
1. Termモードにする
1. パレットを開く
1. 全行にtypeのidが表示されること
1. idが`http://wwww.yahoo.co.jp`のtypeのlabelに`Regulation`が表示されること
1. idがURLのtypeの右端にアイコンが表示される
1. Relationモードにする
1. パレットを開く
1. 全行にtypeのidが表示されること

### typeの変更
1. config入りannotationを指定してEditorをひらく(1_annotation.json)
1. Termモードにする
1. entityを選択する
1. パレットを開く
1. idが`http://wwww.yahoo.co.jp`のtypeのを選択する
1. entityのラベルが`Regulation`になること
1. Vアイコンを押してReadonly-Termモードに切り替える
1. typeのラベルがリンクになること
1. リンクをクリックすると`http://www.yahoo.co.jp`が開くこと

### default typeの変更
1. config入りannotationを指定してEditorをひらく(1_annotation.json)
1. Termモードにする
1. entityを選択する
1. パレットを開く
1. idが`Gene_expression`のtypeのラジオボタンを選択する
1. 新しくspanを作る
1. spanのentityのtypeが`Gene_expression`であること
1. パレットを開く
1. idが`Gene_expression`のtypeのラジオボタンが選択されていること

## オートコンプリートで検索するときにラベルをクリアする
### entity
1. Termモードにする
1. entityを選択する
1. `Change Label[W]`ボタンを押す
1. 既存のidを消す
1. `pa`を入力
1. 候補に`parent@http://dbpedia.org/ontology/parent`と`productionCompany@http://dbpedia.org/ontology/productionCompany`が表示されること
1. `parent@http://dbpedia.org/ontology/parent`を選択する
1. labelが`parent`になること
1. idが`http://dbpedia.org/ontology/parent`になること
1. `OK`ボタンを押す
1. entityのラベルが`parent`になること
1. `Change Label[W]`ボタンを押す
1. 既存のidに1を追加する
1. `OK`ボタンを押す
1. entityのラベルが`parent1`になること

### relation
1. Termモードにする
1. relationを選択する
1. `Change Label[W]`ボタンを押す
1. 既存のidを消す
1. `pa`を入力
1. 候補に`parent@http://dbpedia.org/ontology/parent`と`productionCompany@http://dbpedia.org/ontology/productionCompany`が表示されること
1. `parent@http://dbpedia.org/ontology/parent`を選択する
1. labelが`parent`になること
1. idが`http://dbpedia.org/ontology/parent`になること
1. `OK`ボタンを押す
1. relationのラベルがrelation IDと`http://dbpedia.org/ontology/parent`になること
1. `Change Label[W]`ボタンを押す
1. 既存のidの末尾を1文字消す
1. `OK`ボタンを押す
1. relationのラベルがrelation IDと`http://dbpedia.org/ontology/paren`になること


## type編集をannotationファイルに保存
### entity
1. Termモードにする
1. entityを選択する
1. `Change Label[W]`ボタンを押す
1. 既存のidを消す
1. `pr`を入力
1. `productionCompany@http://dbpedia.org/ontology/productionCompany`を選択
1. `Upload [U]`ボタンを押す
1. `Click to see the json source in a new window.`をクリック
1. `config.entity types`に`{"id":"http://dbpedia.org/ontology/productionCompany","label":"productionCompany"}`が含まれていること

### relation
1. Relationモードにする
1. relationを選択する
1. `Change Label[W]`ボタンを押す
1. 既存のidを消す
1. `pr`を入力
1. `productionCompany@http://dbpedia.org/ontology/productionCompany`を選択
1. `Upload [U]`ボタンを押す
1. `Click to see the json source in a new window.`をクリック
1. `config.relation types`に`{"id":"http://dbpedia.org/ontology/productionCompany","label":"productionCompany"}`が含まれていること

## 複数editorを切り替えた時に、オートコンプリートのsourceとtargetも切り替わる
### distribute
#### entity
1.  http://localhost:8000/dist/demo/bionlp-st-ge/demo-multi.html?autocompletion_ws=%2Fdev%2Fautocomplete&mode=edit を開く
1. 一つ目のエディタを選択する
1. entityを選択する
1. `Change Label[W]`ボタンを押す
1. 既存のidを消す
1. `pr`を入力
1. `productionCompany@http://dbpedia.org/ontology/productionCompany`を選択
1. entityのラベルがproductionCompanyになること
1. 二つ目のエディタを選択する
1. entityを選択する
1. `Change Label[W]`ボタンを押す
1. 既存のidを消す
1. `Ya`を入力
1. `Yahoo!@http://www.yahoo.co.jp`を選択
1. entityのラベルがYahoo!になること

#### relation
1.  http://localhost:8000/dist/demo/bionlp-st-ge/demo-multi.html?autocompletion_ws=%2Fdev%2Fautocomplete&mode=edit を開く
1. 一つ目のエディタを選択する
1. relationを選択する
1. `Change Label[W]`ボタンを押す
1. 既存のidを消す
1. `pr`を入力
1. `productionCompany@http://dbpedia.org/ontology/productionCompany`を選択
1. relationのラベルがrelatian IDとURLになること
1. 二つ目のエディタを選択する
1. relationを選択する
1. `Change Label[W]`ボタンを押す
1. 既存のidを消す
1. `Ya`を入力
1. `Yahoo!@http://www.yahoo.co.jp`を選択
1. relationのラベルがrelatian IDとURLになること

## type編集時のオートコンプリート
### 背景
- 4.3.0でオートコンプリートを導入
- ラベルでconfigとsource serverを検索します

### 手段
#### entity
1. Termモードにする
1. entityを選択する
1. `Change Label[W]`ボタンを押す
1. 既存のidを消す
1. `pa`を入力
1. 候補に`parent@http://dbpedia.org/ontology/parent`と`productionCompany@http://dbpedia.org/ontology/productionCompany`が表示されること
1. `parent@http://dbpedia.org/ontology/parent`を選択する
1. labelが`parent`になること
1. idが`http://dbpedia.org/ontology/parent`になること
1. `OK`ボタンを押す
1. entityのラベルが`parent`になること

#### relation
1. Termモードにする
1. relationを選択する
1. `Change Label[W]`ボタンを押す
1. 既存のidを消す
1. `pa`を入力
1. 候補に`parent@http://dbpedia.org/ontology/parent`と`productionCompany@http://dbpedia.org/ontology/productionCompany`が表示されること
1. `parent@http://dbpedia.org/ontology/parent`を選択する
1. labelが`parent`になること
1. idが`http://dbpedia.org/ontology/parent`になること
1. `OK`ボタンを押す
1. relationのラベルがrelation IDと`http://dbpedia.org/ontology/parent`になること

#### configを優先して表示＠distribute
1.  http://localhost:8000/dist/demo/bionlp-st-ge/demo-multi.html?autocompletion_ws=%2Fdev%2Fautocomplete&mode=edit を開く
1. 二つ目のエディタを選択する
1. entityを選択する
1. `Change Label[W]`ボタンを押す
1. 既存のidを消す
1. `pr`を入力
1. 候補に`production company@http://dbpedia.org/ontology/productionCompany`が表示されること

## typeのconfigのundo/redo
### 背景
- オートコンプリートで選択したtypeをconfigに保存します
- undo/redoが可能です

### entity 追加
1. Termモードにする
1. entityを選択する
1. `Change Label[W]`ボタンを押す
1. 既存のidを消す
1. `pa`を入力
1. `parent@http://dbpedia.org/ontology/parent`を選択する
1. `OK`ボタンを押す
1. `Select Label [Q]`ボタンをクリックする
1. パレットに`http://dbpedia.org/ontology/parent`があること
1. `http://dbpedia.org/ontology/parent`のラベルが`parent`であること
1. `Unod [Z]`ボタンをクリックする
1. entityのラベルが変更前に戻ること
1. `Select Label [Q]`ボタンをクリックする
1. パレットに`http://dbpedia.org/ontology/parent`があること
1. `http://dbpedia.org/ontology/parent`のラベルが空であること

### relation 追加
1. Termモードにする
1. relationを選択する
1. `Change Label[W]`ボタンを押す
1. 既存のidを消す
1. `pa`を入力
1. `parent@http://dbpedia.org/ontology/parent`を選択する
1. `OK`ボタンを押す
1. `Select Label [Q]`ボタンをクリックする
1. パレットに`http://dbpedia.org/ontology/parent`があること
1. `http://dbpedia.org/ontology/parent`のラベルが`parent`であること
1. `Unod [Z]`ボタンをクリックする
1. relationのラベルが変更前に戻ること
1. `Select Label [Q]`ボタンをクリックする
1. パレットに`http://dbpedia.org/ontology/parent`があること
1. `http://dbpedia.org/ontology/parent`のラベルが空であること

## typeの編集
### 編集ダイアログ
#### Change Label[W]ボタン
1. Termモードにする
1. entityを選択する
1. `Change Label[W]`ボタンを押す
1. 編集ダイアログが開くこと
1. ダイアログのタイトルが`Please enter new id`であること
1. 選択したentityのtypeのidが表示されること

#### Wキー
1. Termモードにする
1. entityを選択する
1. `W`キーを押す
1. 編集ダイアログが開くこと

### Relationモード
1. Relationモードにする
1. relationを選択する
1. `W`キーを押す
1. 編集ダイアログが開くこと
1. 選択したrelationのtypeのidが表示されること

### 編集確定
#### OKボタン
1. Termモードにする
1. entityを選択する
1. `W`キーを押す
1. 編集ダイアログが開くこと
1. 文字を変更する
1. `OK`ボタンを押す
1. entityのidが変わること

#### Enterキー
1. Termモードにする
1. entityを選択する
1. `W`キーを押す
1. 編集ダイアログが開くこと
1. 文字を変更する
1. `Enter`キーを押す
1. entityのidが変わること

### 編集キャンセル
#### 閉じるボタン
1. Termモードにする
1. entityを選択する
1. `W`キーを押す
1. 編集ダイアログが開くこと
1. 文字を変更する
1. `X`ボタンを押す
1. entityのidが変わらないこと

#### Escキー
1. Termモードにする
1. entityを選択する
1. `W`キーを押す
1. 編集ダイアログが開くこと
1. 文字を変更する
1. `Esc`キーを押す
1. entityのidが変わらないこと

### 複数選択時は元の文字列は表示されない
#### 背景
1. どの要素のtypeを表示すればいいのかわからないので

#### -- 手段 --
1. Termモードにする
1. 複数entityを選択する
1. typeを編集する
1. 空文字が表示されること
1. Relationモードにする
1. 複数relationを選択する
1. typeを編集する
1. 空文字が表示されること

### entityとrelationを同時に選択した時はrelationのtypeを表示
#### 背景
1. selectionModelはidだけを保持しています
1. idは外部（anntation.js）から指定されることがあります
1. idだけでは何を選択しているかわかりません
1. selectionModelはentityとrelationに分かれています
1. 編集モードに応じて参照するselectionModelを切り替えます

#### -- 手段 --
1. Relationモードにする
1. entityを選択する
1. Ctrlを押しながらrelationを選択する
1. typeを編集する
1. relationの元の文字列が表示されること

### 編集後も選択状態を保持
1. Simpleモードにする
1. typeを選択する
1. typeを編集する
1. type編集後もラベルが選択されていること

## Block Span
### Block Spanを通常のspanに戻したら、entityが表示されること
#### 背景
1. 4.2.1から発生
1. 上キーの移動可能チェックにGridのDOMの有無を使うことにした
1. entityがなくなったpaneとgridを消す
1. entityのtypeを変更時に、新しいentityを作って、古いentityを消す順に変更
1. entityの削除で、同じtitleのDOMの一つ目だけが取れていたため、通常spanでは上手く動いた
1. Block spanは古いentityがないため、新しいentityを削除した
1. 処理順を、古いentityを削除、新しいentityを作成、entityがなくなったpaneとgridを消すの3段階に変更して、対応

#### 手段
1. Termモードにする
1. 通常のspanを作る
1. typeをSentenceに変える
1. Block spanに変わる
1. typeをProteinに変える
1. spanにtypeとentityが表示されること

### Block Spanに他のtypeをつけたら折り返しをやめる
#### 背景
block spanにSentence以外のtypeを作ると上手く表示できない。
1. gridはdivなので折り返せない。位置がズレる
1. block spanでなくなった時にgrid位置が再計算しないとズレたままになる
1. block spanにSentence以外のtypeをつけたら、通常spanになって正しい位置に表示されることを確認

#### -- 手段 --
1. 行を越えるspanを作る
1. 折り返さないこと
1. typeをSentenceに変える
1. Block spanに変わる
1. 折り返すこと
1. 他のtypeを追加する
1. 折り返しをやめること
1. 追加したtypeの高さがBlock Spanの真上であること
1. 追加したtypeの幅がBlock Spanと同じであること
1. 追加したtypeの左端がBlock Spanと同じであること
1. 色はピンクのままであること

## Relationの編集
### ctrl
1. ctrlを押しながらrelationを作る
1. 選んでいたentityと作ったrelationが選択される

### shift
1. shiftを押しながらrelationを作る
1. あとに選んだentityと作ったrelationが選択される

### relation付きのspanを移動
1. relation付きのspanを移動
1. relationが選択されないこと

## shiftを押してspanを選択
### 背景
1. spanのidを文字列順ソートして、正しい並び順を取得できなかったことがあります

### -- 手段 --
1. idが100を跨いぐspanを含む範囲を、後ろから選択する
1. 範囲内のspanを全て選択できること

## shiftでspanを選んで編集
### コピー
1. shiftで複数のspanをえらぶ
1. コピーする
1. 貼り付けする
1. 選択してるspanの全てのentityがコピーされること

### 削除
1. shiftで複数のspanをえらぶ
1. 削除する
1. 貼り付けする
1. 選択してるspanが全て削除されること

## 下キーでspanとentityの選択を切り替える
1. 複数entityがあるtypeの一つのentityを選択する
1. `下キー`を押す
1. typeのlabelが選択されること
1. 複数entityがあるtypeのlabelを選択する
1. `下キー`を押す
1. typeのspanが選択されること

### Safari対応
#### 背景
- SafariにはElement.prototype.closestがない。エラーが起きていた
- 4.3.0でpolyfillを入れて対応

#### 手段
1. spanを選択
1. 上キーでentityを選択
1. 下キーでspanを選択

## spanを選択して削除
### 背景
1. 4.2.1の開発中に、span削除時にunfocusするためのdomが取得できずにエラーが起きました

### -- 手段 --
1. spanを選択する
1. `Dキー`を押す
1. 選択したspanが削除されること
1. spanを選択する
1. `Deleteボタン`（ゴミ箱アイコン）を押す
1. 選択したspanが削除されること

## configのlabel属性
### 背景
1. 4.3.0からconfigにlabelを設定できるようになりました

### -- 手段 --
1. config入りannotationを指定してEditorをひらく(1_annotation.json)
1. entityを選択する
1. `w`キーを押して、typeを`http://www.yahoo.co.jp`に変更します
1. typeの表示が`Regulation`になること
1. Vアイコンを押してReadonly-Termモードに切り替える
1. typeのラベルがリンクになること
1. リンクをクリックすると`http://www.yahoo.co.jp`が開くこと

## config指定
### configなし
1. urlでconfigを指定して、空のEditorを開く(http://localhost:8000/dist/demo/bionlp-st-ge/demo-empty.html?config=/dev/1_config.json)
1. Termモードにする
1. spanを作る
1. typeが`something`であること
1. パレットを開く
1. typeが`something`だけであること

### urlでconfigを指定
1. urlでconfigを指定して、空のEditorを開く(http://localhost:8000/dist/demo/bionlp-st-ge/demo-empty.html?config=/dev/1_config.json)
1. configなしのannotationを開く(2_annotation.json)
1. Termモードにする
1. spanを作る
1. urlのconfigが使用され、Proteinが青であること

### urlより属性を優先
1. urlでconfigを指定して、configありのEditorを開く(http://localhost:8000/dist/demo/bionlp-st-ge/demo-cdn.html?autocompletion_ws=%2Fdev%2Fautocomplete&?config=/dev/1_config.json)
1. Termモードにする
1. spanを作る
1. typeが`something`であること

### urlよりannotationファイル内を優先
1. urlでconfigを指定して、空のEditorを開く(http://localhost:8000/dist/demo/bionlp-st-ge/demo-empty.html?config=/dev/1_config.json)
1. config入りannotationを指定してEditorをひらく(1_annotation.json)
1. Termモードにする
1. spanを作る
1. annotation内のconfigが使用され、Proteinがピンクであること

### 属性よりannotationファイル内をを優先
1. urlでconfigを指定して、configありのEditorを開く(http://localhost:8000/dist/demo/bionlp-st-ge/demo-cdn.html?autocompletion_ws=%2Fdev%2Fautocomplete&?config=/dev/1_config.json)
1. config入りannotationを指定してEditorをひらく(1_annotation.json)
1. Termモードにする
1. spanを作る
1. annotation内のconfigが使用され、Proteinがピンクであること

## block spanを選んで上下キー
### block spanに変更して、上キーを押しても選択が切り替わらない
#### 背景
1. type変更時に表示するtypeがなくなったときは、typeだけ消してgridを残していた
1. block spanかどうかの判定をgridがあるかどうかで判定(4.2.1で追加)
1. typeがないのにlabelを取得しようとしてエラーを起こした
1. typeが0個のときはgridも消すことにした

#### 手段
1. spanのtypeを全て`Sentence`に変更する
1. spanがblock spanになること
1. typeが表示されていないこと
1. spanを選択する
1. `上キー`を押す
1. block spanが選択されたままであること

### block spanを選択して、上下キーを押しても選択が切り替わらない
#### 背景
1. 4.2.1の開発中
1. selectionModel中ではblock spanのentityも選択する
1. 選択entityをselectionModelから取得したら、選択できていることになった
1. 選択entityをDOMから取得することにした

#### 手段
1. block spanを選択する
1. `上キー`を押す
1. block spanが選択されたままであること
1. block spanを選択する
1. `下キー`を押す
1. block spanが選択されたままであること

## RelaitonモードからTerm/Simpleへの自動切り替え
### Termモードになる場合
1. relationがあるannotationを読み込む
（devではeditor1、distでは1_annotations.jsonを読み込む）
1. Relationボタンを押す
1. Relationモードになること
1. Termボタンを押す
1. Termモードになること

### Simpleモードになる場合
1. relationがなく同一typeのentityを複数もつspanがないannotationを読み込む
（devではeditor2、distでは2_annotations.jsonを読み込む）
1. Relationボタンを押す
1. Relationモードになること
1. Termボタンを押す
1. Simpleモードになること

## 選択中に削除すると右の要素を選択する
### span
1. spanを選択する
1. spanを削除する
1. 右のspanが選択されること

### entity label
1. entity labelを選択する
1. entity labelを削除する
1. 右のentity labelが選択されること

### entity
1. entityを選択する
1. entityを削除する
1. 右のentityが選択されること

### relationは選択解除
1. relationを選択する
1. relationを削除する
1. 選択解除されること

## spanを選んで上キーを押すと表示順で一番上のtypeを選択
1. spanを作る
1. spanに`Protein`を追加する
1. spanに`Gene_expression`を追加する
1. `Protein`を`Regulation`に変更する
1. labelが`Gene_expression`, `Regulation`の順に並ぶこと
1. spanを選択する
1. `上キー`を押す
1. `Gene_expression`が選択されること

## 上キーでspanとentityの選択を切り替える
1. spanを選択する
1. `上キー`を押す
1. spanの一番先頭のtypeのlabelが選択されること
1. 複数entityがあるtypeのlabelを選択する
1. `上キー`を押す
1. typeの一番先頭のentityが選択されること

## annotationなし
### 背景
1. 開発中はannotationなしで開くことがないので、エラーが出ていても見落としが多いです。

### -- 手段 --
1. annotationなしでviewモードでeditorを開く
1. devでは `open "http://localhost:8000/dev/development.html?config=1_config.json&mode=view"`
1. distではdemo-empty.html `open "http://localhost:8000/dist/demo/bionlp-st-ge/demo-empty.html?mode=view"`
1. controlバーのアイコンが有効になる
    1. load
    1. keyboard
1. annotationを読み込む
1. controlバーのアイコンが有効になる
    1. view
    1. term
    1. relation
    1. simple
    1. setting
1. editモードの場合は次のアイコンも有効になる
    1. replicate-auto
    1. boundary-detection
    1. Adjust LineHeight

## ブラウザ対応
### development
1. Safariで  http://localhost:8000/dev/development.html?config=1_config.json&target=1_annotations.json を開く
1. Firefox
http://localhost:8000/dev/development.html?config=1_config.json&target=1_annotations.json で開く

### distribute
1. Safariで http://localhost:8000/dist/demo/bionlp-st-ge/demo-cdn.html?mode=edit を開く
1. Firefoxで http://localhost:8000/dist/demo/bionlp-st-ge/demo-cdn.html?mode=edit を開く
