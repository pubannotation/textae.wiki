# 受け入れテスト

共通確認項目
- ブラウザの開発ツールを起動して実行して、エラーが出ないこと

## grunt dev
### 目的
1. ubuntuでだgrunt-browserifyの一部のバージョンでモジュールを解決できないエラーが出ました

### 手段
1. ubuntuで`grunt dev`できること

## source
### 目的
1. targetからsourceに変えた。
1. 後方互換性を考えてtargetも活かしてある
1. 両方指定されている場合はsourceを優先
1. 厳密な優先順位は
    1. 属性のsource
    1. 属性のtarget
    1. URLパラメーターのsource
    1. URLパラメーターのtarget

### 手段
1. targetを使ってannotationが読み込めること(editor1)
1. sourceとtargetを両方していしたらsourceが読み込まれること(editor2)

## ショートカットキー
### 目的
1. ショートカットキーを見直したので動作確認

### 手段
1. 図が正しくでること
1. 図の通りに動作すること

## multi tracks
### 正常系
1. multi_tracks.jsonが読み込めること
1. relationにtrack idが表示されること

### 非multi tracks
#### 目的
1. 非multi tracksでもtrack idを表示しようとして、取得できずundefinedを表示していました。

#### 手順
1. 通常のjsonを読み込む
1. relationにundefinedが表示されないこと

### multi tracksを読み込んだ時にalertが出ないこと

#### 目的
1. 一度表示する実装にしたのを外した。正しく修正できたことを確認します。

#### 手順
1. multi_tracks.jsonが読み込む

## Rockなannotationを開く
1. Multi tracks
http://pubannotation.org/docs/sourcedb/PMC/sourceid/1315279/divs/10/annotations.json
1. Relationがたくさん
http://pubannotation.org/projects/pubmed-enju-pas/docs/sourcedb/PubMed/sourceid/10022882/spans/536-710/annotations.json
1. Spanがたくさん
http://pubannotation.org/docs/sourcedb/PubMed/sourceid/10022882/spans.json

## ブラウザ対応
1. Safariで開く
`open -a Safari "http://localhost:8000/src/development.html?config=1_config.json&target=1_annotations.json"`
1. Firefoxで開く
`open -a Firefox "http://localhost:8000/src/development.html?config=1_config.json&target=1_annotations.json"`
1. Google Chromeで開く

## 保存と読み込み
### ざっくりとした流れ
1. 変更する
1. 読込みする
1. 確認ダイアログが出る
1. キャンセルする
1. 保存する
1. 読込みする
1. 保存する
1. 前回の保存内容と差があること

### ダイアログの二重表示禁止
#### 目的
1. ショートカットキーの動作を止めないとダイアログが多重に開いてしまいます。

#### 手段
1. 保存ダイアログを開く
1. `i`を入力する
1. 読込ダイアログが開き直されないこと
1. `u`を入力する
1. 保存ダイアログが開き直されないこと
1. 詠込ダイアログを開く
1. `i`を入力する
1. 読込ダイアログが開き直されないこと
1. `u`を入力する
1. 保存ダイアログが開き直されないこと

### 保存する
#### 網羅する組み合わせ
安定している時は1pathに省略する。

1. saveする
    1. URL
    1. Local
      1. Safariではダウンロードされずに遷移する
    1. Clipbord
1. 変更する
1. saveする
    1. URL
    1. Local
    1. Clipbord
1. 変更されていること
    1. URLはsublimeTextが確認しやすい
    1. Localはdiffが確認しやすい

#### saveボタン制御
1. URLが空の時はSaveボタンは無効

### 読み込み
#### ファイルから読み込み
1. ローカルファイルからanntationを読み込む

#### openボタン制御
1. URLが空の時はOKボタンは無効
1. Localのファイルが選択されていない時はOKボタンは無効

#### 読み込み時の確認ダイアログ
1. 変更する
1. loadすると確認ダイアログが出る
    1. URL
    1. Local

### saveすると確認ダイアログが出なくなる
安定している時は1pathに省略する。

