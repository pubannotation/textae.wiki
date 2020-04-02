# 受け入れテスト

共通確認項目

1.  `npm run dist`を実行します
2.  `npm run watch`を実行します
3.  <http://localhost:8000/dist/demo/development.html> を開きます
4.  ブラウザの開発ツールを起動します。
5.  以下のテストを実行して、エラーが出ないこと

## オートコンプリートの候補を表示したときにEntityダイアログに横スクロールバーが表示されないこと

### 背景

1.  5.0.6でEntityダイアログのオートコンプリートの候補の幅を、なるべく値が省略されないように、広くしました。
2.  Firefoxでは、Entityダイアログに横スクロールバーが表示されていました。5.2.7で候補の幅を5px短くして、対応しました。

### --- 手段 ---

1.  Editor1を選択
2.  Termモードにする
3.  AttributeのないEntityを選択する
4.  `Change Label[W]`ボタンを押す
5.  既存のidを消す
6.  `par`を入力
7.  候補に`parent@http://dbpedia.org/ontology/parent`が表示されること
8.  ダイアログに横スクロールバー表示されないこと

## オートコンプリートの候補がダイアログの下に隠れないこと

### 背景

1.  4.3.0でオートコンプリート導入。候補をconfigとsource server(オートコンプリートの問い合わせ先サーバー。HTML上のautocompletion_ws属性で設定します)から検索します
2.  4.5.5でjQuery UIをtextae.jsに同梱した時、オートコンプリートの候補が選択できなくなりました。jQuery UIのcore部分とjQuery UIのオートコンプリート機能のバージョン不一致で、オートコンプリートの候補を選択したときにエラーが起きた。4.5.6で対応
3.  5.0.0でtypeの編集機能を追加した際に、オートコンプリートで検索結果のラベルを`Value:`の右に、idをValue欄に表示するように変更しました
4.  5.0.0でRelationのラベルもEntityと同様の短縮表示しました
5.  5.0.5でオートコンプリートの候補がダイアログの裏に隠れるバグを修正した際に、同時に、候補の末尾の文字が見切れない用に右寄せにしました
6.  5.0.5でAttributeのないEntityを編集するときに、オートコンプリートの候補の2つ目以降が見切れていました。5.2.6でダイアログの高さに最小値を設定しました

### -- 手段 --

#### Entity

1.  Editor1を選択
2.  Termモードにする
3.  AttributeのないEntityを選択する
4.  `Change Label[W]`ボタンを押す
5.  既存のidを消す
6.  `pro`を入力
7.  候補に`production@http://dbpedia.org/ontology/production`が右寄せで表示されること
8.  候補に`productionCompany@http://dbpedia.org/ontology/productionCompany`が右寄せで表示されること
9.  2つ目以降の候補が隠れないこと
10. `production@http://dbpedia.org/ontology/production`を選択する
11. Valueの右に`production`が表示されること
12. Valueの値が`http://dbpedia.org/ontology/production`になること
13. `OK`ボタンを押す
14. Entityのラベルが`production`になること

#### Relation

1.  Editor1を選択
2.  Relationモードにする
3.  Relationを選択する
4.  `Change Label[W]`ボタンを押す
5.  既存のidを消す
6.  `par`を入力
7.  候補に`parent@http://dbpedia.org/ontology/parent`が右寄せで表示されること
8.  `parent@http://dbpedia.org/ontology/parent`を選択する
9.  Valueの右に`parent`が表示されること
10. Valueの値が`http://dbpedia.org/ontology/parent`になること
11. `OK`ボタンを押す
12. Relationのラベルが`parent`になること

## URLからアノテーション読み込み

### URLが指定されていなければOpenボタンを押せない

1.  アノテーション読み込みダイアログを開く
2.  URL欄が空の時は`Open`ボタンは無効
3.  Localのファイルが選択されていない時は`Open`ボタンは無効

### 読み込み失敗メッセージ

#### 背景

1.  読み込み失敗時のメッセージが素っ気なかった
2.  4.1.12から優しくなりました

#### -- 手段 --

1.  存在しないファイルを読み込む
2.  赤いトーストが表示されること
3.  `Could not load the target.`が表示されること

### annotation.json以外のファイルを読み込んだらエラーメッセージを表示する

#### 背景

