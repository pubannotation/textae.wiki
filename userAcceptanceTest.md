# 受け入れテスト

共通確認項目

1.  `npm run dist`を実行します
2.  `npm run watch`を実行します
3.  <http://localhost:8000/dist/demo/development.html> を開きます
4.  ブラウザの開発ツールを起動します。
5.  以下のテストを実行して、エラーが出ないこと

## Editorの下の要素をクリックできる

### 背景

1.  テキストの余白が上に大きく、下は少ないように見せています
2.  実際のテキストはパラグラフの中央にあります
3.  Editorの下に透明のパラグラフがはみ出しています
4.  はみ出たパラグラフの下の要素がクリックできません
5.  4.4.0でEditorの`over-flow`スタイルに`hidden`属性を設定。はみ出たパラグラフを非表示にしました
6.  5.0.0でコンテキストメニューを追加したときに、コンテキストメニューをEditorからはみ出させたくなりました
7.  `over-flow`スタイルを設定する要素を、`.textae-editor`から、パラグラフのすぐ親の要素`.textae-editor__body__text-box`に変更しました

### -- 手段 --

1.  Editor1の下のinputをクリックする
2.  inputにフォーカスがうつること
3.  inputに文字が入力できること

## Spanの耳をひっぱてちぢめる

### 背景

1.  パラグラフの端にあるSpanをパラグラフの外から縮められません
2.  v4.4.0から、Spanの端からSpanの内側へテキストを選択した時に、Spanを縮める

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

## パラグラフをまたいでSpanを作成できない

### 背景

1.  5.0.0で、コンテキストメニューの右クリックでSpanを作成しないようにするために、clickイベントの代わりにmouseupイベントを監視するようにしたところアラート表示がされなくなっていました。
2.  5.2.8で、パラグラフのみclickイベントを監視して、アラートを表示できるように戻しました。
3.  5.2.8で、アラート表示がテキスト選択解除のあとになるようにスリープを入れました。

### -- 手段 --

1.  パラグラフをまたいでテキストを選択する
2.  アラートが表示されること
3.  テキスト選択が解除されていること

## スタイルで行の高さを指定できること

### 背景

1.  4.1.14 で行の高さをスタイルで上書きできるようになりました

### -- 手段 --

1.  Editor2を選択する
2.  `.textae-editor__body__text-box`のline-heightが`14px`であること
3.  `.textae-editor__body__text-box`のpadding-topが`7px`であること
4.  Setting ダイアログを開く
5.  Line Heightの値が14であること

## shiftを押してSpanを範囲選択

1.  Termモードにする
2.  Spanを1つ選ぶ
3.  2つ以上のSpanを選んでいると、最後に選んだSpanだけが選択される
4.  shiftを押しながら２つ以上離れたSpanを選ぶ
5.  両端を含む、間のSpanが選択される
6.  Spanの他にEntityを選択していても選ばれること
7.  パラグラフが違っても選ばれること
8.  Block Spanも選択されること

## Relationのラベルからテキストを選択してエラーが起きないこと

### 背景

1.  4.4.0の開発中
2.  同一パラグラフ内にしかSpanを作成できません
3.  Span作成、編集時に同一パラグラフ内の操作かチェックします
4.  Relationのラベルから選択した場合、Relationのラベルは`textae-editor__body__annotation-box`の子孫です
5.  `textae-editor__body__text-box__パラグラフ`の子孫ではないため、パラグラフが取得できません
6.  パラグラフの比較を`id`で行っていたので、パラグラフが取得できなかった時に、`id`が取得できずエラーが起きていました
7.  取得した要素は直接比較可能なので、`id`での比較をやめました

### -- 手段 --

1.  Relationのラベル上でマウスダウン
2.  text上でマウスアップ
3.  `It is ambiguous for which Span you want to adjust the boundary. Select the Span, and try again.`がアラート表示されること
4.  エラーが起きないこと

## 境界検出

### 隣の単語と単語の一部がSpanになっているときに残りをSpanにする

#### Boundary Detection有効時の動作

