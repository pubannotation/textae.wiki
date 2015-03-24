# 受け入れテスト

共通確認項目
- ブラウザの開発ツールを起動して実行して、エラーが出ないこと

## entityを作成すると自動選択
### 背景
1. 新規entityのIDをanntotian.jsonのdennotationのidから連番で降っています
1. TではじまるIDを生成したIDとして扱っていました
1. anntotian.jsonにidがTではじまって数字以外を含むdennotation（たとえばT1.a.b）を入れると新規IDが常にTNaNになります
1. entityを何個作ってもTNaNが振られます
1. 作成後IDでDOMを選択する際に、最初の一個が選択されます
1. 4.1.14で対応しました
1. 生成したIDをT数字のみに制限しました

### -- 手段 --
1. editモードで実施
1. entityを作る
1. entityを作る
1. 二つ目に作ったentityが選択されること

## 選択
### 背景
1. anntotian.jsonのidからentityのDOMのidを生成している
1. idに`:`または`.`が含まれていると、擬似クラス、クラスセレクタと見なされidとして指定できなくなる
1. 4.1.14で対応しました。
1. DOMのidからidの`:`または`.`を削除します。

### -- 手段 --
1. editモードで実施
1. 1_annotation.jsonを読みこむ
1. `null`のentityをクリックできること
1. `null`のentityのidが`editor1__EE1ab`であること
1. `null`のentityのtitleが`E1:a:b`であること
1. `parent`のentityをクリックできること
1. `parent`のentityのidが`editor1__ET1ab`であること
1. `parent`のentityのtitleが`T1.a.b`であること

### Bodyクリックで選択解除
1. 要素を選択する
    1. span
    1. entity
    1. relation
1. Bodyをクリックする
1. 選択が解除される
1. 各ビューで実施（安定している時は1モードに省略する）
    1. term-centric
    1. instance-relation
    1. relation-edit

### Ctrl/Cmdを押して複数選択
1. 要素を複数選択する
    1. span
    1. entity
    1. relation
1. spanとentityは同時に選択できる
1. entityとrelationは同時に選択できる

### Ctrl/Cmdを押して複数選択して編集
1. 複数選択した要素を編集できる
    1. spanのentityをコピー
    1. spanへの貼付け
    1. entityのコピー
    1. entityのtype変更
    1. entityのmodification追加・削除
    1. entityの削除
    1. relationのtype変更
    1. relationのmodification追加・削除
    1. relationの削除

### 連動
1. 全てのentityを選択するとラベルも選択(赤いシャドウを表示)される
1. ラベルを選択すると全てのentityが選択される

## Rockなannotationを開く
### Firefox用
#### 背景
1. Firefoxでは大量のspanからoffsetTop/offsetLeftを取得すると意図しない値が取れることがあります
1. 代わりにgetBoundingClientRect()を使います

#### -- 手段 --
1. Multi tracks
http://pubannotation.org/docs/sourcedb/PMC/sourceid/1315279/divs/10/annotations.json
1. Gridの位置がずれないこと

### 一般的な
1. idにコロンを含む
http://pubannotation.org/projects/新着論文レビュー/docs/sourcedb/FirstAuthor/sourceid/9768/divs/0/annotations.json
1. 行がたくさん
http://pubannotation.org/projects/BLAH2015_Annotations_test_5/docs/sourcedb/PMC/sourceid/4300004/divs/16/annotations.json
1. cross spanがたくさん http://pubannotation.org/projects/BLAH2015_Annotations_test_5/docs/sourcedb/PMC/sourceid/4300004/divs/1/annotations.json
1. Multi tracks
http://pubannotation.org/docs/sourcedb/PMC/sourceid/1315279/divs/10/annotations.json
1. Relationがたくさん
http://pubannotation.org/projects/pubmed-enju-pas/docs/sourcedb/PubMed/sourceid/10022882/spans/536-710/annotations.json
1. Spanがたくさん
http://pubannotation.org/docs/sourcedb/PubMed/sourceid/10022882/spans.json

## 行の高さ調整アイコン
### 背景
1. 4.1.12で行の高さ調整アイコンを追加しました。

### -- 手段 --
1. もっとも高いgridを削除する
1. リフレッシュアイコンをクリックする
1. 高さが調整されること
1. もっとも高いgridより高いgridを作る
1. リフレッシュアイコンをクリックする
1. 高さが調整されること

## 行の高さのスタイル指定
### 他のdivに影響を与えない
#### 背景
1. `text-editor`に`line-height`を指定すると`text-editor__entity-pane`に継承されます
1. `text-editor`の`line-height`を48px以上にするとspanを覆います
1. spanが選択できません
1. 4.1.13で`text-editor__entity-pane`の`line-height`の初期値を`normal`にしました。

