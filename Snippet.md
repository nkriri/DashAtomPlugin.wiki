# スニペットの詳細
## Dashのスニペット（頻出ソース補完）機能
- Atomのスニペット（よく書くコードの補完）機能

|トリガー文字列入力|Enter|補完|
|---|---|---|
| ![snippet_startup_1](snippet_startup_1.PNG) | → |![snippet_startup_2](snippet_startup_2.PNG) |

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



## エージェントの基本構成系
|入力文字列||補完後|説明|
|---|---|---|---|
| (rule) | → | ![snippet_rule](snippet_rule.PNG) | single basic rule |
| (rule-set) | → | ![snippet_ruleset](snippet_ruleset.PNG) | single rule set |
| (property) | → | ![snippet_property](snippet_property.PNG) |  basic properties of agent |
| (message) |→|(Msg :performative @perfName :content (@contentVariable)) = ?msg  //delete-->)|condition to inspect received message and bind to variable ?msg <br>※コメント部分の//delete-->)を手動で消してください|

## メッセージ系
|入力文字列||補完後|説明|
|---|---|---|---|
| (alarmMessage)  | → | (Msg :performative __Alarm :from @alarmID :content (@contentVariable))  | alarm message sent by agent  |
| (initialMessage) | → | (Msg :performative __INIT_I) | initial message on agent startup |
| (startupRule) | → | ![snippet_startup_2](snippet_startup_2.PNG) | rule for agent startup message |
| (startupBPRule) | → | ![snippet_startup_BP](snippet_startup_BP.PNG) | rule for agent startup message with invoke of base-process |
| (removeMessageRule) | → | ![snippet_removeMessage](snippet_removeMessage.PNG) | rule to remove unmatched message |

## 送信系
|入力文字列||補完後|説明|
|---|---|---|---|
| (broadcast) | → | (send :performative @perfName :to _broadcast :content (@ContentVar)) | initial message on agent startup |
| (sendOtherEnv) | → | (send :performative @perfName :to _broadcast :arrival "w1:@HostNameOrIPAddr" :content (@ContentVar)) | action to send message to other environment |
| (sendLongContents) | → | ![snippet_send_long](snippet_send_long.PNG) | action to send message with long contents |

## 結果バインド系
|入力文字列||補完後|説明|
|---|---|---|---|
| (bindSize) | → | (bind ?@hogeVarToBind (size ?@hogeListVar)) | bind size of list to variable |
| (bindPop) | → | (bind ?@hogeVarToBind (pop ?@hogeListVar)) | bind extracted list tail element to variable |
| (bindShift) | → | (bind ?@hogeVarToBind (shift ?@hogeListVar)) | bind extracted list head element to variable |
| (bindControl) | → | (bind ?@hogeVarToBind (control @BPMethod (@methodArgument))) | bind returned value from invoked BP method |
| (bindLookup) | → | (bind ?@hogeVarToBindAgent (lookup :function "@functionName")) | bind searched agent by lookup command |
| (bindTime) | → | (bind ?@hogeVarToBind (current-time)) | bind current time |
| checkListSize | → | ![snippet_check_list](snippet_check_list.PNG)  | condition with checking list size |

## その他
|入力文字列||補完後|説明|
|---|---|---|---|
| (makeFact) | → | (make (@objectName :@hogeAttr ?@hogeVal)) | make fact of OVA format |
| (printVariable) | → | (print "@printTxt" ?@printVar) | action to print variable for debug |
