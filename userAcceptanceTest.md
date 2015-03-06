# 受け入れテスト

共通確認項目
- ブラウザの開発ツールを起動して実行して、エラーが出ないこと

## コントロールバー
### TextAE
1. TextAEをクリックすると新しいタブで`http://textae.pubannotation.org/`が開くこと

### iアイコン
#### 背景
1. 以前はありました
1. 削除しました

#### 手段
1. 一番右に`i`アイコンが表示されないこと

### Relation Edit Mode
#### 背景
1. 4.1.8で`Edit Relation`を`Relation Edit Mode`に修正した

#### 手段
1. Relation Edit Modeをホバーする
1. tooltipが`Relation Edit Mode`であること

## text-boxの下側の空白が狭い
### 背景
1. line-heightで行の高さを設定すると上下に伸びる
1. 上だけに伸びているように見せたい
1. 上はpadding-topで隙間を開けることができる
1. 下の隙間を減らしたい
1. 4.1.8でpadding-topを無視して高さを設定しなおす事で実現

### 初期表示
1. annotationを開く
1. 下側の隙間が狭いこと

### typeGap変更
1. Setingダイアログを開く
1. typeGapを変更する
1. 高さが再計算されること
1. 下側の隙間が狭いこと

### line-height変更
1. Setingダイアログを開く
1. line-heightを変更する
1. 高さが再計算されること
1. 下側の隙間が狭いこと

### リサイズ時に高さが再計算されること
#### 背景
1. リサイズすると行数が変わるので、高さを再計算します。
1. 4.1.11で対応しました。

#### 手段
1. 1_annotation.jsonを開く
1. リサイズする
1. 下側の隙間が狭いこと

### 別のannotatianを開いて高さが再計算されること
#### 背景
1. annotationによって行数が変わるので高さを再計算しなくてはいけません。

#### 手段
1. 1_annotation.jsonを開く
1. multi_tracks.jsonを開く
1. 高さが再計算されること
1. 下側の隙間が狭いこと

## annotationなし

### 背景
1. 開発中はannotationなしで開くことがないので、エラーが出ていても見落としが多いです。

### 手段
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

## annotations validator
### 背景

1. annotation.jsonに不正なデータが入っていた場合にエラーがおきていました
1. 4.1.8でannotation.jsonのデータチェック機能を追加しました
1. 元のデータを修正しているので、保存ボタンを有効にします
1. 4.1.12でクロスするspanの検出機能を追加しました

### 手段

1. invalid.jsonを読みこむ
1. 不正なデータを検出して表示すること
1. `Spans with boundary-cross.`に`T5`が表示されること
1. 保存ボタンが有効になること
1. 編集して戻す
1. 保存ボタンが有効なままであること
1. 保存する
1. 保存ボタンが無効になること

### 表示内容の更新
#### 背景
1. 4.1.8に一度不正内容を表示すると、別の不正ファイルを読んでも内容が変わらないバグがありました。
1. 4.1.10で修正しました。

#### 手段
1. invalid.jsonを読む
1. invalid_multi.jsonを読む
1. invalid_multiの不正内容が表示されること

## Relation描画は非同期
### 高速にRelationのあるSpanを削除して戻す
#### 背景
1. Relationの移動時にRelationのカーブを修正しています
1. RelationのカーブはEntityの位置から決めます
1. Relationの移動が非同期です
1. Relationを作ってから移動するまでの間にEntityが削除されることがある
1. RelationはModelからは削除されない（？）
1. removedフラグをチエックする必要があります

#### 手段
1. Relationのあるspanを削除する
1. `z`と`y`をできる限り高速に連打する
1. 30回、undo/redoを繰り返しても、エラーがでないこと


### 高速にrelationを作ってrelationを作る
#### 背景
1. Relation描画は非同期です
1. Relationを追加後、Relation描画開始前にデータを削除するとエラーが起きます
1. Undo/Redo時は一連の処理が終わるまでrelationのレンダリングをスキップしています

#### 手順
1. relationを作る
1. relationを作る
1. z, z, y, yを10回なるべく高速に繰り返す