1.  隣の単語と単語の一部までがSpanになっている単語（例：`oter met`）の、残りの部分を選択する
2.  Spanができないこと
3.  テキストの選択が解除されること

#### Boundary Detection無効時の動作

1.  隣の単語と単語の一部までがSpanになっている単語（例：`oter met`）の、残りの部分を選択する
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

## Relationの編集

### 作る、変える、消す

1.  Spanを２つ作る
2.  Relationモードにする
3.  Relationを作る
4.  作ったRelationが選択される
5.  RelationのValueを変更する
6.  Relationの線が細くならないこと
7.  Modificationを追加する
8.  作ったRelationを消す
9.  Entityを片方消す
10. Spanが残っていたらSpanを消す（SpanのEntityがゼロ個になると、Spanは自動的に削除されます）
11. 全て戻す
    ## コピー&ペースト

### span

1.  Spanを選択してコピーする
2.  他のSpanを選択して貼り付ける
3.  選択したSpanの全てのEntityとAttributeが、対象Spanに張り付く
4.  Relation、Modificationはコピーされない

### Type

1.  Typeを選択してコピーする
2.  他のSpanを選択して貼り付ける
3.  選択したTypeの全てのEntityとAttributeが、対象Spanに張り付く
4.  Relation、Modificationはコピーされない

### Entity

3.  Entityを選択してコピーする
4.  他のSpanを選択して貼り付ける
5.  選択した全てのEntityとそのAttribute、対象Spanに張り付く
6.  Relation、Modificationはコピーされない

## Spanのばす/縮める処理のロジック変更

### 背景

1.  5.0.0の開発中に、Attributeの描画に対応するために、Spanを伸ばす/縮めるロジックを変えました。
2.  それまで、モデル上でSpan,Entity,Modificationを消して作り直していました。
3.  モデル上のSpanのみを削除して追加しなおし、EntityはSpanへの参照を新しいSpanに変更するロジックに変更しました。
4.  DOM上では、Spanの削除に連動してSpanとGridを削除し、Spanの追加に連動してSpanとGridを追加するロジックに変更しました。

### Block Spanをのばす/縮めたときに通常Spanにならないこと

#### 背景

5.  SpanのDOMをレンダリングする時に、SpanがBlock Spanかどうかはモデル上のentityをなめて対象のspanを参照するBlock Entityがあるかどうかで判定しています。
6.  モデル上のEntityのSpan ID更新をSpanのレンダリングのあとに行ったため、SpanがBlock Spanかどうかの判定に失敗しました。
7.  モデル上のEntityのSpan ID更新をSpanのレンダリングの前に行って対応しました。

#### -- 手段 --

1.  Block Spanをのばす
2.  ピンク色のままであること

### Spanをのばす/縮めたときにGridのDOM要素が重複しない

#### 背景

5.  モデル上のSpan追加時に、SpanがEntityを持っていて、Type DOMがレンダリングされていない場合に、EntityのDOMをレンダリングします。
6.  Spanのレンダリングの前に、モデル上のEntityのSpan ID更新を行うと、DOM上のGridは古いSpan IDを持つため、GridのDOMが既にあるかの判定に失敗し、Spanに対するGridのDOM要素を追加して作成していました。
7.  `span.move`イベントのタイミングで、GridとTypeのDOMのidを旧Span IDから、新Span IDに書き換えて、Gridの幅をSpan
    に合わせて調整する処理をしていたため、重複した両方のGridが更新されて、正しく動いているように見えていました。
8.  Spanの削除に連動したGridを削除処理を追加して、旧GridのDOMを削除、GridのDOMが重複しないようにしました。

### -- 手段 --

1.  Spanを作る
2.  のばす
3.  戻す
4.  戻す
5.  Redo
6.  Redo
7.  戻す
8.  Gridが2つ表示されないこと

## 対象Denotationの削除に連動してModificationが消えること

### Modificationを持つSpanを消したら、Modificationも消えること

#### 背景

1.  5.0.0の開発中に、Spanを消しても、そのEntityのModificationがデータ上から消えずのこることがありました。

