# 受け入れテスト

共通確認項目
- ブラウザの開発ツールを起動して実行して、エラーが出ないこと

## Instance-Relationモード
1. TypeGapのデフォルト値が2

## Relationの強調表示
1. Relation-Editモードに変更
1. Relationをホーバーしながら選択
1. 選択を解除
1. 大きい矢印が残らないこと

## Rockなannotation
1. Relationがたくさん http://pubannotation.org/projects/pubmed-enju-pas/docs/sourcedb/PubMed/sourceid/10022882/spans/536-710/annotations.json
1. Spanがたくさん http://pubannotation.org/docs/sourcedb/PubMed/sourceid/10022882/spans.json を開く

## TypeGapを変更したらLineHeightを自動計算する
1. TypeGapを変更したらLineHeightを自動計算する
1. Gridが正しい位置に表示されること
1. Setting Dialog中のあたいが更新されること
  1. term-centricモード
  1. instance-relationモード
  1. relation-editモード
  1. view-term-centricモード
  1. view-instance-relationモード

## TypeGapの値が保存されている
1. instance-relationモードにする
1. TypeGapを3にする
1. term-centricモードにする
1. TypeGapが0になること
1. TypeGapを2にする
1. instance-relationモードにする
1. TypeGapを3にする
1. term-centricモードにする
1. TypeGapが2になること
1. relation-editモードにする
1. TypeGapが3になること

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

## 保存と読み込み
1. 変更する
1. 読込みする
1. 確認ダイアログが出る
1. キャンセルする
1. 保存する
1. 読込みする
1. 保存する
1. 前回の保存内容と差があること

## コピーしたentityを削除してから貼付ける
1. entityを選択する
1. コピーする
1. 削除する
1. 別のentityを選択する
1. 貼付ける

## typeを２つ持つspanに親を作る
1. typeを２つ持つspanに親を作る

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
1. なんども繰り返す

## relationを連続移動
- relationのあるspanを4回移動する
- z,yで瞬時に繰り返し移動する

## span編集
### メイン
1. spanをのばす
  1. 右に
  1. 左に
1. spanをちぢめる
1. 戻す

### 入れ子span
1. 子のspanを親の範囲内でのばす
1. 親のspanを入れ子にかぶらないようにちぢめる
1. 戻す

### 同じサイズに
1. 親を子と同じサイズに縮める
1. 消える

### 選択したspan
1. 親のspanを選択
1. 子の上からのばす
1. 子のspanを選択
1. 親の範囲外からちぢめる
1. 戻す

### できない
1. 子を親の外までのばす
1. 親を子をかぶってちぢめる
1. alertが表示されること
1. 変更するspanを
  1. 選んでいる
  1. 選んでいない
1. となりのspanの途中までのばす
  1. となりのspanが1語なら、選択してのばせる

### 入れ替える
1. 親と子の片側をあわせる
1. 親の合っていない側を子の内側に寄せる

## span作成する
### メイン
1. spanを作成する
1. defaultのtypeのentityができること

### entityが無いspanは削除する
1. spanのentityを全て消す
1. spanが削除されること

### spanの作成制限
#### paragraphをまたいでspanを作成できない
1. paragraphをまたいでテキストを選択する
1. Alertが表示されること

#### 重複したspanを作る
1. spanになっている単語を選択する
1. 選択できないこと
1. spanができないこと

#### 単語の一部がspanになっているときに残りをspanにする
1. 単語の一部がspanになっている単語（causative）の、残りの部分を選択する
1. 選択できないこと
1. spanができないこと

## 選択
### 見た目の変化
1. 選択するとmodificationが太字になる
  1. entity自信は真ん中が黄色になる
  1. relationは線が太くなる、矢印が大きくなる、ラベルが太字になる

### Bodyクリックで選択解除
1. 要素を選択する
  1. span
  1. entity
  1. relation
1. Bodyをクリックする
1. 選択が解除される
  1. term-centricモード
  1. instance-relationモード
  1. relation-editモード

### Ctrlを押して複数選択
1. 要素を複数選択する
  1. span
  1. entity
  1. relation
