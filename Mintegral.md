# Mintegral

## 利用可能な広告種類

- リワード広告
- インタースティシャル広告
- ネイティブ広告
- バナー広告
- レクタングル広告
- アプリ起動時広告

## 導入手順
> [!NOTE]
> 既に[こちら](アドフリくんSDKの導入)の方法で導入している場合、以下の手順は不要です。

### ① Mintegral SDKをアプリのプロジェクトへ導入

build.gradleに下記の内容を追加してください。

■ build.gradle

```groovy
repositories {
    maven { url 'https://dl-maven-android.mintegral.com/repository/mbridge_android_sdk_oversea' }
}

dependencies {
    implementation 'com.mbridge.msdk.oversea:reward:16.8.11'            // リワード広告
    implementation 'com.mbridge.msdk.oversea:newinterstitial:16.8.11'   // インタースティシャル広告
    implementation 'com.mbridge.msdk.oversea:mbnativeadvanced:16.8.11'  // ネイティブ広告
    implementation 'com.mbridge.msdk.oversea:mbbanner:16.8.11'          // バナー・レクタングル広告
    implementation 'com.mbridge.msdk.oversea:mbsplash:16.8.11'          // アプリ起動時広告
}
```

### ② ProGuardの設定
```
MintegralのSDKに設定ファイルが存在するため、対応は不要です。
```

## 参考資料
- [Mintegral公式マニュアル: Mintegral SDK Integration - Android](https://dev.mintegral.com/doc/index.html?file=sdk-m_sdk-android&lang=en)
