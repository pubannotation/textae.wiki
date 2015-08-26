# 受け入れテスト

共通確認項目
- ブラウザの開発ツールを起動して実行して、エラーが出ないこと

## spanを削除して左右キー選択を変更
### 背景
1. 4.1.20の開発中に判明。span削除時にspanTreeを更新しておらず、
左右spanが削除後のspanを参照していた。

### -- 手段 --
1. spanを選択する
1. `Dキー`を押す
1. 選択したspanが削除されること
1. 削除したspanの左隣のspanを選択する
1. `右キー`を押す
1. 右隣のspanが選択されること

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
1. 全てのentityを選択し、削除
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

## 左右キーで選択spanを変更
1. spanを選択する
1. `左キー`を押す
1. 左隣のspanが選択されること
1. `右キー`を押す
1. 右隣のspanが選択されること

## 左右キーで端っこより先に選択を変更できない
1. 先頭のspanを選択する
1. `左キー`を押す
1. 選択するspanが変わらないこと
1. 最後のspanを選択する
1. `右キー`を押す
1. 選択するspanが変わらないこと

## 左右キーに連動してスクロールすること
1. spanを選択する
1. `左キー`を何回も押して、表示領域外のspanを選択する
1. 選択したspanが表示される位置に表示されること
1. `右キー`を何回も押して、表示領域外のspanを選択する
1. 選択したspanが表示される位置に表示されること

## 複数のspanを選択したら左右キーで選択を変更できない
1. CtrlかShiftを使って複数のspanを選択する
1. `左キー`を押す
1. 選択するspanが変わらないこと
1. `右キー`を押す

## Rockなannotationを開く
### 一般的な
1. Basic認証（Jin-Dong Kim:passpass）
http://pubannotation.org/projects/private-test/docs/sourcedb/PubMed/sourceid/1394444/annotations.json
1. idにコロンを含む
http://pubannotation.org/projects/%E6%96%B0%E7%9D%80%E8%AB%96%E6%96%87%E3%83%AC%E3%83%93%E3%83%A5%E3%83%BC/docs/sourcedb/FirstAuthor/sourceid/10005/divs/0/annotations.json
1. 行がたくさん(不正データあり)
http://pubannotation.org/projects/BLAH2015_Annotations_test_5/docs/sourcedb/PMC/sourceid/4300004/divs/16/annotations.json
1. cross spanがたくさん http://pubannotation.org/projects/BLAH2015_Annotations_test_5/docs/sourcedb/PMC/sourceid/4300004/divs/1/annotations.json
1. Multi tracks（よく行がズレる）
http://pubannotation.org/docs/sourcedb/PMC/sourceid/1315279/divs/10/annotations.json
1. Relationがたくさん
http://pubannotation.org/projects/pubmed-enju-pas/docs/sourcedb/PubMed/sourceid/10022882/spans/536-710/annotations.json
1. Spanがたくさん
http://pubannotation.org/projects/genia-medco-coref/docs/sourcedb/PubMed/sourceid/10022882/annotations.json

### Firefox用
#### 背景
1. Firefoxでは大量のspanからoffsetTop/offsetLeftを取得すると意図しない値が取れることがあります
1. 代わりにgetBoundingClientRect()を使います

#### -- 手段 --
1. Multi tracks
http://pubannotation.org/docs/sourcedb/PMC/sourceid/1315279/divs/10/annotations.json
1. Gridの位置がずれないこと

## 読み込み
### ファイル読み込み時の認証情報入力
#### 背景
1. 4.1.19からBasic認証付きのanntation.jsonの読み込みに対応しました。

#### -- 手段 --
1. http://127.0.0.1:8000/src/private.json を読み込む
1. 認証ダイアログが開くこと
1. ユーザーに`Jin-Dong Kim`、パスワードに`passpass`を設定してログインボタンを押す
1. annotations.jsonを読み込めること
1. 一度認証に成功するとブラウザがユーザーとパスワードを記憶します。もう一度試す場合はブラウザを再起動すること

### ファイル読み込み時のGridを再配置
#### 背景

ファイル読み込み時のGridを再配置の契機が不自然だったので変更しました。
1. 前：typeGapを-1以外に設定した時
1. 今：anntationDataが`all.change`イベントを出した時

#### -- 手段 --
1. 読込みダイアログを表示
1. URLからannotationを読み込む
1. Gridが正しい位置に表示されること
1. ローカルファイルからannotationを読み込む
1. Gridが正しい位置に表示されること