1.  コンソールにエラーを表示して、ぐるぐるが出たままでした。
2.  継続して使うことができませんでした。
3.  4.4.3で導入
4.  5.0.0でエラーメッセージを`This is not a json file of annotations.`から詳細化しました。

#### -- 手段 --

1.  読込みダイアログを表示
2.  URL欄に`development.html`を入力
3.  `Open`ボタンをクリック
4.  赤いトーストが表示されること
5.  `http://localhost:8000/dist/demo/development.html is not a annotation file or its format is invalid.`が表示されること

### URLからはテキストファイルは読み込めない

#### 背景

1.  5.0.0 でローカルファイルからのテストファイル読み込み機能を追加しました。

#### 手段

1.  読込みダイアログを表示
2.  URL欄に`http://localhost:8000/dev/target.txt`を入力し、`Open`ボタンを押して、サーバーから読み込む
3.  右上に`http://localhost:8000/dev/target.txt is not a annotation file or its format is invalid.`と赤色のトースト表示がされること

## 自動レプリケーション機能

### Boundary Detection有効時の動作

1.  `Auto Replicate`ボタンを押下状態にする
2.  単語の一部を選択する
3.  単語単位でレプリカが作られること

### Boundary Detection無効時の動作

1.  `Auto Replicate`ボタンを押下状態にする
2.  単語の一部を選択する
3.  文字単位でレプリカが作られること

## 手動レプリケーション機能

### Boundary Detection有効時の動作

1.  Spanを選択する
2.  `Replicate`ボタンを押下する
3.  単語単位でレプリカが作られること

### Boundary Detection無効時の動作

1.  Spanを選択する
2.  `Replicate`ボタンを押下する
3.  文字単位でレプリカが作られること

### 元SpanのTypeのAttributeをコピーすること

#### 背景

1.  4.4.1でSpanをレプリケーションする際につけるTypeをdefaultから、元SpanについているTypeに変更しました
2.  5.0.0でEntityのTypeにAttributeが追加されました
3.  Attributeもレプリケーションできるようになりました

#### -- 手段 --

1.  Termモードにする
2.  レプリケーション可能な文字列のSpanにTypeを二種類以上、いずれかのTypeに複数のEntity、1つ以上のAttributeを作る
3.  上記Spanだけを選択する
4.  `Replicate Span annotation [R]`ボタンを押下する
5.  レプリカが作られること
6.  レプリカに、選択していたSpanのType（1つのラベルとすべてのAttribute）のEntityが一つずつ作られること

### AttributeのついたSpanをReplicateしてUndo/Redoできること

#### 背景

1.  5.0.0.でAttributeを追加しました。Replicateの対象にしました。
2.  Attributeを作成するためには対象となるEntityのidが必要です。
3.  コマンド実行時にEntityを作成してからAttributeを作成するコマンドを生成していました。
4.  Redoでコマンドを実行するときに、前回実行時に作成したAttributeを作るコマンドを破棄せずに追加するバグがありました。
5.  Redo後にUndoした際に、同じAttributeを2回消そうとしてエラーが起きていました。
6.  subCommandsをオブジェクトのプロパティとして持つのをやめ、コマンド実行時に生成したコマンドだけを`revert`関数に埋め込むようにしました。

#### -- 手段 --

1.  Termモードにする
2.  文字列`suppressor`のSpanにTypeを作る
3.  Attributeを追加する
4.  上記Spanだけを選択する
5.  `Replicate Span annotation [R]`ボタンを押下する
6.  レプリカが作られること
7.  レプリカに、選択していたSpanのTypeのAttributeが作られること
8.  Undoする
9.  Redoする
10. もう一度Undoする

## ステータスバーの表示非表示

### 背景

1.  4.1.6でステータスバーのデフォルト非表示になりました
2.  status_barオプションで切り替えます
3.  値はonとoffの２つです

### -- 手段 --

1.  属性のstatus_barにonを指定するとステータスバーが表示されること（editor1）
2.  属性のstatus_barを指定しないとステータスバーが表示されないこと（editor2）

## 最後のSpanを耳をひっぱて縮めて消す

### 背景

1.  4.4.1 の開発中
2.  Spanを耳をひっぱて縮めたときに、右のSpanを選択する機能を追加
3.  最後のSpanは右にSpanがいない。しかし選択しようとしてエラーを起こした

