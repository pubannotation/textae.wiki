# 受け入れテスト
共通確認項目
- ブラウザの開発ツールを起動して実行して、エラーが出ないこと

## Relationの編集
### 作る、変える、消す
1. Spanを２つ作る
2. Relationモードにする
3. Relationを作る
4. 作ったRelationが選択される
5. Relationのpredicateを変更する
6. Relationの線が細くならないこと
7. Modificationを追加する
8. 作ったRelationを消す
9. Entityを片方消す
10. Spanが残っていたらSpanを消す（SpanのEntityがゼロ個になると、Spanは自動的に削除されます）
11. 全て戻す

## ステータスバーの表示非表示
### 動作確認
#### 背景
1. 4.1.6でステータスバーのデフォルト非表示になりました
2. status_barオプションで切り替えます
3. 値はonとoffの２つです

#### -- 手段 --
1. 属性のstatus_barにonを指定するとステータスバーが表示されること（editor1）
2. 属性のstatus_barを指定しないとステータスバーが表示されないこと（editor2）
3. 属性のstatus_barを指定しなくてもURLでonを指定するとステータスバーが表示されること（editor2）
4. 属性のstatus_barにoffを指定するとURLでonを指定してもステータスバーが表示されないこと（editor4）

## Spanの編集制限
### 子を親の外までのばす
1. 子を親の外までのばす
2. alertが表示されること

### 子を選択して親の外までのばす
1. 子を選択する
2. 子を親の外までのばす
3. テキストの選択が解除されること

### 親を子をかぶってちぢめる
1. 子が複数単語の親子spanを作る
2. 親を子の単語の途中まで縮める
3. alertが表示されること

### 親を選択して、子をかぶってちぢめる
1. 子が複数単語の親子spanを作る
2. 親を選択する
3. 親を子の単語の途中まで縮める
4. テキストの選択が解除されること

### となりのSpanの途中までのばす
1. となりのSpanの途中までのばす
2. となりのSpanが1語で、`Boundary Detection`が有効なら、選択範囲が隣の語全体まで伸びて、のばせる

### 重複したSpanは作れない
1. Spanになっている単語をマウスオーバーで選択する
2. 文字列として選択できないこと
3. Spanができないこと

## Block Span
### 作る
1. Termモードにする
2. 通常のSpanを作る
3. typeをSentenceに変える
4. Block Spanに変わる

### 表示
1. Block Spanがピンク色のSpanで表示されること
2. Block Spanが改行されること（一語は改行しない）

### 編集
1. のびる
2. ちぢむ
3. コピーできる
4. 貼付けできる
5. 削除できる
6. typeを変えられる

### 選択
1. ctrl（Macの場合はCmd）を押してSpanを複数選択できる
2. shiftを押してSpanを範囲選択できる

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

## モデルからModificationを削除
### 背景
1. Modificationの表示だけ消してモデルから消さないバグがありました
2. 同じIDのEntityを作った時に最初からModificationがついて表示されていました
3. 同じIDのRelationを作った時に最初からModificationがついて表示されていました
4. 4.4.1でEntity => Relation => Modificationの連鎖削除時に、モデルから消さないバグを修正しました

### Entity
1. Entityを作る
2. 作ったEntityにModificationをつける
3. 作ったEntityを消す
4. Entityを作る
5. 作ったEntityにModificationがつかないこと

### Relation
1. Relationを作る
2. 作ったRelationにModificationをつける
3. 作ったRelationを消す
4. Relationを作る
5. 作ったRelationにModificationがつかないこと

### RelationをEntityから消す
1. Relationを作る
2. 作ったRelationにModificationをつける
3. 作ったRelationを親entityを選択して消す
4. Relationを作る
5. 作ったRelationにModificationがつかないこと

## 親子Span編集
### typeを２つ持つSpanに親を作る
#### 背景
1. gridの高さを子のSpanのtypeにかぶらないように上にずらしています

#### 手順
1. typeを二つ持つSpanに親を作る
2. 親のtypeが二つのtypeの上に表示されること

### 入れ子Spanを編集
1. 子のSpanを親の範囲内でのばす
2. 親のSpanを子にかぶらないようにちぢめる
3. 戻す

### 同じサイズに
1. 親を子と同じサイズに縮める
2. 消える

### 選択したSpanをのばす、ちぢめる
1. 親のSpanを選択
2. 子の上からのばす
3. 子のSpanを選択
4. 親の範囲外からちぢめる
5. 戻す

### 親子Spanを入れ替える
1. 親Spanと子Spanの片側をあわせる
2. 親Spanの合っていない側を子Spanの内側に寄せる
3. 親と子のtypeの位置が入れ替わること

