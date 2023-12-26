## Zucks

#### 利用可能な広告種類

- リワード広告
- インタースティシャル広告
- バナー広告
- レクタングル広告

#### 導入手順

公式手順
https://ms.zucksadnetwork.com/media/sdk/manual/android/

##### ① Zucks SDKをアプリのプロジェクトへ導入

build.gradleに下記の内容を追加してください。

■ build.gradle

```groovy
repositories {
    maven { url 'https://github.com/zucks/ZucksAdNetworkSDK-Maven/raw/master/' }
}

dependencies {
    implementation 'net.zucks:zucks-ad-network-sdk:6.0.0'
}
```

##### ② AndroidManifest.xmlに記述を追加

以下の内容を追加します。

■ uses-permission

```xml
AAR内で定義されていますので、実行時にマージされて有効になります。
```

- <span style="color:red;">uses-permission 内の他のSDKにて記述済の設定は省略して下さい。</span>

■ activity

```xml
AAR内で定義されていますので、実行時にマージされて有効になります。
```

##### ③ ProGuardの設定

proguard-rules.proに以下の内容を追加します。

```
AARに含まれています。
```

#### トラブルシューティング

##### ① ビルドエラーの対応

##### ■ ビルドエラー内容
```
Could not find com.google.android.exoplayer:exoplayer-core:2.8.4.
Could not find com.google.android.exoplayer:exoplayer-ui:2.8.4
```

##### ■ 対応方法
依存ライブラリのバージョンが合わない為エラーが発生します。Zucks SDK 5.0.0に更新して下さい。

```
dependencies {
    implementation 'net.zucks:zucks-ad-network-sdk:6.0.1'
}
```

##### ② クラッシュ対応

##### ■ クラッシュ内容
```
Caused by: java.lang.NullPointerException: Null reference used for synchronization (monitor-enter)
    at com.google.android.exoplayer2.trackselection.DefaultTrackSelector.setAudioAttributes(DefaultTrackSelector.java:2343)
    at com.google.android.exoplayer2.ExoPlayerImpl.<init>(ExoPlayerImpl.java:397)
    at com.google.android.exoplayer2.SimpleExoPlayer.<init>(SimpleExoPlayer.java:431)
    at com.google.android.exoplayer2.ExoPlayer$Builder.buildSimpleExoPlayer(ExoPlayer.java:1159)
    at com.google.android.exoplayer2.SimpleExoPlayer$Builder.build(SimpleExoPlayer.java:382)
    at net.zucks.sdk.rewardedad.internal.player.VastPlayer.configurePlayer(Unknown Source:23)
    at net.zucks.sdk.rewardedad.internal.player.VastPlayer.<init>(Unknown Source:52)
    at net.zucks.sdk.rewardedad.internal.ZucksRewardedAdActivity.onCreate(Unknown Source:358)
```

##### ■ 対応方法
ExoPlayerライブラリ依存問題でクラッシュエラーが発生します。Zucks SDK 6.0.1以上に更新して下さい。

#### 実装に関しての注意点

- <span style="color:red;">targetSdkVersionを34以上に設定する場合は、build.gradleバージョン7.2.0以上に設定してください。</span>
