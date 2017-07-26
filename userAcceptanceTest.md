# 受け入れテスト

共通確認項目

- ブラウザの開発ツールを起動して実行して、エラーが出ないこと

## spanを縮めて消した時に、次のspanを選択

### 背景

1. 4.4.1で対応
2. ボタンか`d`キーでspanを削除した時は、右のspanを選択していたが、spanを縮めて削除した時は選択していなかった

## ステータスバーの表示

### annotationsファイルをURLで読み込んだとき

1.  絶対URLパスで読み込んだとき、ファイルの絶対パスが表示されること（editor0）
1.  絶対URLパスで読み込んだとき、リンクが開けること（editor0）
1.  相対URLパスで読み込んだとき、ファイルの絶対パスが表示されること（editor1）
1.  相対URLパスで読み込んだとき、リンクが開けること（editor1）

### annotationsファイルをローカルファイルから読み込んだとき

1.  annotationsファイルのファイル名と`(local file)`が表示されること

### annotationsをinlineで指定したとき

1.  inlineでannotationsファイルを読み込んだ場合は`inline`が表示されること（editor5）

## アイコンの並び順

### 背景

1. 以前は`i`がありました。削除しました
2. 4.1.12で高さ調整アイコンを追加しました
3. 4.1.13で`setting`アイコンをギアに変更しました
4. 4.1.17でアイコンの並び順を変更しました

### -- 手段 --

1. 一番右に`i`アイコンが表示されないこと
2. 左から次の順でアイコンが並ぶこと
  1. Import
  1. Upload
  1. View Mode
  1. Term Edit Mode
  1. Relation Edit Mode
  1. Simple View
  1. Adjust LineHeight
1. 一番右にキーボードヘルプアイコンが表示されること
1. 右から2番目にギアのアイコンが表示されること

## Boundary Detection有効時

### spanの耳をひっぱてちぢめる

1. Termモードにする
2. `Boundary Detection`ボタンを押下状態にする
3. spanを選択せずに右から縮めてspanを消す
4. 右のspanが選択されること
5. spanを選択せずに左から縮めてspanを消す
6. 右のspanが選択されること
7. spanを選択して右から縮めてspanを消す
8. 右のspanが選択されること
9. spanを選択して左から縮めてspanを消す
1. 右のspanが選択されること

## Boundary Detection無効時

### spanの耳をひっぱてちぢめる

1. Termモードにする
2. `Boundary Detection`ボタンを押上状態にする
3. spanを選択せずに右から縮めてspanを消す
4. 右のspanが選択されること
5. spanを選択せずに左から縮めてspanを消す
6. 右のspanが選択されること
7. spanを選択して右から縮めてspanを消す
8. 右のspanが選択されること
9. spanを選択して左から縮めてspanを消す
1. 右のspanが選択されること

## 手動Replicate時に元spanのtypeをコピーすること

### 背景

1.  4.4.1でspanをレプリケーションする際につけるtypeをdefaultから、元spanについているtypeに変更しました

### -- 手段 --

1.  Termモードにする
2.  文字列`gene`のspanにtypeを二種類以上作る
3.  上記spanだけを選択する
4.  `Replicate`ボタンを押下する
5.  レプリカが作られること
6.  レプリカに、選択していたspanのtypeのentityが一つずつ作られること

## spanの耳をひっぱてちぢめる

### 背景

- パラグラフの端にあるspanをパラグラフの外から縮められません
- v4.4.0から、spanの端からspanの内側へテキストを選択した時に、spanを縮める

### 一番先頭のspanを左からちぢめる

1. Termモードにする
2. 一番先頭の単語を含む複数語をspanにする
3. 作ったspanを左からちぢめる

### 一番最後のspanを右からちぢめる

1. Termモードにする
2. 一番最後のピリオドを含む複数語をspanにする
3. 作ったspanを右からちぢめる

### span選択時は選択しているspanを縮める

1. Termモードにする
2. 子が一語の親子spanを作る
3. 親spanを選択する
4. 子spanの端をマウスダウン、子spanの途中でマウスアップ
5. 親spanが縮まること

### 左端の単語をダブルクリックするとspanが縮まる

1. Termモードにする
2. 複数語をspanにする
3. 左端の単語をダブルクリックする
4. ダブルクリックした単語分、spanが短くなること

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
