# 受け入れテスト

共通確認項目

-   ブラウザの開発ツールを起動して実行して、エラーが出ないこと

## 起動パラメータsource

### 背景

1.  annotation.jsonを指定するパラメータをtargetからsourceに変えました
2.  後方互換性を考慮してtargetも使えます
3.  両方指定された場合はsourceを優先します
4.  厳密な優先順位は
5.  htmlの属性のsource
6.  htmlの属性のtarget

### -- 手段 --

1.  `target`を使ってannotationが読み込めること(editor1)
2.  htmlの属性で、`source`と`target`を両方指定したら`source`に指定したannotation.jsonが読み込まれること(editor2)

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

## Spanの編集制限

### 子を親の外までのばす

1.  子を親の外までのばす
2.  テキストの選択が解除されること

### 子を選択して親の外までのばす

1.  子を選択する
2.  子を親の外までのばす
3.  alertが表示されること
4.  テキストの選択が解除されること

### 親を子をかぶってちぢめる

1.  子が複数単語の親子spanを作る
2.  選択を解除する
3.  親を子の単語の途中まで縮める

### 親を選択して、子をかぶってちぢめる

1.  子が複数単語の親子spanを作る
2.  親を選択する
3.  親を子の単語の途中まで縮める
4.  alertが表示されること

### 重複したSpanは作れない

1.  Spanになっている単語をマウスオーバーで選択する
2.  文字列として選択できないこと
3.  Spanができないこと

## 最後のspanを耳をひっぱて縮めて消す

### 背景

1.  4.4.1 の開発中
2.  spanを耳をひっぱて縮めたときに、右のspanを選択する機能を追加
3.  最後のspanは右にspanがいない。しかし選択しようとしてエラーを起こした

### 手段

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

### 手段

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

