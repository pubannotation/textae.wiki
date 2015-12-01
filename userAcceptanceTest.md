# 受け入れテスト

共通確認項目
- ブラウザの開発ツールを起動して実行して、エラーが出ないこと

## configのlabel属性
### 背景
1. 5.0.0からconfigにlabelを設定できるようになりました

### -- 手段 --
1. config入りannotationを指定してEditorをひらく(1_annotation.json)
1. entityを選択する
1. `w`キーを押して、typeを`http://www.yahoo.co.jp`に変更します
1. typeの表示が`Regulation`になること
1. Vアイコンを押してReadonly-Termモードに切り替える
1. typeのラベルがリンクになること
1. リンクをクリックすると`http://www.yahoo.co.jp`が開くこと

## config指定
### urlよりannotationファイル内を優先
1. urlでconfigとconfig入りannotationを指定してEditorをひらく(1_annotation.json)
1. spanを作る
1. annotation内のconfigが使用され、Proteinがピンクであること
1. configなしのannotationを開く(2_annotation.json)
1. spanを作る
1. urlのconfigが使用され、Proteinが青であること
1. config入りinline annotationを指定してEditorをひらく(editor4)
1. spanを作る
1. annotation内のconfigが使用されannotation内のconfigが使用され、Proteinが黄色であること

### urlでconfigを指定しない
1. urlのconfigを消してconfig入りannotationを指定してEditorをひらく(1_annotation.json)
1. spanを作る
1. annotation内のconfigが使用され、Proteinがピンクであること
1. configなしのannotationを開く(2_annotation.json)
1. spanを作る
1. typeが`something`であること
1. config入りinline annotationを指定してEditorをひらく(editor4)
1. spanを作る
1. annotation内のconfigが使用されannotation内のconfigが使用され、Proteinが黄色であること

### urlのパラメータなし
1. urlにconfig=を指定して、パラメータを指定せずにEditorをひらく
1. alertが表示されないこと
1. configなしのannotationを開く(2_annotation.json)
1. spanを作る
1. typeが`something`であること

## 特殊なtype文字列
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
1. typeの表示が`http://hoge`になること

## typeの編集
### spanのentityを同じものに変更してもentityが消えない
#### 背景
1. 4.2.2でspanのentityを同じものに変えると消えました
1. typeを同じものに変更した場合は、実行しません

#### -- 手段 --
1. entityを一つ選択する
1. `w`キーを押す
1. 変更せずに`OK`ボタンを押す
1. entityが消えないこと

### spanにentityが一つの時、entityのtypeを変えても消えない
#### 背景
1. 4.2.1で、spanにentityが一つの時、entityのtypeを変えると消えました
1. entity変更時の処理順が古いentity削除、新しいentity追加でした
1. entityを削除して、entityが0個になるとgridを削除します
（block span選択時の上キー押下時に上レイヤーが選択可能か判定を簡単にするため）
1. 新しいentityを追加する時に、gridを追加します。
1. gridの配置を設定しないためgridが表示領域外にあり、entityが消えたように見えます
1. 処理順を新しいentity追加、古いentity削除に変えて、entity数が0にならないようにしました

#### -- 手段 --
1. relationがあるannotationを読み込む
（devではeditor1、distでは1_annotations.jsonを読み込む）
1. `T1.a.b`のtypeを変更
1. 表示されていること

### 編集前の文字列を表示
#### 背景
1. 4.1.13で編集時に元の文字列を表示できるようになりました。

#### -- 手段 --
1. Termモードにする
1. entityを選択する
1. typeを編集する
1. 元の文字列が表示されること
1. Relationモードにする
1. relationを選択する
1. typeを編集する
1. 元の文字列が表示されること

### 編集後も選択状態を保持
1. Simpleモードにする
1. typeを選択する
1. typeを編集する
1. type編集後もラベルが選択されていること

### 複数選択時は元の文字列は表示されない
#### 背景
1. どの要素のtypeを表示すればいいのかわからないので

#### -- 手段 --
1. Termモードにする
1. 複数entityを選択する
1. typeを編集する
1. 空文字が表示されること
1. Relationモードにする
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
1. Relationモードにする
1. entityを選択する
1. Ctrlを押しながらrelationを選択する
1. typeを編集する
1. relationの元の文字列が表示されること

