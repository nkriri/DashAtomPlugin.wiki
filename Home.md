# 関連ページ
- Top・機能説明ページ（このページ）
- [導入方法](Installation)
- [snippet補完候補の一覧](Snippet)
- [開発ガイド・設定ファイル場所](Develop)
- [pluginカスタマイズ用開発環境の導入](DevelopSetup)
- [既知のバグ・改善案](https://github.com/nkriri/DashAtomPlugin/issues)

# プラグインの機能
## ソース色付け（ハイライト）機能
-Dashファイルの文法に従っている（はず）

| | |
|---|---|
|プラグイン適用前|![dash_atom_code_non_highlight](dash_atom_code_non_highlight.PNG)|
|  | ↓ |
| プラグイン適用後 | ![dash_atom_code_highlight](dash_atom_code_highlight.PNG) |

## Dashのソースコード補完
- 3文字入力した際の一致する補完候補の提案
  - ビルトイン関数（loadBPとかinspectとか）
  - エージェントの基本要素・クラス（agentとかknowledgeとかpropertyとか）
  - 予約済定数（\__INIT_Iとか__broadcastとか）
- 選択した補完候補の仕様とマニュアルページへのリンクの表示(下のMore...の部分をクリック)

- 補完ウィンドウ消えてしまったらCtrl+Space押下
- バグが発生する場合あり．詳細は[ページ最下部参照](Home#%E6%97%A2%E7%9F%A5%E3%81%AE%E3%83%90%E3%82%B0)を参照
- 補完後のTabキーによる効率的な変数・引数の入力

| | |
|---|---|
|一部入力|![dash_atom_completion_1](dash_atom_completion_1.PNG) |
| Enter押下 | ↓  （More...をクリックした場合，マニュアルのページにジャンプ） |
| アクション補完 | ![dash_atom_completion_2](dash_atom_completion_2.PNG)|

## Dashのスニペット（頻出ソース補完）機能
- Atomのスニペット（よく書くコードの補完）機能

| | |
|---|---|
|トリガー文字列入力|![snippet_startup_1](snippet_startup_1.PNG)|
|  | ↓ Enter押下 |
| 補完 | ![snippet_startup_2](snippet_startup_2.PNG)|

- タブキーで補完したコードの引数のカーソル移動
  - カーソル移動した状態でそのまま引数内容を入力できる
  - 超便利！

| | |
|---|---|
|トリガー文字列入力|![snippet_bind_1](snippet_bind_1.PNG)|
|  | ↓ Enter押下  |
| 1つ目の引数にカーソル | ![snippet_bind_2](snippet_bind_2.PNG)|
|  | ↓ Tab押下 |
| 2つ目の引数にカーソル | ![snippet_bind_3](snippet_bind_3.PNG)|


- Dashのよく入力するコード補完
  - [snippet補完候補の一覧](Snippet)
  - 補完ウィンドウ消えてしまったらCtrl+Space押下
  - properties（ネームサーバ・lookupを利用したエージェント検索用ファクトから構成
    - create (author)
    - function
    - comment
  - 一つの知識（rule）
  - ファクト作成
  - popやsize，controlなどの結果を変数にbindするアクション
  - エージェント起動時の処理ルール
  - 条件不一致時のメッセージ消去ルール

## ソースコード折りたたみ
- 一つのカッコをブロックとして折りたたみ
- 大量にルールが有る時に便利
- 全て折りたたみ，関連のあるルールのみ展開すると開発しやすい

|操作|キー|
|---|---|
| 折りたたみ | Alt+Ctrl+[ |
| 開く | Alt+Ctrl+] |
| 全て折りたたみ | Alt+Ctrl+Shift+[ |
| 全て開く | Alt+Ctrl+Shift+] |
| N階層目の折りたたみ | Ctrl+k押してからCtrl+N |

- ルールやルールセット，アクションなどで関係ない部分を折りたたみで非表示に


| | |
|---|---|
|折りたたみ前|![dash_atom_fold_1](dash_atom_fold_1.PNG)|
|  | ↓ Ctrl-k, Ctrl-3を連続で押下  |
| ルール(3階層目)折りたたみ | ![dash_atom_fold_2](dash_atom_fold_2.PNG)|


## 既知のバグ
- 補完候補に表示されていてもEnter押したら補完されない
  - 補完候補が白の太字で表示されている部分だけ入力してCtrl-Space押下してみてください
  - 一度このバグが発生するとリフレッシュするまで以後正常に補完されない
  - Ctrl+Shift+F5でリフレッシュして再試行

| | |
|---|---|
|一部入力|![bug1_1](bug1_1.PNG)|
|  | ↓ Enterで保管しようとすると・・・  |
|補完されない！|![bug1_0](bug1_0.PNG)|
|  | ↓ Ctrl-Space押下で再度トライ  |
|一部入力|![bug1_1](bug1_1.PNG)|
|  | ↓ 白太字になっている"look"まで削る  |
|白太字と現在の文字一致 | ![bug1_2](bug1_2.PNG)|
|  | ↓ 白太字部分まで削ってEnter |
| 補完成功 | ![bug1_3](bug1_3.PNG)|
|   | ※これでダメなら，Ctrl+Shift+F5でリフレッシュして再試行  |

- 一行にカッコが複数あり，入れ子になっている場合は正常に折りたたまれない
  - 入れ子になっているものを改行し，一行に複数組のカッコ( )入れない
- [既知のバグ・改善案](https://github.com/nkriri/DashAtomPlugin/issues)
