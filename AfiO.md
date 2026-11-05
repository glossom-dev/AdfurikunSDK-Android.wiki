# AfiO

## 利用可能な広告種類

- 動画リワード広告
- インタースティシャル広告
- ネイティブ広告

## 導入手順
> [!NOTE]
> 既に[こちら](アドフリくんSDKの導入)の方法で導入している場合、以下の手順は不要です。

### ① AfiO SDKをアプリのプロジェクトへ導入

build.gradleに下記の内容を追加してください。

■ build.gradle

```groovy
repositories {
    maven {url 'https://github.com/amoad/amoad-android-sdk-maven/raw/master/' }
}

dependencies {
    implementation 'com.amoad:amoad-sdk:5.2.32'
    implementation 'androidx.localbroadcastmanager:localbroadcastmanager:1.1.0'
}
```

### ② AndroidManifest.xmlに記述を追加

以下の内容を追加します。<br>
※既に記述されている場合は省略して下さい。

■ uses-permission

```xml
<uses-permission android:name="android.permission.INTERNET"/>
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```

### ③ ProGuardの設定

proguard-rules.proに以下の内容を追加します。

```
-keep class com.amoad.** { *; }
-keep interface com.amoad.** { *; }
-dontwarn com.amoad.**
```

## 参考資料
- [AfiO公式マニュアル: SDK 導入ガイド](https://github.com/amoad/amoad-android-sdk/wiki/SDK-%E5%B0%8E%E5%85%A5%E3%82%AC%E3%82%A4%E3%83%89)