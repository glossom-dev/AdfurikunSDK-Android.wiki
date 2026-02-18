# Five

## 利用可能な広告種類

- リワード広告
- インタースティシャル広告

## 導入手順
> [!NOTE]
> 既に[こちら](アドフリくんSDKの導入)の方法で導入している場合、以下の手順は不要です。

### ① Five SDKをアプリのプロジェクトへ導入

build.gradleに下記の内容を追加してください。

```groovy
repositories {
    mavenCentral()
}

dependencies {
    implementation 'com.linecorp.adsnetwork:fivead:2.9.20251028'
}
```

### ② AndroidManifest.xmlに記述を追加

以下の内容を追加します。

■ activity

使用するactivityに下記を追加

```xml
<activity android:hardwareAccelerated="true">
...
</activity>
```

### ③ ProGuardの設定

proguard-rules.proに以下の内容を追加します。

```
-keep class com.five_corp.ad.** { *; }
```
