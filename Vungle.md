# Vungle

## 利用可能な広告種類

- リワード広告
- インタースティシャル広告

## 導入手順
> [!NOTE]
> 既に[こちら](アドフリくんSDKの導入)の方法で導入している場合、以下の手順は不要です。

### ① Vungle SDKをアプリのプロジェクトへ導入

build.gradleに下記の内容を追加してください。

■ build.gradle

```groovy
repositories {
    maven {url "https://jitpack.io" }
}

dependencies {
    implementation 'com.vungle:vungle-ads:7.3.2'
}
```

### ② AndroidManifest.xmlに記述を追加

以下の内容を追加します。<br>
※既に記述されている場合は省略して下さい。

■ uses-permission

```xml
<uses-permission android:name="android.permission.INTERNET"/>
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE" android:maxSdkVersion="18" />
<uses-permission android:name="android.permission.ACCESS_NETWORK_STATE" />
```

### ③ ProGuardの設定
```
VungleのSDKに設定ファイルが存在するため、対応は不要です。
```

## 注意点
### 配信条件に関して
Vungleの動画広告は、現状 **Android 4.4** 以上の端末にのみ配信する設定になっております。<br>
こちらは動画リワード・インタースティシャルに共通した仕様です。
### 複数枠対応
現在Vungleでは、VungleSDKの技術的問題で[同アドネットワークの複数枠(マルチゾーン)設定](同アドネットワークの複数枠(マルチゾーン)設定)に対応しておりません。

## 参考資料
- [Vungle公式マニュアル: Integrate Vungle SDK for Android or Amazon](https://support.vungle.com/hc/en-us/articles/360002922871-Integrate-Vungle-SDK-for-Android-or-Amazon)