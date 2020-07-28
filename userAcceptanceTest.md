# 受け入れテスト

共通確認項目

1.  `npm run dist`を実行します
2.  `npm run watch`を実行します
3.  <http://localhost:8000/dist/demo/development.html> を開きます
4.  ブラウザの開発ツールを起動します。
5.  以下のテストを実行して、エラーが出ないこと

## カット&ペースト

### 背景

1.  6.0.0でカット&ペースト機能を導入しました。
2.  6.0.3でカットをキャンセルできるようにしました。

### カット&ペースト

1.  Spanを選択して`x`キーを押す
2.  Entityとラベルが半透明になること
3.  他のSpanを選択して貼り付ける
4.  選択したSpanの全てのEntityとAttributeが、対象Spanに張り付く
5.  Relationも張り付く
6.  元々あったEntityとラベルはなくなる

### カット&ペースト

1.  Spanを選択して`x`キーを押す
2.  Entityとラベルが半透明になること
3.  Spanを選択して`x`キーを押す
4.  Entityとラベルが半透明でなくなること

## コントロールバーのアイコンのtooltip

### 背景

1.  4.1.8で`Edit Relation`を`Relation Edit Mode`に修正しました
2.  4.1.12で高さ調整アイコンを追加しました
3.  4.1.17で`Simple Mode`を`Simple View`に修正しました
4.  4.1.17で`Auto Adjust LineHeight`を`Adjust LineHeight`に修正しました
5.  5.0.0で`Add Attributes [T]`を追加しました

### -- 手段 --

1.  Relation Edit Modeをホバーする
2.  tooltipが`Relation Edit Mode`であること
3.  Simple Viewをホバーする
4.  tooltipが`Simple View`であること
5.  リフレッシュアイコンをホバーする
6.  tooltipが`Adjust LineHeight`であること
7.  `Add Attributes [T]`アイコンをホバーするtooltipが`Add Attributes [T]`であること

## 行の高さ調整アイコン

### 背景

1.  4.1.12で行の高さ調整アイコンを追加しました。
2.  4.1.16の開発中にモジュール読み込み構文の修正漏れでエラーを起こしていました。

### -- 手段 --

1.  もっとも高いGridを削除する
2.  `Adjust LineHeight`アイコンをクリックする
3.  高さが調整されること
4.  もっとも高いGridより高いGridを作る
5.  `Adjust LineHeight`アイコンをクリックする
6.  高さが調整されること

## 行の高さ自動調整

### 背景

1.  6.0.0から行の高さ自動調整機能を追加しました。
2.  6.0.3から、エンティティをすべて消したときに、行の高さ指定を初期値にもどします。

### -- 手段 --

1.  Editor2を選択
2.  `Auto Adjust LineHeight`アイコンを押下する
3.  Entityを追加する
4.  高さが調整されること
5.  Entityを削除する
6.  line-heightが14pxになること

## 境界検出

### 動作確認

#### 背景

1.  テキストをドラッグするとdelimiter characterまで自動的に調整してくれる機能があります
2.  4.1.7で、この機能を`Boundary Detection`ボタンでOn/Offできるようになりました
3.  ショートカットキーは`b`です
4.  6.0.0でショートカットキー`b`が動作しなくなりました。6.0.3で対応しました。

### ショートカットキー`b`

1.  ショートカット`b`を押す
2.  `Boundary Detection`ボタンを押上状態になること
3.  単語の一部を選択する
4.  単語の選択部分がSpanになること
5.  ショートカット`b`を押す
6.  `Boundary Detection`ボタンを押下状態にする
7.  単語の一部を選択する
8.  単語全体がSpanになること

### `Boundary Detection`ボタン

1.  `Boundary Detection`ボタンを押下状態にする
2.  単語の一部を選択する
3.  単語全体がSpanになること
4.  `Boundary Detection`ボタンを押上状態にする
5.  単語の一部を選択する
6.  単語の選択部分がSpanになること

### Spanをのばす縮める

#### Boundary Detection有効時の動作

1.  Spanをのばす
2.  右に
3.  左に
4.  Spanを縮める
5.  戻す
6.  単語単位で変更されること

#### Boundary Detection無効時の動作

1.  Spanをのばす
2.  右に
3.  左に
4.  Spanを縮める
5.  戻す
6.  文字単位で変更されること

## idなしdenotationへのid自動採番

### idなしdenotationの読み込み

#### 背景

1.  annotation.jsonに記載するdenotationはidが必須でした
2.  idがない場合に、自動でidを振る機能を4.1.8で追加しました
3.  6.0.0でModificationを廃止しました。

#### -- 手段 --

1.  Editor1を開く
2.  `no id`エンティティをホバーしたらid `T18` が表示されること
3.  id `R13` が表示されるRelationにidがあること
4.  annotationをソース表示する

### idなしdenotation入りのmultitrack読み込み

#### 背景

1.  multitrackのannotation.jsonでもidを自動採番します
2.  multitrackでは読み込み時にIDの重複を避けるために`trackX_`なプレフィックスをつけて読み込みます
3.  Entity追加時には`Txx`形式で、trackを無視した連番で自動採番します
4.  idなしdenotationは後者と同じ方式で`Txx`形式で自動採番します

