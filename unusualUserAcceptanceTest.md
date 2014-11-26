# たまにやるテスト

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

## span作成する
### メイン
1. spanを作成する
1. defaultのtypeのentityができること

### entityが無いspanは削除する
1. spanのentityを全て消す
1. spanが削除されること

## ダイアログ
1. keyboard help ダイアログがjQueryダイアログで表示されること
1. information ダイアログがjQueryダイアログで表示されること

## 起動直後のmodification編集
1. 複数のエディタ
1. モードを切り替える前
1. modificationを編集できること

## spanの作成
### paragraphの最後の単語をspanにする
1. paragraphの最後の単語をspanにする
1. 戻す

### spanの作成制限
#### paragraphをまたいでspanを作成できない
1. paragraphをまたいでテキストを選択する
1. Alertが表示されること

#### 単語の一部がspanになっているときに残りをspanにする
1. 単語の一部がspanになっている単語（causative）の、残りの部分を選択する
1. 選択できないこと
1. spanができないこと

## spanの編集制限
1. 子を親の外までのばす
1. 親を子をかぶってちぢめる
1. alertが表示されること
1. 変更するspanを
  1. 選んでいる
  1. 選んでいない
1. となりのspanの途中までのばす
  1. となりのspanが1語なら、選択してのばせる

## コピーしたentityを削除してから貼付ける
1. entityを選択する
1. コピーする
1. 削除する
1. 別のspanを選択する
1. 貼付ける

## 重複してコピーしない
1. spanとそのentityを選択してコピーする
1. 貼付けたときに重複しないこと

## spanの編集

#### 重複したspanは作れない
1. spanになっている単語を選択する
1. 選択できないこと
1. spanができないこと

### 選択したspanをのばす、ちぢめる
1. 親のspanを選択
1. 子の上からのばす
1. 子のspanを選択
1. 親の範囲外からちぢめる
1. 戻す

### 親子spanを入れ替える
1. 親spanと子spanの片側をあわせる
1. 親spanの合っていない側を子spanの内側に寄せる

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

## overspanを消したあともGridが移動する
1. typeを持つ２つのspanを覆うspanを作る
1. 削除する
1. リサイズするとtypeが移動すること
