# UnityAds

## 利用可能な広告種類

- 動画リワード広告
- インタースティシャル広告
- バナー広告

## 導入手順
> [!NOTE]
> 既に[こちら](アドフリくんSDKの導入)の方法で導入している場合、以下の手順は不要です。

### ① UnityAds SDKをアプリのプロジェクトへ導入

build.gradleに下記の内容を追加してください。

```groovy
repositories {
    mavenCentral()
}

dependencies {
    implementation 'com.unity3d.ads:unity-ads:4.20.0'
}
```

### ② ProGuardの設定

Android Gradle Plugin 9 以上かつ `isMinifyEnabled = true`（圧縮・難読化）に設定した状態で、4.20.0 未満のUnityAdsを使用する場合、ProGuard設定にルールを追記してください。

```
-keep class androidx.work.impl.WorkDatabase_Impl { *; }

-keep class * extends androidx.work.ListenableWorker {
<init>(android.content.Context, androidx.work.WorkerParameters);
}

-keep class * extends androidx.work.InputMerger {
<init>();
}
```
