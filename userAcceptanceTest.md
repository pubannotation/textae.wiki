# 受け入れテスト

共通確認項目

1.  `npm run dist`を実行します
2.  `npm run dev:server`を実行します
3.  <http://localhost:8000/dist/demo/development.html> を開きます
4.  ブラウザの開発ツールを起動します。
5.  以下のテストを実行して、エラーが出ないこと

## annotations validator

### 読み込んだアノテーションのblocksに不正データが含まれていたらValidation Dialogを表示すること

#### 背景

1.  6.2.21 でblocksのバリデーションを追加しました。

#### -- 手段 --

1.  invalid.jsonを読み込む
2.  Validation Dialogを表示すること
3.  `Wrong range blocks.`に`E1`が表示されること
4.  `Out of text blokcs.`に`E2`が表示されること
5.  `Dupulicated ID blocks.`に`E3`がふたつ表示されること
6.  `Dupulicated range blocks.`に`E4`と`E5`が表示されること

### 読み込んだアノテーションに不正データが含まれていたらValidation Dialogを表示すること

#### 背景

1.  annotation.jsonに不正なデータが入っていた場合にエラーがおきていました
2.  4.1.8でannotation.jsonのデータチェック機能を追加しました
3.  元のデータを修正しているので、`Upload`ボタンを有効にします
4.  4.1.12でクロスするSpanの検出機能を追加しました
5.  4.1.15でValidation Dialogタイトルのミススペルを修正しました
6.  5.0.0で`Upload`ボタンの制御を有効無効から、星マークの有無に変更しました

#### -- 手段 --

1.  invalid.jsonを読み込む
2.  不正なデータを検出してValidation Dialogを表示すること
3.  Validation Dialogのタイトルが`The following erroneous annotations ignored`であること

### 不正な範囲のSpanの表示

#### 背景

1.  以前から不正な範囲の denotations 検出機能がありました
2.  6.2.17 で不正な範囲の typesettings 検出機能を追加しました

#### -- 手段 --

1.  invalid.jsonを読み込む
2.  `Wrong range denotations.`に`T1`と`E2`が表示されること
3.  `Wrong range typesettings.`に `begin` が `10` で `end` が `5` のtypesettingが表示されること

### テキスト外のSpanの表示

#### 背景

1.  以前から不正な範囲の denotations 検出機能がありました
2.  6.2.19 で不正な範囲の typesettings 検出機能を追加しました

#### -- 手段 --

1.  invalid.jsonを読み込む
2.  `Out of text denotations.`に`begin` が `-2` で `end` が `15` のdenotationと`E1`が表示されること
3.  `Out of text typesettings.`に `begin` が `0` で `end` が `1786` のtypesettingが表示されること

### IDが重複したDenotationの表示

#### 背景

1.  6.2.20 IDが重複した denotations 検出機能を追加しました

#### -- 手段 --

1.  invalid.jsonを読み込む
2.  `Dupulicated ID denotations.`に`T2`がふたつ表示されること

### denotationsとtypesettingsの境界交差の検出

#### 背景

1.  6.0.0 でtypesettingsを導入し、typesettingsの境界交差を検出していました
2.  denotationsとtypesettingsが境界交差した場合にエラーが起きていました
3.  6.1.7で対応しました。
4.  6.2.16でテーブル名を`Denotations or Typesettings with boundary-cross.`に変えました

#### -- 手段 --

1.  invalid.jsonを読み込む
2.  `Denotations or Typesettings with boundary-cross.`にtypesettingsとdenotationsが両方表示されること
3.  `Denotations or Typesettings with boundary-cross.`にtypesettingsとdenotationsが交差している`E21`が表示されること

## モード切り替え

### 背景

1.  モード切り替えが分かりずらい
2.  4.1.16でモード切り替え用のボタンを追加しました

### -- 手段 --

