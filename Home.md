# env

<img width="262" alt="スクリーンショット 2023-03-10 18 57 08" src="https://user-images.githubusercontent.com/16476224/224285709-0258c164-d9c6-440f-b3fe-f9941f2248d3.png">

# target OS version
andorid: OS12 later<br>
ios: 16 later<br>

# architecture

- MVVM
- domain / dataレイヤーは https://github.com/LeoAndo/KMMGithubSearch/tree/develop/shared で共通処理化
- uiレイヤーは各モジュールにて作成(androidApp / iosApp)
- paginationの実装は Android / iOS SDKに依存するようなライブラリは使わない方針 (ex: AndroidのPaging3)
- [DI](https://github.com/LeoAndo/KMMGithubSearch/blob/develop/shared/src/commonMain/kotlin/com/leoleo/kmmgithubsearch/di/Container.kt)