### -- 手段 --

1.  一番最後のSpanを耳をひっぱって縮めて消す
2.  エラーが起きないこと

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

## パラグラフ

### パラグラフをまたいでSpanを作成できない

1.  パラグラフをまたいでテキストを選択する
2.  Alertが表示されること

## annotations validator

### 不正データの表示

#### 背景

1.  annotation.jsonに不正なデータが入っていた場合にエラーがおきていました
2.  4.1.8でannotation.jsonのデータチェック機能を追加しました
3.  元のデータを修正しているので、`Upload`ボタンを有効にします
4.  4.1.12でクロスするSpanの検出機能を追加しました
5.  4.1.15でダイアログタイトルのミススペルを修正しました
6.  5.0.0で`Upload`ボタンの制御を有効無効から、星マークの有無に変更しました

#### -- 手段 --

1.  invalid.jsonを読みこむ
2.  不正なデータを検出してダイアログを表示すること
3.  ダイアログのタイトルが`The following erroneous annotations ignored`であること
4.  `Spans with boundary-cross.`に`T5`が表示されること

### 表示内容の更新

#### 背景

1.  4.1.8に一度不正内容を表示すると、別の不正ファイルを読んでも内容が変わらないバグがありました。
2.  4.1.10で修正しました。

#### -- 手段 --

1.  invalid.jsonを読む
2.  invalid_multi.jsonを読む
3.  invalid_multiの不正内容(Track 1 annotations.以下)が表示されること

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

## 削除してUndoしてもキーボードショートカットが有効

### 背景

1.  4.3.4からキーボードイベントをbody全体からeditor単位でとるように変更
2.  editorかその子要素（SpanかEntity Type）がフォーカスを持っていないとキーイベントが拾えない
3.  通常の作成時は新要素を自動選択する
4.  削除のUndo時は、作成を実行するが、自動選択しない
5.  Undoの時は自動でeditorを選択するようにした

### -- 手段 --

#### Termモード

1.  Termモードにする
2.  Spanを削除する
3.  右のSpanが選択されること
4.  Undoする
5.  Spanが作成されること
6.  `Hキー`を押してキーボードヘルプが表示されること

#### Relationモード

1.  Relationモードにする
2.  Relationを削除する
3.  Undoする
4.  Relationが作成されること
5.  `Hキー`を押してキーボードヘルプが表示されること

## ダイアログを閉じたときにEditorが選択されている

### 背景

1.  jQueryダイアログの閉じるボタンをクリックしたときに、Editor外をクリックしたと判定してEditorの選択を解除していました
2.  4.5.0でjQueryダイアログ上のクリックイベントを無視するようにしました

### -- 手段 --

1.  Editor1を選択する
2.  `Hキー`を押す
3.  キーボードヘルプが表示されること
4.  右上のXボタンをクリックする
5.  Editor1を選択されたままであること（背景色がベージュ）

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
3.  `4.5.0`から、html属性で`mode="edit"`をつけない場合はViewモードになり、Viewモードの場合はコントロールバーを表示しなくしました。

### Editモード

1.  アノテーションのないEditorを表示する(devの場合はeditor7)
2.  Editor中に`Currently, the document is empty. Use the "import" button or press the key "i" to open a document with annotation.`が表示されること
3.  エディタを選択するとコントロールバーが表示されること

### Viewモード

1.  アノテーションのないEditorを表示する(devの場合はeditor8)
2.  Editor中に`Currently, the document is empty. Use the "import" button or press the key "i" to open a document with annotation.`が表示されること
3.  エディタを選択してもコントロールバーが表示されないこと

## 選択

### 連動

#### 背景

1.  5.0.0でラベルの下にAttributeを表示するようになりました。
2.  Attributeをクリックした際もラベルをクリックしたのと同様に、すべてのEntityを選択します。

#### -- 手段 --

1.  全てのEntityを選択するとラベルも選択(赤い枠を表示)される
2.  ラベルをクリックすると全てのEntityが選択される
3.  Attributeをクリックすると全てのEntityが選択される

### モード変更時は選択を解除

#### 背景

1.  4.1.16の開発中にRelationモードに切り替えた際にラベルのシャドウがクリアされなくなるバグが出ました。