1.  Editor1を選択
2.  Termモードであること
3.  Termボタンを押す
4.  Termモードに既になっていて、変わらないこと
5.  Viewボタンを押す
6.  Viewモードになること
7.  Termボタンを押す
8.  Termモードになること
9.  Relationボタンを押す
10. Relationモードになること
11. Simpleボタンが無効になること
12. Viewボタンを押す
13. Viewモードになること
14. Relationボタンを押す
15. Relationモードになること
16. Termボタンを押す
17. Termモードになること
18. Simpleボタンを押す
19. Simpleモードになること
20. Viewボタンを押す
21. Viewモードになること
22. Simpleボタンが押下されたままであること
23. Termボタンを押す
24. Simpleモードになること
25. Relationボタンを押す
26. Relationモードになること
27. Viewボタンを押す
28. Viewモードになること
29. Simpleボタンを押す
30. View-Simpleモードになること

## Viewモードにしても`Upload`ボタンに星マークがついたままである

### 背景

1.  5.0.0で`Upload`ボタンの制御を有効無効から、星マークの有無に変更しました

### -- 手段 --

1.  編集モードで開く
2.  `invalid.json`を読み込む
3.  不正なデータを検出してダイアログを表示すること
4.  `Upload`ボタンに星マークがつくこと
5.  `View Mode`ボタンを押す
6.  `Upload`ボタンに星マークがついたままであること

## Viewモード

### 背景

1.  4.1.6開発中にurlにmodeパラメーターをつけるとViewモードにならなくなりました
2.  4.5.0でurlパラメーターを廃止し、必要な場合は外部のJavaScriptで属性に設定することにしました
3.  5.0.0で`Upload`ボタンの制御を有効無効から、星マークの有無に変更しました
4.  5.0.0の開発中にTypeDomのDOM要素の構成を変更したときに、TypeValuesへのイベントハンドラー無効化処理をいれわすれたため、Typeラベルのリンクがクリックできないバグがありました
5.  5.0.5から、Attributeのラベルも、URLだったらViewモードでリンクとして表示することにしました

### 期待する振る舞い

#### -- 手段 --

1.  Viewモードにする
2.  Viewボタンが押下状態であること
3.  要素を選択できないこと
    1.  Span
    2.  Type
    3.  Entity
    4.  Relation
4.  Typeラベルがリンクになる
5.  Attributeラベルがリンクになる
6.  saveできる
7.  loadできる
8.  TypeGapを変更できる
9.  LineHeightを変更できる
10. EntityをホバーするとRelationも強調される
11. Termモードに変更できる
12. Relationモードに変更できる

### annotationファイルの自動修正時に`Upload`ボタンに星マークがつく

#### -- 手段 --

1.  Viewモードで開く
2.  invalid.jsonを読み込む
3.  `Upload`ボタンに星マークがつくこと
4.  Termモードに変更する
5.  `Upload`ボタンに星マークがついたままであること

## Type定義編集パレットの表示

### パレットの表示項目

#### 背景

1.  5.1.0 からEntityのパレットにAttributeタブを表示します。
2.  5.3.6 からAttributeタブにショートカットキーの番号を表示します。

#### Termモード

1.  Editor1を選択
2.  Termモードにする
3.  パレットを開く
4.  全行にTypeのidが表示されること
5.  idが`http://wwww.yahoo.co.jp`のTypeのlabelに`Regulation`が表示されること
6.  idがURLのTypeの右端にアイコンが表示される
7.  Typeの使用数が表示されること
8.  全選択ボタンが表示されること
9.  編集ボタンが表示されること
10. 削除ボタンが表示されること
11. EntityがないTypeの削除ボタンが有効であること
12. Attributeタブが表示されること
13. 1〜9番目までのAttributeタブにショートカットキーが表示されること

#### Relationモード

1.  Editor1を選択
2.  Relationモードにする
3.  パレットを開く
4.  全行にTypeのidが表示されること
5.  idがURLのTypeの右端にアイコンが表示される
6.  Typeの使用数が表示されること
7.  全選択ボタンが表示されること
8.  編集ボタンが表示されること
9.  削除ボタンが表示されること

