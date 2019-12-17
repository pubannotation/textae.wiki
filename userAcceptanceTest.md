# 受け入れテスト

共通確認項目

1.  `npm run dist`を実行します
2.  `npm run watch`を実行します
3.  <http://localhost:8000/dist/demo/development.html> を開きます
4.  ブラウザの開発ツールを起動します。
5.  以下のテストを実行して、エラーが出ないこと

## Relationを選択

### 背景

1.  5.0.0の開発中に初期表示されているGoogle Chromeでは初期表示しRelationを選択しても太くならないことに気が付きました。

### 初期表示されているRelation

1.  Relationモードにする
2.  初期表示されているRelationを選択する
3.  Modificationが太字になること
4.  Relationは線が太くなる、矢印が大きくなる、ラベルが太字になること（Google Chromeでは線が太くならない）
5.  Relationを選択したときに、speculationが隠れないこと
6.  コントロールバーの`label入力`アイコンが有効になること
7.  コントロールバーの`negation`アイコンが有効になること
8.  コントロールバーの`speculation`アイコンが有効になること
9.  コントロールバーの`delete`アイコンが有効になること

### 作成したRelation

1.  Relationモードにする
2.  Relationを作成する
3.  作成したRelationを選択する
4.  Modificationが太字になること
5.  Relationは線が太くなる、矢印が大きくなる、ラベルが太字になること
6.  Relationを選択したときに、speculationが隠れないこと
7.  コントロールバーの`label入力`アイコンが有効になること
8.  コントロールバーの`negation`アイコンが有効になること
9.  コントロールバーの`speculation`アイコンが有効になること
10. コントロールバーの`delete`アイコンが有効になること

## 複数Entityをまとめて消したときにSpanも削除する

### 背景

1.  EntityのないSpanを削除する機能があります
2.  Entityを一つずつ消して行く場合は正常に動いていました
3.  Entityを複数選択してまとめて消してSpanのEntityがなくなったときに、Spanが残るバグがありました
4.  4.1.8で対応しました
5.  4.2.1の開発中に、Span削除時にunfocusするためのDOM要素が取得できずにエラーが起きました

### -- 手段 --

1.  Spanに複数のEntityを作る
2.  Spanを選択解除する
3.  すべてのEntityを選択し、削除
4.  Spanが削除されること

## Spanを選択して削除

### 背景

1.  4.2.1の開発中に、Span削除時にunfocusするためのDOM要素が取得できずにエラーが起きました

### -- 手段 --

1.  Spanを選択する
2.  `Dキー`を押す
3.  選択したSpanが削除されること
4.  Spanを選択する
5.  `Deleteボタン`（ゴミ箱アイコン）を押す
6.  選択したSpanが削除されること

## Spanを作成して戻す

### 背景

1.  Undo時のrevert処理をfactory（モジュール外に公開する参照用オブジェクト）から取得していました
2.  削除処理を変更するとrevert処理にまで影響が出ていました
3.  revert処理は個々のcommandの情報だけで作れる
4.  4.1.8でfactoryを参照せずにロジカルに生成するようにしました
5.  4.2.1の開発中に、Span削除時にunfocusするためのDOM要素が取得できずにエラーが起きました

### -- 手段 --

1.  Spanを作る
2.  戻す

## Editorを選択解除してもSpanとEntityとRelationは選択解除しない

### 背景

1.  4.4.0の開発中に、Editorのfocus out時に、要素の選択解除をしたら、Entityクリック時にEntityが選択できなくなりました
2.  イベントの発生順序がmouse up, focus out, focus inのため、Entity選択後に、選択解除されます

### -- 手段 --

#### Span

1.  Editorをクリックする
2.  Editorが選択されていること（背景色がベージュ）
3.  Termモードにする
4.  Spanを選択する
5.  一番上のinputをクリックする
6.  Editorが選択解除されること（背景色が白）
7.  Spanが選択されたままであることこと

#### Entity

1.  Editorをクリックする
2.  Editorが選択されていること（背景色がベージュ）
3.  Termモードにする
4.  Entityを選択する
5.  一番上のinputをクリックする
6.  Editorが選択解除されること（背景色が白）
7.  Entityが選択されたままであることこと

#### Relation

1.  Editorをクリックする
2.  Editorが選択されていること（背景色がベージュ）
3.  Relationモードにする
4.  Relationを選択する
5.  一番上のinputをクリックする
6.  Editorが選択解除されること（背景色が白）
7.  Entityが選択されたままであることこと

## editorを選択して、editor外をクリックすると、editorが選択解除される

1.  フォーカスされない要素をclickしても、Editorを選択解除していませんでした
2.  4.4.2からEditor外をclick時に、Editorを選択解除します

### -- 手段 --

1.  Editorをクリックする
2.  Editorが選択されていること（背景色がベージュ）
3.  一番上のinputの横の`Wellcome!`をクリックする
4.  Editorが選択解除されること（背景色が白）

## ラベル編集時にオートコンプリートを表示して、ダイアログをクリックすると、次からオートコンプリートがダイアログの下に表示される

#### 背景

1.  4.4.2で対応
2.  ラベル編集時にオートコンプリートの候補を表示して、ダイアログをクリックしたとき
3.  ダイアログのz-indexがインクリメントされ、オートコンプリートの候補のz-indexより大きくなります
4.  以降、オートコンプリートの候補を表示した際にダイアログの裏に表示されます
5.  5.0.0の開発中に、ことなる再現手順があることを発見しました

#### -- 手段 --

1.  Editor1を選択する
2.  Termモードにする
3.  Entityを選択する
4.  `Change Label[W]`ボタンを押す
5.  既存のidを消す
6.  `par`を入力
7.  候補に`parent@http://dbpedia.org/ontology/parent`が表示されること
8.  編集ダイアログのinput要素をクリックする
9.  候補がダイアログの後ろ表示さること

## WindowsのChromeまたはEdgeで最大化ボタンを押した時にGridの位置がズレる

### 背景

1.  4.4.3で発見
2.  リサイズに合わせてGridが移動したあとにSpanが移動しているようにみえる
3.  リサイズ時のGridの移動を二回行うことで解消
4.  本当はキューとかで管理して、最後のGrid移動の後に一回だけ追加したい
5.  5.0.0の開発中に不要な処理であることを確認して削除した

### -- 手段 --

1.  development.htmlを編集してeditorを一つにする
2.  <http://pubannotation.org/projects/ICD10/docs/sourcedb/PubMed/sourceid/10024669/annotations.json> を開く
3.  最大化ボタンを何度か押す
4.  GridとSpanの位置がずれないこと
