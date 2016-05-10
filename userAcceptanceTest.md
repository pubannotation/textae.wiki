# 受け入れテスト

共通確認項目

- ブラウザの開発ツールを起動して実行して、エラーが出ないこと

## 保存と読み込み
### ざっくりとした流れ
#### 背景
1. 保存していない変更があるか状態を持っています
2. 変更があるときにloadしようとすると確認ダイアログを表示します
3. 一度保存すると変更状態をリセットします
4. 確認ダイアログを表示しなくなります

#### 手順
1. 変更する
2. 読込みする
3. 確認ダイアログが出る
4. キャンセルする
5. 保存する
6. 読込みする
7. 保存する
8. 前回の保存内容と差があること

## ステータスバーの表示非表示
### 動作確認
#### 背景
1. 4.1.6でステータスバーのデフォルト非表示になりました
2. status_barオプションで切り替えます
3. 値はonとoffの２つです

#### -- 手段 --
1. 属性のstatus_barにonを指定するとステータスバーが表示されること（editor1）
2. 属性のstatus_barを指定しないとステータスバーが表示されないこと（editor2）
3. 属性のstatus_barを指定しなくてもURLでonを指定するとステータスバーが表示されること（editor2）
4. 属性のstatus_barにoffを指定するとURLでonを指定してもステータスバーが表示されないこと（editor4）

## Block Span
### 作る
1. Termモードにする
2. 通常のSpanを作る
3. typeをSentenceに変える
4. Block Spanに変わる

### 表示
1. Block Spanがピンク色のSpanで表示されること
2. Block Spanが改行されること（一語は改行しない）

### 編集
1. のびる
2. ちぢむ
3. コピーできる
4. 貼付けできる
5. 削除できる
6. typeを変えられる

### 選択
1. ctrl（Macの場合はCmd）を押してSpanを複数選択できる
2. shiftを押してSpanを範囲選択できる

## モデルからModificationを削除
### 背景
1. Modificationの表示だけ消してモデルから消さないバグがありました
2. 同じIDのEntityを作った時に最初からModificationがついて表示されていました
3. 同じIDのRelationを作った時に最初からModificationがついて表示されていました
4. 4.4.1でEntity => Relation => Modificationの連鎖削除時に、モデルから消さないバグを修正しました

### Entity
1. Entityを作る
2. 作ったEntityにModificationをつける
3. 作ったEntityを消す
4. Entityを作る
5. 作ったEntityにModificationがつかないこと

### Relation
1. Relationを作る
2. 作ったRelationにModificationをつける
3. 作ったRelationを消す
4. Relationを作る
5. 作ったRelationにModificationがつかないこと

### RelationをEntityから消す
1. Relationを作る
2. 作ったRelationにModificationをつける
3. 作ったRelationを親entityを選択して消す
4. Relationを作る
5. 作ったRelationにModificationがつかないこと

## 親子Span編集
### typeを２つ持つSpanに親を作る
#### 背景
1. Gridの高さを子のSpanのtypeにかぶらないように上にずらしています

#### 手順
1. typeを二つ持つSpanに親を作る
2. 親のtypeが二つのtypeの上に表示されること

### 入れ子Spanを編集
1. 子のSpanを親の範囲内でのばす
2. 親のSpanを子にかぶらないようにちぢめる
3. 戻す

### 同じサイズに
1. 親を子と同じサイズに縮める
2. 消える

### 選択したSpanをのばす、ちぢめる
1. 親のSpanを選択
2. 子の上からのばす
3. 子のSpanを選択
4. 親の範囲外からちぢめる
5. 戻す

### 親子Spanを入れ替える
1. 親Spanと子Spanの片側をあわせる
2. 親Spanの合っていない側を子Spanの内側に寄せる
3. 親と子のtypeの位置が入れ替わること

## バウンダリー
### 動作確認
#### 背景
1. テキストをドラッグするとdelimiter characterまで自動的に調整してくれる機能があります
2. 4.1.7で、この機能を`Boundary Detection`ボタンでOn/Offできるようになりました
3. ショートカットキーは`b`です

### -- 手段 --
1. `Boundary Detection`ボタンを押下状態にする
2. 単語の一部を選択する
3. 単語全体がSpanになること
4. `Boundary Detection`ボタンを押上状態にする
5. 単語の一部を選択する
6. 単語の選択部分がSpanになること

### Spanを延ばす縮める
#### Boundary Detection有効時の動作
1. Spanをのばす
2. 右に
3. 左に
4. Spanをちぢめる
5. 戻す
6. 単語単位で変更されること

#### Boundary Detection無効時の動作
1. Spanをのばす
2. 右に
3. 左に
4. Spanをちぢめる
5. 戻す
6. 文字単位で変更されること

