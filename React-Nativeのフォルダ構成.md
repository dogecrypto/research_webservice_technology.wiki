## 概要

React-Nativeアプリのフォルダ構成に関する調査

## 現状の構成

ignite-ir-boilerplate-bowserの構成がよさそう

```
ignite-project
├── src
│   ├── app
│   ├── i18n
│   ├── lib
│   ├── models
│   ├── navigation
│   ├── services
│   ├── theme
│   ├── views
├── storybook
│   ├── views
│   ├── index.ts
│   ├── storybook-registry.ts
│   ├── storybook.ts
├── test
│   ├── __snapshots__
│   ├── storyshots.test.ts.snap
│   ├── mock-i18n.ts
│   ├── mock-reactotron.ts
│   ├── setup.ts
│   ├── storyshots.test.ts
├── README.md
├── android
│   ├── app
│   ├── build.gradle
│   ├── gradle
│   ├── gradle.properties
│   ├── gradlew
│   ├── gradlew.bat
│   ├── keystores
│   └── settings.gradle
├── ignite
│   ├── ignite.json
│   └── plugins
├── index.js
├── ios
│   ├── IgniteProject
│   ├── IgniteProject-tvOS
│   ├── IgniteProject-tvOSTests
│   ├── IgniteProject.xcodeproj
│   └── IgniteProjectTests
└── package.json
```

```
src
├── app
│── i18n
├── lib
├── models
├── navigation
├── services
├── theme
├── views
```

Redux周りの処理はmodels?、views?、別フォルダ？あたりは思案必要

構造化されてるので便利だけど気軽なアプリ作るにはやや重い？

https://github.com/infinitered/ignite-ir-boilerplate-bowser

## Link

- https://github.com/infinitered/ChainReactApp2018
- https://github.com/infinitered/ignite-ir-boilerplate-bowser
  - mobx
- https://github.com/infinitered/ignite-ir-boilerplate-andross
  - https://github.com/infinitered/ignite-ir-boilerplate-andross/tree/master/boilerplate/App
- https://github.com/aerian-studios/ignite-typescript-boilerplate

- https://dev.to/resir014/redux-4--typescript-29-a-type-safe-approach-2lf4

- https://github.com/piotrwitek/typesafe-actions-todo-app.git
- https://github.com/infinitered/ChainReactApp

- https://github.com/piotrwitek/typesafe-actions
  - 利用するライブラリ