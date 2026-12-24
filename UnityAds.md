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

UnityAds向けのProGuard設定の追加は不要です。<br>
ProGuardの設定は、[[ProGuardの設定]]をご確認ください。
