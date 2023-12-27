## Mintegral

#### 利用可能な広告種類

- リワード広告
- インタースティシャル広告
- ネイティブ広告
- バナー広告
- レクタングル広告
- アプリ起動時広告

#### 導入手順

公式手順
https://dev.mintegral.com/doc/index.html?file=sdk-m_sdk-android&lang=en

##### ① Mintegral SDKをアプリのプロジェクトへ導入

build.gradleに下記の内容を追加してください。

■ build.gradle

```groovy
repositories {
    maven { url 'https://dl-maven-android.mintegral.com/repository/mbridge_android_sdk_oversea' }
}

dependencies {
    implementation 'com.mbridge.msdk.oversea:reward:16.5.71'            // リワード広告
    implementation 'com.mbridge.msdk.oversea:newinterstitial:16.5.71'   // インタースティシャル広告
    implementation 'com.mbridge.msdk.oversea:mbnativeadvanced:16.5.71'  // ネイティブ広告
    implementation 'com.mbridge.msdk.oversea:mbbanner:16.5.71'          // バナー・レクタングル広告
    implementation 'com.mbridge.msdk.oversea:mbsplash:16.5.71'          // アプリ起動時広告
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
