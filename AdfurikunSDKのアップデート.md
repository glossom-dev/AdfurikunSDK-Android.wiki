# Adfurikun SDK、アドネットワークのアップデート
### AAR方式で導入した場合

1. アドフリくん管理画面の[ダウンロードページ](https://adfurikun.jp/adfurikun/download)から、アドフリくんAndroid SDKをダウンロードして下さい。<br>
2. adfurikunSDK_Android_moviereward_x_y_z内のlibsフォルダをapp内のlibsフォルダと入れ替えて下さい。アドネットワークSDKの更新は、libsフォルダ内のadfurikunsdk-adnw-maven.gradleファイル入れ替えによって更新されます。<br>
3. アプリのbuild.gradleファイルのadfurikunMovieRewardSDK-x.y.z.aar追加部分のバージョンを修正して下さい。<br>

```
dependencies {
    implementation files('libs/adfurikunMovieRewardSDK-x.y.z.aar')
}
```

### Maven方式で導入した場合
1. アドフリくん管理画面の[ダウンロードページ](https://adfurikun.jp/adfurikun/download)から、アドフリくんAndroid SDKをダウンロードして下さい。<br>
2. adfurikunSDK_Android_moviereward_x_y_z内のlibsフォルダをapp内のlibsフォルダと入れ替えて下さい。アドネットワークSDKの更新は、libsフォルダ内のadfurikunsdk-adnw-maven.gradleファイル入れ替えによって更新されます。<br>
3. アプリのbuild.gradleファイルのjp.adfully:adfurikunsdk:x.y.z追加部分のバージョンを修正して下さい。<br>
```
//設定箇所root/app/build.gradle
dependencies {
    implementation 'jp.adfully:adfurikunsdk:x.y.z'
}
```

# 各アドネットワークのアップデートの注意点
adfurikunsdk-adnw-maven.gradleに対応していないアドネットワークはデベロッパー様の方で更新して頂く必要がございます。<br>
[[アドネットワーク別注意点]]を参考に更新して下さい。
