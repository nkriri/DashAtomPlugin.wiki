# 開発や修正に当たってのガイド
- [参考ページ](https://note.nkmk.me/atom-add-snippets/)
- [参考２](http://blog.takuji31.jp/entry/hatenaac2016)
- 開発してコード変更したら，Ctrl+Shift+F5でウィンドウリセットすると，変更したコードを反映

# ハイライト機能

## ハイライト対象設定ファイル
- 場所： \grammars\dash.cson
- fileTypes
  - この設定を自動適用するファイル拡張子
- patterns
    - ハイライト対象とするソースコードの正規表現
    - 中括弧{}で囲まれた部分に一つの種類のハイライト設定を書く
    - match: ソースコード中でハイライトする部分が抽出できる正規表現
    - name: 上の正規表現でヒットした部分のソースが当てはまる分類のタグ
      - 各分類の定義は[TextMate](http://manual.macromates.com/en/language_grammars#naming_conventions)に準拠
      - [Qiitaの記事](https://qiita.com/Maxfield_Walker/items/51af2984b7a628c41a94#name%E3%81%AE%E5%91%BD%E5%90%8D%E8%A6%8F%E5%89%87)にも一部タグの解説有り

## 色設定ファイル
- 場所：  \styles 以下のファイル
- base.less ベースとなる基本カテゴリのタグと色の名前の対応付け
- language-dash.less 上の定義されていない独自のカテゴリ向けの対応付け
- colors.less 色のタグと実際の16進数の色コードの定義

- https://qiita.com/kujirahand/items/4733f880eb5e1dbb6837

# 補完機能
ファイル場所：settings\language-dash.cson
## 補完候補の設定
- 補完は事前定義された各カテゴリ（シンボルと呼ばれる）で設定
- シンボル
  - 一覧はautocomplete-plusの[wiki](https://github.com/atom/autocomplete-plus/wiki/SymbolProvider-Config-API)の下の方に記載
  - class : クラス．Dashでいうエージェントの構成要素とか？
  - constant 予約された定数 \__INIT_Iとか
  - builtin： ビルトインの予め用意された関数． エージェントで定義されてるアクションとか
- 補完候補
  - 各シンボルの中にある suggestions のカッコ\[\]の中
  - 書き方
    - [コマンドだけ書く方式](http://blog.takuji31.jp/entry/hatenaac2016#SymbolProvider-Config-API)
    - [引数や返戻値など詳しく書く方式](https://github.com/atom/language-less/blob/master/settings/language-less.cson)
    - 前者だと文字補完だけ．後者だとコマンドの説明とか引数の定義を見ながらコーディング可
  - 詳しい書き方
    - [定義できる要素](https://github.com/atom/autocomplete-plus/wiki/Provider-API#suggestions)
    - type ： 定義する補完候補の種類．
      - class： エージェントの構成要素（rule, knowledgeとか）
      - function：エージェントの持つ定義されたアクション
      - constant：予約された定数（\__INIT_Iとか）
    - snippet ： 補完する文字列
      - ${1:arg1} ： 一つの引数の定義
        - 1: 引数の並び順の番号
        - arg1： 引数の名前（わかりやすい名前にしておくと，コーディングのときにベター）
      - $0：引数とか書き終わった最後にかならず書いておくこと．
    - description ： 補完する文字列の説明．コーディング中に補完候補を選ぶときに見れる説明
      - アクションの意味
      - 引数の意味
      - 返戻値や動作の制約などの注意も書いておくと，Dashのマニュアルページ見ずにコーディング可
    - descriptionMoreURL ： 補完候補のドキュメントがあるページのURL．
    - leftLabel：返戻値について書く．型とか？
    - rightLabel：

# スニペット機能
- [参考](https://note.nkmk.me/atom-add-snippets/)
- よく入力するコードとかを，特定文字列入力してタブ押したら，全部入力してくれるやつらしい
- [snippet補完候補の定義一覧](Snippet.md)にユーザ向けの定義の説明記載
- snippets/dash-snippet.scon に補完内容定義
  - 1段階目: 説明 （補完時のポップアップ画面の右側に表示）
  - prefix: 補完のトリガーとなる文字列
  - body: 補完後の文字列

## エディタ設定
- editorタグの中
  - commentStart： コメントの開始文字列
  - increaseIndentPattern：インデントを増やす（1段階字下げする）対象とする文字列の正規表現
  - decreaseIndentPattern：インデント減少 上と逆
  - foldEndPattern：折りたたみする最後の行の文字列の正規表現