#### Lock Edit Config

1.  Editor1を選択
2.  Termモードにする
3.  設定ダイアログをひらく`Lock Edit Config`にチェックを入れること
4.  パレットを開く
5.  全選択ボタンが表示されないこと
6.  編集ボタンが表示されないこと
7.  削除ボタンが表示されないこと
8.  Attirbute追加タブが表示されないこと

### モードに応じてパレットに表示するTypeを変更

#### Termモード

1.  Termモードにする
2.  パレットを開く
3.  EntityのTypeが表示されること

#### Simpleモード

1.  Simpleモードにする
2.  パレットを開く
3.  EntityのTypeが表示されること

#### Relationモード

1.  Relationモードにする
2.  パレットを開く
3.  RelationのTypeが表示されること

#### Viewモード

1.  Viewモードにする
2.  パレットが開けないこと

### パレットの表示位置

1.  Termモードにする
2.  Entityを選択する
3.  `Select Label [Q]`ボタンをクリックする
4.  パレットがボタンの近くに開くこと
5.  `Q`キーを押す
6.  パレットがマウスカーソルの近くに開くこと

### パレットは画面サイズに合わせて縮小する

#### 上下

1.  ブラウザの上下のサイズをパレットより小さくする
2.  Termモードにする
3.  Entityを選択する
4.  `Q`キーを押す
5.  パレットが画面からはみ出ないこと
6.  パレットの上下に1pxずつ隙間ができること
7.  スクロールして、画面外のTypeを選択できること

#### 左右

1.  ブラウザの左右のサイズをパレットより小さくする
2.  Termモードにする
3.  Entityを選択する
4.  `Q`キーを押す
5.  パレットが画面からはみ出ないこと
6.  パレットの左右に1pxずつ隙間ができること

### パレットは画面からはみ出ない

#### 下

1.  Termモードにする
2.  一番下の行のEntityを選択する
3.  `Q`キーを押す
4.  パレットが画面からはみ出ないこと

#### 右

1.  Termモードにする
2.  右端ギリギリのEntityを選択する
3.  `Q`キーを押す
4.  パレットが画面からはみ出ないこと

### パレットはドラッグできる

1.  Termモードにする
2.  Entityを選択する
3.  `Q`キーを押す
4.  パレットがドラッグアンドドロップで移動できること

## Ctrl/Cmdを押して複数選択した要素を編集できる

### 背景

1.  6.0.0でModificationを廃止しました。

### -- 手段 --

1.  Spanを複数選択してEntityをコピー
2.  Spanを複数選択して貼付け
3.  Spanを複数選択して削除
4.  Entityを複数選択してコピーして、Spanに貼りけ
5.  Entityを複数選択してType変更
6.  Entityを複数選択してAttribute追加
7.  Entityを複数選択してAttribute編集
8.  Entityを複数選択してAttribute削除
9.  Entityを複数選択して削除
10. Relationを複数選択してType変更
11. Relationを複数選択して削除

## パスに日本語を含むURLからannotationsファイルを読み込んだときにステータスバーにデコードしたURLを表示する

### 背景

1.  5.0.0の開発中にステータスバーにパスが表示されないURLを発見しました。
2.  パスに日本語を含むURLをURLエンコードしたままステータスバーに表示すると、URLが長くなりすぎます
3.  Firefoxでは一定長で切られ、ChromeとSafariでは改行されて、見えなくなります
4.  長過ぎるURLを省略して表示するで統一してもいいのですが、人間が見たいのはデコードしたURLなので、ステータスバーに表示する
    URLをデコードします

### -- 手段 --

1.  <http://pubannotation.org/projects/%E6%96%B0%E7%9D%80%E8%AB%96%E6%96%87%E3%83%AC%E3%83%93%E3%83%A5%E3%83%BC/docs/sourcedb/FirstAuthor/sourceid/10005/divs/0/annotations.json> を読み込む（現在このファイルはありません。）
2.  ステータスバーに表示されるURLがデコードされていて、日本語になっていること