### 高速にrelationを作ってmodificationを作る
#### 背景
1. Modificationの描画はRelation描画後に行います
1. Relation描画は非同期です
1. RelationにModificationを追加後、Modification描画開始前にデータを削除するとエラーが起きます
1. Undo/Redo時は一連の処理が終わるまでrelationのmodificationのレンダリングをスキップしています

#### 手順
1. relationを作る
1. modificationを足す
1. z, z, y, yを10回なるべく高速に繰り返す

### relationのあるspanを連続してサイズ変更
#### 背景
1. Relation描画は非同期です
1. Relation描画開始前にEntityを削除するとエラーが起きます
1. Undo/Redo時は一連の処理が終わるまでrelationのレンダリングをスキップしています

#### 手段
1. instance-relationモードにする
1. relationのあるspanを4回サイズ変更する
1. z4回,y４回を繰り返す

## 読み込み失敗メッセージ
### 背景
1. 読み込み失敗時のメッセージが素っ気なかった
1. 4.1.12から優しくなりました

### 手段
1. 存在しないファイルを読み込む
1. 赤いトーストが表示されること
1. `Could not load the target.`が表示されること

## namespase
### 背景
1. 4.1.11からannotations.jsonにnamespaceを書けるようになりました。
1. prefixが_baseだとhttpで始まらない全てのtypeに反映されます。
1. uriで指定した値とtypeが結合して、uriになります。
1. prefixが_http以外はprefixと一致した部分が置きかわります。

### 手段
1. ビューモードでprefix.jsonを開く `open http://localhost:8000/src/development.html?config=1_config.json&target=prefix.json&mode=view`
1. 最初のspanのtypeがpubannotation.orgへのリンクになっていること
1. 第二のspanのtypeがgoogleへのリンクになっていること
1. 第三のspanのtypeがabc.comへのリンクになっていること

### namespaceを更新しない
1. prefix.jsonを開く
1. ソースを表示する
1. namespace に id を追加していないこと

## multi tracks
### 正常系
#### 背景1

1. multi tracksでもannotation.textの位置は変わりません。
1. json validatorの導入時にannotation.textをtrack内から取ろうとするバグがありました。
1. 保存ボタンが有効になること
1. 編集して戻す
1. 保存ボタンが有効なままであること
1. 保存する
1. 保存ボタンが無効になること

#### 背景2
1. 一度alertを表示する実装にしました
1. 4.1.10でトースト表示に変更しました

#### 手順

1. multi_tracks.jsonが読み込めること
1. 読み込んだ時にトーストが表示されること
1. 文面は`track annotations have been merged to root annotations.`
1. relationにtrack idが表示されること

### 非multi tracks
#### 背景
1. 非multi tracksでもtrack idを表示しようとして、取得できずundefinedを表示していました。

#### 手順
1. 通常のjsonを読み込む(1_annotations.json)
1. トーストが表示されないこと
1. relationに`undefined`が表示されないこと(idとtypeを表示)

## リサイズするとGridを移動する

### 背景
1. 4.1.10の修正中に、リサイズしても、二段目より上のtypeが横に移動するだけで縦に移動しなくなりました。

### 手段
1. ウインドウをリサイズする
1. gridがspanに追従して移動すること

### 親spanを消したあともGridが移動する
#### 背景
1. gridの位置変更はspanの親子をたどって計算しています
1. 親spanを消した時に子から親の参照を消しを忘れるバグがありました
1. 親を持つspanは位置変更が掛からなくなっていました

#### 手順
1. spanを覆うspanを作る
1. 作ったspanを削除する
1. リサイズするとgridが移動すること

### Relationを選択してリサイズする
1. relation-editモードにする
1. Relationを選択
1. リサイズして選択したRelationを移動する
1. 矢印が小さくならないこと
1. ホバーしても、線が細くならないこと

## Block span

### 作る
1. instance-relationモードにする
1. 通常のspanを作る
1. typeをSentenceに変える
1. Block spanに変わる

### 表示
1. Block spanがピンク色のspanで表示されること
1. Block spanが改行されること（一語は改行しない）

