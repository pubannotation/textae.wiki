# 受け入れテスト

共通確認項目

-   ブラウザの開発ツールを起動して実行して、エラーが出ないこと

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

## モード切り替えボタン

### 背景

1.  モード切り替えが分かりずらい
2.  4.1.16でモード切り替え用のボタンを追加しました

### Viewボタン

1.  Viewモードで開く
2.  Viewボタンをが押下状態であること

### モード切り替えシナリオ

1.  Termモードになるannotationを編集モードで開く（devではeditor1）
2.  Termボタンを押す
3.  Termモードに既になっていて、変わらないこと
4.  Viewボタンを押す
5.  Readonly-Termモードになること
6.  Termボタンを押す
7.  Termモードになること
8.  Relationボタンを押す
9.  Relationモードになること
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

1.  編集モードで開く
2.  `invalid.json`を開く
3.  不正なデータを検出してダイアログを表示すること
4.  `Upload`ボタンが有効になること
5.  `View Mode`ボタンを押す
6.  `Upload`ボタンが無効になること

## `F`と`M`キーでの切り替え

### Fキー

1.

-   Relationがなく同一typeのEntityを複数もつSpanがないannotationを読み込む

    （devではeditor2、distでは2_annotations.jsonを読み込む）

-   Fキーを押す

-   Simpleモードのままであること
-   Simpleボタンを押す
-   Termモードになること
-   Fキーを押す
-   Relationモードになること
-   Fキーを押す
-   simpleモードになること

### Mキー

1.  Relationがなく同一typeのEntityを複数もつSpanがないannotationを読み込む
2.  （devではeditor2、distでは2_annotations.jsonを読み込む）
3.  Mキーを押す
4.  Simpleモードのままであること
5.  Simpleボタンを押す
6.  Termモードになること
7.  Mキーを押す
8.  Relationモードになること
9.  Mキーを押す
10. simpleモードになること

## コントロールバーのアイコンのtooltip

### 背景

1.  4.1.8で`Edit Relation`を`Relation Edit Mode`に修正しました
2.  4.1.12で高さ調整アイコンを追加しました
3.  4.1.17で`Simple Mode`を`Simple View`に修正しました
4.  4.1.17で`Auto Adjust LineHeight`を`Adjust LineHeight`に修正しました

### -- 手段 --

1.  Relation Edit Modeをホバーする
2.  tooltipが`Relation Edit Mode`であること
3.  Simple Viewをホバーする
4.  tooltipが`Simple View`であること
5.  リフレッシュアイコンをホバーする
6.  tooltipが`Adjust LineHeight`であること

## Setting Dialog

### タイトル

#### 背景

1.  タイトルを変更しました。

#### -- 手段 --

1.  Setting Dialogを開く
2.  Setting Dialogのタイトルが`Setting`であること

## ショートカットキー

### 動作確認

#### 背景

1.  ショートカットキーを見直したので動作確認

#### -- 手段 --

1.  図が正しくでること
2.  図の通りに動作すること

### New Entity

#### 背景

1.  EntityをEntryと間違えて書いた

#### -- 手段 --

1.  ショートカットキー図を表示する
2.  `E`の説明が`New Entity`であること

### Switch edit mode

#### 背景

1.  `Switch View mode` を `Switch edit mode` に変えた
2.  4.1.16でアイコンを変更した

#### -- 手段 --

1.  ショートカットキー図を表示する
2.  `F`と`M`の説明が`Switch edit mode`であること
3.  `F`と`M`のアイコンが`T/R`アイコンであること

## annotations validator

### 不正データの表示

#### 背景

1.  annotation.jsonに不正なデータが入っていた場合にエラーがおきていました
2.  4.1.8でannotation.jsonのデータチェック機能を追加しました
3.  元のデータを修正しているので、`Upload`ボタンを有効にします
4.  4.1.12でクロスするSpanの検出機能を追加しました
5.  4.1.15でダイアログタイトルのミススペルを修正しました

#### -- 手段 --

