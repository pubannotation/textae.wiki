# 受け入れテスト
共通確認項目
- ブラウザの開発ツールを起動して実行して、エラーが出ないこと

## Term/Simple 自動切り替え
### Termモードになるannotationの初期表示
1. 編集モードで開く
2. Relationのあるannotationを読み込む
3. （devではeditor1、distでは1_annotations.jsonを読み込む）
4. Termボタンが押下状態であること
5. Simpleボタンが押下状態でないこと

### Simpleモードになるannotaionの初期表示
1. Relationがなく同一typeのEntityを複数もつSpanがないannotationを読み込む
2. （devではeditor2、distでは2_annotations.jsonを読み込む）
3. Termボタンが押下状態であること
4. Simpleボタンが押下状態であること

## RelationモードからTerm/Simpleへの自動切り替え
### Termモードになる場合
1. Relationがあるannotationを読み込む
2. （devではeditor1、distでは1_annotations.jsonを読み込む）
3. Relationボタンを押す
4. Relationモードになること
5. Termボタンを押す
6. Termモードになること

### Simpleモードになる場合
1. Relationがなく同一typeのEntityを複数もつSpanがないannotationを読み込む
2. （devではeditor2、distでは2_annotations.jsonを読み込む）
3. Relationボタンを押す
4. Relationモードになること
5. Termボタンを押す
6. Simpleモードになること


## DOMのidからidの`:`または`.`を削除
### 背景
1. annotation.jsonのidからEntityのDOMのidを生成している
2. idに`:`または`.`が含まれていると、擬似クラス、クラスセレクタと見なされidとして指定できなくなる
3. 4.1.14で対応しました。
4. DOMのidからidの`:`または`.`を削除します。

### -- 手段 --
1. Editモードで実施
2. 1_annotation.jsonを読みこむ
3. `null`のEntityをクリックできること
4. `null`のEntityのidが`editor1__EE1ab`であること
5. `null`のEntityのtitleが`E1:a:b`であること
6. `parent`のEntityをクリックできること
7. `parent`のEntityのidが`editor1__ET1ab`であること
8. `parent`のEntityのtitleが`T1.a.b`であること

## Ctrl/Cmdを押して複数選択
1. 要素を複数選択する
  1. Span
  2. Entity
  3. Relation

2. SpanとEntityは同時に選択できる
3. EntityとRelationは同時に選択できる(Entity -> Relationの順のみ)

## Modificationのあるオブジェクトを削除
### 背景
1. Modificationのあるオブジェクトを削除するとエラーが起きるバグがありました
2. renderModificationを抽出する際に、buttonStateHelperの渡し漏れです
3. 4.1.8の開発中に発生して修正しました

### -- 手段 --
1. 1_annotation.jsonを開く
2. Modificationを持つEntityを削除します
3. Modificationを持つRelationを削除します

## リサイズするとGridを移動する
### 背景
1. 4.1.10の修正中に、リサイズしても、二段目より上のtypeが横に移動するだけで縦に移動しなくなりました。

### -- 手段 --
1. ウインドウをリサイズする
2. gridがSpanに追従して移動すること

### 親Spanを消したあともGridが移動する
#### 背景
1. gridの位置変更はSpanの親子をたどって計算しています
2. 親Spanを消した時に子から親の参照を消しを忘れるバグがありました
3. 親を持つSpanは位置変更が掛からなくなっていました

#### -- 手段 --
1. Spanを覆うSpanを作る
2. 作ったSpanを削除する
3. リサイズするとgridが移動すること

### Relationを選択してリサイズする
1. Relationモードにする
2. Relationを選択
3. リサイズして選択したRelationを移動する
4. 矢印が小さくならないこと
5. ホバーしても、線が細くならないこと

## メッセージをtoastrで表示
### SimpleモードでのEntity追加
#### 背景
1. SimpleモードではEntityを追加しても反応がありません
2. 4.1.8で追加時にトースト表示することにしました

