## 概要

MyCryptoの実装内容メモ

- TypeScriptでReactアプリを作りたいときなどに役立つプロジェクト
  - TypeScript + Redux + Ether Wallet + Electron

### 特徴

- Web + Desktop(electron) App
- Typescript + Electron
- フォルダ構成がしっかりしている
  - https://alligator.io/react/index-js-public-interfaces/
  - https://jaysoo.ca/2016/02/28/organizing-redux-application/
  - ただし、redux関連の処理はviewと分離されている
  - view、redux関連の処理はfeatureごとにフォルダ分けされている
    - redux関連処理はviewに混ぜない構成もけっこうあるのでどちらがいいか検討するのがベター

### 利用技術

- TypeScript
- React + Redux
- Web3

- Redux
  - saga
  - selector

## 実装内容

### Redux

featureフォルダで実装されている
