# アドネットワークSDKの導入・更新方法
1. `root/app/libs`内に`adfurikunsdk-adnw-maven.gradle`が無ければ、新規で作成してください。
2. 導入しているアドフリくんSDKのバージョンに応じて、以下の内容を記載してください。

<details open>
<summary><u><b>4.5.0 ~</b></u></summary>

```
repositories {
    google()
    mavenCentral()
    maven {url "https://imobile-maio.github.io/maven" }
    maven {url 'https://github.com/amoad/amoad-android-sdk-maven/raw/master/' }
    maven {url 'https://artifact.bytedance.com/repository/pangle' }
    maven {url 'https://dl-maven-android.mintegral.com/repository/mbridge_android_sdk_oversea' }
}

dependencies {
    implementation 'com.applovin:applovin-sdk:13.6.4' // AppLovin
    implementation 'com.unity3d.ads:unity-ads:4.20.0' // Unity Ads
    implementation 'com.amoad:amoad-sdk:5.2.32' // AfiO
    implementation 'com.maio:android-sdk-v2:2.0.9@aar' // maio
    implementation 'com.vungle:vungle-ads:7.7.8' // Vungle
    implementation 'com.linecorp.adsnetwork:fivead:3.1.1' // Five
    implementation 'com.pangle.global:pag-sdk:8.2.0.4' // Pangle
    implementation 'com.mbridge.msdk.oversea:mbridge_android_sdk:17.1.81' // Mintegral
    implementation 'com.fyber:marketplace-sdk:8.4.7' // Fyber
    implementation 'com.inmobi.monetization:inmobi-ads-kotlin:11.4.1' // InMobi
    implementation 'com.google.android.gms:play-services-ads:25.4.0' // AdMob
}

```

</details>

<details>
<summary><u><b>4.3.0 ~ 4.4.0</b></u></summary>

```
repositories {
    google()
    mavenCentral()
    maven {url "https://imobile-maio.github.io/maven" }
    maven {url 'https://github.com/amoad/amoad-android-sdk-maven/raw/master/' }
    maven {url 'https://artifact.bytedance.com/repository/pangle' }
    maven {url 'https://dl-maven-android.mintegral.com/repository/mbridge_android_sdk_oversea' }
}

dependencies {
    implementation 'com.applovin:applovin-sdk:13.5.1' // AppLovin
    implementation 'com.unity3d.ads:unity-ads:4.16.5' // Unity Ads
    implementation 'com.amoad:amoad-sdk:5.2.31' // AfiO
    implementation 'com.maio:android-sdk-v2:2.0.8@aar' // maio
    implementation 'com.vungle:vungle-ads:7.6.3' // Vungle
    implementation 'com.linecorp.adsnetwork:fivead:2.9.20251028' // Five
    implementation 'com.pangle.global:pag-sdk:7.8.0.8' // Pangle
    implementation 'com.mbridge.msdk.oversea:mbridge_android_sdk:17.0.61' // Mintegral
    implementation 'com.fyber:marketplace-sdk:8.4.2' // Fyber
    implementation 'com.inmobi.monetization:inmobi-ads-kotlin:11.1.0' // InMobi
    implementation 'com.google.android.gms:play-services-ads:23.2.0' // AdMob
}

```

</details>

<details>
<summary><u><b>4.1.0</b></u></summary>

```
repositories {
    google()
    mavenCentral()
    maven {url "https://imobile-maio.github.io/maven" }
    maven {url 'https://github.com/amoad/amoad-android-sdk-maven/raw/master/' }
    maven {url 'https://artifact.bytedance.com/repository/pangle' }
    maven {url 'https://dl-maven-android.mintegral.com/repository/mbridge_android_sdk_oversea' }
}

dependencies {
    implementation 'com.applovin:applovin-sdk:13.2.0' // AppLovin
    implementation 'com.unity3d.ads:unity-ads:4.16.1' // Unity Ads
    implementation 'com.amoad:amoad-sdk:5.2.30' // AfiO
    implementation 'com.maio:android-sdk-v2:2.0.4@aar' // maio
    implementation 'com.vungle:vungle-ads:7.5.0' // Vungle
    implementation 'com.linecorp.adsnetwork:fivead:2.8.20240827' // Five
    implementation 'com.pangle.global:pag-sdk:7.1.0.8' // Pangle
    implementation 'com.mbridge.msdk.oversea:mbridge_android_sdk:16.9.71' // Mintegral
    implementation 'com.fyber:marketplace-sdk:8.3.7' // Fyber
    implementation 'com.inmobi.monetization:inmobi-ads-kotlin:10.8.3' // InMobi
    implementation 'com.google.android.gms:play-services-ads:23.2.0' // AdMob
}

```

</details>

<details>
<summary><u><b>4.0.0 ~ 4.0.2</b></u></summary>

```
repositories {
    google()
    mavenCentral()
    maven {url "https://imobile-maio.github.io/maven" }
    maven {url 'https://github.com/amoad/amoad-android-sdk-maven/raw/master/' }
    maven {url 'https://artifact.bytedance.com/repository/pangle' }
    maven {url 'https://dl-maven-android.mintegral.com/repository/mbridge_android_sdk_oversea' }
}

dependencies {
    implementation 'com.applovin:applovin-sdk:13.2.0' // AppLovin
    implementation 'com.unity3d.ads:unity-ads:4.14.2' // Unity Ads
    implementation 'com.amoad:amoad-sdk:5.2.30' // AfiO
    implementation 'com.maio:android-sdk-v2:2.0.4@aar' // maio
    implementation 'com.vungle:vungle-ads:7.5.0' // Vungle
    implementation 'com.linecorp.adsnetwork:fivead:2.8.20240827' // Five
    implementation 'com.pangle.global:pag-sdk:7.1.0.8' // Pangle
    implementation 'com.mbridge.msdk.oversea:mbridge_android_sdk:16.9.71' // Mintegral
    implementation 'com.fyber:marketplace-sdk:8.3.7' // Fyber
    implementation 'com.inmobi.monetization:inmobi-ads-kotlin:10.8.3' // InMobi
    implementation 'com.google.android.gms:play-services-ads:23.2.0' // AdMob
}
```
