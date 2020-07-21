# 極めて稀にやるテスト

## 重たい操作にカーソルがぐるぐるになる

1.  次のときリレーションの配置完了までカーソルがぐるぐるになり要素がクリック不能になること
    1.  初回読み込み
    2.  annotationデータ<http://pubannotation.org/docs/sourcedb/PMC/sourceid/1315279/divs/10/annotations.json>読込み時
    3.  リサイズ時
    4.  Simpleモードとその他のモード切り替え時

## Modification

### 背景

1.  6.0.0でModificationを廃止しました。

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

## Modification付きのSpanを伸ばす/縮める

### 背景

1.  5.0.0の開発中まで気づかなかった
2.  6.0.0でModificationを廃止しました。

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
4.  6.0.0でModificationを廃止しました。

### -- 手段 --

1.  1_annotations.jsonを開く
2.  Modificationを持つEntityを削除します
3.  Modificationを持つRelationを削除します

## モデルからModificationを削除

### 背景

1.  Modificationの表示だけ消してモデルから消さないバグがありました
2.  同じIDのEntityを作った時に最初からModificationがついて表示されていました
3.  同じIDのRelationを作った時に最初からModificationがついて表示されていました
4.  4.4.1でEntity => Relation => Modificationの連鎖削除時に、モデルから消さないバグを修正しました
5.  6.0.0でModificationを廃止しました。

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

## 高速にRelationを作ってModificationを作る

### 背景

1.  Modificationの描画はRelation描画後に行います
2.  Relation描画は非同期です
3.  RelationにModificationを追加後、Modification描画開始前にデータを削除するとエラーが起きます
4.  Undo/Redo時は一連の処理が終わるまでRelationのModificationのレンダリングをスキップしています
5.  6.0.0でModificationを廃止しました。

### -- 手段 --

1.  Relationを作る
2.  Modificationを足す
3.  z, z, y, yを10回なるべく高速に繰り返す

## 対象Denotationの削除に連動してModificationが消えること

### Modificationを持つSpanを消したら、Modificationも消えること

#### 背景

1.  5.0.0の開発中に、Spanを消しても、そのEntityのModificationがデータ上から消えずのこることがありました。
2.  6.0.0でModificationを廃止しました。

#### -- 手段 --

1.  Termモードにする
2.  Spanを作る
3.  Entityを作る
4.  Modificationを追加する
5.  Spanを削除する
6.  Modificationが削除されること。保存したデータからModificationが消えていること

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

## ダイアログの二重表示禁止

### 背景

1.  ショートカットキーでダイアログが開けます
2.  ダイアログ表示中にショートカットキーの動作を止めないとダイアログが多重に開きます
3.  ダイアログ開いた時に、ダイアログ中の要素にフォーカスを移すことで、エディタへのキー入力を無効化します
4.  5.0.0でラベル編集、Attribute編集、Type編集のダイアログの対応を追加しました

### -- 手段 --

#### Entity Type and Attribute編集ダイアログ

1.  Termモードにする
2.  Entityを選択する
3.  `Change Label[W]`ボタンを押す
4.  Type and Attribute編集ダイアログを開く
5.  `i`,`u`,`h`を入力する
6.  `×`ボタンを一回だけ押してダイアログが閉じれること

#### Relationラベル編集ダイアログ

1.  Relationモードにする
2.  Relationを選択する
3.  `Change Label[W]`ボタンを押す
4.  ラベル編集ダイアログを開く
5.  `i`,`u`,`h`を入力する
6.  `×`ボタンを一回だけ押してダイアログが閉じれること

#### アノテーション読込みダイアログ

1.  アノテーション読込みダイアログを開く
2.  `i`,`u`,`h`を入力する
3.  `×`ボタンを一回だけ押してダイアログが閉じれること

#### アノテーション保存ダイアログ

1.  アノテーション保存ダイアログを開く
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

#### Type定義編集ダイアログ

1.  `Select Label [Q]`ボタンをクリックする
2.  Type定義編集ダイアログを開く
3.  `i`,`u`,`h`を入力する
4.  `×`ボタンを一回だけ押してダイアログが閉じれること

#### コンフィグレーション読込みダイアログ

1.  `Select Label [Q]`ボタンをクリックする
2.  コンフィグレーション読込みダイアログを開く
3.  `i`,`u`,`h`を入力する
4.  `×`ボタンを一回だけ押してダイアログが閉じれること

#### コンフィグレーション保存ダイアログ