### 隣の単語と単語の一部がSpanになっているときに残りをSpanにする
#### Boundary Detection有効時の動作
1. 隣の単語と単語の一部までがSpanになっている単語（causative）の、残りの部分を選択する
2. Spanができないこと
3. テキストの選択が解除されること

#### Boundary Detection無効時の動作
1. 隣の単語と単語の一部までがSpanになっている単語（causative）の、残りの部分を選択する
2. Spanができること

### Boundary Detectionの境界検出
#### 背景
1. 前の文字が無い場合の境界判定に失敗して無限ループになるバグがありました。
2. 4.1.8で対応しました。

#### パラグラフの端っこでのBoundary Detection
1. `Boundary Detection`ボタンを押下状態にする
2. 最初の単語をSpanにする
3. パラグラフの最後の単語をSpanにする
4. 最後の単語（ピリオドなどがあれば含む）をSpanにする
5. 全て戻す

#### Boundary Detection有効時に先頭の文字を含み区切り文字を含まないSpanを縮める
1. 一番先頭の単語を区切り文字（空白やハイフン）を含めずにSpanにする
2. 後ろから前に縮める
3. 無限ループになって固まらないこと
4. Spanが削除されること

## パラグラフ
### パラグラフをまたいでSpanを作成できない
1. パラグラフをまたいでテキストを選択する
2. Alertが表示されること

## ステータスバーの表示
### annotationsファイルをURLで読み込んだとき
1. 相対URLパスで読み込んだとき、ファイルの絶対パスが表示されること（editor1）
2. 絶対URLパスで読み込んだとき、ファイルの絶対パスが表示されること（editor2）
3. 相対URLパスで読み込んだとき、リンクが開けること（editor1）
4. 絶対URLパスで読み込んだとき、リンクが開けること（editor2）

### annotationsファイルをローカルファイルから読み込んだとき
1. annotationsファイルのファイル名と`(local)`が表示されること

### annotationsをinlineで指定したとき
1. inlineでannotationsファイルを読み込んだ場合は`inline`が表示されること（editor4）

## Relationのラベルからテキストを選択してエラーが起きないこと
### 背景
1. 4.4.0の開発中
2. 同一パラグラフ内にしかspanを作成できません
3. span作成、編集時に同一パラグラフ内の操作かチェックします
4. Relationのラベルから選択した場合、Relationのラベルは`textae-editor__body__annotation-box`の子孫です
5. `textae-editor__body__text-box__パラグラフ`の子孫ではないため、パラグラフが取得できません
6. パラグラフの比較を`id`で行っていたので、パラグラフが取得できなかった時に、`id`が取得できずエラーが起きていました
7. 取得した要素は直接比較可能なので、`id`での比較をやめました

### -- 手段 --
1. Relationのラベル上でマウスダウン
2. text上でマウスアップ
3. `It is ambiguous for which span you want to adjust the boundary. Select the span, and try again.`がアラート表示されること
4. エラーが起きないこと

## 起動パラメータsource
### 背景
1. annotation.jsonを指定するパラメータをtargetからsourceに変えました
2. 後方互換性を考慮してtargetも使えます
3. 両方指定された場合はsourceを優先します
4. 厳密な優先順位は
5. htmlの属性のsource
6. htmlの属性のtarget
7. URLパラメーターのsource
8. URLパラメーターのtarget

### -- 手段 --
1. `target`を使ってannotationが読み込めること(editor1)
2. htmlの属性で、`source`と`target`を両方指定したら`source`に指定したannotation.jsonが読み込まれること(editor2)

## shiftを押してSpanを選択
1. Spanを1つ選ぶ
2. 2つ以上のSpanを選んでいると、最後に選んだSpanだけが選択される
3. shiftを押しながら２つ以上離れたSpanを選ぶ
4. 両端を含む、間のSpanが選択される
5. Spanの他にEntityを選択していても選ばれる
6. パラグラフが違っても選ばれる

## Viewモードでエディタをクリックしてもモード切り替えボタンが無効にならない
### 背景
1. 4.4.0開発中
2. すべてのエディタを選択解除したらコントロールバーのモード切り替えボタンを無効にしたい
3. エディタをべつのエディタに切り替えて選択解除した時に、コントロールバーのモード切り替えボタンが無効にしていました

### -- 手段 --
1. Viewモードにする
2. エディタをクリックする
3. コントロールバーの`View Mode`アイコンが有効であること
4. コントロールバーの`Term Edit Mode`アイコンが有効であること
5. コントロールバーの`Relation Edit Mode`アイコンが有効であること
6. コントロールバーの`Simple View`アイコンが有効であること
7. コントロールバーの`Setting`アイコンが有効であること