#### -- 手段 --
1. Simpleモードにする
2. 既存のSpanを選択する
3. `E`キーを連打する
4. トーストメッセージが表示されること
5. 戻してやり直す
6. トーストメッセージが表示されないこと

### 保存時メッセージ
#### 背景
1. ステータスバーにメッセージを表示していました。
2. エディタが大きいと隠れていた
3. トーストを使って表示します

#### -- 手段 --
1. annotationを保存する
2. 右上に`annotation saved`と緑色のトースト表示がされること
3. サーバを落とす
4. サーバにannotationを保存する
5. 右上に`could not save`と赤色のトースト表示がされること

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
3. 端の単語をダブルクリックする
4. ダブルクリックした単語分、spanが短くなること

## annotations validator
### 不正データの表示
#### 背景
1. annotation.jsonに不正なデータが入っていた場合にエラーがおきていました
2. 4.1.8でannotation.jsonのデータチェック機能を追加しました
3. 元のデータを修正しているので、`Upload`ボタンを有効にします
4. 4.1.12でクロスするSpanの検出機能を追加しました
5. 4.1.15でダイアログタイトルのミススペルを修正しました

#### -- 手段 --
1. invalid.jsonを読みこむ
2. 不正なデータを検出してダイアログを表示すること
3. ダイアログのタイトルが`The following erroneous annotations ignored`であること
4. `Spans with boundary-cross.`に`T5`が表示されること

### Editモード
#### 背景
1. 4.1.13からEditモードでのみ`Upload`ボタンを有効にします

#### ｰｰ 手段 --
1. Editモードにする
2. invalid.jsonを読みこむ
3. `Upload`ボタンが有効になること
4. 編集して戻す
5. `Upload`ボタンが有効なままであること
6. 保存する
7. `Upload`ボタンが無効になること

### Viewモード
#### 背景
1. 4.1.13からViewモードでは`Upload`ボタンを無効のままにします

#### ｰｰ 手段 --
1. Viewモードにする
2. invalid.jsonを読みこむ
3. `Upload`ボタンが無効であること

### 表示内容の更新
#### 背景
1. 4.1.8に一度不正内容を表示すると、別の不正ファイルを読んでも内容が変わらないバグがありました。
2. 4.1.10で修正しました。

#### -- 手段 --
1. invalid.jsonを読む
2. invalid_multi.jsonを読む
3. invalid_multiの不正内容(Track 1 annotations.以下)が表示されること

## ダイアログの二重表示禁止
### 背景
1. ショートカットキーでダイアログが開けます
2. ダイアログ表示中にショートカットキーの動作を止めないとダイアログが多重に開きます

### -- 手段 --
#### 保存ダイアログ
1. 保存ダイアログを開く
2. `i`,`u`,`h`を入力する
3. `×`ボタンを一回だけ押してダイアログが閉じれること

#### 読込みダイアログ
1. 読込みダイアログを開く
2. `i`,`u`,`h`を入力する
3. `×`ボタンを一回だけ押してダイアログが閉じれること

#### 設定ダイアログ
1. 設定ダイアログを開く
2. `i`,`u`,`h`を入力する
3. `×`ボタンを一回だけ押してダイアログが閉じれること

#### ヘルプダイアログ
1. ヘルプダイアログを開く
2. `i`,`u`,`h`を入力する
3. `×`ボタンを一回だけ押してダイアログが閉じれること

## 保存
### URL
1. 変更する
2. 保存ダイアログを開く
3. URLに保存する
4. 指定したファイル名`.dev_data.json`のファイルができていること
5. 指定したファイル名`.dev_data.json`のファイルに変更内容が反映されていること

### Local
1. 変更する
2. 保存ダイアログを開く
3. Localに保存する
4. 指定したファイル名のファイルがダウンロードできること (Safariではダウンロードさずに遷移する)
5. ダウンロードしたファイルに変更内容が反映されていること

