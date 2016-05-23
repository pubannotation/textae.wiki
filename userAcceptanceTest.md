# 受け入れテスト

共通確認項目

- ブラウザの開発ツールを起動して実行して、エラーが出ないこと

## configのlabel属性

### 背景

1. 4.3.0からconfigにlabelを設定できるようになりました

### -- 手段 --

1. config入りannotationを指定してエディタをひらく(1_annotations.json)
2. Entityを選択する
3. `w`キーを押して、typeを`http://www.yahoo.co.jp`に変更します
4. typeの表示が`Regulation`になること
5. Vアイコンを押してReadonly-Termモードに切り替える
6. typeのラベルがリンクになること
7. リンクをクリックすると`http://www.yahoo.co.jp`が開くこと

## namespace

### 背景

1. 4.1.11からannotations.jsonにnamespaceを書けるようになりました。
2. prefixが_baseだとhttpで始まらない全てのtypeに反映されます。
3. uriで指定した値とtypeが結合して、uriになります。
4. prefixが_http以外はprefixと一致した部分が置きかわります。

### -- 手段 --

1. Readonlyモードでprefix.jsonを開く `open http://localhost:8000/dev/development.html?config=1_config.json⌖=prefix.json&mode=View`
2. 最初のSpanのtypeがpubannotation.orgへのリンクになっていること
3. 第二のSpanのtypeが「googleでproteinを検索した結果画面」へのリンクになっていること
4. 第三のSpanのtypeがabc.comへのリンクになっていること(abc.comを開くとabc.go.comへ自動的に遷移します)

### namespaceを更新しない

1. prefix.jsonを開く
2. ソースを表示する
3. namespace に id を追加していないこと

## editorを選択して、editor外をクリックすると、editorが選択解除される

1. フォーカスされない要素をclickしても、エディタを選択解除していませんでした
2. 4.4.2からエディタ外をclick時に、エディタを選択解除します

### -- 手段 --

1. エディタをクリックする
2. エディタが選択されていること（背景色がベージュ）
3. 一番上のinputの横の`Wellcome!`をクリックする
4. エディタが選択解除されること（背景色が白）
5. コントロールバーの`View Mode`アイコンが無効であること
6. コントロールバーの`Term Edit Mode`アイコンが無効であること
7. コントロールバーの`Relation Edit Mode`アイコンが無効であること
8. コントロールバーの`Simple View`アイコンが無効であること
9. コントロールバーの`Setting`アイコンが無効であること

## editorを選択して、editor外inputをクリックすると、editorが選択解除される

1. 4.4.0からエディタのfocus out時に、エディタを選択解除します

### -- 手段 --

1. エディタをクリックする
2. エディタが選択されていること（背景色がベージュ）
3. 一番上のinputをクリックする
4. エディタが選択解除されること（背景色が白）
5. コントロールバーの`View Mode`アイコンが無効であること
6. コントロールバーの`Term Edit Mode`アイコンが無効であること
7. コントロールバーの`Relation Edit Mode`アイコンが無効であること
8. コントロールバーの`Simple View`アイコンが無効であること
9. コントロールバーの`Setting`アイコンが無効であること

### パレットを開いて、エディタを選択解除するとパレットが閉じる

1. エディタをクリックする
2. エディタが選択されていること（背景色がベージュ）
3. Termモードにする
4. Entityを選択する
5. `Select Label [Q]`ボタンをクリックする
6. パレットがボタンの近くに開くこと
7. 一番上のinputをクリックする
8. エディタが選択解除されること（背景色が白）
9. パレットが閉じること

## エディタの下の要素をクリックできる

### 背景

1. テキストの余白が上に大きく、下は少ないようにみせています
2. 実際のテキストはパラグラフの中央にあります
3. エディタの下に透明のパラグラフがはみ出しています
4. はみ出たパラグラフの下の要素がクリックできません
5. 4.4.0でエディタの`over-flow`スタイルに`hidden`属性を設定。はみ出たパラグラフを非表示にしました

### -- 手段 --

1. エディタ1の下のinputをクリックする
2. inputにフォーカスがうつること
3. inputに文字が入力できること

## 下キーでSpanとEntityの選択を切り替える

### Safari対応

#### 背景

- SafariにはElement.prototype.closestがない。エラーが起きていた
- 4.3.0でpolyfillを入れて対応

