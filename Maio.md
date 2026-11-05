# Maio

## 利用可能な広告種類

- 動画リワード広告
- インタースティシャル広告

## 導入手順
> [!NOTE]
> 既に[こちら](アドフリくんSDKの導入)の方法で導入している場合、以下の手順は不要です。

### ① Maio SDKをアプリのプロジェクトへ導入

build.gradleに下記の内容を追加してください。

■ build.gradle

```groovy
repositories {
    maven {url "https://imobile-maio.github.io/maven" }
}

dependencies {
    implementation 'com.maio:android-sdk-v2:2.0.9@aar'
}
```

### ② ProGuardの設定

proguard-rules.proに以下の内容を追加します。

```
-keep class jp.maio.** { *; }
-keep interface jp.maio.** { *; }
-dontwarn jp.maio.**
```

## 参考資料
- [Maio公式マニュアル: maio-Android-SDK](https://github.com/imobile-maio/maio-Android-SDK)