#### -- 手段 --
1. editor2に新しいentityを追加する
1. instanceモードに切り替える
1. spanを選択できること

### grunt distしたら

1. `open "http://localhost:8000/dist/demo/bionlp-st-ge/demo-cdn.html?mode=edit"`
1. `2_annotation.json`を開く
1. instanceモードに切り替える
1. spanを選択できること

### line-heightを指定しない時の最低値は41px
#### 背景
1. 4.1.12でtextae-editorの`line-height`スタイルで、デフォルトの行の高さを指定できるようになりました。

#### -- 手段 --
1. editor2の`textae-editor__body__text-box`の`line-height`が48pxであること
1. editor3の`textae-editor__body__text-box`の`line-height`が41pxであること
1. editor3でspanを複数行に作ると、entityがspanにかぶさらないこと
1. editor2でspanを作って、行の高さを手動調整すると71pxになること
1. editor3でspanを作って、行の高さを手動調整すると71pxになること

### grunt distしたら

1. `open "http://localhost:8000/dist/demo/bionlp-st-ge/demo-empty.html"`
1. `2_annotation.json`を開く
1. `textae-editor__body__text-box`の`line-height`が41pxであること

## multi tracks
### viewモード
#### 背景
1. 4.1.13からviewモードでは、トーストを表示しません。
1. 4.1.13からviewモードでは、保存ボタンを有効にしません。

#### -- 手段 --
1. viewモードにする
1. multi_tracks.jsonが読みむ
1. 読み込んだ時にトーストが表示されないこと
1. 保存ボタンが無効なこと

### editモード
#### 背景1

1. multi tracksでもannotation.textの位置は変わりません。
1. json validatorの導入時にannotation.textをtrack内から取ろうとするバグがありました。

#### 背景2
1. 4.1.10でalertからトーストに表示方法を変更しました

#### -- 手段 --
1. editモードにする
1. multi_tracks.jsonが読み込めること
1. 読み込んだ時にトーストが表示されること
1. 文面は`track annotations have been merged to root annotations.`
1. relationにtrack idが表示されること
1. 保存ボタンが有効なこと

### 非multi tracks
#### 背景
1. 非multi tracksでもtrack idを表示しようとして、取得できずundefinedを表示していました。

#### -- 手段 --
1. editモードにする
1. 通常のjsonを読み込む(1_annotations.json)
1. トーストが表示されないこと
1. relationに`undefined`が表示されないこと(idとtypeを表示)

## annotations validator
### 不正データの表示
#### 背景

1. annotation.jsonに不正なデータが入っていた場合にエラーがおきていました
1. 4.1.8でannotation.jsonのデータチェック機能を追加しました
1. 元のデータを修正しているので、保存ボタンを有効にします
1. 4.1.12でクロスするspanの検出機能を追加しました

#### -- 手段 --
1. invalid.jsonを読みこむ
1. 不正なデータを検出して表示すること
1. `Spans with boundary-cross.`に`T5`が表示されること

### editモード
#### 背景
1. 4.1.13からeditモードでのみ保存ボタンを有効にします

#### ｰｰ 手段 --
1. editモードにする
1. invalid.jsonを読みこむ
1. 保存ボタンが有効になること
1. 編集して戻す
1. 保存ボタンが有効なままであること
1. 保存する
1. 保存ボタンが無効になること

### viewモード
#### 背景
1. 4.1.13からviewモードでは保存ボタンを無効のままにします

#### ｰｰ 手段 --
1. editモードにする
1. invalid.jsonを読みこむ
1. 保存ボタンが無効であること

### 表示内容の更新
#### 背景
1. 4.1.8に一度不正内容を表示すると、別の不正ファイルを読んでも内容が変わらないバグがありました。
1. 4.1.10で修正しました。

#### -- 手段 --
1. invalid.jsonを読む
1. invalid_multi.jsonを読む
1. invalid_multiの不正内容(Track 1 annotations.以下)が表示されること

## typeの編集
### 編集前の文字列を表示
#### 背景
1. 4.1.13で編集時に元の文字列を表示できるようになりました。

#### -- 手段 --
1. intstanceモードにする
1. entityを選択する
1. typeを編集する
1. 元の文字列が表示されること
1. relationモードにする
1. relationを選択する
1. typeを編集する
1. 元の文字列が表示されること

### 複数選択時は元の文字列は表示されない
#### 背景
1. どの要素のtypeを表示すればいいのかわからないので

