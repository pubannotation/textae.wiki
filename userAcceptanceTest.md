# 受け入れテスト

共通確認項目

-   ブラウザの開発ツールを起動して実行して、エラーが出ないこと

## Spanを伸ばす/縮めるたときに折り返さないこと

### 背景

1.  5.0.0の開発中に、Spanを伸ばす/縮めるロジックを変えました。
2.  Entityを消して作り直すのをやめ、モデル上のSpanのみを作り直しEntityのSpanへの参照を新しいSpanに変更するロジックに変更しました。
3.  画面上のSpan作成時に`textae-editor__span--wrap`（テキスト折り返し用のクラス）を一度追加していたロジックが露見しました。
4.  Entityを作り直したさいに、`textae-editor__span--wrap`を消していました。
5.  `textae-editor__span--wrap`追加判定ロジックを、blockスパンのときのみ追加するように修正しました。

### -- 手段 --

1.  Termモードにする
2.  Spanを作る
3.  Spanを伸ばす
4.  Spanに`textae-editor__span--wrap`CSSクラスが設定されないこと

## SpanにEntityが一つの時、EntityのTypeを変えても消えない

### 背景

1.  4.2.1で、SpanにEntityが一つの時、EntityのTypeを変えると消えました
2.  Entity変更時の処理順が古いEntity削除、新しいEntity追加でした
3.  Entityを削除して、Entityが0個になるとGridを削除します
4.  （Block Span選択時の上キー押下時に上レイヤーが選択可能か判定を簡単にするため）
5.  新しいEntityを追加する時に、Gridを追加します。
6.  Gridの配置を設定しないためGridが表示領域外にあり、Entityが消えたように見えます
7.  処理順を新しいEntity追加、古いEntity削除に変えて、Entity数が0にならないようにしました

#### -- 手段 --

1.  Relationがあるannotationを読み込む
2.  （devではeditor1、distでは1_annotations.jsonを読み込む）
3.  `T1.a.b`のTypeを変更
4.  表示されていること

## 左右キーで選択Entityを変更

### 通常

1.  Entityを選択する
2.  `左キー`を押す
3.  左隣のEntityが選択されること
4.  `右キー`を押す
5.  右隣のEntityが選択されること

### 左右キーで選択Entityを変更するときBlock Spanを飛ばす

1.  Block Spanの右隣のSpanのEntityを選択する
2.  `左キー`を押す
3.  左隣のEntityが選択されること
4.  Block Spanの左隣のSpanのEntityを選択する
5.  `右キー`を押す
6.  右隣のEntityが選択されること

## Block Span

### 作る

1.  Termモードにする
2.  通常のSpanを作る
3.  TypeをSentenceに変える
4.  Block Spanに変わる

### 表示

1.  Block Spanがピンク色のSpanで表示されること
2.  Block Spanが改行されること（一語は改行しない）

### 編集

1.  のびる
2.  ちぢむ
3.  コピーできる
4.  貼付けできる
5.  削除できる
6.  Typeを変えられる

### 選択

1.  ctrl（Macの場合はCmd）を押してSpanを複数選択できる
2.  shiftを押してSpanを範囲選択できる

## Block Spanの左に作ったEntityに左右キーで移動できる

### 背景

1.  4.2.1から発生
2.  左右キーで移動するEntityの順序をDOMの順序から取得します
3.  Gridを作るときは右のSpanのGridの前に挿入します
4.  Block SpanはGridが無いので、新規Gridの挿入に失敗し最後に追加していました
5.  4.4.2で修正
6.  すぐ右のSpanにGridがなかったときは次のSpanのGridを辿ります。

### -- 手段 --

1.  Block Spanを作る
2.  Block Spanのすぐ左に新しいSpanを作る
3.  新しく作ったSpanのEntityを選択する
4.  `右キー`を押す
5.  右隣のEntityが選択されること
6.  `左キー`を押す
7.  左隣のEntityが選択されること

## Block Spanを選択して、上下キーを押しても選択が切り替わらない

### 背景

1.  4.2.1の開発中
2.  selectionModel中ではBlock SpanのEntityも選択する
3.  選択EntityをselectionModelから取得したら、選択できていることになった
4.  選択EntityをDOMから取得することにした

### -- 手段 --

1.  Block Spanを選択する
2.  `上キー`を押す
3.  Block Spanが選択されたままであること
4.  Block Spanを選択する
5.  `下キー`を押す
6.  Block Spanが選択されたままであること