## text-boxの下側の空白が狭い
### 背景
1. line-heightで行の高さを設定すると上下に伸びる
1. 上だけに伸びているように見せたい
1. 上はpadding-topで隙間を開けることができる
1. 下の隙間を減らしたい
1. 4.1.8でpadding-topを無視して高さを設定しなおす事で実現

### -- 手段 --
#### 初期表示
1. annotationを開く
1. 下側の隙間が狭いこと

#### typeGap変更
1. Setingダイアログを開く
1. typeGapを変更する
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

## namespace
### 背景
1. 4.1.11からannotations.jsonにnamespaceを書けるようになりました。
1. prefixが_baseだとhttpで始まらない全てのtypeに反映されます。
1. uriで指定した値とtypeが結合して、uriになります。
1. prefixが_http以外はprefixと一致した部分が置きかわります。

### -- 手段 --
1. Readonlyモードでprefix.jsonを開く `open http://localhost:8000/dev/development.html?config=1_config.json&target=prefix.json&mode=view`
1. 最初のspanのtypeがpubannotation.orgへのリンクになっていること
1. 第二のspanのtypeがgoogleへのリンクになっていること
1. 第三のspanのtypeがabc.comへのリンクになっていること

### namespaceを更新しない
1. prefix.jsonを開く
1. ソースを表示する
1. namespace に id を追加していないこと

## block spanを選んで上下キー
### block spanに変更して上を押しても選択が切り替わらない
#### 背景
1. type変更時に表示するtypeがなくなったときは、typeだけ消してgridを残していた
1. block spanかどうかの判定をgridがあるかどうかで判定(4.2.1で追加)
1. typeがないのにlabelを取得しようとしてエラーを起こした
1. typeが0個のときはgridも消すことにした

#### 手段
1. spanのtypeを全て`Sentence`に変更する
1. spanがblock spanになること
1. typeが表示されていないこと
1. spanを選択する
1. `上キー`を押す
1. block spanが選択されたままであること

### 上キーを押しても選択が切り替わらない
1. block spanを選択する
1. `上キー`を押す
1. block spanが選択されたままであること

### 下キーを押しても選択が切り替わらない
#### 背景
1. 4.2.1の開発中
1. selectionModel中ではblock spanのentityも選択する
1. 選択entityをselectionModelから取得したら、選択できていることになった
1. 選択entityをDOMから取得することにした

#### 手段
1. block spanを選択する
1. `下キー`を押す
1. block spanが選択されたままであること

## Term/Simple 自動切り替え
### Termモードになるannotationの初期表示
1. 編集モードで開く
1. relationのあるannotationを読み込む
（devではeditor1、distでは1_annotations.jsonを読み込む）
1. Termボタンが押下状態であること
1. Simpleボタンが押下状態でないこと

### Simpleモードになるannotaionの初期表示
1. relationがなく同一typeのentityを複数もつspanがないannotationを読み込む
（devではeditor2、distでは2_annotations.jsonを読み込む）
1. Termボタンが押下状態であること
1. Simpleボタンが押下状態であること

## `F`と`M`キーでの切り替え
### Fキー
1.
1. relationがなく同一typeのentityを複数もつspanがないannotationを読み込む
（devではeditor2、distでは2_annotations.jsonを読み込む）

1. Fキーを押す
1. Simpleモードのままであること
1. Simpleボタンを押す
1. Termモードになること
1. Fキーを押す
1. Relationモードになること
1. Fキーを押す
1. simpleモードになること

### Mキー
1. relationがなく同一typeのentityを複数もつspanがないannotationを読み込む
（devではeditor2、distでは2_annotations.jsonを読み込む）
1. Mキーを押す
1. Simpleモードのままであること
1. Simpleボタンを押す
1. Termモードになること
1. Mキーを押す
1. Relationモードになること
1. Mキーを押す
1. simpleモードになること

## RelaitonモードからTerm/Simpleへの自動切り替え
### Termモードになる場合
1. relationがあるannotationを読み込む
（devではeditor1、distでは1_annotations.jsonを読み込む）
1. Relationボタンを押す
1. Relationモードになること
1. Termボタンを押す
1. Termモードになること

### Simpleモードになる場合
1. relationがなく同一typeのentityを複数もつspanがないannotationを読み込む
（devではeditor2、distでは2_annotations.jsonを読み込む）
1. Relationボタンを押す
1. Relationモードになること
1. Termボタンを押す
1. Simpleモードになること

