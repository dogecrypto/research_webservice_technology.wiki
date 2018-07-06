## 概要

* チャット実装調査
* GiftedChatがいいか
  * GiftedChatは日本語対応に問題がある
* Chat Kitみたいなのでもいいかな？

## 記事

* https://pusher.com/tutorials/chat-app-react-native-gifted-chat
  * わりと良さげ、導入してみるか
  * まだバグってるな、Firebase使うか？ 

* https://blog.callstack.io/simple-chat-app-with-react-native-part-ii-e3d8fd9c6cd4

* https://blog.expo.io/how-to-build-a-chat-app-with-react-native-3ef8604ebb3c?gi=77da8c975421
  * ココらへん参考にすればいい感じ
  * https://snack.expo.io/@bacon/firebase-basic-chat

* Back to react-native@0.53 fix this, looking forward the official release.
* 0.53に戻すのもありかな。。。

```
react-native init --version="0.53.0" MyNewApp
```

## GiftedChat

* Send componentでのalwaysShowSend対応
  * developにはあるがまだ対応していない
  * 0.53で開発推奨、補完バグあり

* asia keyboardへの対応不足
  * 補完されない致命的なバグあり
  * GiftedChatのonInputTextChanged魔改造する必要あり
  * 面倒だな
  * 0.53にしたら直った

* InputToolbar、Composerあたりの問題かもしれん
* youtube対応したい

* 調整例
  * https://gist.github.com/dogecrypto/2353acc2a5bc08b18f9db0ec4ffa6836


* Slack styleもいいね
  * https://github.com/FaridSafi/react-native-gifted-chat/blob/master/example-slack-message/src/App.js

* https://console.firebase.google.com/u/0/
* https://github.com/facebook/react-native/issues/18403
* https://github.com/facebook/react-native/issues/12599
  * react nativeのバグっぽいね
* https://github.com/facebook/react-native/pull/18456#issuecomment-392472616

## link

* https://github.com/FaridSafi/react-native-gifted-chat
* https://github.com/jevakallio/react-native-chat-tutorial
* https://pusher.com/chatkit
* https://github.com/shoutem/school.git