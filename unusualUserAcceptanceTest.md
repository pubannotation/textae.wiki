# たまにやるテスト

## ショートカットキー
### 動作確認
#### 背景
1. ショートカットキーを見直したので動作確認

#### 手段
1. 図が正しくでること
1. 図の通りに動作すること

### New Entity
#### 背景
1. EntityをEntryと間違えて書いた

#### 手段
1. ショートカットキー図を表示する
1. `E`の説明が`New Entity`であること

### switch edit mode
#### 背景
1. Switch view mode を Switch edit mode に変えた

#### 手段
1. ショートカットキー図を表示する
1. `F`と`M`の説明が`Switch edit mode`であること

## 親子span編集
### typeを２つ持つspanに親を作る
#### 背景
1. gridの高さを計算しています
1. gridの高さは子のspanのtypeにかぶらないように上にずらしています
1. 正しく計算できているか確認します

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

## 保存と読み込み
### ざっくりとした流れ
#### 背景
1. 保存していない変更があるか状態を持っています
1. 変更があるときにloadしようとすると確認ダイアログを表示します
1. 一度保存すると変更状態をリセットします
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

## ステータスバーの表示非表示
### 動作確認
#### 背景
1. 4.1.6でステータスバーのデフォルト非表示になりました
1. status_barオプションで切り替えます
1. 値はonとoffの２つです

#### 手段
1. 属性のstatus_barにonを指定するとステータスバーが表示されること（editor1）
1. 属性のstatus_barを指定しないとステータスバーが表示されないこと（editor2）
1. 属性のstatus_barを指定しなくてもURLでonを指定するとステータスバーが表示されること（editor2）
1. 属性のstatus_barにoffを指定するとURLでonを指定してもステータスバーが表示されないこと（editor3）

## term-centric-view
### term-centricになるannotaionの初期表示
1. relationがなく同一typeのentityを複数もつspanがないannotationを指定して初期表示する（editor2）

### 動作確認
1. term-centric-viewに切り替える
1. SettingダイアログのtypeGapの背景色がグレーになり変更できないこと
1. editor上にrelationが表示されないこと

## view-mode
### 設定方法
1. htmlでもurlでも`mode="edit"`が指定されてない（editor3）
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

## paragraph
### paragraphをまたいでspanを作成できない
1. paragraphをまたいでテキストを選択する
1. Alertが表示されること

## ステータスバーの表示
### annotationsファイルをURLで読み込んだとき
1. 相対URLパスで読み込んだとき、ファイルの絶対パスが表示されること（editor1）
1. 絶対URLパスで読み込んだとき、ファイルの絶対パスが表示されること（editor2）
1. 相対URLパスで読み込んだとき、リンクが開けること（editor1）
1. 絶対URLパスで読み込んだとき、リンクが開けること（editor2）

### annotationsファイルをローカルファイルから読み込んだとき
1. annotationsファイルのファイル名と`(local)`が表示されること

### annotationsをinlineで指定したとき
1. inlineでannotationsファイルを読み込んだ場合は`inline`が表示されること（editor4）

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

## ダイアログの二重表示禁止
### 背景
1. ショートカットキーでダイアログが開けます
1. ダイアログ表示中にショートカットキーの動作を止めないとダイアログが多重に開きます

### 手段
#### 保存ダイアログ
1. 保存ダイアログを開く
1. `i`,`u`,`h`を入力する
1. `×`ボタンを一回だけ押してダイアログが閉じれること

#### 読込みダイアログ
1. 読込みダイアログを開く
1. `i`,`u`,`h`を入力する
1. `×`ボタンを一回だけ押してダイアログが閉じれること

#### 設定ダイアログ
1. 設定ダイアログを開く
1. `i`,`u`,`h`を入力する
1. `×`ボタンを一回だけ押してダイアログが閉じれること

#### ヘルプダイアログ
1. ヘルプダイアログを開く
1. `i`,`u`,`h`を入力する
1. `×`ボタンを一回だけ押してダイアログが閉じれること

#### 情報ダイアログ
1. 情報ダイアログを開く
1. `i`,`u`,`h`を入力する
1. `×`ボタンを一回だけ押してダイアログが閉じれること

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
1. となりのspanが1語で、`Boundary Detection`が有効なら、選択範囲が隣の語全体まで伸びて、のばせる

### 重複したspanは作れない
1. spanになっている単語をマウスオーバーで選択する
1. 文字列として選択できないこと
1. spanができないこと

## 保存
### 動作確認
1. URL
1. devで相対パスを指定すると、指定した名前に`.dev_data`を追加したファイル名で保存します
1. Local
1. Safariではダウンロードされずに遷移する
1. Clipbord

