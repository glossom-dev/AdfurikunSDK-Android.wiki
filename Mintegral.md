# Mintegral

## 利用可能な広告種類

- 動画リワード広告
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
    implementation 'com.mbridge.msdk.oversea:mbridge_android_sdk:17.1.81'
}
```

### ② ProGuardの設定
```
MintegralのSDKに設定ファイルが存在するため、対応は不要です。
```

## 参考資料
- [Mintegral公式マニュアル: Mintegral SDK Integration - Android](https://dev.mintegral.com/doc/index.html?file=sdk-m_sdk-android&lang=en)
