# Pangle

## 利用可能な広告種類

- 動画リワード広告
- インタースティシャル広告
- ネイティブ広告
- レクタングル広告
- バナー広告
- アプリ起動時広告

## 導入手順
> [!NOTE]
> 既に[こちら](アドフリくんSDKの導入)の方法で導入している場合、以下の手順は不要です。

### ① Pangle SDKをアプリのプロジェクトへ導入

build.gradleに下記の内容を追加してください。

■ build.gradle

```groovy
repositories {
    maven {url 'https://artifact.bytedance.com/repository/pangle' }
}

dependencies {
    implementation 'com.pangle.global:pag-sdk:8.2.0.4'
}
```

### ② ProGuardの設定

proguard-rules.proに以下の内容を追加します。

```
-keep class com.bytedance.sdk.** { *; }
-keep class com.pgl.sys.ces.* {*;}
```
