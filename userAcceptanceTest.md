# 受け入れテスト
共通確認項目
- ブラウザの開発ツールを起動して実行して、エラーが出ないこと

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
3. Entityを削除して、Entityが0個になるとgridを削除します
4. （Block Span選択時の上キー押下時に上レイヤーが選択可能か判定を簡単にするため）
5. 新しいEntityを追加する時に、gridを追加します。
6. gridの配置を設定しないためgridが表示領域外にあり、Entityが消えたように見えます
7. 処理順を新しいEntity追加、古いEntity削除に変えて、Entity数が0にならないようにしました

#### -- 手段 --
1. Relationがあるannotationを読み込む
2. （devではeditor1、distでは1_annotations.jsonを読み込む）
3. `T1.a.b`のtypeを変更
4. 表示されていること

## コピー&ペースト
- 選択してコピーする
  1. Span
  2. type
  3. Entity

- 貼付ける
  1. 選択したSpanの全てのEntityが張り付く
  2. 選択したtypeの全てのEntityが張り付く
  3. 選択したEntityが全て張り付く
  4. Relation、Modificationはコピーされない

## `F`と`M`キーでの切り替え
### Fキー
1.
- Relationがなく同一typeのEntityを複数もつSpanがないannotationを読み込む

  （devではeditor2、distでは2_annotations.jsonを読み込む）

- Fキーを押す
- Simpleモードのままであること
- Simpleボタンを押す
- Termモードになること
- Fキーを押す
- Relationモードになること
- Fキーを押す
- simpleモードになること

### Mキー
1. Relationがなく同一typeのEntityを複数もつSpanがないannotationを読み込む
2. （devではeditor2、distでは2_annotations.jsonを読み込む）
3. Mキーを押す
4. Simpleモードのままであること
5. Simpleボタンを押す
6. Termモードになること
7. Mキーを押す
8. Relationモードになること
9. Mキーを押す
10. simpleモードになること

## 行の高さのスタイル指定
### 他のdivに影響を与えない
#### 背景
1. `text-editor`に`line-height`を指定すると`text-editor__Entity-pane`に継承されます
2. `text-editor`の`line-height`を48px以上にするとSpanを覆います
3. Spanが選択できません
4. 4.1.13で`text-editor__Entity-pane`の`line-height`の初期値を`normal`にしました。

#### -- 手段 --
1. editor2に新しいEntityを追加する
2. Termモードに切り替える
3. Spanを選択できること

### line-heightを指定しない時の最低値は41px
#### 背景
1. 4.1.12でtextae-editorの`line-height`スタイルで、デフォルトの行の高さを指定できるようになりました。
2. 4.4.2でFirefoxでも、最低値が守られるようになりました。

#### -- 手段 --
1. editor2の`textae-editor__body__text-box`の`line-height`が48pxであること
2. editor3の`textae-editor__body__text-box`の`line-height`が41pxであること
3. editor3でSpanを複数行に作ると、EntityがSpanにかぶさらないこと
4. editor2でSpanを作って、行の高さを手動調整すると71pxになること
5. editor3でSpanを作って、行の高さを手動調整すると71pxになること