### Clipboard
1. 変更する
2. 保存ダイアログを開く
3. `Click to see the json source in a new window`をクリックする
4. 新しいタブが開いてannotation.jsonが表示されること
5. 表示したjsonに変更内容が反映されていること

### saveボタン制御
1. 保存ダイアログを開く
2. URLを空にする
3. Saveボタンが無効になること

## Simpleモード
### 動作確認
1. 編集モードで開く
2. Simpleボタンをおして、Simpleモードに切り替える
3. SettingダイアログのtypeGapの背景色がグレーになり変更できないこと
4. エディタ上にintstanceが表示されないこと
5. エディタ上にRelationが表示されないこと

## ダイアログがjQuery UI ダイアログで統一されていること
1. Load ダイアログ
2. Save ダイアログ
3. Change label ダイアログ
4. Setting ダイアログ
5. Keyboard help ダイアログ

## text-boxの下側の空白が狭い
### 背景
1. line-heightで行の高さを設定すると上下に伸びる
2. 上だけに伸びているように見せたい
3. 上はpadding-topで隙間を開けることができる
4. 下の隙間を減らしたい
5. 4.1.8でpadding-topを無視して高さを設定しなおす事で実現

### -- 手段 --
#### 初期表示
1. annotationを開く
2. 下側の隙間が狭いこと

#### typeGap変更
1. Setingダイアログを開く
2. typeGapを変更する
3. 高さが再計算されること
4. 下側の隙間が狭いこと

### リサイズ時に高さが再計算されること
#### 背景
1. リサイズすると行数が変わるので、高さを再計算します。
2. 4.1.11で対応しました。

#### -- 手段 --
1. 1_annotation.jsonを開く
2. リサイズする
3. 下側の隙間が狭いこと

## ラベル編集時にオートコンプリートを表示して、ダイアログをクリックすると、次からオートコンプリートがダイアログの下に表示されないこと
### 背景
1. 4.4.2で対応
1. ラベル編集時にオートコンプリートの候補を表示して、ダイアログをクリックしたとき
1. ダイアログのz-indexがインクリメントされ、オートコンプリートの候補のz-indexより大きくなります
1. 以降、オートコンプリートの候補を表示した際にダイアログの裏に表示されます

### -- 手段 --
1. Termモードにする
1. Termモードにする
2. Entityを選択する
3. `Change Label[W]`ボタンを押す
4. 既存のidを消す
5. `pa`を入力
6. 候補に`parent@http://dbpedia.org/ontology/parent`と`productionCompany@http://dbpedia.org/ontology/productionCompany`が表示されること
1. 編集ダイアログのinput要素の無いところをクリックする
1. 候補が消えること
5. `pa`を入力
6. 候補がダイアログの手前に表示されること

## Spanの編集制限
### 子を親の外までのばす
1. 子を親の外までのばす
2. テキストの選択が解除されること

### 子を選択して親の外までのばす
1. 子を選択する
2. 子を親の外までのばす
3. alertが表示されること
4. テキストの選択が解除されること

### 親を子をかぶってちぢめる
1. 子が複数単語の親子spanを作る
2. 選択を解除する
3. 親を子の単語の途中まで縮める

### 親を選択して、子をかぶってちぢめる
1. 子が複数単語の親子spanを作る
2. 親を選択する
3. 親を子の単語の途中まで縮める
4. alertが表示されること

### 重複したSpanは作れない
1. Spanになっている単語をマウスオーバーで選択する
2. 文字列として選択できないこと
3. Spanができないこと

## 最後のspanを耳をひっぱて縮めて消す
### 背景
1. 4.4.1 の開発中
2. spanを耳をひっぱて縮めたときに、右のspanを選択する機能を追加
3. 最後のspanは右にspanがいない。しかし選択しようとしてエラーを起こした

### 手段
1. 一番最後のspanを耳をひっぱって縮めて消す
2. エラーが起きないこと