### saveボタン制御
1. 保存ダイアログを開く
1. URLを空にする
1. Saveボタンが無効になること

## Rockなannotationを開く
1. Multi tracks
http://pubannotation.org/docs/sourcedb/PMC/sourceid/1315279/divs/10/annotations.json
1. Relationがたくさん
http://pubannotation.org/projects/pubmed-enju-pas/docs/sourcedb/PubMed/sourceid/10022882/spans/536-710/annotations.json
1. Spanがたくさん
http://pubannotation.org/docs/sourcedb/PubMed/sourceid/10022882/spans.json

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

## grunt dev
### 背景
1. ubuntuでだgrunt-browserifyの一部のバージョンでモジュールを解決できないエラーが出ました

### 手段
1. ubuntuで`grunt dev`できること

## shiftを押してspanを選択
1. spanを1つ選ぶ
1. 2つ以上のspanを選んでいると、最後に選んだspanだけが選択される
1. shiftを押しながら２つ以上離れたspanを選ぶ
1. 両端を含む、間のspanが選択される
1. spanの他にentityを選択していても選ばれる
1. パラグラフが違っても選ばれる

## Relation描画は非同期
### 高速にrelationを作ってrelationを作る
#### 背景
1. Relation描画は非同期です
1. Relationを追加後、Relation描画開始前にデータを削除するとエラーが起きます
1. Undo/Redo時は一連の処理が終わるまでrelationのレンダリングをスキップしています

#### 手順
1. relationを作る
1. relationを作る
1. z, z, y, yを10回なるべく高速に繰り返す

### 高速にrelationを作ってmodificationを作る
#### 背景
1. Modificationの描画はRelation描画後に行います
1. Relation描画は非同期です
1. RelationにModificationを追加後、Modification描画開始前にデータを削除するとエラーが起きます
1. Undo/Redo時は一連の処理が終わるまでrelationのmodificationのレンダリングをスキップしています

#### 手順
1. relationを作る
1. modificationを足す
1. z, z, y, yを10回なるべく高速に繰り返す

### relationのあるspanを連続してサイズ変更
#### 背景
1. Relation描画は非同期です
1. Relation描画開始前にEntityを削除するとエラーが起きます
1. Undo/Redo時は一連の処理が終わるまでrelationのレンダリングをスキップしています

#### 手段
1. instance-relationモードにする
1. relationのあるspanを4回サイズ変更する
1. z,yで瞬時に繰り返し移動する

## Firofoxでのみ起こるバグ
### 背景
1. Firofoxでのみ起こるバグがありました。

### 手段
1. Firefoxでrelationを作る
1. Firefoxでinline anntationを開く(editor4)
1. controlバーのアイコンに無効のものがあること


## Setting Dialog
### タイトル
#### 背景
1. タイトルを変更しました。

#### 手段
1. Setting Dialogを開く
1. Setting Dialogのタイトルが`Setting`であること

### Line Heightの最大値が50
1. Setting Dialogを開く
1. Line Heightを増やす
1. 最大50まで選べること

## entityのmodificationの削除
### 背景
1. modificationの表示だけ消してモデルから消さないと。同じIDのentityを作った時に最初からmodificationがついてしまいます。

### 手順
1. entityを作る
1. modificationを作る
1. entityを消す
1. entityを作る
1. modificationがつかないこと

## relationのmodificationの削除
### 背景
1. modificationの表示だけ消してモデルから消さないと。同じIDのrelationを作った時に最初からmodificationがついてしまいます。

### 手段
1. relationを作る
1. modificationを作る
1. relationを消す
1. relationを作る
1. modificationがつかないこと

## 保存と読み込みを網羅する組み合わせ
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

## config
### urlよりannotationファイル内を優先
1. urlでconfigとconfig入りannotationを指定してEditorをひらく(1_annotation.json)
1. spanを作る
1. annotation内のconfigが使用され、Proteinがピンクであること
1. configなしのannotationを開く(2_annotation.json)
1. spanを作る
1. urlのconfigが使用され、Proteinが青であること
1. config入りinline annotationを指定してEditorをひらく(editor4)
1. spanを作る
1. annotation内のconfigが使用されannotation内のconfigが使用され、Proteinが黄色であること

### urlでconfigを指定しない
1. urlのconfigを消してconfig入りannotationを指定してEditorをひらく
1. spanを作る
1. annotation内のconfigが使用されること
1. configなしのannotationを開く(2_annotation.json)
1. spanを作る
1. typeが`something`であること
1. config入りinline annotationを指定してEditorをひらく(editor4)
1. spanを作る
1. annotation内のconfigが使用されannotation内のconfigが使用され、Proteinが黄色であること