1. 変更する
1. saveする
    1. URL
    1. Local
    1. Clipbord
1. loadしても確認ダイアログが出ない
    1. URL
    1. Local


## annotationなし
### 目的
1. 開発中はannotationなしで開くことがないので、エラーが出ていても見落としが多いです。

### 手段
1. annotationなしでeditorを開く
    1. distではdemo-empty.html `open "http://localhost:8000/dist/demo/bionlp-st-ge/demo-empty.html"`
1. controlバーのアイコンが有効になる
  1. load
  1. keybord
  1. information
1. annotationを読み込む
1. controlバーのアイコンが有効になる
  1. setting

## term-centric-view
1. term-centric-viewに切り替える
1. typeGapの背景色がグレーになり変更できないこと
1. relationが表示されないこと

### term-centricになるannotaionの初期表示
1. relationがなく同一typeのentityを複数もつspanがないannotationを指定して初期表示する（editor2）

## entityのmodificationの削除
### 目的
1. modificationの表示だけ消してモデルから消さないと。同じIDのentityを作った時に最初からmodificationがついてしまいます。

### 手順
1. entityを作る
1. modificationを作る
1. entityを消す
1. entityを作る
1. modificationがつかないこと

## relationのmodificationの削除
### 目的
1. modificationの表示だけ消してモデルから消さないと。同じIDのrelationを作った時に最初からmodificationがついてしまいます。

### 手段
1. relationを作る
1. modificationを作る
1. relationを消す
1. relationを作る
1. modificationがつかないこと

## status barの表示
1. URLから読み込んだannotationsファイルのパスが表示されること
  1. 相対パスで読み込んだときも絶対パスで読み込んだときも絶対パスが表示されること
  1. 相対パスで読み込んだときも絶対パスで読み込んだときもリンクが開けること
1. ローカルから読み込んだannotationsファイルのファイル名と`(local)`が表示されること
1. inlineでannotationsファイルを読み込んだ場合は`inline`が表示されること（editor4）

## Setting Dialog
### タイトル
#### 目的
1. タイトルを変更しました。

#### 手段
1. Setting Dialogを開く
1. Setting Dialogのタイトルが`Setting`であること

### Line Heightの最大値が50
1. Setting Dialogを開く
1. Line Heightを増やす
1. 最大50まで選べること

## Firofoxでのみ起こるバグ
### 目的
1. Firofoxでのみ起こるバグがありました。

### 手段
1. Firefoxでrelationを作る
1. Firefoxでinline anntationを開く(editor4)
1. controlバーのアイコンに無効のものがあること

## 既存の要素を消す
### メイン
1. relationを消す
1. entityを消す
1. spanを消す
1. relationのあるspanを消す
1. relationのあるentityを消す
1. 全て戻す
1. 選択されないこと
1. やり直す
1. 全て戻してからやり直すのを4回繰り返す

## 高速にrelationを作ってrelationを作る
### 目的
1. Relation描画は非同期です
1. Relationを追加後、Relation描画開始前にデータを削除するとエラーが起きます
1. Undo/Redo時は一連の処理が終わるまでrelationのレンダリングをスキップしています

### 手順
1. relationを作る
1. relationを作る
1. z, z, y, yを10回なるべく高速に繰り返す

## 高速にrelationを作ってmodificationを作る
### 目的
1. Modificationの描画はRelation描画後に行います
1. Relation描画は非同期です
1. RelationにModificationを追加後、Modification描画開始前にデータを削除するとエラーが起きます
1. Undo/Redo時は一連の処理が終わるまでrelationのmodificationのレンダリングをスキップしています

### 手順
1. relationを作る
1. modificationを足す
1. z, z, y, yを10回なるべく高速に繰り返す

## 選択
### Bodyクリックで選択解除
1. 要素を選択する
  1. span
  1. entity
  1. relation
1. Bodyをクリックする
1. 選択が解除される
  1. 安定している時は1モードに省略する
  1. term-centricモード
  1. instance-relationモード
  1. relation-editモード