1.  invalid.jsonを読みこむ
2.  不正なデータを検出してダイアログを表示すること
3.  ダイアログのタイトルが`The following erroneous annotations ignored`であること
4.  `Spans with boundary-cross.`に`T5`が表示されること

### Editモード

#### 背景

1.  4.1.13からEditモードでのみ`Upload`ボタンを有効にします

#### ｰｰ 手段 --

1.  Editモードにする
2.  invalid.jsonを読みこむ
3.  `Upload`ボタンが有効になること
4.  編集して戻す
5.  `Upload`ボタンが有効なままであること
6.  保存する
7.  `Upload`ボタンが無効になること

### Viewモード

#### 背景

1.  4.1.13からViewモードでは`Upload`ボタンを無効のままにします

#### ｰｰ 手段 --

1.  Viewモードにする
2.  invalid.jsonを読みこむ
3.  `Upload`ボタンが無効であること

### 表示内容の更新

#### 背景

1.  4.1.8に一度不正内容を表示すると、別の不正ファイルを読んでも内容が変わらないバグがありました。
2.  4.1.10で修正しました。

#### -- 手段 --

1.  invalid.jsonを読む
2.  invalid_multi.jsonを読む
3.  invalid_multiの不正内容(Track 1 annotations.以下)が表示されること

## ダイアログの二重表示禁止

### 背景

1.  ショートカットキーでダイアログが開けます
2.  ダイアログ表示中にショートカットキーの動作を止めないとダイアログが多重に開きます

### -- 手段 --

#### 保存ダイアログ

1.  保存ダイアログを開く
2.  `i`,`u`,`h`を入力する
3.  `×`ボタンを一回だけ押してダイアログが閉じれること

#### 読込みダイアログ

1.  読込みダイアログを開く
2.  `i`,`u`,`h`を入力する
3.  `×`ボタンを一回だけ押してダイアログが閉じれること

#### 設定ダイアログ

1.  設定ダイアログを開く
2.  `i`,`u`,`h`を入力する
3.  `×`ボタンを一回だけ押してダイアログが閉じれること

#### ヘルプダイアログ

1.  ヘルプダイアログを開く
2.  `i`,`u`,`h`を入力する
3.  `×`ボタンを一回だけ押してダイアログが閉じれること

## ラベル編集時にオートコンプリートを表示して、ダイアログをクリックすると、次からオートコンプリートがダイアログの下に表示されないこと

### 背景

1.  4.4.2で対応
2.  ラベル編集時にオートコンプリートの候補を表示して、ダイアログをクリックしたとき
3.  ダイアログのz-indexがインクリメントされ、オートコンプリートの候補のz-indexより大きくなります
4.  以降、オートコンプリートの候補を表示した際にダイアログの裏に表示されます

### -- 手段 --

1.  Termモードにする
2.  Termモードにする
3.  Entityを選択する
4.  `Change Label[W]`ボタンを押す
5.  既存のidを消す
6.  `pa`を入力
7.  候補に`parent@http://dbpedia.org/ontology/parent`と`productionCompany@http://dbpedia.org/ontology/productionCompany`が表示されること
8.  編集ダイアログのinput要素の無いところをクリックする
9.  候補が消えること
10. `pa`を入力
11. 候補がダイアログの手前に表示されること

## 保存と読み込み

### ざっくりとした流れ

#### 背景

1.  保存していない変更があるか状態を持っています
2.  変更があるときにloadしようとすると確認ダイアログを表示します
3.  一度保存すると変更状態をリセットします
4.  確認ダイアログを表示しなくなります

#### 手順

1.  変更する
2.  読込みする
3.  確認ダイアログが出る
4.  キャンセルする
5.  保存する
6.  読込みする
7.  保存する
8.  前回の保存内容と差があること

## ステータスバーの表示非表示

### 動作確認

#### 背景

1.  4.1.6でステータスバーのデフォルト非表示になりました
2.  status_barオプションで切り替えます
3.  値はonとoffの２つです

#### -- 手段 --

