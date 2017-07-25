# 受け入れテスト

共通確認項目

- ブラウザの開発ツールを起動して実行して、エラーが出ないこと

## Spanの編集制限

### 背景

- v4.4.0から、spanの端からspanの内側へテキストを選択した時に、spanを縮める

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
2. 文字列として選択できないこと

### 親を選択して、子をかぶってちぢめる

1. 子が複数単語の親子spanを作る
2. 親を選択する
3. 親を子の単語の途中まで縮める
4. alertが表示されること

### 重複したSpanは作れない

1. Spanになっている単語をマウスオーバーで選択する
1. Spanを削除すること

## spanの耳をひっぱてちぢめる

### 背景

- パラグラフの端にあるspanをパラグラフの外から縮められません
- v4.4.0から、spanの端からspanの内側へテキストを選択した時に、spanを縮める

### 一番先頭のspanを左からちぢめる

1.  Termモードにする
2.  一番先頭の単語を含む複数語をspanにする
3.  作ったspanを左からちぢめる

### 一番最後のspanを右からちぢめる

1.  Termモードにする
2.  一番最後のピリオドを含む複数語をspanにする
3.  作ったspanを右からちぢめる

### span選択時は選択しているspanを縮める

1.  Termモードにする
2.  親子spanを作る
3.  親spanを選択する
4.  子spanの端をマウスダウン、子spanの途中でマウスアップ
5.  親spanが縮まること

### 左端の単語をダブルクリックするとspanが縮まる

1.  Termモードにする
2.  複数語をspanにする
3.  左端の単語をダブルクリックする
4.  ダブルクリックした単語分、spanが短くなること

## inlineで連続した空白を含むannotationを開けること
### 背景
- inlineのannotationのtextに、連続した空白が含まれていた場合、埋め込んだ時点で、１つの空白にまとめられていた
- annotationのtexteに、連続した空白が含まれていた場合、エディタ上に表示する文字列ので、１つの空白にまとめられていた
- `textae-editor`クラスと、`textae-editor__body__text-box__paragraph-margin`クラスに、`white-space: pre`スタイルを指定が必要
- v4.5.7で対応

### -- 手段 --
1. editor8を開く
1. `stomach`のspanがズレていないこと

## `F`と`M`キーでの切り替え
### 背景
- v4.5.6でSimpleモードからRelationモードに遷移するように変更

### -- 手段 --
#### Fキー

1. Relationがなく同一typeのEntityを複数もつSpanがないannotationを読み込む（devではeditor2、distでは2_annotations.jsonを読み込む）
1. Fキーを押す
1. Relationモードになること
1. Fキーを押す
1. simpleモードになること
1. Fキーを押す
1. Relationモードになること
1. Fキーを押す
1. simpleモードになること

#### Mキー

1.  Relationがなく同一typeのEntityを複数もつSpanがないannotationを読み込む（devではeditor2、distでは2_annotations.jsonを読み込む）
3.  Mキーを押す
8.  Relationモードになること
7.  Mキーを押す
10. simpleモードになること
7.  Mキーを押す
8.  Relationモードになること
9.  Mキーを押す
10. simpleモードになること

## メッセージをtoastrで表示

### SimpleモードでのEntity追加

#### 背景

1.  SimpleモードではEntityを追加しても反応がありません
2.  4.1.8で追加時にトースト表示することにしました

#### -- 手段 --

1.  Simpleモードにする
2.  既存のSpanを選択する
3.  `E`キーを連打する
4.  トーストメッセージが表示されること
5.  戻してやり直す
6.  トーストメッセージが表示されないこと

### 保存時メッセージ

#### 背景

1.  ステータスバーにメッセージを表示していました。
2.  エディタが大きいと隠れていた
3.  トーストを使って表示します

#### -- 手段 --

1.  annotationを保存する
2.  右上に`annotation saved`と緑色のトースト表示がされること
3.  サーバを落とす
4.  サーバにannotationを保存する
5.  右上に`could not save`と赤色のトースト表示がされること

## ラベル編集時にオートコンプリートを表示して、ダイアログをクリックすると、次からオートコンプリートがダイアログの下に表示されないこと

### 背景

1.  4.4.2で対応
2.  ラベル編集時にオートコンプリートの候補を表示して、ダイアログをクリックしたとき
3.  ダイアログのz-indexがインクリメントされ、オートコンプリートの候補のz-indexより大きくなります
4.  以降、オートコンプリートの候補を表示した際にダイアログの裏に表示されます

