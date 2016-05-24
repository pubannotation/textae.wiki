# 受け入れテスト

共通確認項目

- ブラウザの開発ツールを起動して実行して、エラーが出ないこと

## Spanを選んで上キーを押すと表示順で一番上のtypeを選択

1. Spanを作る
2. Spanに`Protein`を追加する
3. Spanに`Gene_expression`を追加する
4. `Protein`を`Regulation`に変更する
5. labelが`Gene_expression`, `Regulation`の順に並ぶこと
6. Spanを選択する
7. `上キー`を押す
8. `Gene_expression`が選択されること

## 起動直後

### 背景

1. `4.4.0`からデフォルト文字列を表示します。
2. annotationがない場合も、エディタはサイズがありクリックできます。
3. 起動時に一番上のエディタを選択する機能を消します。

### -- 手段 --

1. エディタが選択されていないこと（背景色が白い）
2. エディタをクリック
3. エディタが選択されること（背景色がベージュ）

## typeのconfigのundo/redo

### 背景

- オートコンプリートで選択したtypeをconfigに保存します
- undo/redoが可能です

### Entity 追加

1. Termモードにする
2. Entityを選択する
3. `Change Label[W]`ボタンを押す
4. 既存のidを消す
5. `pa`を入力
6. `parent@http://dbpedia.org/ontology/parent`を選択する
7. `OK`ボタンを押す
8. `Select Label [Q]`ボタンをクリックする
9. パレットに`http://dbpedia.org/ontology/parent`があること
10. `http://dbpedia.org/ontology/parent`のラベルが`parent`であること
11. `Unod [Z]`ボタンをクリックする
12. Entityのラベルが変更前に戻ること
13. `Select Label [Q]`ボタンをクリックする
14. パレットに`http://dbpedia.org/ontology/parent`があること
15. `http://dbpedia.org/ontology/parent`のラベルが空であること

### Relation 追加

1. Termモードにする
2. Relationを選択する
3. `Change Label[W]`ボタンを押す
4. 既存のidを消す
5. `pa`を入力
6. `parent@http://dbpedia.org/ontology/parent`を選択する
7. `OK`ボタンを押す
8. `Select Label [Q]`ボタンをクリックする
9. パレットに`http://dbpedia.org/ontology/parent`があること
10. `http://dbpedia.org/ontology/parent`のラベルが`parent`であること
11. `Unod [Z]`ボタンをクリックする
12. Relationのラベルが変更前に戻ること
13. `Select Label [Q]`ボタンをクリックする
14. パレットに`http://dbpedia.org/ontology/parent`がないこと

## undo

### タイプ変更

- タイプを変更する

  1. Entity
  2. Relation

- 戻す

- 選択されないこと

## Modification

### 見た目

1. Entityにnegationだけならx
2. Entityにspeculationだけなら?
3. Entityにnegationてspeculationがついたらxの上に?

### ボタン

1. 選択したEntity/Relationが全てnegation/speculationを持つと押下状態になる

### 編集

1. Entity/Relationを選択し
2. negation/speculationボタンを押下状態にするとx/?がつく
3. negation/speculationボタンを押下状態を解除するとx/?が外れる

### revert

1. RelationモードでEntityのModification編集を戻す
2. RelationモードでRelationのModification編集を戻す

## コピーしたEntityを削除してから貼付ける

1. Entityを選択する
2. コピーする
3. 削除する
4. 別のSpanを選択する
5. 貼付ける

## 重複してコピーしない

1. SpanとそのEntityを選択してコピーする
2. 貼付けたときに重複しないこと

## エディタを選択解除してもSpanとEntityとRelationは選択解除しない

1. 4.4.0の開発中に、エディタのfocus out時に、要素の選択解除をしたら、Entityクリック時にEntityが選択できなくなりました
2. イベントの発生順序がmouse up, focus out, focus inのため、Entity選択後に、選択解除されます

## Termモード

### 背景

1. 4.1.18でtextをRelationより前に表示するようにしました。

### -- 手段 --

1. 編集モードで開く
2. Termボタンをおして(Simpleボタンは押し下げない)、Termモードに切り替える
3. textがRelationとRelationのラベルの手前に表示されること

## 行の高さのスタイル指定

### ステータスバーにline-heightが反映されない

#### 背景

1. 4.4.2でtextae-editorに`line-height`指定したときに、ステータスバーに継承されデザインが崩れました。

#### -- 手段 --

1. editor1のステータスバーの文字が隠れていないこと

### パレットにline-heightが反映されない

#### 背景

1. 4.4.2でtextae-editorに`line-height`指定したときにパレットに継承されデザインが崩れました。

#### -- 手段 --

1. パレットを開く
2. 行の`height`がデフォルト値(Chromeでは11px、Firefoxの日本語版では14px、Firefoxの英語版では12.6px、Safariで12px)であること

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

## Block Spanを選んで上下キー

### Block Spanに変更して、上キーを押しても選択が切り替わらない

#### 背景

1. type変更時に表示するtypeがなくなったときは、typeだけ消してGridを残していた
2. Block Spanかどうかの判定をGridがあるかどうかで判定(4.2.1で追加)
3. typeがないのにlabelを取得しようとしてエラーを起こした
4. typeが0個のときはGridも消すことにした

#### 手段

1. Spanのtypeを全て`Sentence`に変更する
2. SpanがBlock Spanになること
3. typeが表示されていないこと
4. Spanを選択する
5. `上キー`を押す
6. Block Spanが選択されたままであること

