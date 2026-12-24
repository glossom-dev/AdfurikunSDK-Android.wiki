# ProGuardの設定

アプリ側でProGuard(R8)を使用する場合、以下の手順で設定してください。

Google Playでは、2027年2月15日から、DEXサイズがしきい値を超えるアプリとゲームに対して、難読化・最適化・圧縮の各指標で25%以上の適用率が求められます。<br>
以下の設定にすることで、アドフリくんSDKと各アドネットワークSDKの合計で、3つの指標がすべて25%以上になることを確認しています。

## 対象

この要件は、Level Upプログラムへの参加に関係なく、すべてのアプリとゲームが対象です。<br>
DEXコードのサイズが、アプリは10MB、ゲームは50MBを超える場合に適用されます。

- 対象のアプリは、設定の更新をお願いします。
- 要件の詳細は、[Google Playのヘルプ](https://support.google.com/googleplay/android-developer/answer/18852573?hl=ja)をご確認ください。
- 従来の設定のままでも、広告の動作には影響ありません。

## 1. 最適化を有効にする

アプリの`build.gradle`で、ProGuardファイルに`proguard-android-optimize.txt`を指定してください。<br>
`proguard-android.txt`のままでは、最適化が無効になり、最適化の指標が0%になります。

```groovy
buildTypes {
    release {
        minifyEnabled true
        proguardFiles getDefaultProguardFile('proguard-android-optimize.txt'), 'proguard-rules.pro'
    }
}
```

## 2. keep設定を追加する

以下の内容は、アドフリくんSDK 4.5.0向けの設定です。`proguard-rules.pro`にコピー&ペーストしてください。<br>
アドフリくんSDK 4.4.0以前の設定は、下記の「旧バージョン向けの設定」に記載しています。

```pro
# <!-- 動画リワード ProGuard設定 -->
# Support for Adfurikun Movie Reward
-keep interface jp.tjkapp.adfurikunsdk.moviereward.**
-keep class jp.tjkapp.adfurikunsdk.moviereward.** {
    public *;
}
-dontwarn jp.tjkapp.adfurikunsdk.moviereward.**
-dontwarn android.webkit.**

## Support for Adfurikun Movie Reward Unity
-keep interface com.unity3d.player.**
-keep class com.unity3d.player.**
-dontwarn com.unity3d.player.**

## Applovin
-keep interface com.applovin.sdk.**
-keep class com.applovin.** { *; }
-dontwarn com.applovin.**

## UnityAds
# WorkManager の keep は UnityAds 4.20.0 以降の AAR に同梱済み

## Maio
-keep class jp.maio.** { *; }
-keep interface jp.maio.** { *; }
-dontwarn jp.maio.**

## AfiO
-keep public class com.amoad.** { public *; }

# AdMob
-keep class com.google.android.gms.ads.** { *; }

# Google Android Advertising ID
-dontwarn com.google.android.gms.ads.identifier.**

# Pangle
-keep class com.bytedance.sdk.** { *; }
-keep class com.pgl.sys.ces.* {*;}
```

## 注意事項

- 使用していないアドネットワークの設定は、削除しても問題ありません。
- ご利用中のアドネットワークによって、適用率は変わります。AdMobを使わず、PangleまたはMintegralを使う構成では、25%に届かない場合があります。
- 適用率は、アプリ全体(アプリ本体のコードと他社SDKを含む)で評価されます。
- 設定を変更したあとは、リリースビルドで、広告のロードと再生を確認してください。

## 旧バージョン向けの設定

<details>
<summary>アドフリくんSDK 4.4.0以前の設定</summary>

アドフリくんSDK 4.4.0以前の設定です。4.5.0向けの設定への置き換えが難しい場合に、参照してください。

```pro
# <!-- 動画リワード ProGuard設定 -->
# Support for Adfurikun Movie Reward
-keep interface jp.tjkapp.adfurikunsdk.moviereward.**
-keep class jp.tjkapp.adfurikunsdk.moviereward.** {
    public *;
}
-dontwarn jp.tjkapp.adfurikunsdk.moviereward.**
-dontwarn android.webkit.**

## Support for Adfurikun Movie Reward Unity
-keep interface com.unity3d.player.**
-keep class com.unity3d.player.**
-dontwarn com.unity3d.player.**

## Applovin
-keep interface com.applovin.sdk.**
-keep class com.applovin.** { *; }
-dontwarn com.applovin.**

## UnityAds
-keep class androidx.work.impl.WorkDatabase_Impl { *; }
-keep class * extends androidx.work.ListenableWorker {
    <init>(android.content.Context, androidx.work.WorkerParameters);
}
-keep class * extends androidx.work.InputMerger {
    <init>();
}

## Maio
-keep class jp.maio.** { *; }
-keep interface jp.maio.** { *; }
-dontwarn jp.maio.**

## Five
-keep class com.five_corp.ad.** { *; }

## AfiO
-keep class com.amoad.** { *; }
-keep interface com.amoad.** { *; }
-dontwarn com.amoad.**

# AdMob
-keep class com.google.ads.** { *; }
-keep class com.google.android.gms.ads.** { *; }

# Google Android Advertising ID
-keep class com.google.android.gms.internal.** { *; }
-keep class com.google.android.gms.common.GooglePlayServicesUtil { *; }
-keep class com.google.android.gms.ads.identifier.AdvertisingIdClient { *; }
-keep class com.google.android.gms.ads.identifier.AdvertisingIdClient$Info { *; }
-dontwarn com.google.android.gms.ads.identifier.**

# Pangle
-keep class com.bytedance.sdk.** { *; }
-keep class com.pgl.sys.ces.* {*;}
```

</details>
