# AdMob MCMでのアドネットワーク導入方法

## AdMob MCMサポートバージョン

アドフリくんSDKバージョンに対して導入できるAdMobおよびアドネットワークの情報です。

|            | アドフリくん 4.2.0    | アドフリくん 4.3.0    |
| :--------: | :-------------: | :-------------: |
| AdMob      | 23.2.0 \~ 24.9.0 | 23.2.0 \~ 24.9.0 |
| AppLovin   | 13.2.0           | 13.5.1           |
| Five       | 2.8.20240827     | 2.9.20251028     |
| InMobi     | 10.8.3           | 11.1.0           |
| IronSource | 8.10.0           | 9.2.0            |
| Pangle     | 7.1.0.8          | 7.8.0.8          |
| UnityAds   | 4.16.1           | 4.16.5           |

## 導入手順

サポートバージョンの内容を参考にして、導入するアドネットワークとバージョンを確認します。その後、下記手順でAdMobとアドフリくん、およびアドネットワークの導入ができます。

### アドフリくんと関連アドネットワークSDK導入

[[アドフリくんSDKの導入]]の手順に従って導入してください。

### アドネットワークのメディエーションアダプタSDK導入

各アドネットワークのメディエーションアダプタSDKを、以下の方法で導入してください。

#### 4.3.0
- `root/app/build.gradle`に以下の記述を追加してください。<br>
```
    dependencies {
        implementation 'com.google.ads.mediation:applovin:13.5.1.0'     // AppLovin
        implementation 'com.google.ads.mediation:line:2.9.20251028.0'   // Five
        implementation 'com.google.ads.mediation:fyber:8.4.2.1'         // Fyber
        implementation 'com.google.ads.mediation:inmobi:11.1.0.1'       // InMobi
        implementation 'com.google.ads.mediation:ironsource:9.2.0.0'    // IronSource
        implementation 'com.google.ads.mediation:maio:2.0.8.0'          // Maio
        implementation 'com.google.ads.mediation:mintegral:17.0.61.1'   // Mintegral
        implementation 'com.google.ads.mediation:pangle:7.8.0.8.0'      // Pangle
        implementation 'com.google.ads.mediation:unity:4.16.5.0'        // UnityAds
        implementation 'com.google.ads.mediation:vungle:7.6.3.1'        // Vungle
    }
```

<details>
<summary><u><b>4.2.0</b></u></summary>

```
dependencies {
    implementation 'com.google.ads.mediation:applovin:13.2.0.1'     // AppLovin
    implementation 'com.google.ads.mediation:line:2.8.20240827.0'   // Five
    implementation 'com.google.ads.mediation:fyber:8.3.7.0'         // Fyber
    implementation 'com.google.ads.mediation:inmobi:10.8.3.1'       // InMobi
    implementation 'com.google.ads.mediation:ironsource:8.1.0.0'    // IronSource
    implementation 'com.google.ads.mediation:maio:2.0.4.0'          // Maio
    implementation 'com.google.ads.mediation:mintegral:16.9.71.0'   // Mintegral
    implementation 'com.google.ads.mediation:pangle:7.1.0.8.0'      // Pangle
    implementation 'com.google.ads.mediation:unity:4.16.1.0'        // UnityAds
    implementation 'com.google.ads.mediation:vungle:7.5.0.1'        // Vungle
}

```

</details>