### -- 手段 --

1. Editor1を選択する
2. Termモードにする
3. Entityを選択する
4. `Change Label[W]`ボタンを押す
5. 既存のidを消す
6. `par`を入力
7. 候補に`parent@http://dbpedia.org/ontology/parent`が表示されること
8. 編集ダイアログのinput要素の無いところをクリックする
9. 候補が消えること
10. 再度`par`を入力
11. 候補がダイアログの手前に表示されること

## オートコンプリートで検索結果を編集したら、ラベルではなくidを表示する

### Entity

1.  Termモードにする
2.  Entityを選択する
3.  `Change Label[W]`ボタンを押す
4.  既存のidを消す
5.  `par`を入力
6.  候補に`parent@http://dbpedia.org/ontology/parent`が表示されること
7.  `parent@http://dbpedia.org/ontology/parent`を選択する
8.  labelが`parent`になること
9.  idが`http://dbpedia.org/ontology/parent`になること
10. `OK`ボタンを押す
11. Entityのラベルが`parent`になること
12. `Change Label[W]`ボタンを押す
13. 既存のidに1を追加する
14. `OK`ボタンを押す
15. Entityのラベルが`parent1`になること

### Relation

1.  Relationモードにする
2.  Relationを選択する
3.  `Change Label[W]`ボタンを押す
4.  既存のidを消す
5.  `par`を入力
6.  候補に`parent@http://dbpedia.org/ontology/parent`が表示されること
7.  `parent@http://dbpedia.org/ontology/parent`を選択する
8.  labelが`parent`になること
9.  idが`http://dbpedia.org/ontology/parent`になること
10. `OK`ボタンを押す
11. RelationのラベルがRelation IDと`http://dbpedia.org/ontology/parent`になること
12. `Change Label[W]`ボタンを押す
13. 既存のidの末尾を1文字消す
14. `OK`ボタンを押す
15. RelationのラベルがRelation IDと`http://dbpedia.org/ontology/paren`になること

## Rockなannotationを開く

### 一般的な

1. idにコロンを含む <http://pubannotation.org/projects/%E6%96%B0%E7%9D%80%E8%AB%96%E6%96%87%E3%83%AC%E3%83%93%E3%83%A5%E3%83%BC/docs/sourcedb/FirstAuthor/sourceid/10005/divs/0/annotations.json>
1. 行がたくさん(不正データあり) <http://pubannotation.org/projects/BLAH2015_Annotations_test_5/docs/sourcedb/PMC/sourceid/4300004/divs/16/annotations.json>
1. cross Spanがたくさん <http://pubannotation.org/projects/BLAH2015_Annotations_test_5/docs/sourcedb/PMC/sourceid/4300004/divs/1/annotations.json>
1. Multi tracks（よく行がズレる。行の高さ調整アイコンをクリックすると正しい表示になる） <http://pubannotation.org/docs/sourcedb/PMC/sourceid/1315279/divs/10/annotations.json>
1. Spanがたくさん <http://pubannotation.org/projects/genia-medco-coref/docs/sourcedb/PubMed/sourceid/10022882/annotations.json>

## ショートカットキーFでのモード切り替え
### 背景
- モード切り替え時にSpanかEntityが選択されていたら、選択解除する
- SpanとEntityは選択解除時に、対応するhtml要素をblurしていた
- Editor、Span、Entityの全てからフォーカスが外れるため、キーボードショートカットが効かなくなった
- blurは不要な処理なので削除した
- 4.5.6で対応

### -- 手段 --
1. Termモードにする
1. Entityを選択する
1. `F`キーを押す
1. Relationモードになること
1. `F`キーを押す
1. Termモードになること

## 保存

### URL

1.  変更する
2.  保存ダイアログを開く
3.  URLに保存する
4.  指定したファイル名`.dev_data.json`のファイルができていること
5.  指定したファイル名`.dev_data.json`のファイルに変更内容が反映されていること

### Local

1.  変更する
2.  保存ダイアログを開く
3.  Localに保存する
4.  指定したファイル名のファイルがダウンロードできること (Safariではダウンロードさずに遷移する)
5.  ダウンロードしたファイルに変更内容が反映されていること

### Clipboard