#### -- 手段 --

1.  Termモードにする
2.  Typeの全てのEntityを選択する
3.  ラベルに赤いシャドウがつくこと
4.  Relationモードにする
5.  ラベルの赤いシャドウが消えること

### Bodyクリックで選択解除

#### 要素を選択する

1.  Span
2.  Entity
3.  Relation

#### Bodyをクリックする

1.  選択が解除される
2.  各ビューで実施（安定している時は1モードに省略する）
    1.  Simpleモード
    2.  Termモード
    3.  Relationモード

## Setting Dialog

### タイトル

#### 背景

1.  タイトルを変更しました。

#### -- 手段 --

1.  Setting Dialogを開く
2.  Setting Dialogのタイトルが`Setting`であること

### 設定項目

#### 背景

1.  4.1.16でinstance/Simpleモードの切り替えチェックボックスを消しました。

#### -- 手段 --

1.  Setting Dialogを開く
2.  Type Gapがあること
3.  Line Heightがあること

### Line Heightをpxで指定

#### 背景

1.  4.1.12でLine Heightの単位をpxに変えました
2.  4.1.11までは指定値x16pxを行の高さに設定していました
3.  4.2.1で、LineHeightを変更してもGridが移動しなくなっていました

#### -- 手段 --

1.  Setting Dialogを開く
2.  Line Heightを増やす
3.  行の高さがpx単位で変更できること
4.  最大500pxまで選べること
5.  設定した値に応じて行の高さが変わること
6.  行の高さに合わせてGridが移動すること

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

## Attributeの追加

### 背景

1.  5.0.0でAttitudeを追加しました

### -- 手段 --

#### コントロールバー

1.  Termモードにする
2.  Entityを選択する
3.  `Add Attributes [T]`ボタンを押す
4.  Attributeが追加されること

#### ショートカットキー

1.  Termモードにする
2.  Entityを選択する
3.  Tキーを押す
4.  Attributeが追加されること

#### 1つのEntityは同一のPredicateのAttributeをひとつまでしか持てない

##### ショートカットキー

1.  Termモードにする
2.  Entityを選択する
3.  Tキーを押す
4.  Attributeが追加されること
5.  Tキーを押す
6.  Attributeが追加されないこと

##### 編集ダイアログ

1.  Termモードにする
2.  Entityを選択する
3.  Tキーを押す
4.  Attributeが追加されること
5.  Wキーを押す
6.  `add an attribute`ボタンを押す
7.  Predicate欄に`some_predicate`を入力する
8.  OKボタンが押せなくなること
9.  赤字で`An entity cannot have more than one attribute with the same predicate`が表示されること

#### 1つのattributeを複数回レンダリングしないこと

##### 背景

1.  5.0.0の開発中にattributesを二重表示するバグがありました

##### -- 手段 --

1.  Spanを作る
2.  attributesを追加する
3.  包含Spanを作る
4.  最初に作ったSpanのAttributeが2個表示されないこと

## save_to パラメーター

### 背景

1.  5.0.0 から`save_to`パラメーターを導入
2.  現状では、保存ダイアログのURL欄に、`source`パラメーターで指定したannotation.jsonのURLを初期表示します。
3.  `save_to`パラメーターが指定されている場合は、`save_to`パラメーターのURLを表示します。

### -- 手段 --

1.  editor6を選択
2.  アノテーション読込みダイアログを表示する
3.  URL欄に`../../dev/3_annotations.json`が表示されること
4.  アノテーション保存ダイアログを表示する
5.  URL欄に`http://pubannotation.org/projects/penguin-fly/docs/sourcedb/PubMed/sourceid/10089213/annotations.json`が表示されること

### コンフィグレーション保存ダイアログには影響を与えない

1.  editor6を選択
2.  `Select Label [Q]`ボタンをクリックする
3.  コンフィグレーション保存ダイアログを開く
4.  URL欄が空であること

## multi tracks

### Editモード

#### 背景

1.  multi tracksでもjson上のannotation.textの位置は変わりません。
2.  JSON validatorの導入時にannotation.textをtrack内から取ろうとするバグがありました。
3.  4.1.10でalertからトーストに表示方法を変更しました
4.  5.0.0で`Upload`ボタンの制御を有効無効から、星マークの有無に変更しました