## Rockなannotationを開く
### 一般的な
1. Basic認証（Jin-Dong Kim:passpass）
2. [http://pubannotation.org/projects/private-test/docs/sourcedb/PubMed/sourceid/1394444/annotations.json](http://pubannotation.org/projects/private-test/docs/sourcedb/PubMed/sourceid/1394444/annotations.json)
3. idにコロンを含む
4. [http://pubannotation.org/projects/%E6%96%B0%E7%9D%80%E8%AB%96%E6%96%87%E3%83%AC%E3%83%93%E3%83%A5%E3%83%BC/docs/sourcedb/FirstAuthor/sourceid/10005/divs/0/annotations.json](http://pubannotation.org/projects/%E6%96%B0%E7%9D%80%E8%AB%96%E6%96%87%E3%83%AC%E3%83%93%E3%83%A5%E3%83%BC/docs/sourcedb/FirstAuthor/sourceid/10005/divs/0/annotations.json)
5. 行がたくさん(不正データあり)
6. [http://pubannotation.org/projects/BLAH2015_Annotations_test_5/docs/sourcedb/PMC/sourceid/4300004/divs/16/annotations.json](http://pubannotation.org/projects/BLAH2015_Annotations_test_5/docs/sourcedb/PMC/sourceid/4300004/divs/16/annotations.json)
7. cross Spanがたくさん [http://pubannotation.org/projects/BLAH2015_Annotations_test_5/docs/sourcedb/PMC/sourceid/4300004/divs/1/annotations.json](http://pubannotation.org/projects/BLAH2015_Annotations_test_5/docs/sourcedb/PMC/sourceid/4300004/divs/1/annotations.json)
8. Multi tracks（よく行がズレる。行の高さ調整アイコンをクリックすると正しい表示になる）
9. [http://pubannotation.org/docs/sourcedb/PMC/sourceid/1315279/divs/10/annotations.json](http://pubannotation.org/docs/sourcedb/PMC/sourceid/1315279/divs/10/annotations.json)
10. Spanがたくさん
11. [http://pubannotation.org/projects/genia-medco-coref/docs/sourcedb/PubMed/sourceid/10022882/annotations.json](http://pubannotation.org/projects/genia-medco-coref/docs/sourcedb/PubMed/sourceid/10022882/annotations.json)

## namespace
### 背景
1. 4.1.11からannotations.jsonにnamespaceを書けるようになりました。
2. prefixが_baseだとhttpで始まらない全てのtypeに反映されます。
3. uriで指定した値とtypeが結合して、uriになります。
4. prefixが_http以外はprefixと一致した部分が置きかわります。

### -- 手段 --
1. Readonlyモードでprefix.jsonを開く `open http://localhost:8000/dev/development.html?config=1_config.json&target=prefix.json&mode=View`
2. 最初のSpanのtypeがpubannotation.orgへのリンクになっていること
3. 第二のSpanのtypeがgoogleへのリンクになっていること
4. 第三のSpanのtypeがabc.comへのリンクになっていること(abc.comを開くとabc.go.comへ自動的に遷移します)

### namespaceを更新しない
1. prefix.jsonを開く
2. ソースを表示する
3. namespace に id を追加していないこと

## 特殊なtype文字列
### ドメインな文字列
#### 背景
1. typeにurlを指定した場合は短縮してラベルに表示します
2. typeが`http://pubmed.org/`のときにディレクトリ名を取得しようとして空文字を取得していた
3. ラベルが空だと正しくレンダリングできません
4. 4.1.8で対応しました

#### -- 手段 --
1. typeが`http://pubmed.org/`を含むannotation.jsonを開く(1_annotation.json)
2. typeの表示が`pubmed.org`になること

### ドメインがlocalhost
1. 既存のEntityを選択する
2. typeを`http://localhost:8000/abc`に変更する
3. typeの表示がabcになること

### httpで始まるURLではない文字列
1. 既存のEntityを選択する
2. typeを`http://hoge`に変更する
3. typeの表示が`http://hoge`になること

## 左右キーで端っこより先に選択を変更できない
### Termモード
1. 先頭のSpanを選択する
2. `左キー`を押す
3. 選択するSpanが変わらないこと
4. 先頭のEntityを選択する
5. `左キー`を押す
6. 選択するEntityが変わらないこと
7. 最後のSpanを選択する
8. `右キー`を押す
9. 選択するSpanが変わらないこと
10. 最後のEntityを選択する
11. `右キー`を押す
12. 選択するEntityが変わらないこと

### Simpleモード
1. 先頭のSpanを選択する
2. `左キー`を押す
3. 選択するSpanが変わらないこと
4. 先頭のEntity labelを選択する
5. `左キー`を押す
6. 選択するEntity labelが変わらないこと
7. 最後のSpanを選択する
8. `右キー`を押す
9. 選択するSpanが変わらないこと
10. 最後のEntity labelを選択する
11. `右キー`を押す
12. 選択するEntityが変わらないこと

### Relationモード
1. 先頭のEntityを選択する
2. `左キー`を押す
3. 選択するEntityが変わらないこと
4. 最後のEntityを選択する
5. `右キー`を押す
6. 選択するEntityが変わらないこと

## 左右キーに連動してスクロールすること
### Span
1. Spanを選択する
2. `左キー`を何回も押して、表示領域外のSpanを選択する
3. 選択したSpanが表示される位置に表示されること
4. `右キー`を何回も押して、表示領域外のSpanを選択する
5. 選択したSpanが表示される位置に表示されること

### TermモードのEntity
1. Termモードにする
2. Entityを選択する
3. `左キー`を何回も押して、表示領域外のEntityを選択する
4. 選択したEntityが表示される位置に表示されること
5. `右キー`を何回も押して、表示領域外のEntityを選択する
6. 選択したEntityが表示される位置に表示されること

### SimpleモードのEntity
#### 背景
1. SimpleモードではEntityが非表示のためfocusが当たらない
2. Entityを選んだ時はlabelをfocusを当てて対応した

#### 手段
1. Simpleモードにする
2. Entityを選択する
3. `左キー`を何回も押して、表示領域外のEntityを選択する
4. 選択したEntityが表示される位置に表示されること
5. `右キー`を何回も押して、表示領域外のEntityを選択する
6. 選択したEntityが表示される位置に表示されること

## Entityが無いSpanは削除する
### 背景
1. Entityを一つずつ消して行く場合は正常に動いていました
2. Entityを複数選択してまとめて消してSpanのEntityがなくなったときに、Spanが残るバグがありました。
3. 4.1.8で対応しました
4. 4.2.1の開発中に、Span削除時にunfocusするためのdomが取得できずにエラーが起きました

### -- 手段 --
1. Spanに複数のEntityを作る
2. Spanを選択解除する
3. すべてのEntityを選択し、削除
4. Spanが削除されること

## 読み込み
### openボタン制御
1. URLが空の時はOKボタンは無効
2. Localのファイルが選択されていない時はOKボタンは無効

## Spanを作成して戻す
### 背景
1. UNDO時のrevert処理をfactory（モジュール外に公開する参照用オブジェクト）から取得していました
2. 削除処理を変更するとrevert処理にまで影響が出ていました
3. revert処理は個々のcommandの情報だけで作れる
4. 4.1.8でfactoryを参照せずにロジカルに生成するようにしました
5. 4.2.1の開発中に、Span削除時にunfocusするためのdomが取得できずにエラーが起きました

### -- 手段 --
1. Spanを作る
2. 戻す

## 左右キーで選択Spanを変更
1. Spanを選択する
2. `左キー`を押す
3. 左隣のSpanが選択されること
4. `右キー`を押す
5. 右隣のSpanが選択されること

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

#### -- 手段 --
1. Setting Dialogを開く
2. Line Heightを増やす
3. 行の高さがpx単位で変更できること
4. 最大500pxまで選べること

## 行の高さ調整アイコン
### 背景
1. 4.1.12で行の高さ調整アイコンを追加しました。
2. 4.1.16の開発中にモジュール読み込み構文の修正漏れでエラーを起こしていました。

### -- 手段 --
1. もっとも高いgridを削除する
2. リフレッシュアイコンをクリックする
3. 高さが調整されること
4. もっとも高いgridより高いgridを作る
5. リフレッシュアイコンをクリックする
6. 高さが調整されること

## コントロールバーのアイコンのtooltip
### 背景
1. 4.1.8で`Edit Relation`を`Relation Edit Mode`に修正しました
2. 4.1.12で高さ調整アイコンを追加しました
3. 4.1.17で`Simple Mode`を`Simple View`に修正しました
4. 4.1.17で`Auto Adjust LineHeight`を`Adjust LineHeight`に修正しました

### -- 手段 --
1. Relation Edit Modeをホバーする
2. tooltipが`Relation Edit Mode`であること
3. Simple Viewをホバーする
4. tooltipが`Simple View`であること
5. リフレッシュアイコンをホバーする
6. tooltipが`Adjust LineHeight`であること

## 非multi trackファイル読み込み
### 背景
1. 非multi tracksでもtrack idを表示しようとして、取得できずundefinedを表示していました。

### -- 手段 --
1. Editモードにする
2. 通常のjsonを読み込む(1_annotations.json)
3. トーストが表示されないこと
4. Relationに`undefined`が表示されないこと(idとtypeを表示)

## ファイル読み込み時のGridを再配置
### 背景
ファイル読み込み時のGridを再配置の契機が不自然だったので変更しました。
1. 前：typeGapを-1以外に設定した時
2. 今：anntationDataが`all.change`イベントを出した時

### -- 手段 --
1. 読込みダイアログを表示
2. URLからannotationを読み込む
3. Gridが正しい位置に表示されること
4. ローカルファイルからannotationを読み込む
5. Gridが正しい位置に表示されること

## Firefox用
### 背景
1. Firefoxでは大量のSpanからoffsetTop/offsetLeftを取得すると意図しない値が取れることがあります
2. 代わりにgetBoundingClientRect()を使います

### -- 手段 --
1. Multi tracks
2. [http://pubannotation.org/docs/sourcedb/PMC/sourceid/1315279/divs/10/annotations.json](http://pubannotation.org/docs/sourcedb/PMC/sourceid/1315279/divs/10/annotations.json)
3. Gridの位置がずれないこと

## 別のannotatianを開いて高さが再計算されること
### 背景
1. annotationによって行数が変わるので高さを再計算しなくてはいけません。

### -- 手段 --
1. 1_annotation.jsonを開く
2. multi_tracks.jsonを開く
3. 高さが再計算されること
4. 下側の隙間が狭いこと

## line-height変更
### 背景
1. 4.1.8でtext−boxの下の隙間を小さくした
2. 4.1.16の開発中にモジュール読み込み構文の修正漏れでエラーを起こしていました。

### -- 手段 --
1. Setingダイアログを開く
2. line-heightを変更する
3. 高さが再計算されること
4. 下側の隙間が狭いこと
