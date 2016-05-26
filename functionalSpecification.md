# TextAE エディタの機能仕様

## ユーザインタフェース
### アノテーションのセーブ・ロード
URLまたはローカルファイルの二つを使用できます。

#### ロード

URLを指定する場合は

1. [Acess]アイコンをクリック
1. Serverにurlを入れて[OK]ボタンをクリック

ローカルファイルを使う場合は「ファイルを選択」をクリックしてファイルを選びます。

#### セーブ

URLを指定する場合は

1. [Save]アイコンをクリック
1. Serverにurlを入れて[OK]ボタンをクリック

ローカルファイルを使う場合は「ファイルを選択」をクリックしてファイルを選びます。

### UNDO・REDO

####　UNDO

[Undo]アイコンをクリックするたびに直前の変更を取り消します。
メモリがあるかぎり操作を保存します。UNDOします。
アノテーションを「ロード」すると保存した操作を破棄します。

#### REDO

[Redo]アイコンをクリックするとUNDOを取り消します。
UNDOして操作するとREDOできなくなります。
アノテーションを「ロード」すると保存した操作を破棄します。

### SpanのReplication

単一のSpanを複製します。

#### 手動

選択したSpanと同じ単語をSpanにします。

1. ReplicateしたいSpanを選択します。
2. [Replicate Span annotation]アイコンをクリックすると、選択したSpanと同じ単語がSpanになります。

#### 自動

[Auto replicate]アイコンを押下状態にすると、Span追加時に自動的にReplicationを行います。


### 編集機能

#### アノテーションの追加

##### Spanを追加してEntityを追加

1. 文字を選択してSpanを追加
1. [New Entity]アイコンをクリックしてEntityを追加

##### 既存のSpanにEntityを追加

1. Spanを選択（複数可）
1. [New Entity]アイコンをクリックしてEntityを追加

#### アノテーションの変更

既に使用しているTypeに変更する場合

1. Entityを選択（複数可）
1. [Select label]アイコンをクリックしてEntityを変更

新しいTypeを追加する場合

1. Entityを選択（複数可）
1. [Change label]アイコンをクリックしてEntityを変更
1. ダイアログが表示されるので、新しいType名を入力

#### アノテーションの削除
##### Entityを選択して削除

1. Entityを選択（複数可）
1. [Delete]アイコンをクリックしてEntityを削除

##### Spanを選択して削除

1. Spanを選択（複数可）
1. [Delete]アイコンをクリックしてSpanとその上のすべてのEntityを削除

### コピーアンドペースト

#### コピー

##### Entityを選択してコピー

1. Entityを選択（複数可）
1. [Copy]アイコンをクリックしてEntityをコピー

##### Spanを選択してコピー

1. Spanを選択（複数可）
1. [Copy]アイコンをクリックしてSpanの上のすべてのEntityをコピー

#### ペースト

1. Spanを選択（複数可）
1. [Paste]アイコンをクリックしてコピーしたEntityを貼り付ける

### 設定

#### 行の高さ

対象ドキュメントの行間を広げることが出来ます。

1. [Setting]アイコンをクリック
1. Line Heightの値を変更する（初期値4）

#### ビューモード

Instance/Relation View モードでは、Entityが複数のInstanceを持ちInstance同士をRelationで結ぶことが出来ます。
※Relationの編集機能は未実装です。

1. [Setting]アイコンをクリック
1. Instance/Relation View　にチェックを入れる


