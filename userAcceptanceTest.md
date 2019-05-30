# 受け入れテスト

共通確認項目

-   ブラウザの開発ツールを起動して実行して、エラーが出ないこと

## コントロールバー

### スクロールしたときにエディタの表示領域上部に張り付く

#### 背景

1.  4.6.0のコンテキストメニュー追加時に、コントロールバーのみstickyして、コンテキストメニューはstickyしないことにしました。

#### -- 手段 --

1.  エディタを選択する
2.  ブラウザをスクロールする
3.  エディタがスクロールしても、コントロールバーがスクロールアウトせず、エディタの最上部にいつづけること
4.  ブラウザをもっとスクロールする
5.  エディタがスクロールアウトするときに、コントロールバーも一緒にスクロールアウトすること

### エディタ毎に表示

#### 背景

1.  4.4.3まで複数エディタがあってもコントロールバーを一つ表示していました
2.  4.5.0からコントロールバーはエディタ毎に表示します

#### -- 手段 --

1.  各エディタの最上部にコントロールバーが表示されないこと
2.  編集可能なエディタを選択する（devではeditor1）
3.  エディタの上部にコントロールバーが表示されること
4.  Viewモードにする
5.  コントロールバーが表示されたままであること
6.  control属性が`visible`のエディタは選択しなくてもコントロールバーが表示されていること（devではeditor2）
7.  control属性が`hidden`のエディタを選択する
8.  コントロールバーが表示されないこと（devではeditor3）

### エディタの幅に合わせて折り返し

#### 背景

1.  コントロールバーはエディタの幅に合わせて、折り返してアイコンを表示します
2.  コントロールバーの高さが固定であったため、2段目以降はにアイコンだけが表示されていました
3.  4.5.1からコンロトールバーの高さも調整します

#### -- 手段 --

1.  ウインドウの幅をコントロールバーより短くする
2.  アイコンが2段以上に折り返されて表示されること
3.  アイコンの高さに合わせて、コントロールバーの高さが伸びること

### TextAE

1.  TextAEをクリックすると新しいタブで`http://textae.pubannotation.org/`が開くこと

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

## inline annotationのコントロールバーが初期化されること

1.  Editor5を選択する
2.  コントロールバーのアイコンが有効になる
    1.  View Mode
    2.  Term Edit Mode
    3.  Relation Edit Mode
    4.  Simple View
    5.  Setting
    6.  Adjust LineHeight

## annotationなし

### 背景

1.  開発中はannotationなしで開きません。エラーの見落としが多いです。
2.  `4.4.0`から、annotationがない時はデフォルト文字列を表示します。

### -- 手段 --

#### Viewモード

1.  `http://localhost:8000/dist/demo/bionlp-st-ge/demo-empty.html` を開く
2.  エディタ中に`Currently, the document is empty. Use the "import" button or press the key "i" to open a document with annotation.`が表示されること
3.  コントロールバーのアイコンが有効になる

    1.  Import
    2.  View Mode
    3.  Term Edit Mode
    4.  Relation Edit Mode
    5.  Simple View
    6.  Setting
    7.  Help

4.  `View Mode`ボタンが押下状態であること
5.  `Simple View`ボタンが押下状態であること

## editorを選択して、editor外をクリックすると、editorが選択解除される

1.  フォーカスされない要素をclickしても、エディタを選択解除していませんでした
2.  4.4.2からエディタ外をclick時に、エディタを選択解除します

### -- 手段 --

1.  エディタをクリックする
2.  エディタが選択されていること（背景色がベージュ）
3.  一番上のinputの横の`Wellcome!`をクリックする
4.  エディタが選択解除されること（背景色が白）

### パレットを開いて、エディタを選択解除するとパレットが閉じる

1.  エディタをクリックする
2.  エディタが選択されていること（背景色がベージュ）
3.  Termモードにする
4.  Entityを選択する
5.  `Select Label [Q]`ボタンをクリックする
6.  パレットがボタンの近くに開くこと
7.  一番上のinputをクリックする
8.  エディタが選択解除されること（背景色が白）
9.  パレットが閉じること

## Viewモード

### 背景

1.  4.1.6開発中にurlにmodeパラメーターをつけるとViewモードにならなくなりました。
2.  4.5.0でurlパラメーターを廃止し、必要な場合は外部のJavaScriptで属性に設定することにしました。
3.  4.6.0で`Upload`ボタンの制御を有効無効から、星マークの有無に変更しました

### 期待する振る舞い

#### -- 手段 --

1.  Viewモードで開く
2.  Viewボタンが押下状態であること
3.  要素を選択できないこと
    1.  Span
    2.  type
    3.  Entity
    4.  Relation
4.  Typeラベルがリンクになる
5.  saveできる
6.  loadできる
7.  モードを変更できる
8.  TypeGapを変更できる
9.  LineHeightを変更できる
10. EntityをホバーするとRelationも強調される

### annotationファイルの自動修正時に`Upload`ボタンに星マークがつく

#### -- 手段 --

1.  Viewモードで開く
2.  invalid.jsonを読み込む
3.  `Upload`ボタンに星マークがつくこと
4.  Termモードに変更する
5.  `Upload`ボタンに星マークがついたままであること

## 選択時の見た目の変化

### Entity自身

1.  Entityを選択する
2.  Entityの真ん中が黄色になること

### コントロールバー

1.  Termモードにする
2.  Entityを選択する
3.  コントロールバーの`label変更`アイコンが有効になること
4.  コントロールバーの`label入力`アイコンが有効になること
5.  コントロールバーの`negation`アイコンが有効になること
6.  コントロールバーの`speculation`アイコンが有効になること
7.  コントロールバーの`delete`アイコンが有効になること
8.  コントロールバーの`copy`アイコンが有効になること

### Relation

1.  Relationモードにする
2.  Relationを選択する
3.  Modificationが太字になること
4.  Relationは線が太くなる、矢印が大きくなる、ラベルが太字になること
5.  Relationを選択したときに、speculationが隠れないこと
6.  コントロールバーの`label変更`アイコンが有効になること
7.  コントロールバーの`label入力`アイコンが有効になること
8.  コントロールバーの`negation`アイコンが有効になること
9.  コントロールバーの`speculation`アイコンが有効になること
10. コントロールバーの`delete`アイコンが有効になること

## Firefox用

### コンテキストメニュー

#### 背景

1.  4.6.0の開発中にFirefoxで、マウスの右ボタンを押下するとコンテキストメニューが開き、放すと閉じるバグがありました。
2.  Firefoxではマウスの右クリックでclickイベントが発火します。
3.  MouseEventのFirefoxの独自プロパティ`which`を使って、クリックしたボタンを判別し、右クリックの時はコンテキストメニューを閉じません。

#### -- 手段 --

1.  Firefoxでエディタを開く
2.  マウスの右ボタンを押下する
3.  コンテキストメニューが表示されること
4.  マウスの右ボタンを放す
5.  コンテキストメニューが表示されたままであること

### Gridの位置

#### 背景

1.  Firefoxでは大量のSpanからoffsetTop/offsetLeftを取得すると意図しない値が取れることがあります
2.  代わりにgetBoundingClientRect()を使います

#### -- 手段 --

1.  Multi tracks
2.  <http://pubannotation.org/docs/sourcedb/PMC/sourceid/1315279/divs/10/annotations.json>
3.  Gridの位置がずれないこと
