# AdMobメディエーションでのSDK導入方法

> [!NOTE]
> このページは、[[AdMobメディエーションでのアドフリくん連携方法]]でアドフリくんを連携する場合に使用する手順です。

## AdMobメディエーション対応のアドネットワーク情報

アドフリくんSDKバージョンに対して導入できるAdMobおよびアドネットワークの情報です。

|          | アドフリくん 4.2.0 | アドフリくん 4.3.0 ~ 4.4.0 | アドフリくん 4.5.0 ~ |
| :------: | :----------------: | :------------------------: | :------------------: |
|  AdMob   |  23.2.0 \~ 24.9.0  |      23.2.0 \~ 24.9.0      |   24.0.0 \~ 25.5.0   |
| AppLovin |       13.2.0       |           13.5.1           |        13.6.4        |
|   Five   |    2.8.20240827    |        2.9.20251028        |        3.1.1         |
|  InMobi  |       10.8.3       |           11.1.0           |        11.4.1        |
|  Pangle  |      7.1.0.8       |          7.8.0.8           |       8.2.0.4        |
| UnityAds |       4.16.1       |           4.16.5           |        4.20.0        |

## 導入手順

サポートバージョンの内容を参考にして、導入するアドネットワークとバージョンを確認します。その後、下記手順でAdMobとアドフリくん、およびアドネットワークの導入ができます。

### アドフリくんと関連アドネットワークSDK導入

[[アドフリくんSDKの導入]]の手順に従って導入してください。

### アドネットワークのメディエーションアダプタSDK導入

各アドネットワークのメディエーションアダプタSDKを、以下の方法で導入してください。

#### 4.5.0 ~
- `root/app/build.gradle`に以下の記述を追加してください。
```
    apply from: 'libs/adfurikunsdk-admob-mcm-adnw-maven.gradle'
```

##### 「[[アドフリくんSDKの導入]]」でAARファイルを使用して導入した場合
- `root/app/libs`内に`adfurikunsdk-admob-mcm-adnw-maven.gradle`が存在する事を確認してください。<br>
  ※存在しない場合は「[[アドフリくんSDKの導入]]」の「1. 事前準備」からやり直してください。

##### 「[[アドフリくんSDKの導入]]」でMavenを使用して導入した場合
- `root/app/libs`内に`adfurikunsdk-admob-mcm-adnw-maven.gradle`を作成し、以下の内容を記載してください。
```
dependencies {
    implementation 'com.google.ads.mediation:applovin:13.6.4.1'     // AppLovin
    implementation 'com.google.ads.mediation:line:3.1.1.1'          // Five
    implementation 'com.google.ads.mediation:inmobi:11.4.1.2'       // InMobi
    implementation 'com.google.ads.mediation:pangle:8.2.0.4.0'      // Pangle
    implementation 'com.google.ads.mediation:unity:4.20.0.2'        // UnityAds
}
```

<details>
<summary><u><b>4.3.0 ~ 4.4.0</b></u></summary>

- `root/app/build.gradle`に以下の記述を追加してください。

```
dependencies {
    implementation 'com.google.ads.mediation:applovin:13.5.1.0'     // AppLovin
    implementation 'com.google.ads.mediation:line:2.9.20251028.0'   // Five
    implementation 'com.google.ads.mediation:fyber:8.4.2.1'         // Fyber
    implementation 'com.google.ads.mediation:inmobi:11.1.0.1'       // InMobi
    implementation 'com.google.ads.mediation:maio:2.0.8.0'          // Maio
    implementation 'com.google.ads.mediation:mintegral:17.0.61.1'   // Mintegral
    implementation 'com.google.ads.mediation:pangle:7.8.0.8.0'      // Pangle
    implementation 'com.google.ads.mediation:unity:4.16.5.0'        // UnityAds
    implementation 'com.google.ads.mediation:vungle:7.6.3.1'        // Vungle
}
```

</details>

<details>
<summary><u><b>4.2.0</b></u></summary>

- `root/app/build.gradle`に以下の記述を追加してください。

```
dependencies {
    implementation 'com.google.ads.mediation:applovin:13.2.0.1'     // AppLovin
    implementation 'com.google.ads.mediation:line:2.8.20240827.0'   // Five
    implementation 'com.google.ads.mediation:fyber:8.3.7.0'         // Fyber
    implementation 'com.google.ads.mediation:inmobi:10.8.3.1'       // InMobi
    implementation 'com.google.ads.mediation:maio:2.0.4.0'          // Maio
    implementation 'com.google.ads.mediation:mintegral:16.9.71.0'   // Mintegral
    implementation 'com.google.ads.mediation:pangle:7.1.0.8.0'      // Pangle
    implementation 'com.google.ads.mediation:unity:4.16.1.0'        // UnityAds
    implementation 'com.google.ads.mediation:vungle:7.5.0.1'        // Vungle
}

```

</details>