### パラメータなし
1. urlにconfig=を指定して、パラメータを指定せずにEditorをひらく
1. alertが表示されないこと
1. configなしのannotationを開く(2_annotation.json)
1. spanを作る
1. typeが`something`であること

## Relationの選択状態
### メイン
1. Relation-Editモードに変更
1. Relationをホーバーしながら選択
1. 選択を解除
1. 大きい矢印が残らないこと

### Relationを選択してリサイズする
1. Relationを選択
1. リサイズして選択したRelationを移動する
1. 矢印が小さくならないこと
1. ホバーしても、線が細くならないこと

### Relationを選択してInstanceモードに切り替える
1. Relationを選択
1. Instanceモードに切り替える
1. Relationモードに切り替える
1. 同じRelationを選択できること

## 選択
### 見た目の変化
1. entityを選択すると
  1. modificationが太字になる
  1. entity自信は真ん中が黄色になる
1. instanceモードでentityを選択するとcontrolバーのアイコンが有効になる
  1. label変更
  1. label入力
  1. negation
  1. speculation
  1. delete
  1. copy
1. relationモードでrelationを選択すると
  1. modificationが太字になる
  1. relationは線が太くなる、矢印が大きくなる、ラベルが太字になる
  1. relationを選択したときに、speculationが隠れないこと
  1. controlバーのアイコンが有効になる
    1. label変更
    1. label入力
    1. negation
    1. speculation
    1. delete

## undo
### タイプ変更
1. タイプを変更する
  1. entity
  1. relation
1. 戻す
1. 選択されないこと

## modification
### 見た目
1. entityにnegationだけならx
1. entityにspeculationだけなら?
1. entityにnegationてspeculationがついたらxの上に?

### ボタン
1. 選択したentity/relationが全てnegation/speculationを持つと押下状態になる

### 編集
1. entity/relationを選択し
1. negation/speculationボタンを押下状態にするとx/?がつく
1. negation/speculationボタンを押下状態を解除するとx/?が外れる

### revert
1. relation-editモードでentityのmodification編集を戻す
1. instance-relationモードでrelationのmodification編集を戻す

## ダイアログ
1. keyboard help ダイアログがjQueryダイアログで表示されること
1. information ダイアログがjQueryダイアログで表示されること

## 起動直後のmodification編集
1. 複数のエディタ
1. モードを切り替える前
1. modificationを編集できること

## コピーしたentityを削除してから貼付ける
1. entityを選択する
1. コピーする
1. 削除する
1. 別のspanを選択する
1. 貼付ける

## 重複してコピーしない
1. spanとそのentityを選択してコピーする
1. 貼付けたときに重複しないこと

## TypeGap
### TypeGapのデフォルト値
1. Instance-Relationモードが2
1. Tepm-Centricモードが0

### TypeGapを変更したらLineHeightを自動計算する
1. TypeGapを変更したらLineHeightを自動計算する
1. Gridが正しい位置に表示されること
1. Setting Dialog中のあたいが更新されること
  1. term-centricモード
  1. instance-relationモード
  1. relation-editモード
  1. view-term-centricモード
  1. view-instance-relationモード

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

## shiftでspanを選んで
### 編集
1. shiftで複数のspanをえらぶ
1. コピーできること
1. 貼付けできること
1. 削除できること

### shiftを押してspanを選択（ホワイトボックス）
1. 100を跨いで後ろから選択して、正しく選択できること。
1. spanの範囲を文字順でなく、数字順でソートしていることを確認。

## ホバー
### 連動
1. entityをホバーするとrelationも強調する
1. relationのラベルをホバーするとrelationも強調する

### 見た目の変化
1. ホバーするとmodificationにシャドウ
    1. entity自身にもシャドウ
    1. relationはラベルのテキストにもシャドウ

## 新しく作ったrelationをラベルを使って複数選択
1. 新規にrelationを作る
1. 他のrelationを選択
1. Ctrlを押しながら新しく作ったrelationのラベルをクリック
1. 両方のrelaitonが選択されること

## configを指定しない
1. configを指定せずにひらく

## パレット
1. term-centric/instance-relation modeではentityのtypeが表示される
1. relaiton-edit modeではrelationのtypeが表示される

## typeの編集
### ドメインがlocalhost
1. 既存のentityを選択する
1. typeを`http://localhost:8000/abc`に変更する
1. typeの表示がabcになること

### httpで始まるURLではない文字列
1. 既存のentityを選択する
1. typeを`httphoge`に変更する
1. typeの表示がhttphogeになること

## コピー&ペースト
1. 選択してコピーする
    1. span
    1. type
    1. entity
1. 貼付ける
    1. 選択したspanの全てのentityが張り付く
    1. 選択したtypeの全てのentityが張り付く
    1. 選択したentityが全て張り付く
    1. relation、modificationはコピーされない
