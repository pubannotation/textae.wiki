# 受け入れテスト
共通確認項目
- ブラウザの開発ツールを起動して実行して、エラーが出ないこと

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