#### -- 手段 --

1.  idがないdenotiationを持つmultitrackなannotation.jsonを開く(multi_track.json)
2.  `no id t2`エンティティをホバーしたら`T2`が表示されること
3.  `no id t1`エンティティをホバーしたら`T1`が表示されること
4.  idがないRelationにid`R1`が表示されること
5.  annotationをソース表示する

## Editorの下の要素をクリックできる

### 背景

1.  テキストの余白が上に大きく、下は少ないように見せています
2.  実際のテキストはパラグラフの中央にあります
3.  Editorの下に透明のパラグラフがはみ出しています
4.  はみ出たパラグラフの下の要素がクリックできません
5.  4.4.0でEditorの`over-flow`スタイルに`hidden`属性を設定。はみ出たパラグラフを非表示にしました
6.  5.0.0でコンテキストメニューを追加したときに、コンテキストメニューをEditorからはみ出させたくなりました
7.  `over-flow`スタイルを設定する要素を、`.textae-editor`から、パラグラフのすぐ親の要素`.textae-editor__body__text-box`に変更しました
8.  6.0.0でテキスト中の改行のレンダリングをパラグラフから、cssの`white-space: pre-wrap;`に変更しました

### -- 手段 --

1.  Editor1の下のinputをクリックする
2.  inputにフォーカスがうつること
3.  inputに文字が入力できること

## Spanの耳をひっぱてちぢめる

### 背景

1.  パラグラフの端にあるSpanをパラグラフの外から縮められません
2.  v4.4.0から、Spanの端からSpanの内側へテキストを選択した時に、Spanを縮める
3.  6.0.0でテキスト中の改行のレンダリングをパラグラフから、cssの`white-space: pre-wrap;`に変更しました

### -- 手段 --

#### 一番先頭のSpanを左からちぢめる

1.  Termモードにする
2.  一番先頭の単語を含む複数語をSpanにする
3.  作ったSpanを左からちぢめる

#### 一番最後のSpanを右からちぢめる

1.  Termモードにする
2.  一番最後のピリオドを含む複数語をSpanにする
3.  作ったSpanを右からちぢめる

#### Span選択時は選択しているSpanを縮める

1.  Termモードにする
2.  子が一語の親子Spanを作る
3.  親Spanを選択する
4.  子Spanの端をマウスダウン、子Spanの途中でマウスアップ
5.  親Spanが縮まること

#### 左端の単語をダブルクリックするとSpanが縮まる

1.  Termモードにする
2.  複数語をSpanにする
3.  左端の単語をダブルクリックする
4.  ダブルクリックした単語分、Spanが短くなること

## パラグラフをまたいでSpanを作成できる

### 背景

1.  テキスト中の改行をレンダリングするために、テキストを改行単位で区切ってpタグ（パラグラフ）内に描画していました
2.  pタグをまたいでspanを作れないため、パラグラフをまたいだspanの作成を禁止していました
3.  spanが作成できないことをわかりやすくするために、パラグラフをまたいでテキストを選択したときにアラートを表示していました
4.  5.0.0で、コンテキストメニューの右クリックでSpanを作成しないようにするために、clickイベントの代わりにmouseupイベントを監視するようにしたところアラート表示がされなくなっていました。
5.  5.2.8で、パラグラフのみclickイベントを監視して、アラートを表示できるように戻しました。
6.  5.2.8で、アラート表示がテキスト選択解除のあとになるようにスリープを入れました。
7.  6.0.0でテキスト中の改行のレンダリングをパラグラフから、cssの`white-space: pre-wrap;`に変更しました

### -- 手段 --

1.  パラグラフをまたいでテキストを選択する
2.  Spanが作成できること

## shiftを押してSpanを範囲選択

### 背景

1.  6.0.0でテキスト中の改行のレンダリングをパラグラフから、cssの`white-space: pre-wrap;`に変更しました

### -- 手段 --

1.  Termモードにする
2.  Spanを1つ選ぶ
3.  2つ以上のSpanを選んでいると、最後に選んだSpanだけが選択される
4.  shiftを押しながら２つ以上離れたSpanを選ぶ
5.  両端を含む、間のSpanが選択される
6.  Spanの他にEntityを選択していても選ばれること
7.  Block Spanも選択されること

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

### Block Spanをのばす/縮めたときに通常Spanにならないこと

#### 背景

1.  SpanのDOMをレンダリングする時に、SpanがBlock Spanかどうかはモデル上のentityをなめて対象のspanを参照するBlock Entityがあるかどうかで判定しています。
2.  モデル上のEntityのSpan ID更新をSpanのレンダリングのあとに行ったため、SpanがBlock Spanかどうかの判定に失敗しました。
3.  モデル上のEntityのSpan ID更新をSpanのレンダリングの前に行って対応しました。

#### -- 手段 --

1.  Block Spanをのばす
2.  ピンク色のままであること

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