### block spanに他のtypeをつけたら折り返しをやめる
#### 背景
block spanにSentence以外のtypeを作ると上手く表示できない。
1. gridはdivなので折り返せない。位置がズレる
1. block spanでなくなった時にgrid位置が再計算しないとズレたままになる
1. block spanにSentence以外のtypeをつけたら、通常spanになって正しい位置に表示されることを確認

#### 手順
1. 行を越えるspanを作る
1. 折り返さないこと
1. typeをSentenceに変える
1. Block spanに変わる
1. 折り返すこと
1. 他のtypeを追加する
1. 折り返しをやめること
1. 追加したtypeの高さがBlock Spanの真上であること
1. 追加したtypeの幅がBlock Spanと同じであること
1. 追加したtypeの左端がBlock Spanと同じであること
1. 色はピンクのままであること

### 編集
1. のびる
1. ちぢむ
1. コピーできる
1. 貼付けできる
1. 削除できる
1. typeを変えられる

### 選択
1. ctrl（Macの場合はCmd）を押してspanを複数選択できる
1. shiftを押してspanを範囲選択できる

## modificationのあるオブジェクトを削除
### 背景
1. modificationのあるオブジェクトを削除するとエラーが起きるバグがありました
1. renderModificationを抽出する際に、buttonStateHelperの渡し漏れです
1. 4.1.8の開発中に発生して修正しました

### 手段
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

#### 手段
1. spanを作る
1. 戻す

## Rockなannotationを開く
1. Multi tracks
http://pubannotation.org/docs/sourcedb/PMC/sourceid/1315279/divs/10/annotations.json
1. Relationがたくさん
http://pubannotation.org/projects/pubmed-enju-pas/docs/sourcedb/PubMed/sourceid/10022882/spans/536-710/annotations.json
1. Spanがたくさん
http://pubannotation.org/docs/sourcedb/PubMed/sourceid/10022882/spans.json

## typeの編集
### ドメイン/な文字列
#### 背景
1. typeにurlを指定した場合は短縮してラベルに表示します
1. typeが`http://pubmed.org/`のときにディレクトリ名を取得しようとして空文字を取得していた
1. ラベルが空だと正しくレンダリングできません
1. 4.1.8で対応しました

#### 手段
1. typeが`http://pubmed.org/`を含むannotation.jsonを開く(1_annotation.json)
1. typeの表示が`pubmed.org`になること

### ドメインがlocalhost
1. 既存のentityを選択する
1. typeを`http://localhost:8000/abc`に変更する
1. typeの表示がabcになること

### httpで始まるURLではない文字列
1. 既存のentityを選択する
1. typeを`httphoge`に変更する
1. typeの表示がhttphogeになること

## メッセージをtoastrで表示
### term-centricモードでのentity追加
#### 背景
1. term-centricモードではentityを追加しても反応がありません
1. 4.1.8で追加時にトースト表示することにしました

#### 手段
1. term-centricモードにする
1. 既存のspanを選択する
1. `E`キーを連打する
1. トーストメッセージが表示されること
1. 戻してやり直す
1. トーストメッセージが表示されないこと

### 保存時メッセージ
#### 背景
1. ステータスバーにメッセージを表示していました。
1. editorが大きいと隠れていた
1. トーストを使って表示します

#### 手段
1. annotationを保存する
1. 右上に`annotation saved`と緑色のトースト表示がされること
1. サーバを落とす
1. サーバにannotationを保存する
1. 右上に`could not save`と赤色のトースト表示がされること

## spanは必ずentityを持つ

### entityを自動作成
#### 背景
1. 4.1.8でEntityにつけるidのprefixを`E`から`T`に変えました。

#### 手段
1. instance-relationモードにする
1. spanを作成する
1. defaultのtypeのentityができること
1. entityのidが`T`で始まること

### entityが無いspanは削除する
#### 背景
1. entityを一つずつ消して行く場合は正常に動いていました
1. entityを複数選択してまとめて消してspanのentityがなくなったときに、spanが残るバグがありました。
1. 4.1.8で対応しました

#### 確認手順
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
