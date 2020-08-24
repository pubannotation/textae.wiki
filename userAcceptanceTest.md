# 受け入れテスト

共通確認項目

1.  `npm run dist`を実行します
2.  `npm run watch`を実行します
3.  <http://localhost:8000/dist/demo/development.html> を開きます
4.  ブラウザの開発ツールを起動します。
5.  以下のテストを実行して、エラーが出ないこと

## Selection AttributeのValueの編集

### Selection AttributeのValueの削除ボタンの無効化

#### 背景

1.  5.2.0 からEntityパレットでSelection AttributeのValueが編集出来るようになりました。
2.  Selection Attribute定義のvalueがannotation上で使われているときは、削除不可になります。
3.  削除ボタンは見た目上無効になっているだけで、押せば動きました。
4.  6.0.6 で対応しました。

#### -- 手段 --

1.  Editor1を選択
2.  Termモードにする
3.  `Select Label [Q]`ボタンをクリックする
4.  `denote`タブを選択
5.  `Add new value`ボタンをクリックする
6.  `id`欄を入力する
7.  `default`欄にチェックを入れる
8.  `label`欄を入力する
9.  `color`欄を入力する
10. `OK`ボタンを押す
11. パレットに追加したValueが表示されること
12. 削除ボタンが有効であること
13. 新しくdenote attributeを作る
14. Valueが入力した値であること
15. ラベルが入力した値であること
16. 背景色が入力した値であること
17. 追加したValueの`Remove this value.`ボタンが無効になること
18. 実際に`Remove this value.`ボタンを押しても無反応であること
19. denote attributeをもつEntityを削除する
20. 追加したValueの`Remove this value.`ボタンが有効になること
21. 追加したValueの`Remove this value.`ボタンがクリックする
22. 追加したValueが削除されること
23. すべてもどす
24. すべてやり直す

### Selection AttributeのValueのid変更

#### 背景

1.  5.2.0 からEntityパレットでSelection AttributeのValueが編集出来るようになりました。
2.  Selection Attribute定義のvalueのidを変更したときに、annotation上のAttributeのobjの値を更新していなかったため、Attribute定義とannotation上のAttributeの情報が乖離するバグがありました。
3.  6.0.6 で対応しました。

#### -- 手段 --

1.  Editor1を選択
2.  パレットを開く
3.  `denote`タブを選択
4.  `Cell`のEdit Valueボタンをクリック
5.  `id`を変更して`OK`をクリック
6.  エンティティ`E1:a:b`のAttributeの値が変更されること
7.  すべてもどす
8.  すべてやり直す

### Selection AttributeのValueのlabel、color変更

#### 背景

1.  5.2.0 からEntityパレットでSelection AttributeのValueが編集出来るようになりました。

#### -- 手段 --

1.  Editor1を選択
2.  Termモードにする
3.  `Select Label [Q]`ボタンをクリックする
4.  `denote`タブを選択
5.  `Cell`の`Edit this value`ボタンをクリックする
6.  `label`欄を変更する
7.  `color`欄を変更する
8.  `OK`ボタンを押す
9.  パレットのValueの値が更新されるここと
10. エンティティ`E1:a:b`のAttributeのラベルと色が更新されるここと
11. すべてもどす
12. すべてやり直す

## Relationの作成

### ctrl

1.  Relationモードにする
2.  ctrl（Macの場合はCmd）を押しながらRelationを作る
3.  選んでいたEntityと作ったRelationが選択される

### shift

1.  Relationモードにする
2.  shiftを押しながらRelationを作る
3.  あとに選んだEntityと作ったRelationが選択される

## Relationモードの背景色

1.  Relationモードにする
2.  背景が薄ピンク色になること

## 上下キーでSpanとEntityの選択を切り替える

1.  6.0.6で一つのdenotationを一つのエンティティに表示することしました。
2.  TypeとEntityの選択状態が区別されなくなりました。

### 上キーでSpanとEntityの選択を切り替える

1.  Termモードにする
2.  Spanを選択する
3.  `上キー`を押す
4.  Spanの一番先頭のEntityが選択されること

### 下キーでSpanとEntityの選択を切り替える

1.  Termモードにする
2.  Entityを選択する
3.  `下キー`を押す
4.  EntityのSpanが選択されること

## Term/Simple 自動切り替え

1.  6.0.6で一つのdenotationを一つのエンティティに表示することしました。
2.  同時に複数のdennotationを一つのエンティティに表示しているときに初期モードをTermモードにする機能を削除しました。

### Termモードになるannotationの初期表示

1.  Editor1を選択
2.  Termボタンが押下状態であること
3.  Simpleボタンが押下状態でないこと

### Simpleモードになるannotaionの初期表示

1.  Editor2を選択
2.  Termボタンが押下状態であること
3.  Simpleボタンが押下状態であること

### RelationモードからTerm/Simpleへの自動切り替え

#### Termモードになる場合