#### -- 手段 --

1.  multi_tracks.jsonが読み込めること
2.  読み込んだ時にトーストが表示されること
3.  文面は`track annotations have been merged to root annotations.`
4.  Relationにtrack idが表示されること
5.  `Upload`ボタンに星マークがつくこと

### Viewモード

#### 背景

1.  4.1.13からViewモードでは、トーストを表示しません
2.  4.1.13からViewモードでは、`Upload`ボタンを有効にしません
3.  4.5.6からViewモードでも、トーストを表示します
4.  5.0.0で`Upload`ボタンの制御を有効無効から、星マークの有無に変更しました

#### -- 手段 --

1.  Editor2を開く
2.  Viewモードにする（View-SimpleモードでないとTermモードに自動遷移します）
3.  `multi_tracks.json`を開く
4.  読み込んだ時にトーストが表示されること
5.  文面は`track annotations have been merged to root annotations.`
6.  `Upload`ボタンに星マークがつくこと

## アノテーション保存

### Relationのフォーマット

#### 背景

1.  5.0.0で、Attributeを扱う様になった時に内部的に型の名前とAttributeをあわせて管理するTypeModelを導入しました
2.  Relationの保存時にフォーマットを修正する処理が抜けていました
3.  5.0.1で対応

#### -- 手段 --

1.  アノテーション保存ダイアログを開く(editor0)
2.  `Click to see the json source in a new window`をクリックする
3.  Relationのフォーマットのpredが`"pred":{"_name":"associated_with","_entity":null}`の形式にならずに、 `"relations":[{"id":"R1","pred":"associated_with","subj":"T0","obj":"T1"},{"id":"R2","pred":"associated_with","subj":"T2","obj":"T3"},{"id":"R3","pred":"associated_with","subj":"T4","obj":"T5"},{"id":"R4","pred":"associated_with","subj":"T6","obj":"T7"}]`であること

### URL

1.  アノテーション保存ダイアログを開く(editor1)
2.  URLに保存する
3.  指定したファイル名`.dev_data.json`のファイルができていること
4.  指定したファイル名`.dev_data.json`のファイルに変更内容が反映されていること

### Local

1.  アノテーション保存ダイアログを開く
2.  Localに保存する
3.  指定したファイル名のファイルがダウンロードできること
4.  ダウンロードしたファイルに変更内容が反映されていること

### Clipboard

1.  アノテーション保存ダイアログを開く
2.  `Click to see the json source in a new window`をクリックする
3.  新しいタブが開いてannotation.jsonが表示されること（Google ChromeでuBlock Origin拡張を入れていると開きません、テスト時に無効化してください）
4.  表示したjsonに変更内容が反映されていること

### URLが指定されていなければsaveボタンを押せない

1.  アノテーション保存ダイアログを開く
2.  URL欄を空にする
3.  保存ダイアログ上のSaveボタンが無効になること

## WindowsのChromeで最大化ボタンを押した時にGridの位置がズレる

### 背景

1.  4.4.3で発見
2.  リサイズに合わせてGridが移動したあとにSpanが移動しているようにみえる
3.  リサイズ時のGridの移動を二回行うことで解消
4.  本当はキューとかで管理して、最後のGrid移動の後に一回だけ追加したい
5.  5.0.0の開発中に3の処理が不要になっていることを確認して削除した

### -- 手段 --

1.  development.htmlを編集してeditorを一つにする
2.  <http://pubannotation.org/projects/ICD10/docs/sourcedb/PubMed/sourceid/10024669/annotations.json> を開く
3.  最大化ボタンを何度か押す
4.  GridとSpanの位置がずれないこと

## shiftを押してSpanを範囲選択

1.  Termモードにする
2.  Spanを1つ選ぶ
3.  2つ以上のSpanを選んでいると、最後に選んだSpanだけが選択される
4.  shiftを押しながら２つ以上離れたSpanを選ぶ
5.  両端を含む、間のSpanが選択される
6.  Spanの他にEntityを選択していても選ばれること
7.  パラグラフが違っても選ばれること
8.  Block Spanも選択されること

## スタイルで行の高さを指定できること

### 背景

1.  4.1.14 で行の高さをスタイルで上書きできるようになりました

### -- 手段 --

