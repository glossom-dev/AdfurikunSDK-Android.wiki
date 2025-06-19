# Pangle

## 利用可能な広告種類

- リワード広告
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
    implementation 'com.pangle.global:pag-sdk:7.1.0.8'
}
```

### ② AndroidManifest.xmlに記述を追加

以下の内容を追加します。

■ provider
```
// 4.1.1.0より低いバージョンの場合、追加する必要があります。
<provider
    android:name="com.bytedance.sdk.openadsdk.multipro.TTMultiProvider"
    android:authorities="${applicationId}.TTMultiProvider"
    android:exported="false" />
```

### ③ ProGuardの設定

proguard-rules.proに以下の内容を追加します。

```
-keep class com.bytedance.sdk.** { *; }
-keep class com.pgl.sys.ces.* {*;}
```
