# 受け入れテスト

共通確認項目

-   ブラウザの開発ツールを起動して実行して、エラーが出ないこと

## Modification付きのSpanを伸ばす/縮める

### 背景

1.  5.0.0の開発中まで気づかなかった

### -- 手段 --

1.  Termモードにする
2.  Spanを作る
3.  Modificationを追加する
4.  Modification付きのSpanを伸ばす
5.  Modificationが消えないこと
6.  Modificationが消えないこと
7.  Modification付きのSpanを縮める
8.  Modificationが消えないこと

## Attributeを持つSpanを消す

### Attributeを持つSpanを消して戻したら、Attributeが表示されること

#### 背景

1.  5.0.0の開発中に、Spanを消して戻したときに、元あったAttributeが表示されないことがありました。

#### -- 手段 --

1.  Termモードにする
2.  Spanを作る
3.  Attributeを追加する
4.  Spanを削除する
5.  戻す
6.  Attributeが表示されること

### Attributeを持つSpanを消したら、Attributeも消えること

#### 背景

1.  5.0.0の開発中に、Spanを消しても、そのEntityのAttributeがデータ上から消えずのこることがありました。

#### -- 手段 --

1.  Termモードにする
2.  Spanを作る
3.  Entityを2つ作る
4.  Attributeを追加する
5.  Spanを削除する
6.  Attributeが削除されること。保存したデータからAttributeが消えていること

## Attributeを持つEntityを消す

### Attributeを持つEntityを消して戻したら、Attributeが表示されること

#### 背景

1.  5.0.0の開発中に、Entityを消して戻したときに、元あったAttributeが表示されないことがありました。

#### -- 手段 --

1.  Termモードにする
2.  Spanを作る
3.  Typeの異なるEntityを追加する
4.  どちらかのEntityにAttributeを追加する
5.  Attributeを持つEntityを削除する
6.  戻す
7.  Attributeが表示されること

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

## Attribute付きのSpanを伸ばす/縮める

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

## 選択中に削除すると右の要素を選択する

### Attributeの表示が消えないこと

#### 背景

1.  5.0.0の開発中にAttributeのあるSpanを伸ばしたり縮めたりすると、Attributeが消えることがありました。

#### -- 手段 --

1.  Termモードにする
2.  Spanを作る
3.  Attributeを追加する
4.  Attribute付きのSpanを伸ばす/縮める
5.  Attributeが消えないこと

## 選択中に削除すると右の要素を選択する

## inlineで連続した空白を含むannotationを開けること

### 背景

-   inlineのannotationのtextに、連続した空白が含まれていた場合、埋め込んだ時点で、１つの空白にまとめられていた
-   annotationのtexteに、連続した空白が含まれていた場合、エディタ上に表示する文字列ので、１つの空白にまとめられていた
-   `textae-editor`クラスと、`textae-editor__body__text-box__paragraph-margin`クラスに、`white-space: pre`スタイルを指定が必要
-   v4.5.7で対応

### -- 手段 --

1.  editor8を開く
2.  `stomach`のSpanがズレていないこと

## Rockなannotationを開く

### 一般的な

1.  idにコロンを含む <http://pubannotation.org/projects/%E6%96%B0%E7%9D%80%E8%AB%96%E6%96%87%E3%83%AC%E3%83%93%E3%83%A5%E3%83%BC/docs/sourcedb/FirstAuthor/sourceid/10005/divs/0/annotations.json>
2.  行がたくさん(不正データあり) <http://pubannotation.org/projects/BLAH2015_Annotations_test_5/docs/sourcedb/PMC/sourceid/4300004/divs/16/annotations.json>
3.  cross Spanがたくさん <http://pubannotation.org/projects/BLAH2015_Annotations_test_5/docs/sourcedb/PMC/sourceid/4300004/divs/1/annotations.json>
4.  Multi tracks（よく行がズレる。行の高さ調整アイコンをクリックすると正しい表示になる） <http://pubannotation.org/docs/sourcedb/PMC/sourceid/1315279/divs/10/annotations.json>
5.  Spanがたくさん <http://pubannotation.org/projects/genia-medco-coref/docs/sourcedb/PubMed/sourceid/10022882/annotations.json>

## 最後のSpanを耳をひっぱて縮めて消す

### 背景

1.  4.4.1 の開発中
2.  Spanを耳をひっぱて縮めたときに、右のSpanを選択する機能を追加
3.  最後のSpanは右にSpanがいない。しかし選択しようとしてエラーを起こした

### -- 手段 --

1.  一番最後のSpanを耳をひっぱって縮めて消す
2.  エラーが起きないこと

## 初期表示されたSpanをのばす/縮めるて戻す

### 背景

1.  v5.0.0の開発中に、初期表示されたSpanをのばす/縮めるて戻したときにエラーが起きました。

### -- 手段 --

1.  初期表示されたSpanをのばす
2.  戻す
3.  初期表示されたSpanを縮める
4.  戻す

