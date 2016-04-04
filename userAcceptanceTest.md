# 受け入れテスト
共通確認項目
- ブラウザの開発ツールを起動して実行して、エラーが出ないこと

## 手動Replicate時に元spanのtypeをコピーすること
### 背景
1. 4.4.1でspanをレプリケーションする際につけるtypeをdefaultから、元spanについているtypeに変更しました

### 手段
1. Termモードにする
2. 文字列`gene`のspanにtypeを二種類以上作る
3. spanを一つだけ選択する
4. `Replicate`ボタンを押下する
5. レプリカが作られること
6. レプリカに、選択していたspanのtypeのentityが一つずつ作られること

## レプリケーション機能
### 手動Replicate
#### Boundary Detection有効時の動作
1. Spanを選択する
2. `Replicate`ボタンを押下する
3. 単語単位でレプリカが作られること

#### Boundary Detection無効時の動作
1. Spanを選択する
2. `Replicate`ボタンを押下する
3. 文字単位でレプリカが作られること

### 自動Replicate
#### Boundary Detection有効時の動作
1. `Auto Replicate`ボタンを押下状態にする
2. 単語の一部を選択する
3. 単語単位でレプリカが作られること

#### Boundary Detection無効時の動作
1. `Auto Replicate`ボタンを押下状態にする
2. 単語の一部を選択する
3. 文字単位でレプリカが作られること

## 削除ボタンが有効になる
### 背景
1. 4.4.1開発中のバグ
2. 選択モデル中のリファクタリング中に、関数を呼ぶべきところを()をつけずに呼んでいました

### Termモード
1. Termモードにする
2. Entityを選択する
3. 削除ボタンが有効になること
4. Spanを選択する
5. 削除ボタンが有効になること

### Relation-editモード
1. Relation-editモードにする
2. Relationを選択する
3. 削除ボタンが有効になること

## 選択中に削除すると右の要素を選択する
### Span
1. Spanを選択する
2. Spanを削除する
3. 右のSpanが選択されること

### Entity label
1. Entity labelを選択する
2. Entity labelを削除する
3. 右のEntity labelが選択されること

### Entity
1. Entityを選択する
2. Entityを削除する
3. 右のEntityが選択されること

### Relationは選択解除
1. Relationを選択する
2. Relationを削除する
3. 選択解除されること

## spanを縮めて消した時に、次のspanを選択
### 背景
1. 4.4.1で対応
2. ボタンか`d`キーでspanを削除した時は、右のspanを選択していたが、spanを縮めて削除した時は選択していなかった

## Boundary Detection有効時
### spanの耳をひっぱてちぢめる
1. Termモードにする
2. `Boundary Detection`ボタンを押下状態にする
3. spanを選択せずに右から縮めてspanを消す
4. 右のspanが選択されること
5. spanを選択せずに左から縮めてspanを消す
6. 右のspanが選択されること
7. spanを選択して右から縮めてspanを消す
8. 右のspanが選択されること
9. spanを選択して左から縮めてspanを消す
10. 右のspanが選択されること

### spanをまたいでちぢめる
1. Termモードにする
2. `Boundary Detection`ボタンを押下状態にする
3. spanを選択せずに右から縮めてspanを消す
4. 右のspanが選択されること
5. spanを選択せずに左から縮めてspanを消す
6. 右のspanが選択されること
7. spanを選択して右から縮めてspanを消す
8. 右のspanが選択されること
9. spanを選択して左から縮めてspanを消す
10. 右のspanが選択されること

## Boundary Detection無効時
### spanの耳をひっぱてちぢめる
1. Termモードにする
2. `Boundary Detection`ボタンを押上状態にする
3. spanを選択せずに右から縮めてspanを消す
4. 右のspanが選択されること
5. spanを選択せずに左から縮めてspanを消す
6. 右のspanが選択されること
7. spanを選択して右から縮めてspanを消す
8. 右のspanが選択されること
9. spanを選択して左から縮めてspanを消す
10. 右のspanが選択されること

### spanをまたいでちぢめる
1. Termモードにする
2. `Boundary Detection`ボタンを押上状態にする
3. spanを選択せずに右から縮めてspanを消す
4. 右のspanが選択されること
5. spanを選択せずに左から縮めてspanを消す
6. 右のspanが選択されること
7. spanを選択して右から縮めてspanを消す
8. 右のspanが選択されること
9. spanを選択して左から縮めてspanを消す
10. 右のspanが選択されること

## 保存と読み込み
### ざっくりとした流れ
#### 背景
1. 保存していない変更があるか状態を持っています
2. 変更があるときにloadしようとすると確認ダイアログを表示します
3. 一度保存すると変更状態をリセットします
4. 確認ダイアログを表示しなくなります
5. 正しく制御できているか確かめます

#### 手順
1. 変更する
2. 読込みする
3. 確認ダイアログが出る
4. キャンセルする
5. 保存する
6. 読込みする
7. 保存する
8. 前回の保存内容と差があること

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
