# Fyber

## 利用可能な広告種類

- リワード広告
- インタースティシャル広告
- バナー広告
- レクタングル広告

## 導入手順
> [!NOTE]
> 既に[こちら](アドフリくんSDKの導入)の方法で導入している場合、以下の手順は不要です。

### ① Fyber SDKをアプリのプロジェクトへ導入

build.gradleに下記の内容を追加してください。

■ build.gradle

```groovy
repositories {
    mavenCentral()
}

dependencies {
    implementation 'com.fyber:marketplace-sdk:8.3.7'
}
```

### ② ProGuardの設定
```
FyberのSDKに設定ファイルが存在するため、対応は不要です。
```

## 注意点
`targetSdkVersion`を34以上に設定する場合は、`build.gradle`のバージョンを7.2.0以上に設定してください。

## 参考資料
- [Fyber公式マニュアル: Integrating the Android SDK](https://developer.digitalturbine.com/hc/en-us/articles/360010822437-Integrating-the-Android-SDK)