# アドネットワークSDKの導入・更新方法
1. `root/app/libs`内に`adfurikunsdk-adnw-maven.gradle`が無ければ、新規で作成してください。
2. 導入しているアドフリくんSDKのバージョンに応じて、以下の内容を記載してください。

<details>
<summary><u><b>4.3.0</b></u></summary>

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
    implementation 'com.amoad:amoad-sdk:5.2.31' // Afio
    implementation 'com.maio:android-sdk-v2:2.0.8@aar' // maio
    implementation 'com.vungle:vungle-ads:7.6.3' // Vungle
    implementation 'com.linecorp.adsnetwork:fivead:2.9.20251028' // Five
    implementation 'com.pangle.global:pag-sdk:7.8.0.8' // Pangle
    implementation 'com.unity3d.ads-mediation:mediation-sdk:9.2.0' // IronSource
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
    implementation 'com.amoad:amoad-sdk:5.2.30' // Afio
    implementation 'com.maio:android-sdk-v2:2.0.4@aar' // maio
    implementation 'com.vungle:vungle-ads:7.5.0' // Vungle
    implementation 'com.linecorp.adsnetwork:fivead:2.8.20240827' // Five
    implementation 'com.pangle.global:pag-sdk:7.1.0.8' // Pangle
    implementation 'com.unity3d.ads-mediation:mediation-sdk:8.10.0' // IronSource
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
    implementation 'com.amoad:amoad-sdk:5.2.30' // Afio
    implementation 'com.maio:android-sdk-v2:2.0.4@aar' // maio
    implementation 'com.vungle:vungle-ads:7.5.0' // Vungle
    implementation 'com.linecorp.adsnetwork:fivead:2.8.20240827' // Five
    implementation 'com.pangle.global:pag-sdk:7.1.0.8' // Pangle
    implementation 'com.unity3d.ads-mediation:mediation-sdk:8.8.0' // IronSource
    implementation 'com.mbridge.msdk.oversea:mbridge_android_sdk:16.9.71' // Mintegral
    implementation 'com.fyber:marketplace-sdk:8.3.7' // Fyber
    implementation 'com.inmobi.monetization:inmobi-ads-kotlin:10.8.3' // InMobi
    implementation 'com.google.android.gms:play-services-ads:23.2.0' // AdMob
}
```

</details>

<details>
<summary><u><b>3.24.1</b></u></summary>

```
repositories {
    google()
    jcenter()
    mavenCentral()
    maven {url "https://jitpack.io" }
    maven {url "https://imobile-maio.github.io/maven" }
    maven {url 'https://github.com/amoad/amoad-android-sdk-maven/raw/master/' }
    maven {url 'https://artifact.bytedance.com/repository/pangle' }
    maven {url 'https://android-sdk.is.com/' }
    maven {url 'https://dl-maven-android.mintegral.com/repository/mbridge_android_sdk_oversea' }
}

dependencies {
    implementation 'com.applovin:applovin-sdk:12.6.0'
    implementation 'com.unity3d.ads:unity-ads:4.12.4'
    implementation 'com.amoad:amoad-sdk:5.2.28'
    implementation 'com.maio:android-sdk-v2:2.0.2@aar'
    implementation 'com.vungle:vungle-ads:7.4.2'
    implementation 'com.linecorp.adsnetwork:fivead:2.8.20240827'
    implementation 'com.pangle.global:ads-sdk:6.1.0.9'
    implementation 'com.ironsource.sdk:mediationsdk:8.4.0'
    implementation 'com.mbridge.msdk.oversea:mbridge_android_sdk:16.8.81'
    implementation 'com.fyber:marketplace-sdk:8.3.5'
    implementation 'com.inmobi.monetization:inmobi-ads-kotlin:10.7.8'
}
```

</details>

<details>
<summary><u><b>3.24.0</b></u></summary>

```
repositories {
    google()
    jcenter()
    mavenCentral()
    maven {url "https://jitpack.io" }
    maven {url "https://imobile-maio.github.io/maven" }
    maven {url 'https://github.com/amoad/amoad-android-sdk-maven/raw/master/' }
    maven {url 'https://artifact.bytedance.com/repository/pangle' }
    maven {url 'https://android-sdk.is.com/' }
    maven {url 'https://dl-maven-android.mintegral.com/repository/mbridge_android_sdk_oversea' }
}

dependencies {
    implementation 'com.applovin:applovin-sdk:12.6.0'
    implementation 'com.unity3d.ads:unity-ads:4.12.4'
    implementation 'com.amoad:amoad-sdk:5.2.28'
    implementation 'com.maio:android-sdk-v2:2.0.2@aar'
    implementation 'com.vungle:vungle-ads:7.4.2'
    implementation 'com.linecorp.adsnetwork:fivead:2.8.20240827'
    implementation 'com.pangle.global:ads-sdk:6.1.0.9'
    implementation 'com.ironsource.sdk:mediationsdk:8.4.0'
    implementation 'com.mbridge.msdk.oversea:mbridge_android_sdk:16.8.81'
    implementation 'com.fyber:marketplace-sdk:8.3.3'
    implementation 'com.inmobi.monetization:inmobi-ads-kotlin:10.7.8'
}
```

</details>

<details>
<summary><u><b>3.23.0</b></u></summary>

```
repositories {
    google()
    jcenter()
    mavenCentral()
    maven {url "https://jitpack.io" }
    maven {url "https://imobile-maio.github.io/maven" }
    maven {url 'https://github.com/amoad/amoad-android-sdk-maven/raw/master/' }
    maven {url 'https://artifact.bytedance.com/repository/pangle' }
    maven {url 'https://android-sdk.is.com/' }
    maven {url 'https://dl-maven-android.mintegral.com/repository/mbridge_android_sdk_oversea' }
}

dependencies {
    implementation 'com.applovin:applovin-sdk:12.6.0'
    implementation 'com.unity3d.ads:unity-ads:4.12.0'
    implementation 'com.amoad:amoad-sdk:5.2.26'
    implementation 'com.maio:android-sdk:1.1.16@aar'
    implementation 'com.vungle:vungle-ads:7.3.2'
    implementation 'com.linecorp.adsnetwork:fivead:2.8.20240808'
    implementation 'com.pangle.global:ads-sdk:6.1.0.9'
    implementation 'com.ironsource.sdk:mediationsdk:7.4.0'
    implementation 'com.mbridge.msdk.oversea:reward:16.8.11'
    implementation 'com.mbridge.msdk.oversea:newinterstitial:16.8.11'
    implementation 'com.mbridge.msdk.oversea:mbnativeadvanced:16.8.11'
    implementation 'com.mbridge.msdk.oversea:mbbanner:16.8.11'
    implementation 'com.mbridge.msdk.oversea:mbsplash:16.8.11'
    implementation 'com.fyber:marketplace-sdk:8.3.0'
}
```

</details>