#### -- 手段 --

1.  Termモードにする
2.  Spanを作る
3.  Entityを作る
4.  Modificationを追加する
5.  Spanを削除する
6.  Modificationが削除されること。保存したデータからModificationが消えていること

## Relation描画は非同期

### 高速にRelationのあるSpanを削除して戻す

#### 背景

1.  Relationの移動時にRelationのカーブの曲率を修正しています
2.  RelationのカーブはEntityの位置から決めます
3.  Relationの移動が非同期です
4.  Relationを作ってから移動するまでの間にEntityが削除されることがある
5.  RelationはModelからは削除されない（？）
6.  removedフラグをチエックする必要があります

#### -- 手段 --

1.  RelationのあるSpanを削除する
2.  `z`と`y`をできる限り高速に連打する
3.  30回、Undo/Redoを繰り返しても、エラーがでないこと

### 高速にRelationを作ってRelationを作る

#### 背景

1.  Relation描画は非同期です
2.  Relationを追加後、Relation描画開始前にデータを削除するとエラーが起きます
3.  Undo/Redo時は一連の処理が終わるまでRelationのレンダリングをスキップしています

#### -- 手段 --

1.  Relationを作る
2.  Relationを作る
3.  z, z, y, yを10回なるべく高速に繰り返す

### 高速にRelationを作ってModificationを作る

#### 背景

1.  Modificationの描画はRelation描画後に行います
2.  Relation描画は非同期です
3.  RelationにModificationを追加後、Modification描画開始前にデータを削除するとエラーが起きます
4.  Undo/Redo時は一連の処理が終わるまでRelationのModificationのレンダリングをスキップしています

#### -- 手段 --

1.  Relationを作る
2.  Modificationを足す
3.  z, z, y, yを10回なるべく高速に繰り返す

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
3.  作ったRelationを親Entityを選択して消す
4.  Relationを作る
5.  作ったRelationにModificationがつかないこと

## ホバー

### 背景

1.  5.4.0でModificationを廃止しました。

### 連動

1.  EntityをホバーするとRelationも強調する
2.  RelationのラベルをホバーするとRelationも強調する

### 見た目の変化

1.  Entity自身にもシャドウ
2.  Relationはラベルのテキストにもシャドウ

## Modification付きのSpanを伸ばす/縮める

### 背景

1.  5.0.0の開発中まで気づかなかった

### -- 手段 --

1.  Termモードにする
2.  Spanを作る
3.  Modificationを追加する
4.  Modification付きのSpanを伸ばす
5.  Modificationが消えないこと
6.  Modification付きのSpanを縮める
7.  Modificationが消えないこと

## Modificationのあるオブジェクトを削除

### 背景

1.  Modificationのあるオブジェクトを削除するとエラーが起きるバグがありました
2.  renderModificationを抽出する際に、buttonStateHelperの渡し漏れです
3.  4.1.8の開発中に発生して修正しました

### -- 手段 --

1.  1_annotations.jsonを開く
2.  Modificationを持つEntityを削除します
3.  Modificationを持つRelationを削除します

## Ctrl/Cmdを押して複数選択した要素を編集できる

### 背景

1.  5.4.0でModificationを廃止しました。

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

## Modification

### 見た目

1.  Entityにnegationだけなら、Entityの上にxを表示
2.  Entityにspeculationだけなら、Entityの上に?を表示
3.  Entityにnegationとspeculationがついたら、xの上に?を表示

### ボタン

1.  選択したEntity/Relationが全てnegation/speculationを持つと押下状態になる

### 編集

1.  Entity/Relationを選択し
2.  negation/speculationボタンを押下状態にするとx/?がつく
3.  negation/speculationボタンを押下状態を解除するとx/?が外れる

### Undo/Redo

1.  RelationモードでEntityのModification編集を戻す、やりなおす
2.  RelationモードでRelationのModification編集を戻す、やりなおす

## Relationを選択する

### 背景

1.  5.0.0の開発中に初期表示されているGoogle Chromeでは初期表示しRelationを選択しても太くならないことに気が付きました。
2.  5.4.0でModificationを廃止しました。