#### 手段

1. Spanを選択
2. 上キーでEntityを選択
3. 下キーでSpanを選択

## Block Span

### Block Spanを通常のSpanに戻したら、Entityが表示されること

#### 背景

1. 4.2.1から発生
2. 上キーの移動可能チェックにGridのDOMの有無を使うことにした
3. EntityがなくなったpaneとGridを消す
4. Entityのtypeを変更時に、新しいEntityを作って、古いEntityを消す順に変更
5. Entityの削除で、同じtitleのDOMの一つ目だけが取れていたため、通常Spanでは上手く動いた
6. Block Spanは古いEntityがないため、新しいEntityを削除した
7. 処理順を、古いEntityを削除、新しいEntityを作成、EntityがなくなったpaneとGridを消すの3段階に変更して、対応

#### 手段

1. Termモードにする
2. 通常のSpanを作る
3. typeをSentenceに変える
4. Block Spanに変わる
5. typeをProteinに変える
6. SpanにtypeとEntityが表示されること

### Block Spanに他のtypeをつけたら折り返しをやめる

#### 背景

Block SpanにSentence以外のtypeを作ると上手く表示できない。

1. Gridはdivなので折り返せない。位置がズレる
2. Block Spanでなくなった時にGrid位置が再計算しないとズレたままになる
3. Block SpanにSentence以外のtypeをつけたら、通常Spanになって正しい位置に表示されることを確認

#### -- 手段 --

1. 行を越えるSpanを作る
2. 折り返さないこと
3. typeをSentenceに変える
4. Block Spanに変わる
5. 折り返すこと
6. 他のtypeを追加する
7. 折り返しをやめること
8. 追加したtypeの高さがBlock Spanの真上であること
9. 追加したtypeの幅がBlock Spanと同じであること
10. 追加したtypeの左端がBlock Spanと同じであること
11. 色はピンクのままであること

## オートコンプリートで検索するときにラベルをクリアする

### Entity

1. Termモードにする
2. Entityを選択する
3. `Change Label[W]`ボタンを押す
4. 既存のidを消す
5. `pa`を入力
6. 候補に`parent@http://dbpedia.org/ontology/parent`と`productionCompany@http://dbpedia.org/ontology/productionCompany`が表示されること
7. `parent@http://dbpedia.org/ontology/parent`を選択する
8. labelが`parent`になること
9. idが`http://dbpedia.org/ontology/parent`になること
10. `OK`ボタンを押す
11. Entityのラベルが`parent`になること
12. `Change Label[W]`ボタンを押す
13. 既存のidに1を追加する
14. `OK`ボタンを押す
15. Entityのラベルが`parent1`になること

### Relation

1. Termモードにする
2. Relationを選択する
3. `Change Label[W]`ボタンを押す
4. 既存のidを消す
5. `pa`を入力
6. 候補に`parent@http://dbpedia.org/ontology/parent`と`productionCompany@http://dbpedia.org/ontology/productionCompany`が表示されること
7. `parent@http://dbpedia.org/ontology/parent`を選択する
8. labelが`parent`になること
9. idが`http://dbpedia.org/ontology/parent`になること
10. `OK`ボタンを押す
11. RelationのラベルがRelation IDと`http://dbpedia.org/ontology/parent`になること
12. `Change Label[W]`ボタンを押す
13. 既存のidの末尾を1文字消す
14. `OK`ボタンを押す
15. RelationのラベルがRelation IDと`http://dbpedia.org/ontology/paren`になること

## type編集をannotationファイルに保存

### Entity

1. Termモードにする
2. Entityを選択する
3. `Change Label[W]`ボタンを押す
4. 既存のidを消す
5. `pr`を入力
6. `productionCompany@http://dbpedia.org/ontology/productionCompany`を選択
7. `Upload [U]`ボタンを押す
8. `Click to see the json source in a new window.`をクリック
9. `config.Entity types`に`{"id":"http://dbpedia.org/ontology/productionCompany","label":"productionCompany"}`が含まれていること

### Relation