### Ctrl/Cmdを押して複数選択
1. 要素を複数選択する
  1. span
  1. entity
  1. relation
1. spanとentityは同時に選択できる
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

### 連動
1. 全てのentityを選択するとラベルも選択(赤いシャドウを表示)される
1. ラベルを選択すると全てのentityが選択される

## relationのラベル
1. relationのラベルをクリックするとrelationが選択される
1. relationのラベルをホバーするとrelationがホバーされる

## relation-editモード
### 背景色
1. 背景が薄ピンク色になること

### コピーボタンが有効にならない
1. entityを選択する
1. bodyをクリックする
1. コピーボタンが有効にならないこと

## 重たい操作
1. 次のときリレーションの配置完了までカーソルがぐるぐるになり要素がクリック不能になること
  1. 初回読み込み
  1. annotaitonデータ読込み時
  1. リサイズ時
  1. term-centricモードとその他のモード切り替え時

## TypeGap

### TypeGapの値が保存されている
1. instance-relationモードにする
1. TypeGapを3にする
1. LineHeightが自動計算される
1. term-centricモードにする
1. TypeGapが0になること
1. instance-relationモードにする
1. TypeGapを3になること
1. term-centricモードにする
1. TypeGapが0になること
1. relation-editモードにする
1. TypeGapが3になること

## span編集
### メイン
1. spanをのばす
  1. 右に
  1. 左に
1. spanをちぢめる
1. 戻す

### typeを２つ持つspanに親を作る
1. typeを２つ持つspanに親を作る

### 入れ子span
1. 子のspanを親の範囲内でのばす
1. 親のspanを入れ子にかぶらないようにちぢめる
1. 戻す

### 同じサイズに
1. 親を子と同じサイズに縮める
1. 消える

### relationのあるspanを連続してサイズ変更
#### 目的
1. Relation描画は非同期です
1. Relation描画開始前にEntityを削除するとエラーが起きます
1. Undo/Redo時は一連の処理が終わるまでrelationのレンダリングをスキップしています

#### 手段
1. instance-relationモードにする
1. relationのあるspanを4回サイズ変更する
1. z,yで瞬時に繰り返し移動する

## Relationの編集
### 作る、変える、消す
1. spanを２つ作る
1. relation-editモードにする
1. relationを作る
1. 作ったrelationが選択される
1. relationのpredicateを変更する
1. relationの線が細くならないこと
1. modificationを追加する
1. 作ったrelationを消す
1. entityを片方消す
1. spanを消す
1. 全て戻す

## Block span

### 表示
1. Block spanがピンク色のspanで表示されること
1. Block spanが改行されること

### 編集
1. のびる
1. ちぢむ
1. コピーできる
1. 貼付けできる
1. 削除できる
1. typeを変えられる

### 作る
1. 通常のspanを作る
1. typeをSentenceに変える
1. Block spanに変わる

### 選択
1. ctrlを押して複数選択できる
1. shiftを押して範囲選択できる

## shiftを押してspanを選択
1. spanを1つ選ぶ
    1. 2つ以上のspanを選んでいると、最後に選んだspanだけが選択される
1. shiftを押しながら２つ以上離れたspanを選ぶ
1. 両端を含む、間のspanが選択される
    1. spanの他にentityを選択していても選ばれる
    1. パラグラフが違っても選ばれる

## replicate
1. replicateが機能すること
1. 自動replicateが機能すること

## view-mode
### 設定方法
1. htmlでもurlでも`mode="edit"`が指定されてない
1. htmlで`mode="edit"`が指定されているが、urlで`mode="view"`が指定されている

### 振る舞い
1. 要素を選択できない
    1. span
    1. type
    1. entity
    1. relation
1. Typeラベルがリンクになる
1. saveできる
1. loadできる
1. instance-mode、term-centric-modeを切り替えられる
1. TypeGapを変更できる
1. LineHeightを変更できる
1. entityをホバーするとrelationも強調される
