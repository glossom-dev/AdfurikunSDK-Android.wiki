# SDKの更新方法
## AARファイルを使用して導入した場合

1. アドフリくん管理画面の[ダウンロードページ](https://adfurikun.jp/adfurikun/download)から<br>
   `adfurikunSDK_Android_jointed_{バージョン番号}.zip`をダウンロードしてください。
2. ダウンロードしたzipを解凍し、格納されていた`libs`フォルダを、アプリの`root/app`内の`libs`フォルダと入れ替えてください。
3. `root/app/build.gradle`の下記の'x.y.z'の部分を、更新後のアドフリくんのバージョン番号と一致するように書き換えてください。
```
dependencies {
    implementation files('libs/adfurikunMovieRewardSDK-x.y.z.aar')
}
```
## Mavenを使用して導入した場合

`root/app/build.gradle`の下記の'x.y.z'の部分を、更新後のアドフリくんのバージョン番号と一致するように書き換えてください。
```
dependencies {
    implementation 'jp.adfully:adfurikunsdk:x.y.z'
}
```
## 各アドネットワークのアップデートの注意点
`adfurikunsdk-adnw-maven.gradle`に対応していないアドネットワークはデベロッパー様の方で更新して頂く必要がございます。<br>
[[アドネットワーク別注意点]]を参考に更新して下さい。