1.  `Select Label [Q]`ボタンをクリックする
2.  コンフィグレーション保存ダイアログを開く
3.  `i`,`u`,`h`を入力する
4.  `×`ボタンを一回だけ押してダイアログが閉じれること

## ヘルプダイアログのショートカットキーの説明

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

## SpanのEntityにAttributeがある時、EntityのTypeを変えてもAttributeが消えない

### 背景

1.  5.0.0 の開発中に、AttributeのあるEntityのTypeを変えると、Attributeが消えました

### -- 手段 --

1.  Termモードにする
2.  Spanを作る
3.  Typeを作る
4.  Attributeを作る
5.  Typeを変更
6.  Attributeが表示されていること

## 複数Editorを切り替えた時に、オートコンプリートのsourceが切り替わる

1.  <http://localhost:8000/dist/demo/bionlp-st-ge/demo-multi.html> を開く
2.  HTMLのautocompletion_ws属性でURLを指定してあるEditorを選択する（1つめのEditor）
3.  Entityを選択する
4.  `Change Label[W]`ボタンを押す
5.  既存のValueを消す
6.  `pro`を入力
7.  `productionCompany@http://dbpedia.org/ontology/productionCompany`を選択
8.  Entityのラベルが`productionCompany`になること
9.  autocompletion_ws属性を指定していないエディタを選択する（二つ目のEditor）
10. 1_annotations.jsonを読み込む
11. Entityを選択する
12. `Change Label[W]`ボタンを押す
13. 既存のValueを消す
14. `pro`を入力
15. `production coompany@http://dbpedia.org/ontology/productionCompany`を選択
16. Entityのラベルが`production coompany`になること

## text-boxの下側の空白が狭い

### 背景

1.  line-heightで行の高さを設定すると上下に伸びる
2.  上だけに伸びているように見せたい
3.  上はpadding-topで隙間を開けることができる
4.  下の隙間を減らしたい
5.  4.1.8でpadding-topを無視して高さを設定しなおす事で実現
6.  4.5.6でinlineアノテーションに含まれる連続した空白を読み取るために`textae-editor`に`white-space:pre`スタイルを設定しました
7.  このときHTMLタグの改行も表示に反映され、text-boxの下の幅が広くなっていました
8.  5.0.0で`textae-editor__body`と`textae-editor__footer`から改行を取り除いて、text-boxの下を狭くしました

### -- 手段 --

#### 初期表示

1.  annotationを開く
2.  下側の隙間が狭いこと

#### TypeGap変更

1.  Setingダイアログを開く
2.  TypeGapを変更する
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

## ステータスバーの表示

### URLをデコードして表示する

#### 背景

1.  URLが長い場合に、 `Source:` の後ろで改行され、URLがフッターの範囲外に出てしまい表示されていませんでした
2.  日本語URLは長いため、上記の現象がおきやすかったです
3.  5.0.0 からステータスバーに表示するURLをURLデコードします
4.  テストに使える日本語URLがなくなりました

#### -- 手段 --

1.  <http://pubannotation.org/projects/%E6%96%B0%E7%9D%80%E8%AB%96%E6%96%87%E3%83%AC%E3%83%93%E3%83%A5%E3%83%BC/docs/sourcedb/FirstAuthor/sourceid/10005/divs/0/annotations.json> を読み込みます
2.  `http://pubannotation.org/projects/新着論文レビュー/docs/sourcedb/FirstAuthor/sourceid/10005/divs/0/annotations.json` と表示されること

## ブラウザをリサイズして、カーソルがぐるぐる中にEditorをクリックした

### 背景

1.  4.3.4開発中のできごと
2.  ぐるぐる表示中は、操作禁止にするためEditorのbefore擬似要素をz−index最大で表示しています
3.  before擬似要素の表示位置はwindowサイズ100%です
4.  before擬似要素のfocusイベントも親要素のfocusイベントとして発火します
5.  z−indexが同じ要素html上後の要素の方が上に描画されます
6.  ぐるぐる表示中はどのEditorをクリックしても、一番したのEditorのfocusイベントが発火します
7.  ぐるぐる表示をbefore擬似要素から、divに変更します。また、divはtoolが管理して一つだけ持ちます。

### -- 手段 --

1.  Termモードにする
2.  ブラウザをリサイズする
3.  ぐるぐるが出ている間にEditorをクリックする
4.  一番下のEditorが選択されずに、クリックしたEditorが選択されること

## editorを選択して、Entityをクリックすると、Entityが選択される