## configのlabel属性

### 背景

1. 4.3.0からconfigにlabelを設定できるようになりました

### -- 手段 --

1. config入りannotationを指定してエディタをひらく(1_annotations.json)
2. Entityを選択する
3. `w`キーを押して、typeを`http://www.yahoo.co.jp`に変更します
4. typeの表示が`Regulation`になること
5. Vアイコンを押してReadonly-Termモードに切り替える
6. typeのラベルがリンクになること
7. リンクをクリックすると`http://www.yahoo.co.jp`が開くこと

## namespace

### 背景

1. 4.1.11からannotations.jsonにnamespaceを書けるようになりました。
2. prefixが_baseだとhttpで始まらない全てのtypeに反映されます。
3. uriで指定した値とtypeが結合して、uriになります。
4. prefixが_http以外はprefixと一致した部分が置きかわります。

### -- 手段 --

1. Readonlyモードでprefix.jsonを開く `open http://localhost:8000/dev/development.html?config=1_config.json⌖=prefix.json&mode=View`
2. 最初のSpanのtypeがpubannotation.orgへのリンクになっていること
3. 第二のSpanのtypeが「googleでproteinを検索した結果画面」へのリンクになっていること
4. 第三のSpanのtypeがabc.comへのリンクになっていること(abc.comを開くとabc.go.comへ自動的に遷移します)

### namespaceを更新しない

1. prefix.jsonを開く
2. ソースを表示する
3. namespace に id を追加していないこと

## editorを選択して、editor外をクリックすると、editorが選択解除される

1. フォーカスされない要素をclickしても、エディタを選択解除していませんでした
2. 4.4.2からエディタ外をclick時に、エディタを選択解除します

### -- 手段 --

1. エディタをクリックする
2. エディタが選択されていること（背景色がベージュ）
3. 一番上のinputの横の`Wellcome!`をクリックする
4. エディタが選択解除されること（背景色が白）
5. コントロールバーの`View Mode`アイコンが無効であること
6. コントロールバーの`Term Edit Mode`アイコンが無効であること
7. コントロールバーの`Relation Edit Mode`アイコンが無効であること
8. コントロールバーの`Simple View`アイコンが無効であること
9. コントロールバーの`Setting`アイコンが無効であること

## editorを選択して、editor外inputをクリックすると、editorが選択解除される

1. 4.4.0からエディタのfocus out時に、エディタを選択解除します

### -- 手段 --

1. エディタをクリックする
2. エディタが選択されていること（背景色がベージュ）
3. 一番上のinputをクリックする
4. エディタが選択解除されること（背景色が白）
5. コントロールバーの`View Mode`アイコンが無効であること
6. コントロールバーの`Term Edit Mode`アイコンが無効であること
7. コントロールバーの`Relation Edit Mode`アイコンが無効であること
8. コントロールバーの`Simple View`アイコンが無効であること
9. コントロールバーの`Setting`アイコンが無効であること

### パレットを開いて、エディタを選択解除するとパレットが閉じる

1. エディタをクリックする
2. エディタが選択されていること（背景色がベージュ）
3. Termモードにする
4. Entityを選択する
5. `Select Label [Q]`ボタンをクリックする
6. パレットがボタンの近くに開くこと
7. 一番上のinputをクリックする
8. エディタが選択解除されること（背景色が白）
9. パレットが閉じること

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

## 下キーでSpanとEntityの選択を切り替える

### Safari対応

#### 背景

- SafariにはElement.prototype.closestがない。エラーが起きていた
- 4.3.0でpolyfillを入れて対応

#### 手段

1. Spanを選択
2. 上キーでEntityを選択
3. 下キーでSpanを選択

## Block Span

### Block Spanを通常のSpanに戻したら、Entityが表示されること

#### 背景

1. 4.2.1から発生
2. 上キーの移動可能チェックにGridのDOMの有無を使うことにした
3. EntityがなくなったpaneとGridを消す
4. Entityのtypeを変更時に、新しいEntityを作って、古いEntityを消す順に変更
5. Entityの削除で、同じtitleのDOMの一つ目だけが取れていたため、通常Spanでは上手く動いた
6. Block Spanは古いEntityがないため、新しいEntityを削除した
7. 処理順を、古いEntityを削除、新しいEntityを作成、EntityがなくなったpaneとGridを消すの3段階に変更して、対応

#### 手段

1. Termモードにする
2. 通常のSpanを作る
3. typeをSentenceに変える
4. Block Spanに変わる
5. typeをProteinに変える
6. SpanにtypeとEntityが表示されること

### Block Spanに他のtypeをつけたら折り返しをやめる

#### 背景

Block SpanにSentence以外のtypeを作ると上手く表示できない。

1. Gridはdivなので折り返せない。位置がズレる
2. Block Spanでなくなった時にGrid位置が再計算しないとズレたままになる
3. Block SpanにSentence以外のtypeをつけたら、通常Spanになって正しい位置に表示されることを確認

#### -- 手段 --

1. 行を越えるSpanを作る
2. 折り返さないこと
3. typeをSentenceに変える
4. Block Spanに変わる
5. 折り返すこと
6. 他のtypeを追加する
7. 折り返しをやめること
8. 追加したtypeの高さがBlock Spanの真上であること
9. 追加したtypeの幅がBlock Spanと同じであること
10. 追加したtypeの左端がBlock Spanと同じであること
11. 色はピンクのままであること