### openボタン制御
1. URLが空の時はOKボタンは無効
1. Localのファイルが選択されていない時はOKボタンは無効

### 非multi trackファイル読み込み
#### 背景
1. 非multi tracksでもtrack idを表示しようとして、取得できずundefinedを表示していました。

#### -- 手段 --
1. editモードにする
1. 通常のjsonを読み込む(1_annotations.json)
1. トーストが表示されないこと
1. relationに`undefined`が表示されないこと(idとtypeを表示)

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

### アイコンのtooltip
#### 背景
1. 4.1.8で`Edit Relation`を`Relation Edit Mode`に修正しました
1. 4.1.12で高さ調整アイコンを追加しました
1. 4.1.17で`Simple Mode`を`Simple View`に修正しました
1. 4.1.17で`Auto Adjust LineHeight`を`Adjust LineHeight`に修正しました

#### -- 手段 --
1. Relation Edit Modeをホバーする
1. tooltipが`Relation Edit Mode`であること
1. Simple Viewをホバーする
1. tooltipが`Simple View`であること
1. リフレッシュアイコンをホバーする
1. tooltipが`Adjust LineHeight`であること

## text-boxの下側の空白が狭い
### 背景
1. line-heightで行の高さを設定すると上下に伸びる
1. 上だけに伸びているように見せたい
1. 上はpadding-topで隙間を開けることができる
1. 下の隙間を減らしたい
1. 4.1.8でpadding-topを無視して高さを設定しなおす事で実現

### -- 手段 --
#### 初期表示
1. annotationを開く
1. 下側の隙間が狭いこと

#### typeGap変更
1. Setingダイアログを開く
1. typeGapを変更する
1. 高さが再計算されること
1. 下側の隙間が狭いこと

### リサイズ時に高さが再計算されること
#### 背景
1. リサイズすると行数が変わるので、高さを再計算します。
1. 4.1.11で対応しました。

#### -- 手段 --
1. 1_annotation.jsonを開く
1. リサイズする
1. 下側の隙間が狭いこと

### 別のannotatianを開いて高さが再計算されること
#### 背景
1. annotationによって行数が変わるので高さを再計算しなくてはいけません。

#### -- 手段 --
1. 1_annotation.jsonを開く
1. multi_tracks.jsonを開く
1. 高さが再計算されること
1. 下側の隙間が狭いこと

## 行の高さ調整アイコン
### 背景
1. 4.1.12で行の高さ調整アイコンを追加しました。
1. 4.1.16の開発中にモジュール読み込み構文の修正漏れでエラーを起こしていました。

### -- 手段 --
1. もっとも高いgridを削除する
1. リフレッシュアイコンをクリックする
1. 高さが調整されること
1. もっとも高いgridより高いgridを作る
1. リフレッシュアイコンをクリックする
1. 高さが調整されること

## モード切り替えボタン
### 背景
1. モード切り替えが分かりずらい
1. 4.1.16でモード切り替え用のボタンを追加しました。

### Viewボタン
1. Viewモードで開く
1. Viewボタンをが押下状態であること

### モード切り替えシナリオ
1. 編集モードで開く
1. Termボタンを押す
1. instanceモードになること（既になっている場合は変わらないこと）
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

## intstance/simple-view 自動切り替え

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

## view-mode
### 背景
1. 4.1.6開発中にurlにmodeパラメーターをつけるとviewモードにならなくなりました。

### 設定方法
1. htmlでもurlでも`mode="edit"`が指定されてない（editor4）
1. htmlで`mode="edit"`が指定されているが、urlで`mode="view"`が指定されている

### 振る舞い
1. viewモードで開く
1. Viewボタンが押下状態であること
1. 要素を選択できない
    1. span
    1. type
    1. entity
    1. relation
1. Typeラベルがリンクになる
1. saveできる（`u`キーを押したときのみ）
1. loadできる
1. モードを変更できる
1. TypeGapを変更できる
1. LineHeightを変更できる
1. entityをホバーするとrelationも強調される

### annotationファイルの自動修正時に保存ボタンが有効にならない
1. viewモードで開く
1. invalid.jsonを読み込む
1. 保存ボタンが有効にならないこと
1. instanceモードに変更する
1. 保存ボタンが有効になること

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

### ドメインな文字列
#### 背景
1. typeにurlを指定した場合は短縮してラベルに表示します
1. typeが`http://pubmed.org/`のときにディレクトリ名を取得しようとして空文字を取得していた
1. ラベルが空だと正しくレンダリングできません
1. 4.1.8で対応しました

