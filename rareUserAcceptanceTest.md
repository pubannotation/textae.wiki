# 極めて稀にやるテスト

## Termになるannotationを初期表示するときに行の高さが自動調整されること

### 背景

1. 4.4.2で、annotationsを読み込み時にEditモードにするかViewにするかを、現在のモードで判断していたのをmodeパラメータから判断することにした
2. 初期化時にもmodeパラメータに応じてtermかterm-viewかにモード遷移することで、1を実現していた
3. Termになるannotationsを読み込んだときに、モードが遷移せず行が再計算されなかった
4. 4.4.3で、初期化時はInitモードのままにし、読み込み時にmodeパラメータを元に判断するように修正

### -- 手段 --

1. [http://localhost:8000/dev/development.html?config=1_config.json%3Faaa⌖=http://pubannotation.org/projects/ICD10/docs/sourcedb/PubMed/sourceid/10024669/annotations.json](http://localhost:8000/dev/development.html?config=1_config.json%3Faaa&target=http://pubannotation.org/projects/ICD10/docs/sourcedb/PubMed/sourceid/10024669/annotations.json) を開く
2. typeが上の行にかぶらないこと

## 行の高さのスタイル指定 grunt dist用

### 他のdivに影響を与えない

1. `open "http://localhost:8000/dist/demo/bionlp-st-ge/demo-cdn.html?mode=edit"`
2. `2_annotation.json`を開く
3. 新しいEntityを追加する
4. Termモードに切り替える
5. Spanを選択できること

### line-heightを指定しない時の最低値は41px

1. `open "http://localhost:8000/dist/demo/bionlp-st-ge/demo-empty.html"`
2. `2_annotation.json`を開く
3. `textae-editor__body__text-box`の`line-height`が41pxであること

## ダイアログ表示時のベールが欠けない

### 背景

1. jQuery UI 1.10.4のcssを使うとベールが欠けていました。

### -- 手段 --

1. `open 'http://localhost:8000/dist/demo/bionlp-st-ge/demo-cdn.html'`
2. Settingダイアログを開く
3. ベールが欠けないこと

## grunt dev

### 背景

1. ubuntuでgrunt-browserifyの一部のバージョンでモジュールを解決できないエラーが出ました

### -- 手段 --

1. ubuntuで`grunt dev`できること

## Firofoxでのみ起こるバグ

### 背景

1. Firofoxでのみ起こるバグがありました。

### -- 手段 --

1. FirefoxでRelationを作る
2. Firefoxでinline annotationを開く(editor4)
3. コントロールバーのアイコンに無効のものがあること

## WindowsのChromeまたはEdgeで最大化ボタンを押した時にGridの位置がズレる

### 背景

- 4.4.3で発見
- リサイズに合わせてGridが移動したあとにSpanが移動しているようにみえる
- リサイズ時のGridの移動を二回行うことで解消
- 本当はキューとかで管理して、最後のGrid移動の後に一回だけ追加したい

### -- 手段 --

- development.htmlを編集してeditorを一つにする
- <http://pubannotation.org/projects/ICD10/docs/sourcedb/PubMed/sourceid/10024669/annotations.json> を開く
- 最大化ボタンを何度か押す
- GridとSpanの位置がずれないこと

## アイコンの並び順

### 背景

1. 以前は`i`がありました。削除しました
2. 4.1.12で高さ調整アイコンを追加しました
3. 4.1.13で`setting`アイコンをギアに変更しました
4. 4.1.17でアイコンの並び順を変更しました

### -- 手段 --

1. 一番右に`i`アイコンが表示されないこと
2. 左から次の順でアイコンが並ぶこと
  1. Import
  1. Upload
  1. View Mode
  1. Term Edit Mode
  1. Relation Edit Mode
  1. Simple View
  1. Adjust LineHeight
1. 一番右にキーボードヘルプアイコンが表示されること
1. 右から2番目にギアのアイコンが表示されること
