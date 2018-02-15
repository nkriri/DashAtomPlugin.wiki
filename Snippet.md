# スニペットの詳細
## Dashのスニペット（頻出ソース補完）機能
- Atomのスニペット（よく書くコードの補完）機能

|トリガー文字列入力|Enter|補完|
|---|---|---|---|
| ![snippet_startup_1](snippet_startup_1.PNG) | → |![snippet_startup_2](snippet_startup_2.PNG) |

- タブキーで補完したコードの引数のカーソル移動
  - カーソル移動した状態でそのまま引数内容を入力できる
  - 超便利！

| トリガー文字列入力 | | 補完 | | カーソルが次の変数に移動 |
|---|---|---|---|---|
| ![snippet_bind_1](snippet_bind_1.PNG) | Enter押下→ | ![snippet_bind_2](snippet_bind_2.PNG) | Tab押下→ | ![snippet_bind_3](snippet_bind_3.PNG)|



## エージェントの基本構成系
|入力文字列||補完後|説明|
|---|---|---|---|
| (rule) | → | ![snippet_rule](snippet_rule.PNG) | single basic rule |
| (property) | → | ![snippet_property](snippet_property.PNG) |  basic properties of agent |
| (message) |→|(Msg :performative verifyPolicy :content ( )) = ?msg  //delete-->)|condition to inspect received message and bind to variable ?msg ※コメント部分の//delete-->)を手動で消してください|

## メッセージ系
|入力文字列||補完後|説明|
|---|---|---|---|
| (initialMessage) | → | (Msg :performative __INIT_I) | initial message on agent startup |
| (broadcast) | → | (send :performative @perfName :to _broadcast :content (@ContentVar)) | initial message on agent startup |
| (startupMessage) | → | ![snippet_startup_2](snippet_startup_2.PNG) | rule for agent startup message |
| (removeMessage) | → | ![snippet_removeMessage](snippet_removeMessage.PNG) | rule to remove unmatched message |

## 結果バインド系
|入力文字列||補完後|説明|
|---|---|---|---|
| (bindSize) | → | (bind ?@hogeVarToBind (size ?@hogeListVar) | bind size of list to variable |
| (bindPop) | → | (bind ?@hogeVarToBind (pop ?@hogeListVar)) | bind extracted list tail element to variable |
| (bindShift) | → | (bind ?@hogeVarToBind (shift ?@hogeListVar)) | bind extracted list head element to variable |
| (bindControl) | → | (bind ?@hogeVarToBind (control @BPMethod (@methodArgument))) | bind returned value from invoked BP method |

## その他
|入力文字列||補完後|説明|
|---|---|---|---|
| (makeFact) | → | (make (@objectName :@hogeAttr ?@hogeVal)) | make fact of OVA format |