## Block Span

### Block Spanを通常のSpanに戻したら、Entityが表示されること

#### 背景

1.  4.2.1から発生
2.  上キーの移動可能チェックにGridのDOMの有無を使うことにした
3.  EntityがなくなったpaneとGridを消す
4.  EntityのTypeを変更時に、新しいEntityを作って、古いEntityを消す順に変更
5.  Entityの削除で、同じtitleのDOMの一つ目だけが取れていたため、通常Spanでは上手く動いた
6.  Block Spanは古いEntityがないため、新しいEntityを削除した
7.  処理順を、古いEntityを削除、新しいEntityを作成、EntityがなくなったpaneとGridを消すの3段階に変更して、対応

#### 手段

1.  Termモードにする
2.  通常のSpanを作る
3.  TypeをSentenceに変える
4.  Block Spanに変わる
5.  TypeをProteinに変える
6.  SpanにTypeとEntityが表示されること

### Block Spanに他のTypeをつけたら折り返しをやめる

#### 背景

Block SpanにSentence以外のTypeを作ると上手く表示できない。

1.  Gridはdivなので折り返せない。位置がズレる
2.  Block Spanでなくなった時にGrid位置が再計算しないとズレたままになる
3.  Block SpanにSentence以外のTypeをつけたら、通常Spanになって正しい位置に表示されることを確認

#### -- 手段 --

1.  行を越えるSpanを作る
2.  折り返さないこと
3.  TypeをSentenceに変える
4.  Block Spanに変わる
5.  折り返すこと
6.  他のTypeを追加する
7.  折り返しをやめること
8.  追加したTypeの高さがBlock Spanの真上であること
9.  追加したTypeの幅がBlock Spanと同じであること
10. 追加したTypeの左端がBlock Spanと同じであること
11. 色はピンクのままであること

## Relationの曲率設定にEntityの位置が必要

### 背景

1.  Relationの移動時にRelationのカーブの曲率を修正しています
2.  RelationのカーブはEntityの位置から決めます
3.  Relation描画開始前にEntityを削除するとエラーが起きます
4.  Undo/Redo時は一連の処理が終わるまでRelationのレンダリングをスキップしています
5.  Entityの位置はキャッシュしたGridの位置から求めています
6.  5.0.0の開発中、spanの移動時にGridの位置をキャッシュから削除したら、キャッシュ削除とリレーション移動が入れ違い、Gridの位置が取れずにエラーが発生しました

### -- 手段 --

1.  Termモードにする
2.  RelationのあるSpanを4回サイズ変更する
3.  z4回,y４回を繰り返す

## 対象Denotationの削除に連動してAttributeが消えること

### Attributeを持つSpanを消したら、Attributeも消えること

#### 背景

1.  5.0.0の開発中に、Spanを消しても、そのEntityのAttributeがデータ上から消えずのこることがありました。

#### -- 手段 --

1.  Termモードにする
2.  Spanを作る
3.  Entityを2つ作る
4.  Attributeを追加する
5.  Spanを削除する
6.  新しいSpanを作る。Attributeが勝手につかないこと

### Attributeを持つEntityを消したら、Attributeも消えること

#### 背景

1.  5.0.0の開発中に、Entityを消しても、そのAttributeが画面上から消えずのこることがありました。

#### -- 手段 --

1.  Termモードにする
2.  Spanを作る
3.  Entityを2つ作る
4.  Attributeを追加する
5.  先頭のEntityを選択する
6.  削除する
7.  Attributeが削除されること。EntityをホバーしてもAttributeが表示されないこと

## Rockなannotationを開く

### 一般的な

1.  Multi tracks（レンダリングに時間がかかる） <http://pubannotation.org/docs/sourcedb/PMC/sourceid/1315279/divs/10/annotations.json>
2.  行がたくさん(不正データあり) <http://pubannotation.org/projects/BLAH2015_Annotations_test_5/docs/sourcedb/PMC/sourceid/4300004/divs/16/annotations.json>
3.  cross Spanがたくさん <http://pubannotation.org/projects/BLAH2015_Annotations_test_5/docs/sourcedb/PMC/sourceid/4300004/divs/1/annotations.json>
4.  Spanがたくさん <http://pubannotation.org/projects/genia-medco-coref/docs/sourcedb/PubMed/sourceid/10022882/annotations.json>

