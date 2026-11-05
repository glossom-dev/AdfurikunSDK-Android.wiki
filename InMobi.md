# InMobi

## 利用可能な広告種類

- 動画リワード広告
- インタースティシャル広告
- バナー広告
- レクタングル広告

## 導入手順
> [!NOTE]
> 既に[こちら](アドフリくんSDKの導入)の方法で導入している場合、以下の手順は不要です。

### ① InMobi SDKをアプリのプロジェクトへ導入

build.gradleに下記の内容を追加してください。

■ build.gradle

```groovy
repositories {
    mavenCentral()
}

dependencies {
    implementation 'com.inmobi.monetization:inmobi-ads-kotlin:11.4.1'
}
```

### ② ProGuardの設定
```
InMobiのSDKに設定ファイルが存在するため、対応は不要です。
```

## 参考資料
- [InMobi公式マニュアル: Getting Started with Android SDK Integration](https://support.inmobi.com/monetize/sdk-documentation/android-guidelines/overview-android-guidelines#add-the-inmobi-sdk)