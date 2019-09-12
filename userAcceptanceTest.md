# 受け入れテスト

共通確認項目
# 受け入れテスト

共通確認項目

1.  `npm run dist`を実行します
2.  `npm run watch`を実行します
3.  <http://localhost:8000/dist/demo/development.html> を開きます
4.  ブラウザの開発ツールを起動します。
5.  以下のテストを実行して、エラーが出ないこと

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

## 手動Replicate時に元SpanのTypeのAttributeをコピーすること

### 背景

1.  5.0.0.でAttributeを追加しました。Replicateの対象にしました。
2.  アトリビュートを作成するためには対象となるEntityのidが必要です。
3.  コマンド実行時にEntityを作成してからアトリビュートを作成するコマンドを生成していました。
4.  Redoでコマンドを実行するときに、前回実行時に作成したアトリビュートを作るコマンドを破棄せずに追加するバグがありました。
5.  Redo後にUndoした際に、同じアトリビュートを2回消そうとしてエラーが起きていました。
6.  subCommandsをオブジェクトのプロパティとして持つのをやめ、コマンド実行時に生成したコマンドだけを`revert`関数に埋め込むようにしました。

### -- 手段 --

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

## 手動Replicate時に元SpanのTypeをコピーすること

### 背景

1.  4.4.1でSpanをレプリケーションする際につけるTypeをdefaultから、元SpanについているTypeに変更しました
2.  5.0.0でEntityのTypeにAttributeが追加されました
3.  Attributeもレプリケーションできるようになりました

### -- 手段 --

1.  Termモードにする
2.  レプリケーション可能な文字列のSpanにTypeを二種類以上、いずれかのTypeに複数のEntity、1つ以上のAttributeを作る
3.  上記Spanだけを選択する
4.  `Replicate Span annotation [R]`ボタンを押下する
5.  レプリカが作られること
6.  レプリカに、選択していたSpanのTypeのEntityとAttributeが一つずつ作られること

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

## Setting Dialog

### タイトル

#### 背景

1.  タイトルを変更しました。

#### -- 手段 --

1.  Setting Dialogを開く
2.  Setting Dialogのタイトルが`Setting`であること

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

## コントロールバー

### スクロールしたときにEditorの表示領域上部に張り付く

#### 背景

1.  5.0.0のコンテキストメニュー追加時に、コントロールバーのみstickyして、コンテキストメニューはstickyしないことにしました。

#### -- 手段 --

1.  Editorを選択する
2.  ブラウザをスクロールする
3.  Editorがスクロールしても、コントロールバーがスクロールアウトせず、Editorの最上部にいつづけること
4.  ブラウザをもっとスクロールする
5.  Editorがスクロールアウトするときに、コントロールバーも一緒にスクロールアウトすること

### Editor毎に表示

#### 背景

1.  4.4.3まで複数Editorがあってもコントロールバーを一つ表示していました
2.  4.5.0からコントロールバーはEditor毎に表示します

#### -- 手段 --

1.  各Editorの最上部にコントロールバーが表示されないこと
2.  編集可能なEditorを選択する（devではeditor1）
3.  Editorの上部にコントロールバーが表示されること
4.  Viewモードにする
5.  コントロールバーが表示されたままであること
6.  control属性が`visible`のEditorは選択しなくてもコントロールバーが表示されていること（devではeditor2）
7.  control属性が`hidden`のEditorを選択する
8.  コントロールバーが表示されないこと（devではeditor3）

### Editorの幅に合わせて折り返し

#### 背景

1.  コントロールバーはEditorの幅に合わせて、折り返してアイコンを表示します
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
2.  Editor中に`Currently, the document is empty. Use the "import" button or press the key "i" to open a document with annotation.`が表示されること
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

## annotation.json以外のファイルを読み込んだらエラーメッセージを表示する

### 背景

1.  コンソールにエラーを表示して、ぐるぐるが出たままでした。
2.  継続して使うことができませんでした。
3.  4.4.3で導入

### -- 手段 --

1.  読込みダイアログを表示
2.  URLに`development.html`を入力
3.  `Open`ボタンをクリック
4.  赤いトーストが表示されること
5.  `This is not a json file of annotations.`が表示されること