### 初期表示されているRelation

1.  Relationモードにする
2.  初期表示されているRelationを選択する
3.  Modificationが太字になること
4.  Relationは線が太くなる、矢印が大きくなる、ラベルが太字になること（Google Chromeでは線が太くならない）
5.  コントロールバーの`label入力`アイコンが有効になること
6.  コントロールバーの`delete`アイコンが有効になること

### 作成したRelation

1.  Relationモードにする
2.  Relationを作成する
3.  作成したRelationを選択する
4.  Modificationが太字になること
5.  Relationは線が太くなる、矢印が大きくなる、ラベルが太字になること
6.  コントロールバーの`label入力`アイコンが有効になること
7.  コントロールバーの`delete`アイコンが有効になること

## 選択時の見た目の変化

### 背景

1.  5.0.0になるときに、labelの編集機能を追加しました。
2.  `Show label list editor [Q]`ボタンをクリックするとパレットで、labelを編集します。
3.  変更対象を選んでいるかどうかによらず、`Show label list editor [Q]`は常に有効です。
4.  5.4.0でModificationを廃止しました。

### Entity

1.  Entityを選択する
2.  Entityの真ん中が赤色になること

### コントロールバー

1.  Termモードにする
2.  Entityを選択する
3.  コントロールバーの`Show label list editor [Q]`アイコンが有効になること
4.  コントロールバーの`Change label [W]`アイコンが有効になること
5.  コントロールバーの`Add attributes [T]`アイコンが有効になること
6.  コントロールバーの`Delete [D]`アイコンが有効になること
7.  コントロールバーの`Copy [C]`アイコンが有効になること

## 1つのEntityは同一のPredicateのAttributeをひとつまでしか持てない

### 背景

1.  5.0.0で、エディタ上でのAttributeの追加・編集機能を追加しました。Annotationファイルの読み込み時はチェックしていませんでした。
2.  5.3.2から、Annotationファイルの読み込み時に1つのEntityにPredicateが等しいAttributeが複数ついているかチェックします。
3.  5.3.5から、アラートをpred単位で分けました。

### Annotationファイルの読み込み時に1つのEntityにPredicateが等しいAttributeが複数ついているかチェックする

1.  Editor1を選択
2.  アノテーション読み込みダイアログを開く
3.  `duplicated_attributes.json`を読み込む
4.  右上に`Predicate "remark" of denotation "E2" has duplicated attributes "A3","A4","A5".`と`Predicate "precision" of denotation "E1" has duplicated attributes "A1","A2".`の2つの赤色のトースト表示がされること

### ショートカットキー

1.  Editor1を選択
2.  Termモードにする
3.  Entityを選択する
4.  1キーを押す
5.  Attributeが追加されること
6.  1キーを押す
7.  パレットが開いてdenoteタブが選択されていること
8.  Attributeが追加されないこと

#### パレット

1.  Editor1を選択
2.  Termモードにする
3.  Entityを選択する
4.  パレットを開く
5.  denoteタブを選ぶ
6.  `Add to selected entity`ボタンを押す
7.  Attributeが追加されること
8.  `Add to selected entity`ボタンが`Remove from selected entity`ボタンに変わること
9.  Entityの選択を解除する
10. `Add to selected entity`ボタンが表示されること

## 重たい操作にカーソルがぐるぐるになる

1.  次のときリレーションの配置完了までカーソルがぐるぐるになり要素がクリック不能になること
    1.  初回読み込み
    2.  annotationデータ<http://pubannotation.org/docs/sourcedb/PMC/sourceid/1315279/divs/10/annotations.json>読込み時
    3.  リサイズ時
    4.  Simpleモードとその他のモード切り替え時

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

## idなしdenotationへのid自動採番

### idなしdenotationの読み込み

#### 背景

1.  annotation.jsonに記載するdenotationはidが必須でした
2.  idがない場合に、自動でidを振る機能を4.1.8で追加しました
3.  5.4.0でModificationを廃止しました。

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