## パレットの操作
### typeの変更
1. config入りannotationを指定してエディタをひらく(1_annotation.json)
2. Termモードにする
3. Entityを選択する
4. パレットを開く
5. idが`http://wwww.yahoo.co.jp`のtypeを選択する
6. Entityのラベルが`Regulation`になること
7. Vアイコンを押してReadonly-Termモードに切り替える
8. typeのラベルがリンクになること
9. リンクをクリックすると`http://www.yahoo.co.jp`が新しいタブで開くこと

### default typeの変更
1. config入りannotationを指定してエディタをひらく(1_annotation.json)
2. Termモードにする
3. Entityを選択する
4. パレットを開く
5. idが`Gene_expression`のtypeのラジオボタンを選択する
6. 新しくSpanを作る
7. SpanのEntityのtypeが`Gene_expression`であること
8. パレットを開く
9. idが`Gene_expression`のtypeのラジオボタンが選択されていること

## Relationを作った時にエディタが選択解除されない
### 背景
1. 4.4.0からエディタのfocus out時に、エディタを選択解除します
2. Relationを作った時は、エディタを選択解除されたくないので、focusし直します
3. -- 手段 --
4. Relationボタンを押す
5. Entityを選択する
6. 異なるEntityを選択する
7. Relationができること
8. エディタが選択されていること（背景色がピンク）

## Relationモード
### 背景色
1. 背景が薄ピンク色になること

### コピーボタンが有効にならない
1. Entityを選択する
2. コピーボタンが有効にならないこと

## 重たい操作にカーソルがぐるぐるになる
1. 次のときリレーションの配置完了までカーソルがぐるぐるになり要素がクリック不能になること
  1. 初回読み込み
  2. annotationデータ読込み時
  3. リサイズ時
  4. Simpleモードとその他のモード切り替え時

## パレットの表示位置
### パレットを開く
1. Termモードにする
2. Entityを選択する
3. `Select Label [Q]`ボタンをクリックする
4. パレットがボタンの近くに開くこと
5. `Q`キーを押す
6. パレットがマウスカーソルの近くに開くこと

### パレットは画面サイズに合わせて縮小する
#### 上下
1. ブラウザの上下のサイズをパレットより小さくする
2. Termモードにする
3. Entityを選択する
4. `Q`キーを押す
5. パレットが画面からはみ出ないこと
6. パレットの上下に1pxずつ隙間ができること
7. スクロールして、画面外のtypeを選択できること

#### 左右
1. ブラウザの左右のサイズをパレットより小さくする
2. Termモードにする
3. Entityを選択する
4. `Q`キーを押す
5. パレットが画面からはみ出ないこと
6. パレットの左右に1pxずつ隙間ができること

### パレットは画面からはみ出ない
#### 下
1. Termモードにする
2. 一番下の行のEntityを選択する
3. `Q`キーを押す
4. パレットが画面からはみ出ないこと

#### 右
1. Termモードにする
2. 右端ギリギリのEntityを選択する
3. `Q`キーを押す
4. パレットが画面からはみ出ないこと

## 削除してundoしてもキーボードショートカットが有効
### 背景
1. 4.3.4からキーボードイベントをbody全体からeditor単位でとるように変更
2. editorかその子要素（spanかentity type）がフォーカスを持っていないとキーイベントが拾えない
3. 通常の作成時は新要素を自動選択する
4. 削除のundo時は、作成を実行するが、自動選択しない
5. undoの時は自動でeditorを選択するようにした

### -- 手段 --
#### Termモード
1. Termモードにする
2. Spanを削除する
3. 右のSpanが選択されること
4. undoする
5. Spanが作成されること
6. `Hキー`を押してキーボードヘルプが表示されること

#### Relationモード
1. Relationモードにする
2. Relationを削除する
3. undoする
4. Relationが作成されること
5. `Hキー`を押してキーボードヘルプが表示されること

## 作ってundoしてもキーボードショートカットが有効
### 背景
1. 4.3.4からキーボードイベントをbody全体からeditor単位でとるように変更
2. editorかその子要素（spanかentity type）がフォーカスを持っていないとキーイベントが拾えない
3. 通常の削除時は右要素を自動選択する
4. 作成のundo時は、削除を実行するが、自動選択しない
5. Focus対象がなくなった時に自動でeditorを選択するようにした

### -- 手段 --
#### Termモード
1. Termモードにする
2. Spanを作成する
3. Spanが選択されること
4. undoする
5. Spanが削除されること
6. `Hキー`を押してキーボードヘルプが表示されること

#### Relationモード
1. Relationモードにする
2. Relationを作成する
3. undoする
4. Relationが削除されること
5. `Hキー`を押してキーボードヘルプが表示されること

## 最後から2番目のentityと最後のentityを消したときに削除ボタンが有効にならない
### 背景
- entity削除時の自動選択で選択モデル内にゴミデータが入っていました
- 最後のentityを消しても、選択モデルないのゴミがあるため、ボタンの有効無効がentity選択時と同じになっていました
- 4.4.0でゴミデータが入らないよう修正しました

