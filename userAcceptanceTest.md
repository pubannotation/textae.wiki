# 受け入れテスト

共通確認項目
- ブラウザの開発ツールを起動して実行して、エラーが出ないこと

## バウンダリー
### 動作確認
#### 背景
1. テキストをドラッグするとdelimiter characterまで自動的に調整してくれる機能があります
1. この機能をOn/Offできるtoggle buttonを入れます
1. 名前は「boundary detection」として「b」キーをshortcutにします

## spanを作成
### entityを自動作成
1. spanを作成する
1. defaultのtypeのentityができること

### entityが無いspanは削除する
1. spanのentityを全て消す
1. spanが削除されること

### paragraphの最後の単語をspanにする
#### 背景
1. paragraphの境界判定に失敗するバグがあった気がする

#### 手段
1. paragraphの最後の単語をspanにする
1. 戻す

## spanの作成制限
### paragraphをまたいでspanを作成できない
1. paragraphをまたいでテキストを選択する
1. Alertが表示されること

### 単語の一部がspanになっているときに残りをspanにする
1. 単語の一部がspanになっている単語（causative）の、残りの部分を選択する
1. 選択できないこと
1. spanができないこと

## span編集
### メイン
1. spanをのばす
1. 右に
1. 左に
1. spanをちぢめる
1. 戻す

### typeを２つ持つspanに親を作る
#### 背景
1. gridの高さは計算して設定しています
1. gridの高さを計算するときに子のspanのtypeにかぶらないように上にずらしています
1. 正しく計算できているか確認したいです

#### 手順
1. typeを２つ持つspanに親を作る

### 入れ子span
1. 子のspanを親の範囲内でのばす
1. 親のspanを子にかぶらないようにちぢめる
1. 戻す

### 同じサイズに
1. 親を子と同じサイズに縮める
1. 消える

### 選択したspanをのばす、ちぢめる
1. 親のspanを選択
1. 子の上からのばす
1. 子のspanを選択
1. 親の範囲外からちぢめる
1. 戻す

### 親子spanを入れ替える
1. 親spanと子spanの片側をあわせる
1. 親spanの合っていない側を子spanの内側に寄せる

### 親spanを消したあともGridが移動する
#### 背景
1. gridの位置変更はspanの親子をたどって計算しています
1. 親spanを消した時に子から親の参照を消しを忘れるバグがありました
1. 親を持つspanは位置変更が掛からなくなっていました

#### 手順
1. spanを覆うspanを作る
1. 削除する
1. リサイズするとgridが移動すること

## spanの編集制限
### 子を親の外までのばす
1. 子を親の外までのばす
1. alertが表示されること
1. 変更するspanを選んでいる
1. 変更するspanを選んでいない

### 親を子をかぶってちぢめる
1. 親を子をかぶってちぢめる
1. alertが表示されること
1. 変更するspanを選んでいる
1. 変更するspanを選んでいない

### となりのspanの途中までのばす
1. となりのspanの途中までのばす
1. となりのspanが1語なら、選択してのばせる

### 重複したspanは作れない
1. spanになっている単語をマウスオーバーで選択する
1. 文字列として選択できないこと
1. spanができないこと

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


## メッセージをtoastrで表示
### 動作確認
#### 背景
1. ステータスバーにメッセージを表記しています
1. editorが大きいと読みにくいです
1. トーストを使って表示します

## ステータスバーの表示非表示
### 動作確認
#### 背景
1. ステータスバーのデフォルト非表示にします
1. status_barオプションで切り替えます
1. 値はonとoffの２つです

## status barの表示
1. URLから読み込んだannotationsファイルのパスが表示されること
    1. 相対パスで読み込んだときも絶対パスで読み込んだときも絶対パスが表示されること
    1. 相対パスで読み込んだときも絶対パスで読み込んだときもリンクが開けること
1. ローカルから読み込んだannotationsファイルのファイル名と`(local)`が表示されること
1. inlineでannotationsファイルを読み込んだ場合は`inline`が表示されること（editor4）

