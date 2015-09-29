# 受け入れテスト

共通確認項目
- ブラウザの開発ツールを起動して実行して、エラーが出ないこと

## relaitonモードからintstance/simpleへの自動切り替え
### Simpleになる場合
1. relationがなく同一typeのentityを複数もつspanがないannotationを読み込む
（devではeditor2、distでは2_annotations.jsonを読み込む）
1. Relationボタンを押す
1. relationモードになること
1. Termボタンを押す
1. simpleモードになること
1. Fキーを押す
1. relationモードになること
1. Fキーを押す
1. simpleモードになること
1. Mキーを押す
1. relationモードになること
1. Mキーを押す
1. simpleモードになること

### Simpleにならない場合
1. relationがあるannotationを読み込む
（devではeditor1、distでは1_annotations.jsonを読み込む）
1. Relationボタンを押す
1. relationモードになること
1. Termボタンを押す
1. Termモードになること
1. Fキーを押す
1. relationモードになること
1. Fキーを押す
1. Termモードになること
1. Mキーを押す
1. relationモードになること
1. Mキーを押す
1. Termモードになること

## intstance/simple 自動切り替え
### simple-viewモードになるannotaionの初期表示
1. relationがなく同一typeのentityを複数もつspanがないannotationを読み込む
（devではeditor2、distでは2_annotations.jsonを読み込む）
1. Termボタンが押下状態であること
1. Simpleボタンが押下状態であること

### intstanceモードになるannotationの初期表示
1. 編集モードで開く
1. relationのあるannotationを読み込む
（devではeditor1、distでは1_annotations.jsonを読み込む）
1. Termボタンが押下状態であること
1. Simpleボタンが押下状態でないこと

## モード切り替えボタン
### 背景
1. モード切り替えが分かりずらい
1. 4.1.16でモード切り替え用のボタンを追加しました

### Viewボタン
1. Viewモードで開く
1. Viewボタンをが押下状態であること

### モード切り替えシナリオ
1. instanceモードになるannotationを編集モードで開く（devではeditor1）
1. Termボタンを押す
1. instanceモードに既になっていて、変わらないこと
1. Viewボタンを押す
1. view-intstanceモードになること
1. Termボタンを押す
1. instanceモードになること
1. Relationボタンを押す
1. Relationモードになること
1. Simpleボタンが無効になること
1. Viewボタンを押す
1. view-intstanceモードになること
1. Relationボタンを押す
1. Relationモードになること
1. Termボタンを押す
1. instanceモードになること
1. Simpleボタンを押す
1. simple-viewモードになること
1. Viewボタンを押す
1. view-simpleモードになること
1. Termボタンを押す
1. simple-viewモードになること
1. Relationボタンを押す
1. Relationモードになること
1. Viewボタンを押す
1. view-intstanceモードになること
1. Simpleボタンを押す
1. view-simpleモードになること

### viewモードにすると保存ボタンが無効になる
1. 編集モードで開く
1. `invalid.json`を開く
1. 保存ボタンが有効になること
1. viewボタンを押す
1. 保存ボタンが無効になること

## simple-viewモード
### 動作確認
1. 編集モードで開く
1. Simpleボタンをおして、simple-viewモードに切り替える
1. SettingダイアログのtypeGapの背景色がグレーになり変更できないこと
1. editor上にintstanceが表示されないこと
1. editor上にrelationが表示されないこと

## intstanceモード
### 背景
1. 4.1.18でtextをrelationより前に表示するようにしました。

### -- 手段 --
1. 編集モードで開く
1. Termボタンをおして(Simpleボタンは押し下げない)、intstanceモードに切り替える
1. textがrelationとrelationのラベルの手前に表示されること

## 選択中に削除すると右の要素を選択する
1. spanを選択する
1. spanを削除する
1. 右のspanが選択されること
1. entity labelを選択する
1. entity labelを削除する
1. 右のentity labelが選択されること
1. entityを選択する
1. entityを削除する
1. 右のentityが選択されること

## block spanで下キーを押しても選択が切り替わらない
### 背景
1. 4.1.20の開発中
1. selectionModel中ではblock spanのentityも選択する
1. 選択entityをselectionModelから取得したら、選択できていることになった
1. 選択entityをDOMから取得することにした

### 手段
1. block spanを選択する
1. `下キー`を押す
1. block spanが選択されたままであること

## block spanで上キーを押しても選択が切り替わらない
1. block spanを選択する
1. `上キー`を押す
1. block spanが選択されたままであること

## spanを選んで上キーを押すと表示順で一番上のtypeを選択
1. spanを作る
1. spanに`Protein`を追加する
1. spanに`Gene_expression`を追加する
1. `Protein`を`Regulation`に変更する
1. labelが`Gene_expression`, `Regulation`の順に並ぶこと
1. spanを選択する
1. `上キー`を押す
1. `Gene_expression`が選択されること