### -- 手段 --
1. Termモードにする
2. 最後から2番目のEntityを選択する
3. 削除ボタンを押す
4. 最後のEntityが選択されること
5. 削除ボタンを押す
6. 削除ボタンが無効になること

## 選択
### 連動
1. 全てのEntityを選択するとラベルも選択(赤い枠を表示)される
2. ラベルを選択すると全てのEntityが選択される

### モード変更時は選択を解除
#### 背景
1. 4.1.16の開発中にRelationモードに切り替えた際にラベルのシャドウがクリアされなくなるバグが出ました。

#### -- 手段 --
1. Termモードにする
2. typeの全てのEntityを選択する
3. ラベルに赤いシャドウがつくこと
4. Relationモードにする
5. ラベルの赤いシャドウが消えること

### Bodyクリックで選択解除
- 要素を選択する
  1. Span
  2. Entity
  3. Relation

- Bodyをクリックする
- 選択が解除される
- 各ビューで実施（安定している時は1モードに省略する）
  1. simple-View
  2. instance-Relation
  3. Relation-edit

### Ctrl/Cmdを押して複数選択して編集
1. 複数選択した要素を編集できる
  1. SpanのEntityをコピー
  2. Spanへの貼付け
  3. Entityのコピー
  4. Entityのtype変更
  5. EntityのModification追加・削除
  6. Entityの削除
  7. Relationのtype変更
  8. RelationのModification追加・削除
  9. Relationの削除

## editorを選択して、Entityをクリックすると、Entityが選択される

### 背景

1. 4.4.0の開発中に、エディタのfocus out時に、要素の選択解除をしたら、Entityクリック時にEntityが選択できなくなりました
2. イベントの発生順序がmouse up, focus out, focus inのため、Entity選択後に、選択解除されます

### -- 手段 --

1. Termモードにする
2. エディタをクリックする
3. Entityをクリックする
4. Entityの真ん中が赤くなること

## ファイル読み込み時のGridを再配置

### 背景

ファイル読み込み時のGridを再配置の契機が不自然だったので変更しました。

1. 前：typeGapを-1以外に設定した時
2. 今：annotationDataが`all.change`イベントを出した時

### -- 手段 --

1. 読込みダイアログを表示
2. URLからannotationを読み込む
3. Gridが正しい位置に表示されること
4. ローカルファイルからannotationを読み込む
5. Gridが正しい位置に表示されること

## 行の高さを変更してannotationを読み直すと行が再計算されること

### 背景

1. ファイルを読み直したときに行の高さを再計算していませんでした
2. 4.4.3で再計算することにしました

### -- 手段 --

1. Settingダイアログで行の高さを変更する
2. 行の高さが変わること
3. Gridの位置が変わること
4. 読込みダイアログを表示
5. URLからannotationを読み込む
6. 行の高さが再計算されること

## Termになるannotationを初期表示するときに行の高さが自動調整されること

### 背景

1. 4.4.2で、annotationsを読み込み時にEditモードにするかViewにするかを、現在のモードで判断していたのをmodeパラメータから判断することにした
2. 初期化時にもmodeパラメータに応じてtermかterm-viewかにモード遷移することで、1を実現していた
3. Termになるannotationsを読み込んだときに、モードが遷移せず行が再計算されなかった
4. 4.4.3で、初期化時はInitモードのままにし、読み込み時にmodeパラメータを元に判断するように修正

### -- 手段 --

1. [http://localhost:8000/dev/development.html?config=1_config.json%3Faaa⌖=http://pubannotation.org/projects/ICD10/docs/sourcedb/PubMed/sourceid/10024669/annotations.json](http://localhost:8000/dev/development.html?config=1_config.json%3Faaa&target=http://pubannotation.org/projects/ICD10/docs/sourcedb/PubMed/sourceid/10024669/annotations.json) を開く
2. typeが上の行にかぶらないこと

## Setting Dialog

### 設定項目

#### 背景

1. 4.1.16でinstance/Simpleモードの切り替えチェックボックスを消しました。

#### -- 手段 --

1. Setting Dialogを開く
2. Type Gapがあること
3. Line Heightがあること

### Line Heightをpxで指定

#### 背景

1. 4.1.12でLine Heightの単位をpxに変えました
2. 4.1.11までは指定値x16pxを行の高さに設定していました
3. 4.2.1で、LineHeightを変更してもGridが移動しなくなっていました

#### -- 手段 --

1. Setting Dialogを開く
2. Line Heightを増やす
3. 行の高さがpx単位で変更できること
4. 最大500pxまで選べること
5. 設定した値に応じて行の高さが変わること
6. 行の高さに合わせてGridが移動すること