1. 複数選択した要素を編集できる
  1. spanのentityをコピー
  1. spanへの貼付け
  1. entityのコピー
  1. entityのtype変更
  1. entityの削除
  1. entityのmodification追加・削除
  1. relationのtype変更
  1. relationの削除
  1. relationのmodification追加・削除
1. spanとentityは同時に選択できる

### 重複してコピーしない
1. spanとそのentityを選択してコピーする
1. 貼付けたときに重複しないこと

### 連動
1. 全てのentityを選択するとラベルも選択(赤いシャドウを表示)される
1. ラベルを選択すると全てのentityが選択される
1. relationのラベルをクリックするとrelationが選択される

### relationのラベルをホバーするとrelationがホバーされる
1.relationのラベルをホバーするとrelationがホバーされる

### shiftを押してspanを選択
1. spanを1つ選ぶ
    1. 2つ以上のspanを選んでいると、最後に選んだspanだけが選択される
1. shiftを押しながら２つ以上離れたspanを選ぶ
1. 両端を含む、間のspanが選択される
    1. spanの他にentityを選択していても選ばれる
    1. パラグラフが違っても選ばれる
1. 選んだ全てのspanを
    1. コピーできる
    1. 削除できる

### shiftを押してspanを選択（ホワイトボックス）
1. 100を跨いで後ろから選択して、正しく選択できること。
spanの範囲を文字順でなく、数字順でソートしていることを確認。

## Relationの編集
### メイン
1. spanを２つ作る
1. relation-editモードにする
1. relationを作る
1. 作ったrelationが選択される
1. relationのpredicateを変更する
1. 作ったrelationを消す
1. entityを片方消す
1. spanを消す
1. 全て戻す

### ctrl
1. ctrlを押しながらrelationを作る
1. 選んでいたentityと作ったrelationが選択される

### shift
1. shiftを押しながらrelationを作る
1. あとに選んだentityと作ったrelationが選択される

## undo
### タイプ変更
1. タイプを変更する
  1. entity
  1. relation
1. 戻す
1. 選択されないこと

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
1. LineHeightを変更できる
1. TypeGapを変更できる
1. entityをホバーするとrelationも強調される

## replicate
1. replicateが機能すること
1. 自動replicateが機能すること

# たまにやるテスト

## spanの作成
### paragraphの最後の単語をspanにする
1. paragraphの最後の単語をspanにする
1. 戻す


## 保存する
安定している時は1pathに省略する。

1. saveする
    1. Sever
    1. Local
    1. Clipbord
1. 変更する
1. saveする
    1. Sever
    1. Local
    1. Clipbord
1. 変更されていること
    1. ServerはsublimeTextが確認しやすい
    1. Localはdiffが確認しやすい

## Load時の確認ダイアログ
安定している時は1pathに省略する。

1. 変更する
1. loadすると確認ダイアログが出る
    1. Server
    1. Local
1. saveする
    1. Sever
    1. Local
    1. Clipbord
1. loadしても確認ダイアログが出ない
    1. Server
    1. Local

## modification
### ボタン
1. entity/relationを選択すると有効になる
1. 選択したentity/relationが全てnegation/speculationを持つと押下状態になる

### 編集
1. entity/relationを選択し
1. negation/speculationボタンを押下状態にするとx/?がつく
1. negation/speculationボタンを押下状態を解除するとx/?が外れる

### revert
1. relation-editモードでentityのmodification編集を戻す
1. instance-relationモードでrelationのmodification編集を戻す

## ホバー
### 連動
1. entityをホバーするとrelationも強調する
1. relationのラベルをホバーするとrelationも強調する

### 見た目の変化

1. ホバーするとmodificationにシャドウ
    1. entity自身にもシャドウ
    1. relationはラベルのテキストにもシャドウ

## entityが無ければコピーしない
1. entityのないspanをコピーする
1. spanを選んでも貼付けボタンが有効にならない
1. vキーを押しても何も貼付かないこと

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

## term-centric-view

1. term-centric-viewに切り替える
1. relationが表示されないこと

## overspanを消したあともGridが移動する
1. typeを持つ２つのspanを覆うspanを作る
1. 削除する
1. リサイズするとtypeが移動すること