## 左右キーで端っこより先に選択を変更できない
### Term Edit Mode
1. 先頭のspanを選択する
1. `左キー`を押す
1. 選択するspanが変わらないこと
1. 先頭のentityを選択する
1. `左キー`を押す
1. 選択するentityが変わらないこと
1. 最後のspanを選択する
1. `右キー`を押す
1. 選択するspanが変わらないこと
1. 最後のentityを選択する
1. `右キー`を押す
1. 選択するentityが変わらないこと

### Relation Edit Mode
1. 先頭のentityを選択する
1. `左キー`を押す
1. 選択するentityが変わらないこと
1. 最後のentityを選択する
1. `右キー`を押す
1. 選択するentityが変わらないこと

## 左右キーに連動してスクロールすること
### span
1. spanを選択する
1. `左キー`を何回も押して、表示領域外のspanを選択する
1. 選択したspanが表示される位置に表示されること
1. `右キー`を何回も押して、表示領域外のspanを選択する
1. 選択したspanが表示される位置に表示されること

### Term Edit Modeのentity 
1. Term Edit Modeにする
1. entityを選択する
1. `左キー`を何回も押して、表示領域外のentityを選択する
1. 選択したentityが表示される位置に表示されること
1. `右キー`を何回も押して、表示領域外のentityを選択する
1. 選択したentityが表示される位置に表示されること

### Term Edit Mode + Simple Viewのentity
#### 背景
1. Simple Viewではentityが非表示のためfocusが当たらない
1. entityを選んだ時はlabelをfocusを当てて対応した

#### 手段
1. Term Edit ModeのSimple Viewにする
1. entityを選択する
1. `左キー`を何回も押して、表示領域外のentityを選択する
1. 選択したentityが表示される位置に表示されること
1. `右キー`を何回も押して、表示領域外のentityを選択する
1. 選択したentityが表示される位置に表示されること

## 上キーでspanとentityの選択を切り替える
1. spanを選択する
1. `上キー`を押す
1. spanの一番先頭のtypeのlabelが選択されること
1. 複数entityがあるtypeのlabelを選択する
1. `上キー`を押す
1. typeの一番先頭のentityが選択されること

## 下キーでspanとentityの選択を切り替える
1. 複数entityがあるtypeの一つのentityを選択する
1. `下キー`を押す
1. typeのlabelが選択されること
1. 複数entityがあるtypeのlabelを選択する
1. `下キー`を押す
1. typeのspanが選択されること

## 左右キーで選択entityを変更
### 通常
1. entityを選択する
1. `左キー`を押す
1. 左隣のentityが選択されること
1. `右キー`を押す
1. 右隣のentityが選択されること

### 左右キーで選択entityを変更するときblock spanを飛ばす
1. block spanの右隣のspanのentityを選択する
1. `左キー`を押す
1. 左隣のentityが選択されること
1. block spanの左隣のspanのentityを選択する
1. `右キー`を押す
1. 右隣のentityが選択されること

## 左右キーで選択spanを変更
1. spanを選択する
1. `左キー`を押す
1. 左隣のspanが選択されること
1. `右キー`を押す
1. 右隣のspanが選択されること

## 複数のspanを選択したら左右キーで選択を変更できない
1. CtrlかShiftを使って複数のspanを選択する
1. `左キー`を押す
1. 選択するspanが変わらないこと
1. `右キー`を押す

## 複数のentityを選択したら左右キーで選択を変更できない
1. CtrlかShiftを使って複数のentityを選択する
1. `左キー`を押す
1. 選択するentityが変わらないこと
1. `右キー`を押す

## spanを選択して削除
### 背景
1. 4.1.20の開発中に、span削除時にunfocusするためのdomが取得できずにエラーが起きました

### -- 手段 --
1. spanを選択する
1. `Dキー`を押す
1. 選択したspanが削除されること
1. spanを選択する
1. `Deleteボタン`（ゴミ箱アイコン）を押す
1. 選択したspanが削除されること

## entityが無いspanは削除する
### 背景
1. entityを一つずつ消して行く場合は正常に動いていました
1. entityを複数選択してまとめて消してspanのentityがなくなったときに、spanが残るバグがありました。
1. 4.1.8で対応しました
1. 4.1.20の開発中に、span削除時にunfocusするためのdomが取得できずにエラーが起きました

### -- 手段 --
1. spanに複数のentityを作る
1. spanを選択解除する
1. すべてのentityを選択し、削除
1. spanが削除されること

## spanを作成して戻す
### 背景
1. UNDO時のrevert処理をfactory（モジュール外に公開する参照用オブジェクト）から取得していました
1. 削除処理を変更するとrevert処理にまで影響が出ていました
1. revert処理は個々のcommandの情報だけで作れる
1. 4.1.8でfactoryを参照せずにロジカルに生成するようにしました
1. 4.1.20の開発中に、span削除時にunfocusするためのdomが取得できずにエラーが起きました

