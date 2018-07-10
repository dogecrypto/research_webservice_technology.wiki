## 方法

最近はtypescript利用してるケースが多いので調査

awesome react, typescript, electronあたりで調査するのもあり

有力なプロジェクトの調査するのもいいね

### 簡単な方法

create-react-appで--scripts-versionを指定するとよい

```
create-react-app my-app --scripts-version=react-scripts-ts
```

* https://github.com/Microsoft/TypeScript-React-Starter

### node libraryの利用方法

definitelytypedを利用するとよい

* http://definitelytyped.org/

## Electron対応方法

React, Reduxも対応してるとなお良い

boilerplate使うとよさげ？

* https://github.com/electron/electron-quick-start-typescript
  * 公式のboilerplateがあった
  * これベースでいい？
  * React, Redux設定めんどいな
  * ただのサンプルとみたほうがよさそう

### WebアプリとElectronアプリの両方対応

## React-native対応方法


## 記事

* https://github.com/sindresorhus/awesome-electron

* https://github.com/dzharii/awesome-typescript

* https://github.com/enaqx/awesome-react

* https://electronjs.org/blog/typescript

* https://blog.scottlogic.com/2017/06/06/typescript-electron-webpack.html

## 参考プロジェクト

* https://github.com/MyCryptoHQ/MyCrypto
  * typescript + electron

* https://github.com/bitpay/copay
  * typescript + Cordova

## template

* https://github.com/electron/electron-quick-start-typescript

* https://github.com/iRath96/electron-react-typescript-boilerplate

* https://github.com/Microsoft/TypeScript-React-Starter