#### -- 手段 --
1. typeが`http://pubmed.org/`を含むannotation.jsonを開く(1_annotation.json)
1. typeの表示が`pubmed.org`になること

### ドメインがlocalhost
1. 既存のentityを選択する
1. typeを`http://localhost:8000/abc`に変更する
1. typeの表示がabcになること

### httpで始まるURLではない文字列
1. 既存のentityを選択する
1. typeを`http://hoge`に変更する
1. typeの表示が`http://hoge`になること

## 選択
### 連動
1. 全てのentityを選択するとラベルも選択(赤いシャドウを表示)される
1. ラベルを選択すると全てのentityが選択される

### モード変更時は選択を解除
#### 背景
1. 4.1.16の開発中にrelationモードに切り替えた際にラベルのシャドウがクリアされなくなるバグが出ました。

#### -- 手段 --
1. instance-modeにする
1. typeの全てのentityを選択する
1. ラベルに赤いシャドウがつくこと
1. relationモードにする
1. ラベルの赤いシャドウが消えること

### Bodyクリックで選択解除
1. 要素を選択する
    1. span
    1. entity
    1. relation
1. Bodyをクリックする
1. 選択が解除される
1. 各ビューで実施（安定している時は1モードに省略する）
    1. simple-view
    1. instance-relation
    1. relation-edit

### Ctrl/Cmdを押して複数選択して編集
1. 複数選択した要素を編集できる
    1. spanのentityをコピー
    1. spanへの貼付け
    1. entityのコピー
    1. entityのtype変更
    1. entityのmodification追加・削除
    1. entityの削除
    1. relationのtype変更
    1. relationのmodification追加・削除
    1. relationの削除

## multi tracks
### viewモード
#### 背景
1. 4.1.13からviewモードでは、トーストを表示しません。
1. 4.1.13からviewモードでは、保存ボタンを有効にしません。

#### -- 手段 --
1. viewモードにする
1. `multi_tracks.json`を開く
1. 読み込んだ時にトーストが表示されないこと
1. 保存ボタンが無効なこと

### editモード
#### 背景

1. multi tracksでもjson上のannotation.textの位置は変わりません。
1. json validatorの導入時にannotation.textをtrack内から取ろうとするバグがありました。
1. 4.1.10でalertからトーストに表示方法を変更しました

#### -- 手段 --
1. editモードにする
1. multi_tracks.jsonが読み込めること
1. 読み込んだ時にトーストが表示されること
1. 文面は`track annotations have been merged to root annotations.`
1. relationにtrack idが表示されること
1. 保存ボタンが有効なこと

## Setting Dialog
### Line Heightをpxで指定
### タイトル
#### 背景
1. タイトルを変更しました。

#### -- 手段 --
1. Setting Dialogを開く
1. Setting Dialogのタイトルが`Setting`であること

### 設定項目
#### 背景
1. 4.1.16でinstance/simple-viewモードの切り替えチェックボックスを消しました。

#### -- 手段 --
1. Setting Dialogを開く
1. Type Gapがあること
1. Line Heightがあること

#### 背景
1. 4.1.12でLine Heightの単位をpxに変えました
1. 4.1.11までは指定値x16pxを行の高さに設定していました

#### -- 手段 --
1. Setting Dialogを開く
1. Line Heightを増やす
1. 行の高さがpx単位で変更できること
1. 最大500pxまで選べること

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

## line-height変更
### 背景
1. 4.1.8でtext−boxの下の隙間を小さくした
1. 4.1.16の開発中にモジュール読み込み構文の修正漏れでエラーを起こしていました。

### -- 手段 --
1. Setingダイアログを開く
1. line-heightを変更する
1. 高さが再計算されること
1. 下側の隙間が狭いこと

## ブラウザ対応
1. Safariで開く
`open -a Safari "http://localhost:8000/src/development.html?config=1_config.json&target=1_annotations.json"`
1. Firefoxで開く
`open -a Firefox "http://localhost:8000/src/development.html?config=1_config.json&target=1_annotations.json"`
1. Google Chromeで開く

### grunt distしたら

1. `open -a Safari "http://localhost:8000/dist/demo/bionlp-st-ge/demo-cdn.html?mode=edit"`
1. `open -a Firefox "http://localhost:8000/dist/demo/bionlp-st-ge/demo-cdn.html?mode=edit"`