#### -- 手段 --
1. intstanceモードにする
1. 複数entityを選択する
1. typeを編集する
1. 空文字が表示されること
1. relationモードにする
1. 複数relationを選択する
1. typeを編集する
1. 空文字が表示されること

### entityとrelationを同時に選択した時はrelationのtypeを表示
#### 背景
1. selectionModelはidだけを保持しています
1. idは外部（anntation.js）から指定されることがあります
1. idだけでは何を選択しているかわかりません
1. selectionModelはentityとrelationに分かれています
1. 編集モードに応じて参照するselectionModelを切り替えます

#### -- 手段 --
1. relationモードにする
1. entityを選択する
1. Ctrlを押しながらrelationを選択する
1. typeを編集する
1. relationの元の文字列が表示されること

### ドメインな文字列
#### 背景
1. typeにurlを指定した場合は短縮してラベルに表示します
1. typeが`http://pubmed.org/`のときにディレクトリ名を取得しようとして空文字を取得していた
1. ラベルが空だと正しくレンダリングできません
1. 4.1.8で対応しました

#### -- 手段 --
1. typeが`http://pubmed.org/`を含むannotation.jsonを開く(1_annotation.json)
1. typeの表示が`pubmed.org`になること

### ドメインがlocalhost
1. 既存のentityを選択する
1. typeを`http://localhost:8000/abc`に変更する
1. typeの表示がabcになること

### httpで始まるURLではない文字列
1. 既存のentityを選択する
1. typeを`http://hoge`に変更する
1. typeの表示が`htt://hoge`になること

## Setting Dialog
### Line Heightをpxで指定
#### 背景
1. 4.1.12でLine Heightの単位をpxに変えました
1. 4.1.11までは指定値x16pxを行の高さに設定していました

#### -- 手段 --
1. Setting Dialogを開く
1. Line Heightを増やす
1. 行の高さがpx単位で変更できること
1. 最大500pxまで選べること

### タイトル
#### 背景
1. タイトルを変更しました。

#### -- 手段 --
1. Setting Dialogを開く
1. Setting Dialogのタイトルが`Setting`であること

## annotationなし

### 背景
1. 開発中はannotationなしで開くことがないので、エラーが出ていても見落としが多いです。

### -- 手段 --
1. annotationなしでeditorを開く
1. devでは `open "http://localhost:8000/src/development.html?config=1_config.json&mode=view"`
1. distではdemo-empty.html `open "http://localhost:8000/dist/demo/bionlp-st-ge/demo-empty.html"`
1. controlバーのアイコンが有効になる
    1. load
    1. keybord
1. annotationを読み込む
1. controlバーのアイコンが有効になる
    1. setting
1. editモードの場合は次のアイコンも有効になる
    1. replicate-auto
    1. boundary-detection
    1. relation-edit-mode
    1. Adapt LineHeight

## text-boxの下側の空白が狭い
### 背景
1. line-heightで行の高さを設定すると上下に伸びる
1. 上だけに伸びているように見せたい
1. 上はpadding-topで隙間を開けることができる
1. 下の隙間を減らしたい
1. 4.1.8でpadding-topを無視して高さを設定しなおす事で実現

### -- 初期表示 --
1. annotationを開く
1. 下側の隙間が狭いこと

### -- typeGap変更 --
1. Setingダイアログを開く
1. typeGapを変更する
1. 高さが再計算されること
1. 下側の隙間が狭いこと

### -- line-height変更 --
1. Setingダイアログを開く
1. line-heightを変更する
1. 高さが再計算されること
1. 下側の隙間が狭いこと

### リサイズ時に高さが再計算されること
#### 背景
1. リサイズすると行数が変わるので、高さを再計算します。
1. 4.1.11で対応しました。

#### -- 手段 --
1. 1_annotation.jsonを開く
1. リサイズする
1. 下側の隙間が狭いこと

### 別のannotatianを開いて高さが再計算されること
#### 背景
1. annotationによって行数が変わるので高さを再計算しなくてはいけません。

#### -- 手段 --
1. 1_annotation.jsonを開く
1. multi_tracks.jsonを開く
1. 高さが再計算されること
1. 下側の隙間が狭いこと

## Relation描画は非同期
### 高速にRelationのあるSpanを削除して戻す
#### 背景
1. Relationの移動時にRelationのカーブを修正しています
1. RelationのカーブはEntityの位置から決めます
1. Relationの移動が非同期です
1. Relationを作ってから移動するまでの間にEntityが削除されることがある
1. RelationはModelからは削除されない（？）
1. removedフラグをチエックする必要があります

#### -- 手段 --
1. Relationのあるspanを削除する
1. `z`と`y`をできる限り高速に連打する
1. 30回、undo/redoを繰り返しても、エラーがでないこと