## ショートカットキー
### 動作確認
#### 背景
1. ショートカットキーを見直したので動作確認

#### 手段
1. 図が正しくでること
1. 図の通りに動作すること

### 文言確認
#### 背景
1. EntityをEntryと間違えて書いた

#### 手段
1. ショートカットキー図を表示する
1. `E`の説明が`New Entity`であること

## grunt dev
### 背景
1. ubuntuでだgrunt-browserifyの一部のバージョンでモジュールを解決できないエラーが出ました

### 手段
1. ubuntuで`grunt dev`できること

## source
### 背景
1. targetからsourceに変えました
1. 後方互換性を考慮してtargetも使えます
1. 両方指定された場合はsourceを優先します
1. 厳密な優先順位は
    1. 属性のsource
    1. 属性のtarget
    1. URLパラメーターのsource
    1. URLパラメーターのtarget

### 手段
1. targetを使ってannotationが読み込めること(editor1)
1. sourceとtargetを両方していしたらsourceが読み込まれること(editor2)

## multi tracks
### 正常系
1. multi_tracks.jsonが読み込めること
1. relationにtrack idが表示されること

### 非multi tracks
#### 背景
1. 非multi tracksでもtrack idを表示しようとして、取得できずundefinedを表示していました。

#### 手順
1. 通常のjsonを読み込む
1. relationにundefinedが表示されないこと

### multi tracksを読み込んだ時にalertが出ないこと

#### 背景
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

## ダイアログの二重表示禁止
### 背景
1. ショートカットキーでダイアログが開けます
1. ダイアログ表示中にショートカットキーの動作を止めないとダイアログが多重に開きます

### 手段
#### 保存ダイアログ
1. 保存ダイアログを開く
1. `i`,`u`,`s`を入力する
1. `×`ボタンを一回だけ押してダイアログが閉じれること

#### 読込みダイアログ
1. 読込みダイアログを開く
1. `i`,`u`,`s`を入力する
1. `×`ボタンを一回だけ押してダイアログが閉じれること

#### ヘルプダイアログ
1. ヘルプダイアログを開く
1. `i`,`u`,`s`を入力する
1. `×`ボタンを一回だけ押してダイアログが閉じれること

#### 情報ダイアログ
1. 情報ダイアログを開く
1. `i`,`u`,`s`を入力する
1. `×`ボタンを一回だけ押してダイアログが閉じれること

## 保存と読み込み
### ざっくりとした流れ
#### 背景
1. 保存していない変更があるか状態を保持しています
1. 変更があるときにloadしようとすると確認ダイアログを表示します
1. 一度保存すると変更状態がリセットされます
1. 確認ダイアログを表示しなくなります
1. 正しく制御できているか確かめます

#### 手順
1. 変更する
1. 読込みする
1. 確認ダイアログが出る
1. キャンセルする
1. 保存する
1. 読込みする
1. 保存する
1. 前回の保存内容と差があること

### 保存
#### 動作確認
1. URL
    1. devで相対パスを指定すると、指定した名前に`.dev_data`を追加したファイル名で保存します
1. Local
    1. Safariではダウンロードされずに遷移する
1. Clipbord

#### saveボタン制御
1. 保存ダイアログを開く
1. URLを空にする
1. Saveボタンが無効になること

### 読み込み
#### 動作確認
1. URLからanntationを読み込む
1. ローカルファイルからanntationを読み込む

#### openボタン制御
1. URLが空の時はOKボタンは無効
1. Localのファイルが選択されていない時はOKボタンは無効

## annotationなし
### 背景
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
### term-centricになるannotaionの初期表示
1. relationがなく同一typeのentityを複数もつspanがないannotationを指定して初期表示する（editor2）

### 動作確認
1. term-centric-viewに切り替える
1. SettingダイアログのtypeGapの背景色がグレーになり変更できないこと
1. editor上にrelationが表示されないこと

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
