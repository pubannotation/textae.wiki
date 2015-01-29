# 受け入れテスト

共通確認項目
- ブラウザの開発ツールを起動して実行して、エラーが出ないこと

## spanは必ずentityを持つ

## 読み込み
### idなしdenotationの読み込み
#### 背景

1. annotation.jsonに記載するdenotationはidが必須でした
1. idがない場合に、自動でidを振る機能を4.1.8で追加しました

#### 手段

1. idがないdenotiationとExxなidを持つdenotationをもつannotation.jsonを開く(editor1)
1. `no id`エンティティをホバーしたらExxなidが表示されること

### idなしdenotation入りのmultitrack読み込み

#### 背景

1. multitrackのannotation.jsonでもidを自動採番します
1. multitrackでは読み込み時にIDの重複を避けるために`trackX_`なプレフィックスをつけて読み込みます
1. entity追加時には`Txx`形式で、trackを無視した連番で自動採番します
1. idなしdenotationは後者と同じ方式で`Exx`形式で自動採番します

#### 手段

1. idがないdenotiationを持つmultitrackなannotation.jsonを開く(multitrack.json)
1. `no id in track2`エンティティをホバーしたら`T2`が表示されること
1. `no id in track1`エンティティをホバーしたら`T1`が表示されること

### 動作確認
#### 背景

ファイル読み込み時のGridを再配置の契機が不自然だったので変更しました。
1. 前：typeGapを-1以外に設定した時
1. 今：anntationDataが`all.change`イベントを出した時

#### 手段
1. 読込みダイアログを表示
1. URLからannotationを読み込む
1. Gridが正しい位置に表示されること
1. ローカルファイルからanntationを読み込む
1. Gridが正しい位置に表示されること

### openボタン制御
1. URLが空の時はOKボタンは無効
1. Localのファイルが選択されていない時はOKボタンは無効

### entityを自動作成
#### 背景
1. 4.1.8でEntityにつけるidのprefixを`E`から`T`に変えました。

#### 手段
1. spanを作成する
1. defaultのtypeのentityができること
1. entityのidが`T`で始まること

### entityが無いspanは削除する
#### 背景
1. entityを一つずつ消して行く場合は正常に動いていました
1. entityを複数選択してまとめて消してspanのentityがなくなったときに、spanが残るバグがありました。
1. 4.1.8で対応しました

## バウンダリー
### 動作確認
#### 背景
1. テキストをドラッグするとdelimiter characterまで自動的に調整してくれる機能があります
1. 4.1.7で、この機能を`Boundary Detection`ボタンでOn/Offできるようになりました
1. ショートカットキーは`b`です

### 手段
1. `Boundary Detection`ボタンを押下状態にする
1. 単語の一部を選択する
1. 単語全体がspanになること
1. `Boundary Detection`ボタンを押上状態にする
1. 単語の一部を選択する
1. 単語の選択部分がspanになること

### spanを延ばす縮める
#### Boundary Detection有効時の動作
1. spanをのばす
1. 右に
1. 左に
1. spanをちぢめる
1. 戻す
1. 単語単位で変更されること

#### Boundary Detection無効時の動作
1. spanをのばす
1. 右に
1. 左に
1. spanをちぢめる
1. 戻す
1. 文字単位で変更されること

### Boundary Detection有効時に先頭の文字を含み区切り文字を含まないspanを縮める
#### 背景
1. 前の文字が無い場合の境界判定に失敗して無限ループになるバグがありました。
1. 4.1.8で対応しました。

#### 手段
1. 最初の単語を区切り文字を含めずにspanにする
1. 後ろから前に縮める
1. 無限ループになって固まらないこと
1. spanが削除されること

### 単語の一部がspanになっているときに残りをspanにする
#### Boundary Detection有効時の動作
1. 隣の単語から単語の一部までがspanになっている単語（causative）の、残りの部分を選択する
1. 選択できないこと
1. spanができないこと

#### Boundary Detection無効時の動作
1. 隣の単語から単語の一部までがspanになっている単語（causative）の、残りの部分を選択する
1. 選択できないこと
1. spanができること

### replicate
#### Boundary Detection有効時の動作
1. 単語単位でreplcationが作られること

#### Boundary Detection無効時の動作
1. 文字単位でreplcationが作られること

### 自動replicate
#### Boundary Detection有効時の動作
1. `Auto replicate`ボタンを押下状態にする
1. 単語の一部を選択する
1. 単語単位でreplcationが作られること

#### Boundary Detection無効時の動作
1. `Auto replicate`ボタンを押下状態にする
1. 単語の一部を選択する
1. 文字単位でreplcationが作られること

## 親子span編集
### typeを２つ持つspanに親を作る
#### 背景
1. gridの高さを計算しています
1. gridの高さは子のspanのtypeにかぶらないように上にずらしています
1. 正しく計算できているか確認します

#### 手順
1. typeを２つ持つspanに親を作る

### 入れ子span
1. 子のspanを親の範囲内でのばす
1. 親のspanを子にかぶらないようにちぢめる
1. 戻す

### 同じサイズに
1. 親を子と同じサイズに縮める
1. 消える

### 選択したspanをのばす、ちぢめる
1. 親のspanを選択
1. 子の上からのばす
1. 子のspanを選択
1. 親の範囲外からちぢめる
1. 戻す

### 親子spanを入れ替える
1. 親spanと子spanの片側をあわせる
1. 親spanの合っていない側を子spanの内側に寄せる

### 親spanを消したあともGridが移動する
#### 背景
1. gridの位置変更はspanの親子をたどって計算しています
1. 親spanを消した時に子から親の参照を消しを忘れるバグがありました
1. 親を持つspanは位置変更が掛からなくなっていました