1.  Editor2を選択する
2.  `.textae-editor__body__text-box`のline-heightが`14px`であること
3.  `.textae-editor__body__text-box`のpadding-topが`7px`であること
4.  Setting ダイアログを開く
5.  Line Heightの値が14であること

## アノテーションが無いときに行の高さが41pxになること

### 背景

1.  5.0.0 でアノテーションが無いときに行の高さがなくなっていました
2.  5.2.4 で対応しました

### -- 手段 --

1.  Editor7を選択する
2.  `.textae-editor__body__text-box`のline-heightが`41px`であること
3.  `.textae-editor__body__text-box`のpadding-topが`20.5px`であること
4.  Setting ダイアログを開く
5.  Line Heightの値が41であること

## TypeGap

### TypeGapのデフォルト値

1.  Settingダイアログを開く
2.  Simpleモードが0（変更不可）
3.  Termモードが2
4.  Relationモードが2

### TypeGapを変更したらLineHeightを自動計算する

1.  TypeGapを変更したらLineHeightを自動計算する
2.  Setting DialogのLineHeightの値が更新されること
3.  Gridが正しい位置に表示されること

### 一回Simpleモードにしてから元のモードに戻したときにTypeGapの値が保存されている

#### 背景

1.  TypeGapの値を保存しなくなっていた。
2.  4.1.8で修正

#### -- 手段 --

1.  Relationモードにする
2.  TypeGapを3にする
3.  Simpleモードにする
4.  TypeGapが0になること
5.  Relationモードにする
6.  TypeGapが3になること

## ショートカットキー

### 全体的な動作確認

#### 背景

1.  ショートカットキーを見直したので動作確認

#### -- 手段 --

1.  図が正しくでること
2.  図の通りに動作すること

### Attributeの追加・削除

#### 背景

1.  5.0.0で、Attributeを追加するためにのショートカットキーTを追加しました
2.  5.0.2で、1~5のキーで選択中のEntityへ、Attributeを追加、shiftと同時押しで削除するようにしました
3.  5.0.5で、Attributeのショートカットキーを1~9までに増やしました
4.  5.2.0で、AttributeのショートカットキーTを廃止しました

#### -- 手段 --

1.  Attribute定義が含まれるAnnotationを読み込む（editor1）
2.  Termモードにする
3.  Entityを選択する
4.  1キーを押す、Attributeを追加させること
5.  1キーをもう一度押すと、Value選択用のパレットが表示されること
6.  パレットのValueを押すと、選択中のEntityの該当predicateのAttributeのValueが変更できること
7.  Shiftを押しながら1キーを押すと、選択中のEntityの該当predicateのAttributeが削除されること
8.  Tキーを押しても何も起きないこと

### ショートカットキーFでのモード切り替え

#### 背景

1.  SpanとEntityは選択解除時に、対応するhtml要素をblurしていた
2.  Editor、Span、Entityの全てからフォーカスが外れるため、キーボードショートカットが効かなくなった
3.  4.5.6で、blurは不要な処理なので削除した

#### -- 手段 --

1.  Termモードにする
2.  Entityを選択する
3.  `F`キーを押す
4.  Entityが選択解除されること
5.  Relationモードになること
6.  `F`キーを押す
7.  Termモードになること

## ラベル編集時にオートコンプリートを表示して、ダイアログをクリックすると、次からオートコンプリートがダイアログの下に表示される

#### 背景

1.  ラベル編集時にオートコンプリートの候補を表示して、ダイアログをクリックしたとき、ダイアログのz-indexがインクリメントされ、オートコンプリートの候補のz-indexより大きくなります。以降、オートコンプリートの候補を表示した際にダイアログの裏に表示されます。4.4.2で対応
2.  5.0.0の開発中に、ダイアログ内のinput要素をクリックしたときに再現することを発見。5.0.5で対応しました

#### -- 手段 --

1.  Editor1を選択する
2.  Termモードにする
3.  Entityを選択する
4.  `Change Label[W]`ボタンを押す
5.  既存のidを消す
6.  `par`を入力
7.  候補に`parent@http://dbpedia.org/ontology/parent`が表示されること
8.  編集ダイアログのinput要素をクリックする
9.  `par`を入力しなおす
10. 候補に`parent@http://dbpedia.org/ontology/parent`が表示されること