## 重たい操作にカーソルがぐるぐるになる

1.  次のときリレーションの配置完了までカーソルがぐるぐるになり要素がクリック不能になること

2.  初回読み込み
3.  annotationデータ読込み時
4.  リサイズ時
5.  Simpleモードとその他のモード切り替え時

## ショートカットキー

### Editor未選択時にエラーが出ない

#### 背景

1.  5.0.0の開発時に、Editorの初期化前にEditorのDOM要素をフォーカスすると、ショートカットキー入力時にエラーが起きていました。
2.  開発用のdevelopment.htmlに、Editorの初期化前にEditorのDOM要素をフォーカスするスクリプトを追加しました。

#### -- 手段 --

1.  Editorを選択する前にショートカットキーを押す
2.  開発ツールのコンソールにエラーが表示されないこと

### 全体的な動作確認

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

## ショートカットキーFでのモード切り替え

### 背景

-   モード切り替え時にSpanかEntityが選択されていたら、選択解除する
-   SpanとEntityは選択解除時に、対応するhtml要素をblurしていた
-   Editor、Span、Entityの全てからフォーカスが外れるため、キーボードショートカットが効かなくなった
-   blurは不要な処理なので削除した
-   4.5.6で対応

### -- 手段 --

1.  Termモードにする
2.  Entityを選択する
3.  `F`キーを押す
4.  Relationモードになること
5.  `F`キーを押す
6.  Termモードになること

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

## attributesの編集

### 背景

1.  5.0.0の開発中にattributesを二重表示するバグがありました

### -- 手段 --

1.  Spanを作る
2.  attributesを追加する
3.  包含Spanを作る
4.  最初に作ったSpanのattributesが2個表示されないこと

## 保存と読み込み

## ステータスバーの表示非表示

### 背景

1.  4.1.6でステータスバーのデフォルト非表示になりました
2.  status_barオプションで切り替えます
3.  値はonとoffの２つです

### -- 手段 --

1.  属性のstatus_barにonを指定するとステータスバーが表示されること（editor1）
2.  属性のstatus_barを指定しないとステータスバーが表示されないこと（editor2）

## 読み込み失敗メッセージ

### 背景

1.  読み込み失敗時のメッセージが素っ気なかった
2.  4.1.12から優しくなりました

### -- 手段 --

1.  存在しないファイルを読み込む
2.  赤いトーストが表示されること
3.  `Could not load the target.`が表示されること

## multi tracks

### Viewモード

#### 背景

1.  4.1.13からViewモードでは、トーストを表示しません。
2.  4.1.13からViewモードでは、`Upload`ボタンを有効にしません。
3.  5.0.0で`Upload`ボタンの制御を有効無効から、星マークの有無に変更しました

#### -- 手段 --

1.  Editor4で`i`キーを押して、`multi_tracks.json`を開く
2.  読み込んだ時にトーストが表示されないこと
3.  `Upload`ボタンに星マークがつくこと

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

## shiftを押してSpanを選択

1.  Spanを1つ選ぶ
2.  2つ以上のSpanを選んでいると、最後に選んだSpanだけが選択される
3.  shiftを押しながら２つ以上離れたSpanを選ぶ
4.  両端を含む、間のSpanが選択される
5.  Spanの他にEntityを選択していても選ばれる
6.  パラグラフが違っても選ばれる

## Relationモード

### 背景色

1.  背景が薄ピンク色になること

### コピーボタンが有効にならない

1.  Entityを選択する
2.  コピーボタンが有効にならないこと

## 最後から2番目のEntityと最後のEntityを消したときに削除ボタンが有効にならない

### 背景

-   Entity削除時の自動選択で選択モデル内にゴミデータが入っていました
-   最後のEntityを消しても、選択モデルないのゴミがあるため、ボタンの有効無効がEntity選択時と同じになっていました
-   4.4.0でゴミデータが入らないよう修正しました

### -- 手段 --