1.  属性のstatus_barにonを指定するとステータスバーが表示されること（editor1）
2.  属性のstatus_barを指定しないとステータスバーが表示されないこと（editor2）
3.  属性のstatus_barを指定しなくてもURLでonを指定するとステータスバーが表示されること（editor2）
4.  属性のstatus_barにoffを指定するとURLでonを指定してもステータスバーが表示されないこと（editor4）

## Block Span

### 作る

1.  Termモードにする
2.  通常のSpanを作る
3.  typeをSentenceに変える
4.  Block Spanに変わる

### 表示

1.  Block Spanがピンク色のSpanで表示されること
2.  Block Spanが改行されること（一語は改行しない）

### 編集

1.  のびる
2.  ちぢむ
3.  コピーできる
4.  貼付けできる
5.  削除できる
6.  typeを変えられる

### 選択

1.  ctrl（Macの場合はCmd）を押してSpanを複数選択できる
2.  shiftを押してSpanを範囲選択できる

## モデルからModificationを削除

### 背景

1.  Modificationの表示だけ消してモデルから消さないバグがありました
2.  同じIDのEntityを作った時に最初からModificationがついて表示されていました
3.  同じIDのRelationを作った時に最初からModificationがついて表示されていました
4.  4.4.1でEntity => Relation => Modificationの連鎖削除時に、モデルから消さないバグを修正しました

### Entity

1.  Entityを作る
2.  作ったEntityにModificationをつける
3.  作ったEntityを消す
4.  Entityを作る
5.  作ったEntityにModificationがつかないこと

### Relation

1.  Relationを作る
2.  作ったRelationにModificationをつける
3.  作ったRelationを消す
4.  Relationを作る
5.  作ったRelationにModificationがつかないこと

### RelationをEntityから消す

1.  Relationを作る
2.  作ったRelationにModificationをつける
3.  作ったRelationを親entityを選択して消す
4.  Relationを作る
5.  作ったRelationにModificationがつかないこと

## 親子Span編集

### typeを２つ持つSpanに親を作る

#### 背景

1.  Gridの高さを子のSpanのtypeにかぶらないように上にずらしています

#### 手順

1.  typeを二つ持つSpanに親を作る
2.  親のtypeが二つのtypeの上に表示されること

### 入れ子Spanを編集

1.  子のSpanを親の範囲内でのばす
2.  親のSpanを子にかぶらないようにちぢめる
3.  戻す

### 同じサイズに

1.  親を子と同じサイズに縮める
2.  消える

### 選択したSpanをのばす、ちぢめる

1.  親のSpanを選択
2.  子の上からのばす
3.  子のSpanを選択
4.  親の範囲外からちぢめる
5.  戻す

### 親子Spanを入れ替える

1.  親Spanと子Spanの片側をあわせる
2.  親Spanの合っていない側を子Spanの内側に寄せる
3.  親と子のtypeの位置が入れ替わること

## バウンダリー

### 動作確認

#### 背景

1.  テキストをドラッグするとdelimiter characterまで自動的に調整してくれる機能があります
2.  4.1.7で、この機能を`Boundary Detection`ボタンでOn/Offできるようになりました
3.  ショートカットキーは`b`です

### -- 手段 --

1.  `Boundary Detection`ボタンを押下状態にする
2.  単語の一部を選択する
3.  単語全体がSpanになること
4.  `Boundary Detection`ボタンを押上状態にする
5.  単語の一部を選択する
6.  単語の選択部分がSpanになること

### Spanを延ばす縮める

#### Boundary Detection有効時の動作

1.  Spanをのばす
2.  右に
3.  左に
4.  Spanをちぢめる
5.  戻す
6.  単語単位で変更されること

#### Boundary Detection無効時の動作

1.  Spanをのばす
2.  右に
3.  左に
4.  Spanをちぢめる
5.  戻す
6.  文字単位で変更されること

### 隣の単語と単語の一部がSpanになっているときに残りをSpanにする

#### Boundary Detection有効時の動作

1.  隣の単語と単語の一部までがSpanになっている単語（causative）の、残りの部分を選択する
2.  Spanができないこと
3.  テキストの選択が解除されること

#### Boundary Detection無効時の動作