1.  変更する
2.  保存ダイアログを開く
3.  `Click to see the json source in a new window`をクリックする
4.  新しいタブが開いてannotation.jsonが表示されること
5.  表示したjsonに変更内容が反映されていること

### saveボタン制御

1.  保存ダイアログを開く
2.  URLを空にする
3.  Saveボタンが無効になること

## Simpleモード

### 動作確認

1.  編集モードで開く
2.  Simpleボタンをおして、Simpleモードに切り替える
3.  SettingダイアログのtypeGapの背景色がグレーになり変更できないこと
4.  エディタ上にintstanceが表示されないこと
5.  エディタ上にRelationが表示されないこと

## ダイアログがjQuery UI ダイアログで統一されていること

1.  Load ダイアログ
2.  Save ダイアログ
3.  Change label ダイアログ
4.  Setting ダイアログ
5.  Keyboard help ダイアログ

## text-boxの下側の空白が狭い

### 背景

1.  line-heightで行の高さを設定すると上下に伸びる
2.  上だけに伸びているように見せたい
3.  上はpadding-topで隙間を開けることができる
4.  下の隙間を減らしたい
5.  4.1.8でpadding-topを無視して高さを設定しなおす事で実現

### -- 手段 --

#### 初期表示

1.  annotationを開く
2.  下側の隙間が狭いこと

#### typeGap変更

1.  Setingダイアログを開く
2.  typeGapを変更する
3.  高さが再計算されること
4.  下側の隙間が狭いこと

### リサイズ時に高さが再計算されること

#### 背景

1.  リサイズすると行数が変わるので、高さを再計算します。
2.  4.1.11で対応しました。

#### -- 手段 --

1.  1_annotations.jsonを開く
2.  リサイズする
3.  下側の隙間が狭いこと

## 最後のspanを耳をひっぱて縮めて消す

### 背景

1.  4.4.1 の開発中
2.  spanを耳をひっぱて縮めたときに、右のspanを選択する機能を追加
3.  最後のspanは右にspanがいない。しかし選択しようとしてエラーを起こした

### -- 手段 --

1.  一番最後のspanを耳をひっぱって縮めて消す
2.  エラーが起きないこと

## TypeGap

### TypeGapのデフォルト値

1.  Settingダイアログを開く
2.  Relationモードが2

### TypeGapを変更したらLineHeightを自動計算する

1.  TypeGapを変更したらLineHeightを自動計算する
2.  Setting DialogのLineHeightの値が更新されること
3.  Gridが正しい位置に表示されること

### TypeGapの値が保存されている

#### 背景

1.  typeGapの値を保存しなくなっていた。
2.  4.1.8で修正

#### -- 手段 --

1.  Relationモードにする
2.  TypeGapを3にする
3.  Simpleモードにする
4.  TypeGapが0になること
5.  Relationモードにする
6.  TypeGapが3になること

## 手動Replicate時に元spanのtypeをコピーすること

### 背景

1.  4.4.1でspanをレプリケーションする際につけるtypeをdefaultから、元spanについているtypeに変更しました

### -- 手段 --

1.  Termモードにする
2.  文字列`gene`のspanにtypeを二種類以上作る
3.  spanを一つだけ選択する
4.  `Replicate`ボタンを押下する
5.  レプリカが作られること
6.  レプリカに、選択していたspanのtypeのentityが一つずつ作られること

## レプリケーション機能

### 手動Replicate

#### Boundary Detection有効時の動作

1.  Spanを選択する
2.  `Replicate`ボタンを押下する
3.  単語単位でレプリカが作られること

#### Boundary Detection無効時の動作

1.  Spanを選択する
2.  `Replicate`ボタンを押下する
3.  文字単位でレプリカが作られること

### 自動Replicate

#### Boundary Detection有効時の動作

1.  `Auto Replicate`ボタンを押下状態にする
2.  単語の一部を選択する
3.  単語単位でレプリカが作られること

#### Boundary Detection無効時の動作

1.  `Auto Replicate`ボタンを押下状態にする
2.  単語の一部を選択する
3.  文字単位でレプリカが作られること

## 削除ボタンが有効になる

### 背景

1.  4.4.1開発中のバグ
2.  選択モデル中のリファクタリング中に、関数を呼ぶべきところを()をつけずに呼んでいました

### Termモード

1.  Termモードにする
2.  Entityを選択する
3.  削除ボタンが有効になること
4.  Spanを選択する
5.  削除ボタンが有効になること
6.  選択解除する
7.  削除ボタンが無効になること

