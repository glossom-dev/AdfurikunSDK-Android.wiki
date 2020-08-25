# AdfurikunSDK、アドネットワークのアップデート
### AAR方式で導入した場合
① libsフォルダ入れ替え

### Maven方式で導入した場合
① libsフォルダ入れ替え<br>
② gradleファイル以下x.y.zバージョン部分を修正
```
//設定箇所root/app/build.gradle
dependencies {
    implementation 'jp.adfully:adfurikunsdk:x.y.z'
}
```

# 各アドネットワークのアップデートの注意点
adfurikunsdk-adnw-maven.gradleに対応していないアドネットワークはデベロッパー様の方で更新して頂く必要がございます。<br>
[[アドネットワーク別注意点]]を参考に更新して下さい。