## Spanの編集制限

### 背景

1.  v4.4.0から、Spanの端からSpanの内側へテキストを選択した時に、Spanを縮める

### 子を親の外までのばす

1.  子を親の外までのばす
2.  テキストの選択が解除されること

### 子を選択して親の外までのばす

1.  子を選択する
2.  子を親の外までのばす
3.  alertが表示されること
4.  テキストの選択が解除されること

### 親を子をかぶってちぢめる

1.  子が複数単語の親子Spanを作る
2.  選択を解除する
3.  親を子の単語の途中まで縮める
4.  文字列として選択できないこと

### 親を選択して、子をかぶってちぢめる

1.  子が複数単語の親子Spanを作る
2.  親を選択する
3.  親を子の単語の途中まで縮める
4.  alertが表示されること

### 重複したSpanは作れない

1.  Spanになっている単語をマウスオーバーで選択する
2.  Spanを削除すること

## Relation付きのSpanを伸ばす/縮める

1.  Termモードにする
2.  Relation付きのSpanを伸ばす/縮める
3.  Relationが選択されないこと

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

### Span

1.  Spanを選択する
2.  Spanを削除する
3.  右のSpanが選択されること

### Entity label

1.  Entity labelを選択する
2.  Entity labelを削除する
3.  右のEntity labelが選択されること

### Entity

1.  Entityを選択する
2.  Entityを削除する
3.  右のEntityが選択されること

### Relationは選択解除

1.  Relationを選択する
2.  Relationを削除する
3.  選択解除されること

### Spanを縮めて消した時に、次のSpanを選択

#### 背景

1.  4.4.1で対応
2.  ボタンか`d`キーでSpanを削除した時は、右のSpanを選択していたが、Spanを縮めて削除した時は選択していなかった

#### Boundary Detection有効時

##### Spanの耳をひっぱてちぢめる

1.  Termモードにする
2.  `Boundary Detection`ボタンを押下状態にする
3.  Spanを選択せずに右から縮めてSpanを消す
4.  右のSpanが選択されること
5.  Spanを選択せずに左から縮めてSpanを消す
6.  右のSpanが選択されること
7.  Spanを選択して右から縮めてSpanを消す
8.  右のSpanが選択されること
9.  Spanを選択して左から縮めてSpanを消す
10. 右のSpanが選択されること

#### Boundary Detection無効時

##### Spanの耳をひっぱてちぢめる

1.  Termモードにする
2.  `Boundary Detection`ボタンを押上状態にする
3.  Spanを選択せずに右から縮めてSpanを消す
4.  右のSpanが選択されること
5.  Spanを選択せずに左から縮めてSpanを消す
6.  右のSpanが選択されること
7.  Spanを選択して右から縮めてSpanを消す
8.  右のSpanが選択されること
9.  Spanを選択して左から縮めてSpanを消す
10. 右のSpanが選択されること

## ステータスバーの表示

### annotationsファイルをURLで読み込んだとき

1.  絶対URLパスで読み込んだとき、ファイルの絶対パスが表示されること（editor0）
2.  絶対URLパスで読み込んだとき、リンクが開けること（editor0）
3.  相対URLパスで読み込んだとき、ファイルの絶対パスが表示されること（editor1）
4.  相対URLパスで読み込んだとき、リンクが開けること（editor1）

### annotationsファイルをローカルファイルから読み込んだとき

1.  annotationsファイルのファイル名と`(local file)`が表示されること

### annotationsをinlineで指定したとき

1.  inlineでannotationsファイルを読み込んだ場合は`inline`が表示されること（editor5）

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

## 親子Span編集

### 親子Spanを作る

#### 背景

1.  5.0.0の開発中にAttributeを含めたGridの位置計算が上手く行かず、Gridが重なりあうことがありました。

#### -- 手段 --

1.  Termモードにする
2.  Spanを作る
3.  親Spanを作る
4.  Gridが重なりあわないこと
5.  Simpleモードにする
6.  Gridが重なりあわないこと

### Typeを２つ持つSpanに親を作る

#### 背景

1.  Gridの高さを子のSpanのTypeにかぶらないように上にずらしています

#### -- 手段 --

1.  Typeを二つ持つSpanに親を作る
2.  親のTypeが二つのTypeの上に表示されること

### 入れ子Spanを編集

1.  子のSpanを親の範囲内でのばす
2.  親のSpanを子にかぶらないようにちぢめる
3.  戻す

### 同じサイズに

1.  親を子と同じサイズに縮める
2.  消える

### 選択したSpanをのばす、ちぢめる

1.  親のSpanを選択
2.  子の上からのばす
3.  子のSpanを選択
4.  親の範囲外からちぢめる
5.  戻す

### 親子Spanを入れ替える

1.  親Spanと子Spanの片側をあわせる
2.  親Spanの合っていない側を子Spanの内側に寄せる
3.  親と子のTypeの位置が入れ替わること