1.  Editor1を選択
2.  Relationボタンを押す
3.  Relationモードになること
4.  Termボタンを押す
5.  Termモードになること

#### Simpleモードになる場合

1.  Editor2を選択
2.  Relationボタンを押す
3.  Relationモードになること
4.  Termボタンを押す
5.  Simpleモードになること

## Spanを伸ばす/縮めるたときに折り返さないこと

### 背景

1.  5.0.0の開発中に、Spanを伸ばす/縮めるロジックを変えました。
2.  Entityを消して作り直すのをやめ、モデル上のSpanのみを作り直しEntityのSpanへの参照を新しいSpanに変更するロジックに変更しました。
3.  画面上のSpan作成時に`textae-editor__span--wrap`（テキスト折り返し用のクラス）を一度追加し、Entityを作り直した際に、`textae-editor__span--wrap`を消していたロジックが露見しました。
4.  `textae-editor__span--wrap`追加判定ロジックを、Block Spanのときのみ追加するように修正しました。

### -- 手段 --

1.  Termモードにする
2.  行を越えるSpanを作る
3.  折り返さないこと
4.  Spanを伸ばす
5.  折り返さないこと

## 境界検出

### Boundary Detectionの境界検出

#### 背景

1.  前の文字が無い場合の境界判定に失敗して無限ループになるバグがありました。
2.  4.1.8で対応しました。
3.  6.0.0でテキスト中の改行のレンダリングをパラグラフから、cssの`white-space: pre-wrap;`に変更しました

#### 端っこの単語のBoundary Detection

1.  `Boundary Detection`ボタンを押下状態にする
2.  最初の単語をSpanにする
3.  最後の単語をSpanにする
4.  最後の単語（ピリオドなどがあれば含む）をSpanにする
5.  全て戻す

#### Boundary Detection有効時に先頭の文字を含み区切り文字を含まないSpanを縮める

1.  一番先頭の単語を区切り文字（空白やハイフン）を含めずにSpanにする
2.  後ろから前に縮める
3.  無限ループになって固まらないこと
4.  Spanが削除されること

## Relationの編集

### 背景

1.  6.0.0でModificationを廃止しました。

### 作る、変える、消す

1.  Spanを２つ作る
2.  Relationモードにする
3.  Relationを作る
4.  作ったRelationが選択される
5.  RelationのValueを変更する
6.  Relationの線が細くならないこと
7.  作ったRelationを消す
8.  Entityを片方消す
9.  Spanが残っていたらSpanを消す（SpanのEntityがゼロ個になると、Spanは自動的に削除されます）
10. 全て戻す

## `F`と`M`キーでの切り替え

### 背景

1.  4.5.6でSimpleモードからRelationモードに遷移するように変更
2.  6.0.0でショートカットキーによるモード切替にViewモードを含めました

### -- 手段 --

#### Fキー

1.  Editor2を開く
2.  Fキーを押す
3.  Relationモードになること
4.  Fキーを押す
5.  Viewモードになること
6.  Fキーを押す
7.  Termモードになること
8.  Fキーを押す
9.  Relationモードになること

#### Mキー

1.  Editor2を開く
2.  Fキーを押す
3.  Relationモードになること
4.  Fキーを押す
5.  Viewモードになること
6.  Fキーを押す
7.  Termモードになること
8.  Fキーを押す
9.  Relationモードになること

## コピー&ペースト

### 背景

1.  6.0.0でModificationを廃止しました。

### span

1.  Spanを選択してコピーする
2.  他のSpanを選択して貼り付ける
3.  選択したSpanの全てのEntityとAttributeが、対象Spanに張り付く
4.  Relationはコピーされない

### Type

1.  Typeを選択してコピーする
2.  他のSpanを選択して貼り付ける
3.  選択したTypeの全てのEntityとAttributeが、対象Spanに張り付く
4.  Relationはコピーされない

### Entity

1.  Entityを選択してコピーする
2.  他のSpanを選択して貼り付ける
3.  選択した全てのEntityとそのAttribute、対象Spanに張り付く
4.  Relationはコピーされない

## Spanのばす/縮める処理のロジック変更

### 背景

1.  5.0.0の開発中に、Attributeの描画に対応するために、Spanを伸ばす/縮めるロジックを変えました。
2.  それまで、モデル上でSpan,Entity,Modificationを消して作り直していました。
3.  モデル上のSpanのみを削除して追加しなおし、EntityはSpanへの参照を新しいSpanに変更するロジックに変更しました。
4.  DOM上では、Spanの削除に連動してSpanとGridを削除し、Spanの追加に連動してSpanとGridを追加するロジックに変更しました。

### Spanをのばす/縮めたときにGridのDOM要素が重複しない

#### 背景

