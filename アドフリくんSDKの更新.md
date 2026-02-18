# SDKの更新方法
## AARファイルを使用して導入した場合
以下に記載したファイル名やフォルダ名はあくまで例ですので、実際の環境に合わせて正しく設定してください。<br>
また、`root`はアプリケーションのルートフォルダを指します。

1. アドフリくん管理画面の[ダウンロードページ](https://adfurikun.jp/adfurikun/download)から<br>
   `adfurikunSDK_Android_jointed_{バージョン番号}.zip`をダウンロードしてください。
2. ダウンロードしたzipを解凍し、格納されていた`libs`フォルダを<br>
   アプリの`root/app`内の`libs`フォルダと入れ替えてください。
3. `root/app/build.gradle`の下記の'x.y.z'の部分を<br>
   更新後のアドフリくんのバージョン番号と一致するように書き換えてください。
```
dependencies {
    implementation files('libs/adfurikunMovieRewardSDK-x.y.z.aar')
}
```
## Mavenを使用して導入した場合

1. `root/app/build.gradle`の下記の'x.y.z'の部分を<br>
更新後のアドフリくんのバージョン番号と一致するように書き換えてください。
```
dependencies {
    implementation 'jp.adfully:adfurikunsdk:x.y.z'
}
```
2. `root/app/libs`内の`adfurikunsdk-adnw-maven.gradle`を<br>
導入したアドフリくんSDKのバージョンに応じて、[こちら](アドネットワークSDKの導入・更新方法)の内容に書き換えてください。
3. `root/app/libs`内の`adfurikunsdk-support-androidx.gradle`を<br>
導入したアドフリくんSDKのバージョンに応じて、[こちら](AndroidX_Support_Libraryの導入・更新方法)の内容に書き換えてください。

## ProGuardの設定の更新
ProGuardを有効にしている場合、proguard-rules.proに記載されたアドフリくんSDK関連の設定を<br>
[ProGuardの設定](https://github.com/gree-glossom/gls-adfurikunsdk-android-manual/wiki/アドフリくんSDKの導入#5-proguardの設定)の記載の通りに更新してください。

## 各アドネットワークのアップデートの注意点
アドネットワークによっては、SDKの更新時に特別な注意が必要な場合があります。<br>
[[アドネットワークごとの実装方法と注意点]]の各アドネットワークのページに記載されている「注意点」をご確認ください。
