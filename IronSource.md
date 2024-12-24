# IronSource

## 利用可能な広告種類

- リワード広告
- インタースティシャル広告
- バナー広告
- レクタングル広告

## 導入手順
> [!NOTE]
> 既に[こちら](アドフリくんSDKの導入)の方法で導入している場合、以下の手順は不要です。

### ① IronSource SDKをアプリのプロジェクトへ導入

build.gradleに下記の内容を追加してください。

■ build.gradle

```groovy
repositories {
    maven { url 'https://android-sdk.is.com/' }
}

dependencies {
    implementation 'com.ironsource.sdk:mediationsdk:8.4.0'
}
```

### ② ProGuardの設定
```
IronSourceのSDKに設定ファイルが存在するため、対応は不要です。
```

## 参考資料
- [IronSource公式マニュアル: Android SDK Integration](https://developers.is.com/ironsource-mobile/android/android-sdk/)