### 背景

1.  4.4.0の開発中に、Editorのfocus out時に、要素の選択解除をしたら、Entityクリック時にEntityが選択できなくなりました
2.  イベントの発生順序がmouse up, focus out, focus inのため、Entity選択後に、選択解除されます

### -- 手段 --

1.  Termモードにする
2.  Editorをクリックする
3.  Entityをクリックする
4.  Entityの真ん中が赤くなること

## ダイアログがjQuery UI ダイアログで統一されていること

1.  Load ダイアログ
2.  Save ダイアログ
3.  Change label ダイアログ
4.  Setting ダイアログ
5.  Keyboard help ダイアログ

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

## Editor未選択時にショートカットキーを押した時にエラーが出ない

### 背景

1.  5.0.0の開発時に、Editorの初期化前にEditorのDOM要素をフォーカスすると、ショートカットキー入力時にエラーが起きていました。
2.  開発用のdevelopment.htmlに、Editorの初期化前にEditorのDOM要素をフォーカスするスクリプトを追加しました。

### -- 手段 --

1.  <http://localhost:8000/dev/development.html> を開きます
2.  Editorを選択する前にショートカットキーを押す
3.  開発ツールのコンソールにエラーが表示されないこと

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

### Relationモード

1.  Relationモードにする
2.  Relationを選択する
3.  削除ボタンが有効になること
4.  選択解除する
5.  削除ボタンが無効になること

## Element.closest()のSafari対応

### 背景

-   SafariにはElement.protoType.closestがない。エラーが起きていた
-   4.3.0でpolyfillを入れて対応
-   Safari 6移行で対応済み。palyfillを削除しました。

### −− 手段 --

1.  Spanを選択
2.  上キーでEntityを選択
3.  下キーでSpanを選択

## ブラウザ対応

1.  Safariで <http://localhost:8000/dev/development.html> を開く
2.  Firefoxで <http://localhost:8000/dev/development.html> を開く

## Termになるannotationを初期表示するときに行の高さが自動調整されること

### 背景

1.  4.4.2で、annotationsを読み込み時にEditモードにするかViewにするかを、現在のモードで判断していたのをmodeパラメータから判断することにした
2.  初期化時にもmodeパラメータに応じてtermかterm-viewかにモード遷移することで、1を実現していた
3.  Termになるannotationsを読み込んだときに、モードが遷移せず行が再計算されなかった
4.  4.4.3で、初期化時はInitモードのままにし、読み込み時にmodeパラメータを元に判断するように修正

### -- 手段 --

1.  [http://localhost:8000/dev/development.html?config=1_config.json%3Faaa⌖=http://pubannotation.org/projects/ICD10/docs/sourcedb/PubMed/sourceid/10024669/annotations.json](http://localhost:8000/dev/development.html?config=1_config.json%3Faaa&target=http://pubannotation.org/projects/ICD10/docs/sourcedb/PubMed/sourceid/10024669/annotations.json) を開く
2.  typeが上の行にかぶらないこと

## 行の高さのスタイル指定 grunt dist用

### 他のdivに影響を与えない

1.  `open "http://localhost:8000/dist/demo/bionlp-st-ge/demo-cdn.html?mode=edit"`
2.  `2_annotation.json`を開く
3.  新しいEntityを追加する
4.  Termモードに切り替える
5.  Spanを選択できること

### line-heightを指定しない時の最低値は41px

1.  `open "http://localhost:8000/dist/demo/bionlp-st-ge/demo-empty.html"`
2.  `2_annotation.json`を開く
3.  `textae-editor__body__text-box`の`line-height`が41pxであること

## ダイアログ表示時のベールが欠けない

### 背景

1.  jQuery UI 1.10.4のcssを使うとベールが欠けていました。

### -- 手段 --

1.  `open 'http://localhost:8000/dist/demo/bionlp-st-ge/demo-cdn.html'`
2.  Settingダイアログを開く
3.  ベールが欠けないこと

## grunt dev

### 背景

1.  ubuntuでgrunt-browserifyの一部のバージョンでモジュールを解決できないエラーが出ました

### -- 手段 --

1.  ubuntuで`grunt dev`できること

## アイコンの並び順

### 背景

1.  以前は`i`がありました。削除しました
2.  4.1.12で高さ調整アイコンを追加しました
3.  4.1.13で`setting`アイコンをギアに変更しました
4.  4.1.17でアイコンの並び順を変更しました

### -- 手段 --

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