### Relation-editモード

1.  Relation-editモードにする
2.  Relationを選択する
3.  削除ボタンが有効になること
4.  選択解除する
5.  削除ボタンが無効になること

## 選択中に削除すると右の要素を選択する

### Span

1.  Spanを選択する
2.  Spanを削除する
3.  右のSpanが選択されること

### Entity label

1.  Entity labelを選択する
2.  Entity labelを削除する
3.  右のEntity labelが選択されること

### Entity

1.  Entityを選択する
2.  Entityを削除する
3.  右のEntityが選択されること

### Relationは選択解除

1.  Relationを選択する
2.  Relationを削除する
3.  選択解除されること

## spanを縮めて消した時に、次のspanを選択

### 背景

1.  4.4.1で対応
2.  ボタンか`d`キーでspanを削除した時は、右のspanを選択していたが、spanを縮めて削除した時は選択していなかった

## Boundary Detection有効時

### spanの耳をひっぱてちぢめる

1.  Termモードにする
2.  `Boundary Detection`ボタンを押下状態にする
3.  spanを選択せずに右から縮めてspanを消す
4.  右のspanが選択されること
5.  spanを選択せずに左から縮めてspanを消す
6.  右のspanが選択されること
7.  spanを選択して右から縮めてspanを消す
8.  右のspanが選択されること
9.  spanを選択して左から縮めてspanを消す
10. 右のspanが選択されること

### spanをまたいでちぢめる

1.  Termモードにする
2.  `Boundary Detection`ボタンを押下状態にする
3.  spanを選択せずに右から縮めてspanを消す
4.  右のspanが選択されること
5.  spanを選択せずに左から縮めてspanを消す
6.  右のspanが選択されること
7.  spanを選択して右から縮めてspanを消す
8.  右のspanが選択されること
9.  spanを選択して左から縮めてspanを消す
10. 右のspanが選択されること

## Boundary Detection無効時

### spanの耳をひっぱてちぢめる

1.  Termモードにする
2.  `Boundary Detection`ボタンを押上状態にする
3.  spanを選択せずに右から縮めてspanを消す
4.  右のspanが選択されること
5.  spanを選択せずに左から縮めてspanを消す
6.  右のspanが選択されること
7.  spanを選択して右から縮めてspanを消す
8.  右のspanが選択されること
9.  spanを選択して左から縮めてspanを消す
10. 右のspanが選択されること

### spanをまたいでちぢめる

1.  Termモードにする
2.  `Boundary Detection`ボタンを押上状態にする
3.  spanを選択せずに右から縮めてspanを消す
4.  右のspanが選択されること
5.  spanを選択せずに左から縮めてspanを消す
6.  右のspanが選択されること
7.  spanを選択して右から縮めてspanを消す
8.  右のspanが選択されること
9.  spanを選択して左から縮めてspanを消す
10. 右のspanが選択されること

### アイコンの並び順

#### 背景

1.  以前は`i`がありました。削除しました
2.  4.1.12で高さ調整アイコンを追加しました
3.  4.1.13で`setting`アイコンをギアに変更しました
4.  4.1.17でアイコンの並び順を変更しました

#### -- 手段 --

1.  一番右に`i`アイコンが表示されないこと
2.  左から次の順でアイコンが並ぶこと

  3.  Import
  4.  Upload
  5.  View Mode
  6.  Term Edit Mode
  7.  Relation Edit Mode
  8.  Simple View
  9.  Adjust LineHeight

10. 一番右にキーボードヘルプアイコンが表示されること
11. 右から2番目にギアのアイコンが表示されること

## ステータスバーの表示

### annotationsファイルをURLで読み込んだとき

1.  相対URLパスで読み込んだとき、ファイルの絶対パスが表示されること（editor1）
2.  絶対URLパスで読み込んだとき、ファイルの絶対パスが表示されること（editor2）
3.  相対URLパスで読み込んだとき、リンクが開けること（editor1）
4.  絶対URLパスで読み込んだとき、リンクが開けること（editor2）

### annotationsファイルをローカルファイルから読み込んだとき

1.  annotationsファイルのファイル名と`(local)`が表示されること

### annotationsをinlineで指定したとき

1.  inlineでannotationsファイルを読み込んだ場合は`inline`が表示されること（editor4）
