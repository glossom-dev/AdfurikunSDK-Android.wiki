# UnityAds

## 利用可能な広告種類

- リワード広告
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
    implementation 'com.unity3d.ads:unity-ads:4.16.5'
}
```

### ② ProGuardの設定
```
UnityAdsのSDKに設定ファイルが存在するため、対応は不要です。
```