1.  隣の単語と単語の一部までがSpanになっている単語（causative）の、残りの部分を選択する
2.  Spanができること

### Boundary Detectionの境界検出

#### 背景

1.  前の文字が無い場合の境界判定に失敗して無限ループになるバグがありました。
2.  4.1.8で対応しました。

#### パラグラフの端っこでのBoundary Detection

1.  `Boundary Detection`ボタンを押下状態にする
2.  最初の単語をSpanにする
3.  パラグラフの最後の単語をSpanにする
4.  最後の単語（ピリオドなどがあれば含む）をSpanにする
5.  全て戻す

#### Boundary Detection有効時に先頭の文字を含み区切り文字を含まないSpanを縮める

1.  一番先頭の単語を区切り文字（空白やハイフン）を含めずにSpanにする
2.  後ろから前に縮める
3.  無限ループになって固まらないこと
4.  Spanが削除されること

## パラグラフ

### パラグラフをまたいでSpanを作成できない

1.  パラグラフをまたいでテキストを選択する
2.  Alertが表示されること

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

## Relationのラベルからテキストを選択してエラーが起きないこと

### 背景

1.  4.4.0の開発中
2.  同一パラグラフ内にしかspanを作成できません
3.  span作成、編集時に同一パラグラフ内の操作かチェックします
4.  Relationのラベルから選択した場合、Relationのラベルは`textae-editor__body__annotation-box`の子孫です
5.  `textae-editor__body__text-box__パラグラフ`の子孫ではないため、パラグラフが取得できません
6.  パラグラフの比較を`id`で行っていたので、パラグラフが取得できなかった時に、`id`が取得できずエラーが起きていました
7.  取得した要素は直接比較可能なので、`id`での比較をやめました

### -- 手段 --

1.  Relationのラベル上でマウスダウン
2.  text上でマウスアップ
3.  `It is ambiguous for which span you want to adjust the boundary. Select the span, and try again.`がアラート表示されること
4.  エラーが起きないこと

## shiftを押してSpanを選択

1.  Spanを1つ選ぶ
2.  2つ以上のSpanを選んでいると、最後に選んだSpanだけが選択される
3.  shiftを押しながら２つ以上離れたSpanを選ぶ
4.  両端を含む、間のSpanが選択される
5.  Spanの他にEntityを選択していても選ばれる
6.  パラグラフが違っても選ばれる

## Viewモードでエディタをクリックしてもモード切り替えボタンが無効にならない

### 背景

1.  4.4.0開発中
2.  すべてのエディタを選択解除したらコントロールバーのモード切り替えボタンを無効にしたい
3.  エディタをべつのエディタに切り替えて選択解除した時に、コントロールバーのモード切り替えボタンが無効にしていました

### -- 手段 --

1.  Viewモードにする
2.  エディタをクリックする
3.  コントロールバーの`View Mode`アイコンが有効であること
4.  コントロールバーの`Term Edit Mode`アイコンが有効であること
5.  コントロールバーの`Relation Edit Mode`アイコンが有効であること
6.  コントロールバーの`Simple View`アイコンが有効であること
7.  コントロールバーの`Setting`アイコンが有効であること

## パレットの操作

### typeの変更

1.  config入りannotationを指定してエディタをひらく(1_annotations.json)
2.  Termモードにする
3.  Entityを選択する
4.  パレットを開く
5.  idが`http://wwww.yahoo.co.jp`のtypeを選択する
6.  Entityのラベルが`Regulation`になること
7.  Vアイコンを押してReadonly-Termモードに切り替える
8.  typeのラベルがリンクになること
9.  リンクをクリックすると`http://www.yahoo.co.jp`が新しいタブで開くこと

### default typeの変更

1.  config入りannotationを指定してエディタをひらく(1_annotations.json)
2.  Termモードにする
3.  Entityを選択する
4.  パレットを開く
5.  idが`Gene_expression`のtypeのラジオボタンを選択する
6.  新しくSpanを作る
7.  SpanのEntityのtypeが`Gene_expression`であること
8.  パレットを開く
9.  idが`Gene_expression`のtypeのラジオボタンが選択されていること

