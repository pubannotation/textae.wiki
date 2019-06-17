# 受け入れテスト

共通確認項目

-   ブラウザの開発ツールを起動して実行して、エラーが出ないこと

## WindowsのChromeまたはEdgeで最大化ボタンを押した時にGridの位置がズレる

### 背景

- 4.4.3で発見
- リサイズに合わせてGridが移動したあとにSpanが移動しているようにみえる
- リサイズ時のGridの移動を二回行うことで解消
- 本当はキューとかで管理して、最後のGrid移動の後に一回だけ追加したい

### -- 手段 --

- development.htmlを編集してeditorを一つにする
- <http://pubannotation.org/projects/ICD10/docs/sourcedb/PubMed/sourceid/10024669/annotations.json> を開く
- 最大化ボタンを何度か押す
- GridとSpanの位置がずれないこと

## Attribute付きのSpanを伸ばす/縮める

### 画面上のAttributeが増えないこと

#### 背景

1.  5.0.0の開発中にAttributeのあるSpanを伸ばしたり縮めると、画面上のAttributeが増えることがありました。
1.  Entityの場合は既にDOMがある場合に二重に描かないチェックを指定していました。
1.  Attributeでは同様のチェックが抜けていました。

#### -- 手段 --

1.  Termモードにする
2.  Spanを作る
3.  Attributeを追加する
4.  Attribute付きのSpanを伸ばす
5.  画面上のAttributeの数が増えないこと
6.  Attribute付きのSpanを縮める
7.  画面上のAttributeの数が増えないこと

### 戻したときにAttributeの表示が消えないこと

#### 背景

1.  5.0.0の開発中に新規追加したAttributeのあるSpanを伸ばしたり縮めたあとに戻すと、Attributeが消えることがありました。

#### -- 手段 --

1.  Termモードにする
2.  Spanを作る
3.  Attributeを追加する
4.  Attribute付きのSpanを伸ばす
5.  戻す
6.  Attributeが消えないこと
7.  Attribute付きのSpanを縮める
8.  戻す
9.  Attributeが消えないこと

## オートコンプリートで検索結果を編集したら、Value欄にラベルではなくidを表示する

### Entity

1.  Termモードにする
2.  Entityを選択する
3.  `Change Label[W]`ボタンを押す
4.  既存のValueを消す
5.  `par`を入力
6.  候補に`parent@http://dbpedia.org/ontology/parent`が表示されること
7.  `parent@http://dbpedia.org/ontology/parent`を選択する
8.  Valueの右に`parent`が表示されること
9.  Valueが`http://dbpedia.org/ontology/parent`になること
10. `OK`ボタンを押す
11. Entityのラベルが`parent`になること
12. `Change Label[W]`ボタンを押す
13. 既存のValueに1を追加する
14. `OK`ボタンを押す
15. Entityのラベルが`parent1`になること

### Relation

1.  Relationモードにする
2.  Relationを選択する
3.  `Change Label[W]`ボタンを押す
4.  既存のValueを消す
5.  `par`を入力
6.  候補に`parent@http://dbpedia.org/ontology/parent`が表示されること
7.  `parent@http://dbpedia.org/ontology/parent`を選択する
8.  Valueの右に`parent`が表示されること
9.  Valueが`http://dbpedia.org/ontology/parent`になること
10. `OK`ボタンを押す
11. RelationのラベルがRelation IDと`http://dbpedia.org/ontology/parent`になること
12. `Change Label[W]`ボタンを押す
13. 既存のValueの末尾を1文字消す
14. `OK`ボタンを押す
15. RelationのラベルがRelation IDと`http://dbpedia.org/ontology/paren`になること

## Simpleモード

### 動作確認

1.  Simpleモードにする
2.  SettingダイアログのTypeGapの背景色がグレーになり変更できないこと
3.  エディタ上にInstanceが表示されないこと
4.  エディタ上にAttributeが表示されること
5.  エディタ上にRelationが表示されないこと

### 上のTypeにAttributeがあるときにAttributeが下のTypeの背後に隠れないこと

#### 背景

1.  5.0.0からAttributeを追加しました
2.  最下段以外のTypeの高さを決定するロジックからAttributeの高さを抜きました
3.  Simpleモードでは意図したようには表示されませんでした

#### -- 手段 --

1.  Termモードにする
2.  Spanを作る
3.  Typeを2つ以上作る
4.  最下段以外のTypeにAttributeを追加する
5.  Simpleモードでにする
6.  最下段以外のTypeのAttributeが、その下のTypeの背後に隠れないこと

## SpanのEntityが一つの時、EntityのTypeを変えてもEntityが消えない

### 背景

1.  4.2.1で、SpanにEntityが一つの時、EntityのTypeを変えると消えました
2.  Entity変更時の処理順が古いEntity削除、新しいEntity追加でした
3.  Entityを削除して、Entityが0個になるとGridを削除します
4.  （Block Span選択時の上キー押下時に上レイヤーが選択可能か判定を簡単にするため）
5.  新しいEntityを追加する時に、Gridを追加します。
6.  Gridの位置を設定しないためGridが表示領域外にあり、Entityが消えたように見えます
7.  処理順を新しいEntity追加、古いEntity削除に変え、Entity数が0にならないようにしました

#### -- 手段 --

1.  Relationがあるannotationを読み込む
2.  （devではeditor1、distでは1_annotations.jsonを読み込む）
3.  `T1.a.b`のTypeを変更
4.  表示されていること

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