## バウンダリー
### 動作確認
#### 背景
1. テキストをドラッグするとdelimiter characterまで自動的に調整してくれる機能があります
2. 4.1.7で、この機能を`Boundary Detection`ボタンでOn/Offできるようになりました
3. ショートカットキーは`b`です

### -- 手段 --
1. `Boundary Detection`ボタンを押下状態にする
2. 単語の一部を選択する
3. 単語全体がSpanになること
4. `Boundary Detection`ボタンを押上状態にする
5. 単語の一部を選択する
6. 単語の選択部分がSpanになること

### Spanを延ばす縮める
#### Boundary Detection有効時の動作
1. Spanをのばす
2. 右に
3. 左に
4. Spanをちぢめる
5. 戻す
6. 単語単位で変更されること

#### Boundary Detection無効時の動作
1. Spanをのばす
2. 右に
3. 左に
4. Spanをちぢめる
5. 戻す
6. 文字単位で変更されること

### 隣の単語と単語の一部がSpanになっているときに残りをSpanにする
#### Boundary Detection有効時の動作
1. 隣の単語と単語の一部までがSpanになっている単語（causative）の、残りの部分を選択する
2. Spanができないこと
3. テキストの選択が解除されること

#### Boundary Detection無効時の動作
1. 隣の単語と単語の一部までがSpanになっている単語（causative）の、残りの部分を選択する
2. Spanができること

### Boundary Detectionの境界検出
#### 背景
1. 前の文字が無い場合の境界判定に失敗して無限ループになるバグがありました。
2. 4.1.8で対応しました。

#### パラグラフの端っこでのBoundary Detection
1. `Boundary Detection`ボタンを押下状態にする
2. 最初の単語をSpanにする
3. パラグラフの最後の単語をSpanにする
4. 最後の単語（ピリオドなどがあれば含む）をSpanにする
5. 全て戻す

#### Boundary Detection有効時に先頭の文字を含み区切り文字を含まないSpanを縮める
1. 一番先頭の単語を区切り文字（空白やハイフン）を含めずにSpanにする
2. 後ろから前に縮める
3. 無限ループになって固まらないこと
4. Spanが削除されること

## Relation付きのSpanを伸ばす/縮める
1. Termモードにする
2. Relation付きのSpanを伸ばす/縮める
3. Relationが選択されないこと

## パラグラフ
### パラグラフをまたいでSpanを作成できない
1. パラグラフをまたいでテキストを選択する
2. Alertが表示されること

## ステータスバーの表示
### annotationsファイルをURLで読み込んだとき
1. 相対URLパスで読み込んだとき、ファイルの絶対パスが表示されること（editor1）
2. 絶対URLパスで読み込んだとき、ファイルの絶対パスが表示されること（editor2）
3. 相対URLパスで読み込んだとき、リンクが開けること（editor1）
4. 絶対URLパスで読み込んだとき、リンクが開けること（editor2）

### annotationsファイルをローカルファイルから読み込んだとき
1. annotationsファイルのファイル名と`(local)`が表示されること

### annotationsをinlineで指定したとき
1. inlineでannotationsファイルを読み込んだ場合は`inline`が表示されること（editor4）

## Relationのラベルからテキストを選択してエラーが起きないこと
### 背景
1. 4.4.0の開発中
2. 同一パラグラフ内にしかspanを作成できません
3. span作成、編集時に同一パラグラフ内の操作かチェックします
4. Relationのラベルから選択した場合、Relationのラベルは`textae-editor__body__annotation-box`の子孫です
5. `textae-editor__body__text-box__パラグラフ`の子孫ではないため、パラグラフが取得できません
6. パラグラフの比較を`id`で行っていたので、パラグラフが取得できなかった時に、`id`が取得できずエラーが起きていました
7. 取得した要素は直接比較可能なので、`id`での比較をやめました

### -- 手段 --
1. Relationのラベル上でマウスダウン
2. text上でマウスアップ
3. `It is ambiguous for which span you want to adjust the boundary. Select the span, and try again.`がアラート表示されること
4. エラーが起きないこと

## Relationのラベル
1. Relationモードにする
2. RelationのラベルをクリックするとRelationが選択される
3. RelationのラベルをホバーするとRelationがホバーされる

## 既存の要素を消す
### メイン
1. Relationを消す
2. Entityを消す
3. Spanを消す
4. RelationのあるSpanを消す
5. RelationのあるEntityを消す
6. 全て戻す
7. 選択されないこと
8. やり直す
9. 全て戻してからやり直すのを4回繰り返す