1. Relationモードにする
2. Relationを選択する
3. `Change Label[W]`ボタンを押す
4. 既存のidを消す
5. `pr`を入力
6. `productionCompany@http://dbpedia.org/ontology/productionCompany`を選択
7. `Upload [U]`ボタンを押す
8. `Click to see the json source in a new window.`をクリック
9. `config.Relation types`に`{"id":"http://dbpedia.org/ontology/productionCompany","label":"productionCompany"}`が含まれていること

## Block Spanを選択して、上下キーを押しても選択が切り替わらない

### 背景

1. 4.2.1の開発中
2. selectionModel中ではBlock SpanのEntityも選択する
3. 選択EntityをselectionModelから取得したら、選択できていることになった
4. 選択EntityをDOMから取得することにした

### 手段

1. Block Spanを選択する
2. `上キー`を押す
3. Block Spanが選択されたままであること
4. Block Spanを選択する
5. `下キー`を押す
6. Block Spanが選択されたままであること

## Spanを選択して削除

### 背景

1. 4.2.1の開発中に、Span削除時にunfocusするためのdomが取得できずにエラーが起きました

### -- 手段 --

1. Spanを選択する
2. `Dキー`を押す
3. 選択したSpanが削除されること
4. Spanを選択する
5. `Deleteボタン`（ゴミ箱アイコン）を押す
6. 選択したSpanが削除されること

## EntityとRelationを同時に選択した時のtype編集はRelationのtypeを表示

### 背景

1. selectionModelはidだけを保持しています
2. idは外部（anntation.js）から指定されることがあります
3. idだけでは何を選択しているかわかりません
4. selectionModelはEntityとRelationに分かれています
5. 編集モードに応じて参照するselectionModelを切り替えます

### -- 手段 --

1. Relationモードにする
2. Entityを選択する
3. Ctrlを押しながらRelationを選択する
4. typeを編集する
5. Relationの元の文字列が表示されること

## Block Spanの左に作ったEntityに左右キーで移動できる

### 背景

1. 4.2.1から発生
2. 左右キーで移動するEntityの順序をDOMの順序から取得します
3. Gridを作るときは右のspanのGridの前に挿入します
4. Block SpanはGridが無いので、新規Gridの挿入に失敗し最後に追加していました
5. 4.4.2で修正
6. すぐ右のSpanにGridがなかったときは次のSpanのGridを辿ります。

### 手段

1. Block Spanを作る
2. Block Spanのすぐ左に新しいSpanを作る
3. 新しく作ったSpanのEntityを選択する
4. `右キー`を押す
5. 右隣のEntityが選択されること
6. `左キー`を押す
7. 左隣のEntityが選択されること

## 左右キーで選択Entityを変更

### 通常

1. Entityを選択する
2. `左キー`を押す
3. 左隣のEntityが選択されること
4. `右キー`を押す
5. 右隣のEntityが選択されること

### 左右キーで選択Entityを変更するときBlock Spanを飛ばす

1. Block Spanの右隣のSpanのEntityを選択する
2. `左キー`を押す
3. 左隣のEntityが選択されること
4. Block Spanの左隣のSpanのEntityを選択する
5. `右キー`を押す
6. 右隣のEntityが選択されること

## SpanのEntityを同じものに変更してもEntityが消えない

### 背景

1. 4.2.2でSpanのEntityを同じものに変えると消えました
2. typeを同じものに変更した場合は、実行しません

### -- 手段 --

1. Entityを一つ選択する
2. `w`キーを押す
3. 変更せずに`OK`ボタンを押す
4. Entityが消えないこと

## SpanにEntityが一つの時、Entityのtypeを変えても消えない

### 背景

1. 4.2.1で、SpanにEntityが一つの時、Entityのtypeを変えると消えました
2. Entity変更時の処理順が古いEntity削除、新しいEntity追加でした
3. Entityを削除して、Entityが0個になるとGridを削除します
4. （Block Span選択時の上キー押下時に上レイヤーが選択可能か判定を簡単にするため）
5. 新しいEntityを追加する時に、Gridを追加します。
6. Gridの配置を設定しないためGridが表示領域外にあり、Entityが消えたように見えます
7. 処理順を新しいEntity追加、古いEntity削除に変えて、Entity数が0にならないようにしました

#### -- 手段 --

1. Relationがあるannotationを読み込む
2. （devではeditor1、distでは1_annotations.jsonを読み込む）
3. `T1.a.b`のtypeを変更
4. 表示されていること