1.  モデル上のSpan追加時に、SpanがEntityを持っていて、Type DOMがレンダリングされていない場合に、EntityのDOMをレンダリングします。
2.  Spanのレンダリングの前に、モデル上のEntityのSpan ID更新を行うと、DOM上のGridは古いSpan IDを持つため、GridのDOMが既にあるかの判定に失敗し、Spanに対するGridのDOM要素を追加して作成していました。
3.  `span.move`イベントのタイミングで、GridとTypeのDOMのidを旧Span IDから、新Span IDに書き換えて、Gridの幅をSpan
    に合わせて調整する処理をしていたため、重複した両方のGridが更新されて、正しく動いているように見えていました。
4.  Spanの削除に連動したGridを削除処理を追加して、旧GridのDOMを削除、GridのDOMが重複しないようにしました。

### -- 手段 --

1.  Spanを作る
2.  のばす
3.  戻す
4.  戻す
5.  Redo
6.  Redo
7.  戻す
8.  Gridが2つ表示されないこと

## Relationを選択する

### 背景

1.  5.0.0の開発中に初期表示されているGoogle Chromeでは初期表示しRelationを選択しても太くならないことに気が付きました。
2.  6.0.0でModificationを廃止しました。
3.  Relationの太さは、jsPlumbでpath要素のstroke-width属性を設定していました。上手く反映されないことがあります。
4.  6.0.1で、外部スタイルシートでstroke-widthスタイルを指定してRelationを太くするようにしました。

### 初期表示されているRelation

1.  Relationモードにする
2.  初期表示されているRelationを選択する
3.  Relationは線が太くなる、矢印が大きくなる、ラベルが太字になること
4.  コントロールバーの`label入力`アイコンが有効になること
5.  コントロールバーの`delete`アイコンが有効になること

### 作成したRelation

1.  Relationモードにする
2.  Relationを作成する
3.  作成したRelationを選択する
4.  Relationは線が太くなる、矢印が大きくなる、ラベルが太字になること
5.  コントロールバーの`label入力`アイコンが有効になること
6.  コントロールバーの`delete`アイコンが有効になること

## コントロールバーのアイコンのtooltip

### 背景

1.  4.1.8で`Edit Relation`を`Relation Edit Mode`に修正しました
2.  4.1.12で高さ調整アイコンを追加しました
3.  4.1.17で`Simple Mode`を`Simple View`に修正しました
4.  4.1.17で`Auto Adjust LineHeight`を`Adjust LineHeight`に修正しました
5.  5.0.0で`Add Attributes [T]`を追加しました
6.  5.3.0で`Add Attributes [T]`を廃止しました

### -- 手段 --

1.  Relation Edit Modeをホバーする
2.  tooltipが`Relation Edit Mode`であること
3.  Simple Viewをホバーする
4.  tooltipが`Simple View`であること
5.  リフレッシュアイコンをホバーする
6.  tooltipが`Adjust LineHeight`であること

## 長い文字列を含むアノテーションを開く

### 背景

1.  Google chromeとSafariは65536文字以上のテキストを複数のtext nodeに分割します。
2.  spanの開始位置のoffsetがtext nodeの範囲を越えることがあります。
3.  text nodeの中にspanをつくる場所が見つからずエラーになっていました。
4.  6.0.4で対応しました。

### 手段

1.  <http://pubannotation.org/projects/Genomics_Informatics/docs/sourcedb/@ewha-bio/sourceid/365/annotations.json> を読み込む
2.  エラーが起きないこと

## 改行をまたいでSpanを作成できる

### 背景

1.  テキスト中の改行をレンダリングするために、テキストを改行単位で区切ってpタグ（パラグラフ）内に描画していました
2.  pタグをまたいでspanを作れないため、パラグラフをまたいだspanの作成を禁止していました
3.  spanが作成できないことをわかりやすくするために、パラグラフをまたいでテキストを選択したときにアラートを表示していました
4.  5.0.0で、コンテキストメニューの右クリックでSpanを作成しないようにするために、clickイベントの代わりにmouseupイベントを監視するようにしたところアラート表示がされなくなっていました。
5.  5.2.8で、パラグラフのみclickイベントを監視して、アラートを表示できるように戻しました。
6.  5.2.8で、アラート表示がテキスト選択解除のあとになるようにスリープを入れました。
7.  6.0.0でテキスト中の改行のレンダリングをパラグラフから、cssの`white-space: pre-wrap;`に変更しました

### -- 手段 --

1.  Editor1を選択
2.  改行をまたいでテキストを選択する
3.  Spanが作成できること

## Typeset

### 背景

1.  6.0.0でTypesetの表示に対応
2.  6.0.5でアノテーションファイル上のTypesetのプロパティ名を`type stes`から`typesettings`に変更

### -- 手段 --

#### レンダリング

1.  Editor1を選択
2.  1行目の`Down-regulation`が斜体で表示されていること
3.  1行目の`regulatory fact`が太字で表示されていること
4.  2行目の`gene`が字下げして表示されていること
5.  2行目の`euk`が地上げして表示されていること

#### Span作成

1.  Editor1を選択
2.  Style Spanを子とする親Spanが作れること
3.  Style Spanを親とする子Spanが作れること
4.  Style SpanとクロスしたSpanが作れないこと