### -- 手段 --
1. spanを作る
1. 戻す

## Rockなannotationを開く
### 一般的な
1. Basic認証（Jin-Dong Kim:passpass）
http://pubannotation.org/projects/private-test/docs/sourcedb/PubMed/sourceid/1394444/annotations.json
1. idにコロンを含む
http://pubannotation.org/projects/%E6%96%B0%E7%9D%80%E8%AB%96%E6%96%87%E3%83%AC%E3%83%93%E3%83%A5%E3%83%BC/docs/sourcedb/FirstAuthor/sourceid/10005/divs/0/annotations.json
1. 行がたくさん(不正データあり)
http://pubannotation.org/projects/BLAH2015_Annotations_test_5/docs/sourcedb/PMC/sourceid/4300004/divs/16/annotations.json
1. cross spanがたくさん http://pubannotation.org/projects/BLAH2015_Annotations_test_5/docs/sourcedb/PMC/sourceid/4300004/divs/1/annotations.json
1. Multi tracks（よく行がズレる。行の高さ調整アイコンをクリックすると正しい表示になる）
http://pubannotation.org/docs/sourcedb/PMC/sourceid/1315279/divs/10/annotations.json
1. Relationがたくさん
http://pubannotation.org/projects/pubmed-enju-pas/docs/sourcedb/PubMed/sourceid/10022882/spans/536-710/annotations.json
1. Spanがたくさん
http://pubannotation.org/projects/genia-medco-coref/docs/sourcedb/PubMed/sourceid/10022882/annotations.json

## 読み込み
### openボタン制御
1. URLが空の時はOKボタンは無効
1. Localのファイルが選択されていない時はOKボタンは無効

## コントロールバー
### TextAE
1. TextAEをクリックすると新しいタブで`http://textae.pubannotation.org/`が開くこと

### アイコンの並び順
#### 背景
1. 以前は`i`がありました。削除しました
1. 4.1.12で高さ調整アイコンを追加しました
1. 4.1.13で`setting`アイコンをギアに変更しました
1. 4.1.17でアイコンの並び順を変更しました

#### -- 手段 --
1. 一番右に`i`アイコンが表示されないこと
1. 左から次の順でアイコンが並ぶこと
  1. Import
  1. Upload
  1. View Mode
  1. Term Edit Mode
  1. Relation Edit Mode
  1. Simple View
  1. Adjust LineHeight
1. 一番右にキーボードヘルプアイコンが表示されること
1. 右から2番目にギアのアイコンが表示されること

## typeの編集
### 編集後も選択状態を保持
1. simple-viewモードにする
1. typeを選択する
1. typeを編集する
1. type編集後もラベルに赤いシャドウがつくこと

### 編集前の文字列を表示
#### 背景
1. 4.1.13で編集時に元の文字列を表示できるようになりました。

#### -- 手段 --
1. intstanceモードにする
1. entityを選択する
1. typeを編集する
1. 元の文字列が表示されること
1. relationモードにする
1. relationを選択する
1. typeを編集する
1. 元の文字列が表示されること

### 複数選択時は元の文字列は表示されない
#### 背景
1. どの要素のtypeを表示すればいいのかわからないので

#### -- 手段 --
1. intstanceモードにする
1. 複数entityを選択する
1. typeを編集する
1. 空文字が表示されること
1. relationモードにする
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
1. relationモードにする
1. entityを選択する
1. Ctrlを押しながらrelationを選択する
1. typeを編集する
1. relationの元の文字列が表示されること

## annotationなし
### 背景
1. 開発中はannotationなしで開くことがないので、エラーが出ていても見落としが多いです。

### -- 手段 --
1. annotationなしでviewモードでeditorを開く
1. devでは `open "http://localhost:8000/src/development.html?config=1_config.json&mode=view"`
1. distではdemo-empty.html `open "http://localhost:8000/dist/demo/bionlp-st-ge/demo-empty.html?mode=view"`
1. controlバーのアイコンが有効になる
    1. load
    1. keybord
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
1. Safariで開く
`open -a Safari "http://localhost:8000/src/development.html?config=1_config.json&target=1_annotations.json"`
1. Firefoxで開く
`open -a Firefox "http://localhost:8000/src/development.html?config=1_config.json&target=1_annotations.json"`
1. Google Chromeで開く

### grunt distしたら

1. `open -a Safari "http://localhost:8000/dist/demo/bionlp-st-ge/demo-cdn.html?mode=edit"`
1. `open -a Firefox "http://localhost:8000/dist/demo/bionlp-st-ge/demo-cdn.html?mode=edit"`