1.  Termモードにする
2.  最後から2番目のEntityを選択する
3.  削除ボタンを押す
4.  最後のEntityが選択されること
5.  削除ボタンを押す
6.  削除ボタンが無効になること

## ファイル読み込み時のGridを再配置

### 背景

ファイル読み込み時のGridを再配置の契機が不自然だったので変更しました。

1.  前：TypeGapを-1以外に設定した時
2.  今：annotationDataが`all.change`イベントを出した時

### -- 手段 --

1.  読込みダイアログを表示
2.  URLからannotationを読み込む
3.  Gridが正しい位置に表示されること
4.  ローカルファイルからannotationを読み込む
5.  Gridが正しい位置に表示されること

## 行の高さを変更してannotationを読み直すと行が再計算されること

### 背景

1.  ファイルを読み直したときに行の高さを再計算していませんでした
2.  4.4.3で再計算することにしました

### -- 手段 --

1.  Settingダイアログで行の高さを変更する
2.  行の高さが変わること
3.  Gridの位置が変わること
4.  読込みダイアログを表示
5.  URLからannotationを読み込む
6.  行の高さが再計算されること

## config指定

### configなし

1.  空のEditorを開く(<http://localhost:8000/dist/demo/bionlp-st-ge/demo-empty.html>)
2.  configなしのannotationを開く(2_annotation.json)
3.  Termモードにする
4.  Spanを作る
5.  Typeが`something`であること
6.  パレットを開く
7.  Typeが`something`だけであること

### 属性よりannotationファイル内をを優先

1.  configありのEditorを開く(<http://localhost:8000/dist/demo/bionlp-st-ge/demo-cdn.html>)
2.  config入りannotationを指定してEditorをひらく(1_annotations.json)
3.  Termモードにする
4.  Spanを作る
5.  annotation内のconfigが使用され、Proteinがピンクであること

## 複数Editorを切り替えた時に、オートコンプリートのsourceが切り替わる＠distribute

1.  <http://localhost:8000/dist/demo/bionlp-st-ge/demo-multi.html> を開く
2.  Editor1を選択する
3.  Entityを選択する
4.  `Change Label[W]`ボタンを押す
5.  既存のValueを消す
6.  `pro`を入力
7.  `productionCompany@http://dbpedia.org/ontology/productionCompany`を選択
8.  Entityのラベルが`productionCompany`になること
9.  二つ目のEditorを選択する
10. 1_annotations.jsonを読み込む
11. Entityを選択する
12. `Change Label[W]`ボタンを押す
13. 既存のValueを消す
14. `pro`を入力
15. `production coompany@http://dbpedia.org/ontology/productionCompany`を選択
16. Entityのラベルが`production coompany`になること

## autocompletion_ws属性で指定したサーバからオートコンプリートの候補を取得

1.  <http://localhost:8000/dist/demo/bionlp-st-ge/demo-multi.html> を開く
2.  一つ目のEditorを選択する
3.  Entityを選択する
4.  `Change Label[W]`ボタンを押す
5.  既存のValueを消す
6.  `Lig`を入力
7.  候補に`Light stuff@http://www.yahoo.co.jp`が表示されること

## configからオートコンプリートの候補を取得

1.  <http://localhost:8000/dist/demo/bionlp-st-ge/demo-multi.html> を開く
2.  二つ目のEditorを選択する
3.  Entityを選択する
4.  `Change Label[W]`ボタンを押す
5.  既存のValueを消す
6.  `pro`を入力
7.  候補に`production company@http://dbpedia.org/ontology/productionCompany`が表示されること

* * *

## コンフィグレーション保存時にメッセージをtoastrで表示

### 背景

1.  5.0.0 でコンフィグレーションの保存機能を追加しました
2.  サーバーに保存するときのみ、トーストメッセージが間違っていました

### -- 手段 --

1.  editor1を選択
2.  `Select Label [Q]`ボタンをクリックする
3.  コンフィグレーション保存ダイアログを開く
4.  `Save`ボタンをクリックする
5.  右上に`configuration saved`と緑色のトースト表示がされること

## inlineで連続した空白を含むannotationを開けること

### 背景

1.  inlineのannotationのtextに、連続した空白が含まれていた場合、埋め込んだ時点で、１つの空白にまとめられていた
2.  annotationのtexteに、連続した空白が含まれていた場合、Editor上に表示する文字列ので、１つの空白にまとめられていた
3.  `textae-editor`クラスと、`textae-editor__body__text-box__paragraph-margin`クラスに、`white-space: pre`スタイルを指定が必要
4.  v4.5.7で対応

### -- 手段 --

1.  editor8を開く
2.  `stomach`のSpanがズレていないこと

## 意図しないスクロールが起きないこと

### 背景

1.  Editorを選択切り替えの検知にブラウザのfocusイベントを監視し、focusメソッドでfocusイベントを発生させていました
2.  Editorのfocusメソッドを呼ぶと、ブラウザによってEditorがスクロールします（SafariではEditorの最上部がスクロールイン、ChromeではEditorの最下部がスクロールイン）
3.  5.0.0 で、意図しないスクロールを防止するため、Editor選択をブラウザのfocusイベントからEditor内のカスタムイベントに置き換えました

### Editor内のGrid, Relation, Spanをクリックしたときにeditorを選択すること

1.  Editorを選択解除する
2.  Editor内のGridをクリックする
3.  Editorが選択されること
4.  Editorを選択解除する
5.  Editor内のSpanをクリックする
6.  Editorが選択されること
7.  Editorを選択解除する
8.  Editor内のRelationをクリックする
9.  Editorが選択されること

### Gridをクリックして意図しないスクロールしないこと

1.  ChromeまたはSafariでEditorを開く
2.  Editorをスクロールして、上部をスクロールアウトさせること
3.  Gridをクリックする
4.  Editorがスクロールしないこと

### Relationを作成して意図しないスクロールしないこと

1.  ChromeまたはSafariでEditorを開く
2.  Editorをスクロールして、上部をスクロールアウトさせること
3.  Relationを作成する
4.  Editorがスクロールしないこと

## Relationを作った時にEditorが選択解除されない

### 背景

1.  4.4.0からEditorのfocus out時に、Editorを選択解除します
2.  Relationを作った時は、Editorを選択解除されたくないので、focusし直します
3.  5.0.0でEditor選択をfocusイベントから、カスタムイベントに変更しました

### -- 手段 --

1.  Relationボタンを押す
2.  Entityを選択する
3.  異なるEntityを選択する
4.  Relationができること
5.  Editorが選択されていること（背景色がピンク）

## ラベル編集時にオートコンプリートを表示して、ダイアログをクリックすると、次からオートコンプリートがダイアログの下に表示されないこと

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
9.  候補がダイアログの手前に表示されつづけること

1.  `npm run dist`を実行します
2.  `npm run watch`を実行します
3.  <http://localhost:8000/dist/demo/development.html> を開きます
4.  ブラウザの開発ツールを起動します。
5.  以下のテストを実行して、エラーが出ないこと

## 手動Replicate時に元SpanのTypeをコピーすること

### 背景

1.  4.4.1でSpanをレプリケーションする際につけるTypeをdefaultから、元SpanについているTypeに変更しました

### -- 手段 --

1.  Termモードにする
2.  文字列`gene`のSpanにTypeを二種類以上作る
3.  上記Spanだけを選択する
4.  `Replicate Span annotation [R]`ボタンを押下する
5.  レプリカが作られること
6.  レプリカに、選択していたSpanのTypeのEntityが一つずつ作られること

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

## Setting Dialog

### タイトル

#### 背景

1.  タイトルを変更しました。

#### -- 手段 --

1.  Setting Dialogを開く
2.  Setting Dialogのタイトルが`Setting`であること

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

## コントロールバー

### スクロールしたときにEditorの表示領域上部に張り付く

#### 背景

1.  5.0.0のコンテキストメニュー追加時に、コントロールバーのみstickyして、コンテキストメニューはstickyしないことにしました。

#### -- 手段 --

1.  Editorを選択する
2.  ブラウザをスクロールする
3.  Editorがスクロールしても、コントロールバーがスクロールアウトせず、Editorの最上部にいつづけること
4.  ブラウザをもっとスクロールする
5.  Editorがスクロールアウトするときに、コントロールバーも一緒にスクロールアウトすること

### Editor毎に表示

#### 背景

1.  4.4.3まで複数Editorがあってもコントロールバーを一つ表示していました
2.  4.5.0からコントロールバーはEditor毎に表示します

#### -- 手段 --

1.  各Editorの最上部にコントロールバーが表示されないこと
2.  編集可能なEditorを選択する（devではeditor1）
3.  Editorの上部にコントロールバーが表示されること
4.  Viewモードにする
5.  コントロールバーが表示されたままであること
6.  control属性が`visible`のEditorは選択しなくてもコントロールバーが表示されていること（devではeditor2）
7.  control属性が`hidden`のEditorを選択する
8.  コントロールバーが表示されないこと（devではeditor3）

### Editorの幅に合わせて折り返し

#### 背景

1.  コントロールバーはEditorの幅に合わせて、折り返してアイコンを表示します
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
2.  Editor中に`Currently, the document is empty. Use the "import" button or press the key "i" to open a document with annotation.`が表示されること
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

## annotation.json以外のファイルを読み込んだらエラーメッセージを表示する

### 背景

1.  コンソールにエラーを表示して、ぐるぐるが出たままでした。
2.  継続して使うことができませんでした。
3.  4.4.3で導入

### -- 手段 --

1.  読込みダイアログを表示
2.  URLに`development.html`を入力
3.  `Open`ボタンをクリック
4.  赤いトーストが表示されること
5.  `This is not a json file of annotations.`が表示されること

## 重たい操作にカーソルがぐるぐるになる

1.  次のときリレーションの配置完了までカーソルがぐるぐるになり要素がクリック不能になること

2.  初回読み込み
3.  annotationデータ読込み時
4.  リサイズ時
5.  Simpleモードとその他のモード切り替え時

## ショートカットキー

### Editor未選択時にエラーが出ない

#### 背景

1.  5.0.0の開発時に、Editorの初期化前にEditorのDOM要素をフォーカスすると、ショートカットキー入力時にエラーが起きていました。
2.  開発用のdevelopment.htmlに、Editorの初期化前にEditorのDOM要素をフォーカスするスクリプトを追加しました。

#### -- 手段 --

1.  Editorを選択する前にショートカットキーを押す
2.  開発ツールのコンソールにエラーが表示されないこと

### 全体的な動作確認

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

## ショートカットキーFでのモード切り替え

### 背景

-   モード切り替え時にSpanかEntityが選択されていたら、選択解除する
-   SpanとEntityは選択解除時に、対応するhtml要素をblurしていた
-   Editor、Span、Entityの全てからフォーカスが外れるため、キーボードショートカットが効かなくなった
-   blurは不要な処理なので削除した
-   4.5.6で対応

### -- 手段 --

1.  Termモードにする
2.  Entityを選択する
3.  `F`キーを押す
4.  Relationモードになること
5.  `F`キーを押す
6.  Termモードになること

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

## attributesの編集

### 背景

1.  5.0.0の開発中にattributesを二重表示するバグがありました

### -- 手段 --

1.  Spanを作る
2.  attributesを追加する
3.  包含Spanを作る
4.  最初に作ったSpanのattributesが2個表示されないこと

## 保存と読み込み

## ステータスバーの表示非表示

### 背景

1.  4.1.6でステータスバーのデフォルト非表示になりました
2.  status_barオプションで切り替えます
3.  値はonとoffの２つです

### -- 手段 --

1.  属性のstatus_barにonを指定するとステータスバーが表示されること（editor1）
2.  属性のstatus_barを指定しないとステータスバーが表示されないこと（editor2）

## 読み込み失敗メッセージ

### 背景

1.  読み込み失敗時のメッセージが素っ気なかった
2.  4.1.12から優しくなりました

### -- 手段 --

1.  存在しないファイルを読み込む
2.  赤いトーストが表示されること
3.  `Could not load the target.`が表示されること

## multi tracks

### Viewモード

#### 背景

1.  4.1.13からViewモードでは、トーストを表示しません。
2.  4.1.13からViewモードでは、`Upload`ボタンを有効にしません。
3.  5.0.0で`Upload`ボタンの制御を有効無効から、星マークの有無に変更しました

#### -- 手段 --

1.  Editor4で`i`キーを押して、`multi_tracks.json`を開く
2.  読み込んだ時にトーストが表示されないこと
3.  `Upload`ボタンに星マークがつくこと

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

## shiftを押してSpanを選択

1.  Spanを1つ選ぶ
2.  2つ以上のSpanを選んでいると、最後に選んだSpanだけが選択される
3.  shiftを押しながら２つ以上離れたSpanを選ぶ
4.  両端を含む、間のSpanが選択される
5.  Spanの他にEntityを選択していても選ばれる
6.  パラグラフが違っても選ばれる

## Relationモード

### 背景色

1.  背景が薄ピンク色になること

### コピーボタンが有効にならない

1.  Entityを選択する
2.  コピーボタンが有効にならないこと

## 最後から2番目のEntityと最後のEntityを消したときに削除ボタンが有効にならない

### 背景

-   Entity削除時の自動選択で選択モデル内にゴミデータが入っていました
-   最後のEntityを消しても、選択モデルないのゴミがあるため、ボタンの有効無効がEntity選択時と同じになっていました
-   4.4.0でゴミデータが入らないよう修正しました

### -- 手段 --

1.  Termモードにする
2.  最後から2番目のEntityを選択する
3.  削除ボタンを押す
4.  最後のEntityが選択されること
5.  削除ボタンを押す
6.  削除ボタンが無効になること

## ファイル読み込み時のGridを再配置

### 背景

ファイル読み込み時のGridを再配置の契機が不自然だったので変更しました。

1.  前：TypeGapを-1以外に設定した時
2.  今：annotationDataが`all.change`イベントを出した時

### -- 手段 --

1.  読込みダイアログを表示
2.  URLからannotationを読み込む
3.  Gridが正しい位置に表示されること
4.  ローカルファイルからannotationを読み込む
5.  Gridが正しい位置に表示されること

## 行の高さを変更してannotationを読み直すと行が再計算されること

### 背景

1.  ファイルを読み直したときに行の高さを再計算していませんでした
2.  4.4.3で再計算することにしました

### -- 手段 --

1.  Settingダイアログで行の高さを変更する
2.  行の高さが変わること
3.  Gridの位置が変わること
4.  読込みダイアログを表示
5.  URLからannotationを読み込む
6.  行の高さが再計算されること

## config指定

### configなし

1.  空のEditorを開く(<http://localhost:8000/dist/demo/bionlp-st-ge/demo-empty.html>)
2.  configなしのannotationを開く(2_annotation.json)
3.  Termモードにする
4.  Spanを作る
5.  Typeが`something`であること
6.  パレットを開く
7.  Typeが`something`だけであること

### 属性よりannotationファイル内をを優先

1.  configありのEditorを開く(<http://localhost:8000/dist/demo/bionlp-st-ge/demo-cdn.html>)
2.  config入りannotationを指定してEditorをひらく(1_annotations.json)
3.  Termモードにする
4.  Spanを作る
5.  annotation内のconfigが使用され、Proteinがピンクであること

## 複数Editorを切り替えた時に、オートコンプリートのsourceが切り替わる＠distribute

1.  <http://localhost:8000/dist/demo/bionlp-st-ge/demo-multi.html> を開く
2.  Editor1を選択する
3.  Entityを選択する
4.  `Change Label[W]`ボタンを押す
5.  既存のValueを消す
6.  `pro`を入力
7.  `productionCompany@http://dbpedia.org/ontology/productionCompany`を選択
8.  Entityのラベルが`productionCompany`になること
9.  二つ目のEditorを選択する
10. 1_annotations.jsonを読み込む
11. Entityを選択する
12. `Change Label[W]`ボタンを押す
13. 既存のValueを消す
14. `pro`を入力
15. `production coompany@http://dbpedia.org/ontology/productionCompany`を選択
16. Entityのラベルが`production coompany`になること

## autocompletion_ws属性で指定したサーバからオートコンプリートの候補を取得

1.  <http://localhost:8000/dist/demo/bionlp-st-ge/demo-multi.html> を開く
2.  一つ目のEditorを選択する
3.  Entityを選択する
4.  `Change Label[W]`ボタンを押す
5.  既存のValueを消す
6.  `Lig`を入力
7.  候補に`Light stuff@http://www.yahoo.co.jp`が表示されること

## configからオートコンプリートの候補を取得

1.  <http://localhost:8000/dist/demo/bionlp-st-ge/demo-multi.html> を開く
2.  二つ目のEditorを選択する
3.  Entityを選択する
4.  `Change Label[W]`ボタンを押す
5.  既存のValueを消す
6.  `pro`を入力
7.  候補に`production company@http://dbpedia.org/ontology/productionCompany`が表示されること

* * *

## コンフィグレーション保存時にメッセージをtoastrで表示

### 背景

1.  5.0.0 でコンフィグレーションの保存機能を追加しました
2.  サーバーに保存するときのみ、トーストメッセージが間違っていました

### -- 手段 --

1.  editor1を選択
2.  `Select Label [Q]`ボタンをクリックする
3.  コンフィグレーション保存ダイアログを開く
4.  `Save`ボタンをクリックする
5.  右上に`configuration saved`と緑色のトースト表示がされること

## inlineで連続した空白を含むannotationを開けること

### 背景

1.  inlineのannotationのtextに、連続した空白が含まれていた場合、埋め込んだ時点で、１つの空白にまとめられていた
2.  annotationのtexteに、連続した空白が含まれていた場合、Editor上に表示する文字列ので、１つの空白にまとめられていた
3.  `textae-editor`クラスと、`textae-editor__body__text-box__paragraph-margin`クラスに、`white-space: pre`スタイルを指定が必要
4.  v4.5.7で対応

### -- 手段 --

1.  editor8を開く
2.  `stomach`のSpanがズレていないこと

## 意図しないスクロールが起きないこと

### 背景

1.  Editorを選択切り替えの検知にブラウザのfocusイベントを監視し、focusメソッドでfocusイベントを発生させていました
2.  Editorのfocusメソッドを呼ぶと、ブラウザによってEditorがスクロールします（SafariではEditorの最上部がスクロールイン、ChromeではEditorの最下部がスクロールイン）
3.  5.0.0 で、意図しないスクロールを防止するため、Editor選択をブラウザのfocusイベントからEditor内のカスタムイベントに置き換えました

### Editor内のGrid, Relation, Spanをクリックしたときにeditorを選択すること

1.  Editorを選択解除する
2.  Editor内のGridをクリックする
3.  Editorが選択されること
4.  Editorを選択解除する
5.  Editor内のSpanをクリックする
6.  Editorが選択されること
7.  Editorを選択解除する
8.  Editor内のRelationをクリックする
9.  Editorが選択されること

### Gridをクリックして意図しないスクロールしないこと

1.  ChromeまたはSafariでEditorを開く
2.  Editorをスクロールして、上部をスクロールアウトさせること
3.  Gridをクリックする
4.  Editorがスクロールしないこと

### Relationを作成して意図しないスクロールしないこと

1.  ChromeまたはSafariでEditorを開く
2.  Editorをスクロールして、上部をスクロールアウトさせること
3.  Relationを作成する
4.  Editorがスクロールしないこと

## Relationを作った時にEditorが選択解除されない

### 背景

1.  4.4.0からEditorのfocus out時に、Editorを選択解除します
2.  Relationを作った時は、Editorを選択解除されたくないので、focusし直します
3.  5.0.0でEditor選択をfocusイベントから、カスタムイベントに変更しました

### -- 手段 --

1.  Relationボタンを押す
2.  Entityを選択する
3.  異なるEntityを選択する
4.  Relationができること
5.  Editorが選択されていること（背景色がピンク）

## ラベル編集時にオートコンプリートを表示して、ダイアログをクリックすると、次からオートコンプリートがダイアログの下に表示されないこと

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
9.  候補がダイアログの手前に表示されつづけること