## ステータスバーの表示

### 特定のURLからannotationsファイルを読み込んだときにステータスバーにファイルの絶対パスが表示されること

#### 背景

1.  5.0.0の開発中にステータスバーにパスが表示されないURLを発見しました。

#### 手段

1.  日本語text(ChromeとSafariでステータスバーの表示がおかしい) <http://pubannotation.org/projects/%E6%96%B0%E7%9D%80%E8%AB%96%E6%96%87%E3%83%AC%E3%83%93%E3%83%A5%E3%83%BC/docs/sourcedb/FirstAuthor/sourceid/10005/divs/0/annotations.json>

### annotationsファイルをURLで読み込んだとき

1.  絶対URLパスで読み込んだとき、ファイルの絶対パスが表示されること（editor0）
2.  絶対URLパスで読み込んだとき、リンクが開けること（editor0）
3.  相対URLパスで読み込んだとき、ファイルの絶対パスが表示されること（editor1）
4.  相対URLパスで読み込んだとき、リンクが開けること（editor1）

### annotationsファイルをローカルファイルから読み込んだとき

1.  annotationsファイルのファイル名と`(local file)`が表示されること

### annotationsをinlineで指定したとき

1.  inlineでannotationsファイルを読み込んだ場合は`inline`が表示されること（editor5）

## 手動Replicate時に元SpanのTypeのAttributeをコピーすること

### 背景

1.  5.0.0.でAttributeを追加しました。Replicateの対象にしました。

### -- 手段 --

1.  Termモードにする
2.  文字列`suppressor`のSpanにTypeを作る
3.  Attributeを追加する
4.  上記Spanだけを選択する
5.  `Replicate Span annotation [R]`ボタンを押下する
6.  レプリカが作られること
7.  レプリカに、選択していたSpanのTypeのAttributeが作られること

## inlineで連続した空白を含むannotationを開けること

### 背景

-   inlineのannotationのtextに、連続した空白が含まれていた場合、埋め込んだ時点で、１つの空白にまとめられていた
-   annotationのtexteに、連続した空白が含まれていた場合、エディタ上に表示する文字列ので、１つの空白にまとめられていた
-   `textae-editor`クラスと、`textae-editor__body__text-box__paragraph-margin`クラスに、`white-space: pre`スタイルを指定が必要
-   v4.5.7で対応

### -- 手段 --

1.  editor8を開く
2.  `stomach`のSpanがズレていないこと

## Simpleモード

### 動作確認

1.  編集モードで開く
2.  Simpleボタンをおして、Simpleモードに切り替える
3.  SettingダイアログのTypeGapの背景色がグレーになり変更できないこと
4.  エディタ上にInstanceが表示されないこと
5.  エディタ上にAttributeが表示されること
6.  エディタ上にRelationが表示されないこと

## オートコンプリートで検索結果を編集したら、ラベルではなくidを表示する

### Entity

1.  Termモードにする
2.  Entityを選択する
3.  `Change Label[W]`ボタンを押す
4.  既存のidを消す
5.  `par`を入力
6.  候補に`parent@http://dbpedia.org/ontology/parent`が表示されること
7.  `parent@http://dbpedia.org/ontology/parent`を選択する
8.  labelが`parent`になること
9.  idが`http://dbpedia.org/ontology/parent`になること
10. `OK`ボタンを押す
11. Entityのラベルが`parent`になること
12. `Change Label[W]`ボタンを押す
13. 既存のidに1を追加する
14. `OK`ボタンを押す
15. Entityのラベルが`parent1`になること

### Relation

1.  Relationモードにする
2.  Relationを選択する
3.  `Change Label[W]`ボタンを押す
4.  既存のidを消す
5.  `par`を入力
6.  候補に`parent@http://dbpedia.org/ontology/parent`が表示されること
7.  `parent@http://dbpedia.org/ontology/parent`を選択する
8.  labelが`parent`になること
9.  idが`http://dbpedia.org/ontology/parent`になること
10. `OK`ボタンを押す
11. RelationのラベルがRelation IDと`http://dbpedia.org/ontology/parent`になること
12. `Change Label[W]`ボタンを押す
13. 既存のidの末尾を1文字消す
14. `OK`ボタンを押す
15. RelationのラベルがRelation IDと`http://dbpedia.org/ontology/paren`になること