## 選択中に削除すると右の要素を選択する
### span
1. spanを選択する
1. spanを削除する
1. 右のspanが選択されること

### entity label
1. entity labelを選択する
1. entity labelを削除する
1. 右のentity labelが選択されること

### entity
1. entityを選択する
1. entityを削除する
1. 右のentityが選択されること

### relationは選択解除
1. relationを選択する
1. relationを削除する
1. 選択解除されること

## spanを選んで上キーを押すと表示順で一番上のtypeを選択
1. spanを作る
1. spanに`Protein`を追加する
1. spanに`Gene_expression`を追加する
1. `Protein`を`Regulation`に変更する
1. labelが`Gene_expression`, `Regulation`の順に並ぶこと
1. spanを選択する
1. `上キー`を押す
1. `Gene_expression`が選択されること

## 上キーでspanとentityの選択を切り替える
1. spanを選択する
1. `上キー`を押す
1. spanの一番先頭のtypeのlabelが選択されること
1. 複数entityがあるtypeのlabelを選択する
1. `上キー`を押す
1. typeの一番先頭のentityが選択されること

## 下キーでspanとentityの選択を切り替える
1. 複数entityがあるtypeの一つのentityを選択する
1. `下キー`を押す
1. typeのlabelが選択されること
1. 複数entityがあるtypeのlabelを選択する
1. `下キー`を押す
1. typeのspanが選択されること

## Rockなannotationを開く
### 一般的な
1. Basic認証（Jin-Dong Kim:passpass）
http://pubannotation.org/projects/private-test/docs/sourcedb/PubMed/sourceid/1394444/annotations.json
1. idにコロンを含む
http://pubannotation.org/projects/%E6%96%B0%E7%9D%80%E8%AB%96%E6%96%87%E3%83%AC%E3%83%93%E3%83%A5%E3%83%BC/docs/sourcedb/FirstAuthor/sourceid/10005/divs/0/annotations.json
1. 行がたくさん(不正データあり)
http://pubannotation.org/projects/BLAH2015_Annotations_test_5/docs/sourcedb/PMC/sourceid/4300004/divs/16/annotations.json
1. cross spanがたくさん http://pubannotation.org/projects/BLAH2015_Annotations_test_5/docs/sourcedb/PMC/sourceid/4300004/divs/1/annotations.json
1. Multi tracks（よく行がズレる。行の高さ調整アイコンをクリックすると正しい表示になる）
http://pubannotation.org/docs/sourcedb/PMC/sourceid/1315279/divs/10/annotations.json
1. Relationがたくさん
http://pubannotation.org/projects/pubmed-enju-pas/docs/sourcedb/PubMed/sourceid/10022882/spans/536-710/annotations.json
1. Spanがたくさん
http://pubannotation.org/projects/genia-medco-coref/docs/sourcedb/PubMed/sourceid/10022882/annotations.json

## annotationなし
### 背景
1. 開発中はannotationなしで開くことがないので、エラーが出ていても見落としが多いです。

### -- 手段 --
1. annotationなしでviewモードでeditorを開く
1. devでは `open "http://localhost:8000/dev/development.html?config=1_config.json&mode=view"`
1. distではdemo-empty.html `open "http://localhost:8000/dist/demo/bionlp-st-ge/demo-empty.html?mode=view"`
1. controlバーのアイコンが有効になる
    1. load
    1. keybord
1. annotationを読み込む
1. controlバーのアイコンが有効になる
    1. view
    1. term
    1. relation
    1. simple
    1. setting
1. editモードの場合は次のアイコンも有効になる
    1. replicate-auto
    1. boundary-detection
    1. Adjust LineHeight

## ブラウザ対応
### dev
1. Safariで  http://localhost:8000/dev/development.html?config=1_config.json&target=1_annotations.json を開く
1. Firefox
http://localhost:8000/dev/development.html?config=1_config.json&target=1_annotations.json で開く

### dist
1. Safariで http://localhost:8000/dist/demo/bionlp-st-ge/demo-cdn.html?mode=edit を開く
1. Firefoxで http://localhost:8000/dist/demo/bionlp-st-ge/demo-cdn.html?mode=edit を開く
