# 受け入れテスト
共通確認項目
- ブラウザの開発ツールを起動して実行して、エラーが出ないこと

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
10. Relationがたくさん
11. [http://pubannotation.org/projects/pubmed-enju-pas/docs/sourcedb/PubMed/sourceid/10022882/Spans/536-710/annotations.json](http://pubannotation.org/projects/pubmed-enju-pas/docs/sourcedb/PubMed/sourceid/10022882/Spans/536-710/annotations.json)
12. Spanがたくさん
13. [http://pubannotation.org/projects/genia-medco-coref/docs/sourcedb/PubMed/sourceid/10022882/annotations.json](http://pubannotation.org/projects/genia-medco-coref/docs/sourcedb/PubMed/sourceid/10022882/annotations.json)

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

## 左右キーで選択Entityを変更
### 通常
1. Entityを選択する
2. `左キー`を押す
3. 左隣のEntityが選択されること
4. `右キー`を押す
5. 右隣のEntityが選択されること

### 左右キーで選択Entityを変更するときblock Spanを飛ばす
1. block Spanの右隣のSpanのEntityを選択する
2. `左キー`を押す
3. 左隣のEntityが選択されること
4. block Spanの左隣のSpanのEntityを選択する
5. `右キー`を押す
6. 右隣のEntityが選択されること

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

## ファイル読み込み時の認証情報入力
### 背景
1. 4.1.19からBasic認証付きのanntation.jsonの読み込みに対応しました。

### -- 手段 --
1. [http://127.0.0.1:8000/dev/private.json](http://127.0.0.1:8000/dev/private.json) を読み込む
2. 認証ダイアログが開くこと
3. ユーザーに`Jin-Dong Kim`、パスワードに`passpass`を設定してログインボタンを押す
4. annotations.jsonを読み込めること
5. 一度認証に成功するとブラウザがユーザーとパスワードを記憶します。もう一度試す場合はブラウザを再起動すること

## Firefox用
### 背景
1. Firefoxでは大量のSpanからoffsetTop/offsetLeftを取得すると意図しない値が取れることがあります
2. 代わりにgetBoundingClientRect()を使います

### -- 手段 --
1. Multi tracks
2. [http://pubannotation.org/docs/sourcedb/PMC/sourceid/1315279/divs/10/annotations.json](http://pubannotation.org/docs/sourcedb/PMC/sourceid/1315279/divs/10/annotations.json)
3. Gridの位置がずれないこと

## Spanを削除して左右キー選択を変更
### 背景
1. 4.2.1の開発中に判明。Span削除時にSpanTreeを更新しておらず、
2. 左右Spanが削除後のSpanを参照していた。

### -- 手段 --
1. Spanを選択する
2. `Dキー`を押す
3. 選択したSpanが削除されること
4. 削除したSpanの左隣のSpanを選択する
5. `右キー`を押す
6. 右隣のSpanが選択されること

## 別のannotatianを開いて高さが再計算されること
### 背景
1. annotationによって行数が変わるので高さを再計算しなくてはいけません。

### -- 手段 --
1. 1_annotation.jsonを開く
2. multi_tracks.jsonを開く
3. 高さが再計算されること
4. 下側の隙間が狭いこと

## Setting Dialog
### タイトル
#### 背景
1. タイトルを変更しました。

#### -- 手段 --
1. Setting Dialogを開く
2. Setting Dialogのタイトルが`Setting`であること

## multi tracks
### Viewモード
#### 背景
1. 4.1.13からViewモードでは、トーストを表示しません。
2. 4.1.13からViewモードでは、`Upload`ボタンを有効にしません。

#### -- 手段 --
1. Viewモードにする
2. `multi_tracks.json`を開く
3. 読み込んだ時にトーストが表示されないこと
4. `Upload`ボタンが無効なこと

### Editモード
#### 背景
1. multi tracksでもjson上のannotation.textの位置は変わりません。
2. JSON validatorの導入時にannotation.textをtrack内から取ろうとするバグがありました。
3. 4.1.10でalertからトーストに表示方法を変更しました

#### -- 手段 --
1. Editモードにする
2. multi_tracks.jsonが読み込めること
3. 読み込んだ時にトーストが表示されること
4. 文面は`track annotations have been merged to root annotations.`
5. Relationにtrack idが表示されること
6. `Upload`ボタンが有効なこと

## line-height変更
### 背景
1. 4.1.8でtext−boxの下の隙間を小さくした
2. 4.1.16の開発中にモジュール読み込み構文の修正漏れでエラーを起こしていました。

### -- 手段 --
1. Setingダイアログを開く
2. line-heightを変更する
3. 高さが再計算されること
4. 下側の隙間が狭いこと

## ショートカットキー
### 動作確認
#### 背景
1. ショートカットキーを見直したので動作確認

#### -- 手段 --
1. 図が正しくでること
2. 図の通りに動作すること

### New Entity
#### 背景
1. EntityをEntryと間違えて書いた

#### -- 手段 --
1. ショートカットキー図を表示する
2. `E`の説明が`New Entity`であること

### Switch edit mode
#### 背景
1. `Switch View mode` を `Switch edit mode` に変えた
2. 4.1.16でアイコンを変更した

#### -- 手段 --
1. ショートカットキー図を表示する
2. `F`と`M`の説明が`Switch edit mode`であること
3. `F`と`M`のアイコンが`T/R`アイコンであること

## Entityを作成すると自動選択
### 背景
1. 新規EntityのIDをanntotian.jsonのdennotationのidから連番で降っています
2. TではじまるIDを生成したIDとして扱っていました
3. annotation.jsonにidがTではじまって数字以外を含むdennotation（たとえばT1.a.b）を入れると新規IDが常にTNaNになります
4. Entityを何個作ってもTNaNが振られます
5. 作成後IDでDOMを選択する際に、最初の一個が選択されます
6. 4.1.14で対応しました
7. 生成したIDをT数字のみに制限しました

### -- 手段 --
1. Editモードで実施
2. Spanを作る
3. Entityを追加する
4. 二つの作ったEntityが選択されること
5. Spanを作る
6. 後に作ったSpanのEntityだけが選択されること(前に作ったSpanのEntityが選択されないこと)

## 読み込み失敗メッセージ
### 背景
1. 読み込み失敗時のメッセージが素っ気なかった
2. 4.1.12から優しくなりました

### -- 手段 --
1. 存在しないファイルを読み込む
2. 赤いトーストが表示されること
3. `Could not load the target.`が表示されること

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

#### -- 手段 --
1. editor2の`textae-editor__body__text-box`の`line-height`が48pxであること
2. editor3の`textae-editor__body__text-box`の`line-height`が41pxであること
3. editor3でSpanを複数行に作ると、EntityがSpanにかぶさらないこと
4. editor2でSpanを作って、行の高さを手動調整すると71pxになること
5. editor3でSpanを作って、行の高さを手動調整すると71pxになること

## spanの耳をひっぱてちぢめる
### 背景
1. パラグラフの端にあるspanをパラグラフの外から縮められません
2. 4.4.0から、spanの端からspanの内側へテキストを選択した時に、spanを縮めます

### 一番先頭のspanを左からちぢめる
1. Termモードにする
2. 一番先頭の単語を含む複数語をspanにする
3. 作ったspanを左からちぢめる

### 一番最後のspanを右からちぢめる
1. Termモードにする
2. 一番最後のピリオドを含む複数語をspanにする
3. 作ったspanを右からちぢめる

### span選択時は選択しているspanを縮める
1. Termモードにする
2. 親子spanを作る
3. 親spanを選択する
4. 子spanの端をマウスダウン、子spanの途中でマウスアップ
5. 親spanが縮まること

### 端の単語をダブルクリックするとspanが縮まる
1. Termモードにする
2. 複数語をspanにする
3. 左端の単語をダブルクリックする
4. ダブルクリックした単語分、spanが短くなること

## idなしdenotationへのid自動採番
### idなしdenotationの読み込み
#### 背景
1. annotation.jsonに記載するdenotationはidが必須でした
2. idがない場合に、自動でidを振る機能を4.1.8で追加しました

#### -- 手段 --
1. idがないdenotiationとTxxなidを持つdenotationをもつannotation.jsonを開く(1_annotation.json)
2. `no id`エンティティをホバーしたらTxxなidが表示されること
3. idがないRelationにidが表示されること（1_annotation.jsonの場合はR13）
4. annotationをソース表示する
5. idがないModificationにidが設定されていること（1_annotation.jsonの場合はM12）

### idなしdenotation入りのmultitrack読み込み
#### 背景
1. multitrackのannotation.jsonでもidを自動採番します
2. multitrackでは読み込み時にIDの重複を避けるために`trackX_`なプレフィックスをつけて読み込みます
3. Entity追加時には`Txx`形式で、trackを無視した連番で自動採番します
4. idなしdenotationは後者と同じ方式で`Txx`形式で自動採番します

#### -- 手段 --
1. idがないdenotiationを持つmultitrackなannotation.jsonを開く(multi_track.json)
2. `no id t2`エンティティをホバーしたら`T2`が表示されること
3. `no id t1`エンティティをホバーしたら`T1`が表示されること
4. idがないRelationにid`R1`が表示されること
5. annotationをソース表示する
6. idがないModificationにid`M1`が設定されていること