### 高速にrelationを作ってrelationを作る
#### 背景
1. Relation描画は非同期です
1. Relationを追加後、Relation描画開始前にデータを削除するとエラーが起きます
1. Undo/Redo時は一連の処理が終わるまでrelationのレンダリングをスキップしています

#### -- 手段 --
1. relationを作る
1. relationを作る
1. z, z, y, yを10回なるべく高速に繰り返す

### 高速にrelationを作ってmodificationを作る
#### 背景
1. Modificationの描画はRelation描画後に行います
1. Relation描画は非同期です
1. RelationにModificationを追加後、Modification描画開始前にデータを削除するとエラーが起きます
1. Undo/Redo時は一連の処理が終わるまでrelationのmodificationのレンダリングをスキップしています

#### -- 手段 --
1. relationを作る
1. modificationを足す
1. z, z, y, yを10回なるべく高速に繰り返す

### relationのあるspanを連続してサイズ変更
#### 背景
1. Relation描画は非同期です
1. Relation描画開始前にEntityを削除するとエラーが起きます
1. Undo/Redo時は一連の処理が終わるまでrelationのレンダリングをスキップしています

#### -- 手段 --
1. instance-relationモードにする
1. relationのあるspanを4回サイズ変更する
1. z4回,y４回を繰り返す

## 読み込み失敗メッセージ
### 背景
1. 読み込み失敗時のメッセージが素っ気なかった
1. 4.1.12から優しくなりました

### -- 手段 --
1. 存在しないファイルを読み込む
1. 赤いトーストが表示されること
1. `Could not load the target.`が表示されること

## リサイズするとGridを移動する

### 背景
1. 4.1.10の修正中に、リサイズしても、二段目より上のtypeが横に移動するだけで縦に移動しなくなりました。

### -- 手段 --
1. ウインドウをリサイズする
1. gridがspanに追従して移動すること

### 親spanを消したあともGridが移動する
#### 背景
1. gridの位置変更はspanの親子をたどって計算しています
1. 親spanを消した時に子から親の参照を消しを忘れるバグがありました
1. 親を持つspanは位置変更が掛からなくなっていました

#### -- 手段 --
1. spanを覆うspanを作る
1. 作ったspanを削除する
1. リサイズするとgridが移動すること

### Relationを選択してリサイズする
1. relation-editモードにする
1. Relationを選択
1. リサイズして選択したRelationを移動する
1. 矢印が小さくならないこと
1. ホバーしても、線が細くならないこと

## modificationのあるオブジェクトを削除
### 背景
1. modificationのあるオブジェクトを削除するとエラーが起きるバグがありました
1. renderModificationを抽出する際に、buttonStateHelperの渡し漏れです
1. 4.1.8の開発中に発生して修正しました

### -- 手段 --
1. 1_annotation.jsonを開く
1. modificationを持つentityを削除します
1. modificationを持つrelationを削除します

## spanを作成
### spanを作成して戻す
#### 背景
1. UNDO時のrevert処理をfactory（モジュール外に公開する参照用オブジェクト）から取得していました
1. 削除処理を変更するとrevert処理にまで影響が出ていました
1. revert処理は個々のcommandの情報だけで作れる
1. 4.1.8でfactoryを参照せずにロジカルに生成するようにしました

#### -- 手段 --
1. spanを作る
1. 戻す

## spanは必ずentityを持つ
### entityを自動作成
#### 背景
1. 4.1.8でEntityにつけるidのprefixを`E`から`T`に変えました。

#### -- 手段 --
1. instance-relationモードにする
1. spanを作成する
1. defaultのtypeのentityができること
1. entityのidが`T`で始まること

### entityが無いspanは削除する
#### 背景
1. entityを一つずつ消して行く場合は正常に動いていました
1. entityを複数選択してまとめて消してspanのentityがなくなったときに、spanが残るバグがありました。
1. 4.1.8で対応しました

#### -- 手段 --
1. spanに複数のentityを作る
1. spanを選択解除する
1. 全てのentityを選択し、削除
1. spanが削除されること

## ブラウザ対応
1. Safariで開く
`open -a Safari "http://localhost:8000/src/development.html?config=1_config.json&target=1_annotations.json"`
1. Firefoxで開く
`open -a Firefox "http://localhost:8000/src/development.html?config=1_config.json&target=1_annotations.json"`
1. Google Chromeで開く

### grunt distしたら

1. `open -a Safari "http://localhost:8000/dist/demo/bionlp-st-ge/demo-cdn.html?mode=edit"`
1. `open -a Firefox "http://localhost:8000/dist/demo/bionlp-st-ge/demo-cdn.html?mode=edit"`