#### 手順
1. spanを覆うspanを作る
1. 削除する
1. リサイズするとgridが移動すること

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
1. anntationを保存する
1. 右上に`anntation saved`と緑色のトースト表示がされること
1. サーバを落とす
1. サーバにanntationを保存する
1. 右上に`could not save`と赤色のトースト表示がされること

## ショートカットキー
### 動作確認
#### 背景
1. ショートカットキーを見直したので動作確認

#### 手段
1. 図が正しくでること
1. 図の通りに動作すること

### New Entity
#### 背景
1. EntityをEntryと間違えて書いた

#### 手段
1. ショートカットキー図を表示する
1. `E`の説明が`New Entity`であること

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

## TypeGapの値が保存されている

### 背景
1. typeGapの値を保存しなくなっていた。
1. 4.1.8で対応

### 手段
1. instance-relationモードにする
1. TypeGapを3にする
1. LineHeightが自動計算される
1. term-centricモードにする
1. TypeGapが0になること
1. relation-editモードにする
1. TypeGapが3になること
1. LineHeightが再度自動計算されること

#### 確認手順
1. spanに複数のentityを作る
1. 全てのentityを選択して、spanは選択しないで、削除
1. spanが削除されること

## spanを作成
### spanを作成して戻す
#### 背景
1. UNDO時のrevert処理をfactory（モジュール外に公開する参照用オブジェクト）から取得していました
1. 削除処理を変更するとrevert処理にまで影響が出ていました
1. revert処理は個々のcommandの情報だけで作れる
1. 4.1.8でfactoryを参照せずにロジカルに生成するようにしました

#### 手段
1. saanを作る
1. 戻す

### 最初の単語をspanにする
#### 背景
1. 前の文字が無い場合の境界判定に失敗して無限ループになったことがある

#### 手段
1. 最初の単語をspanにする
1. 戻す

### paragraphの最後の単語をspanにする
#### 背景
1. paragraphの境界判定に失敗するバグがあった気がする

#### 手段
1. paragraphの最後の単語をspanにする
1. 戻す

### 最後の単語をspanにする
#### 背景
1. 続く文字が無い場合の境界判定に失敗して無限ループになったことがある

#### 手段
1. 最後の単語（ピリオドなどがあれば含む）をspanにする
1. 戻す

## 保存と読み込み
### ざっくりとした流れ
#### 背景
1. 保存していない変更があるか状態を持っています
1. 変更があるときにloadしようとすると確認ダイアログを表示します
1. 一度保存すると変更状態をリセットします
1. 確認ダイアログを表示しなくなります
1. 正しく制御できているか確かめます

#### 手順
1. 変更する
1. 読込みする
1. 確認ダイアログが出る
1. キャンセルする
1. 保存する
1. 読込みする
1. 保存する
1. 前回の保存内容と差があること

## Block span

### 作る
1. 通常のspanを作る
1. typeをSentenceに変える
1. Block spanに変わる

### 表示
1. Block spanがピンク色のspanで表示されること
1. Block spanが改行されること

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
1. ctrlを押して複数選択できる
1. shiftを押して範囲選択できる

## annotationなし
### 背景
1. 開発中はannotationなしで開くことがないので、エラーが出ていても見落としが多いです。

### 手段
1. annotationなしでeditorを開く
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
    1. edit-relation

## ステータスバーの表示非表示
### 動作確認
#### 背景
1. 4.1.6でステータスバーのデフォルト非表示になりました
1. status_barオプションで切り替えます
1. 値はonとoffの２つです

#### 手段
1. 属性のstatus_barにonを指定するとステータスバーが表示されること（editor1）
1. 属性のstatus_barを指定しないとステータスバーが表示されないこと（editor2）
1. 属性のstatus_barを指定しなくてもURLでonを指定するとステータスバーが表示されること（editor2）
1. 属性のstatus_barにoffを指定するとURLでonを指定してもステータスバーが表示されないこと（editor3）

## multi tracks
### 正常系
1. multi_tracks.jsonが読み込めること
1. relationにtrack idが表示されること

### 非multi tracks
#### 背景
1. 非multi tracksでもtrack idを表示しようとして、取得できずundefinedを表示していました。

#### 手順
1. 通常のjsonを読み込む
1. relationにundefinedが表示されないこと

### multi tracksを読み込んだ時にalertが出ないこと

#### 背景
1. 一度表示する実装にしたのを外した。正しく修正できたことを確認します。

#### 手順
1. multi_tracks.jsonが読み込む

## ブラウザ対応
1. Safariで開く
`open -a Safari "http://localhost:8000/src/development.html?config=1_config.json&target=1_annotations.json"`
1. Firefoxで開く
`open -a Firefox "http://localhost:8000/src/development.html?config=1_config.json&target=1_annotations.json"`
1. Google Chromeで開く

## term-centric-view
### term-centricになるannotaionの初期表示
1. relationがなく同一typeのentityを複数もつspanがないannotationを指定して初期表示する（editor2）

### 動作確認
1. term-centric-viewに切り替える
1. SettingダイアログのtypeGapの背景色がグレーになり変更できないこと
1. editor上にrelationが表示されないこと

## view-mode
### 設定方法
1. htmlでもurlでも`mode="edit"`が指定されてない（editor3）
1. htmlで`mode="edit"`が指定されているが、urlで`mode="view"`が指定されている

### 振る舞い
1. 要素を選択できない
    1. span
    1. type
    1. entity
    1. relation
1. Typeラベルがリンクになる
1. saveできる
1. loadできる
1. instance-mode、term-centric-modeを切り替えられる
1. TypeGapを変更できる
1. LineHeightを変更できる
1. entityをホバーするとrelationも強調される
