# AdMob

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

### ① AdMob SDKをアプリのプロジェクトへ導入

build.gradleに下記の内容を追加してください。

```groovy
repositories {
    mavenCentral()
}

dependencies {
    implementation 'com.google.android.gms:play-services-ads:23.2.0'
}
```

`com.google.android.gms:play-services-ads`が20.5.0以上の場合<br>
`com.android.tools.build:gradle`のバージョンを4.0.0以上に設定する必要があります。

### ② AndroidManifest.xmlに記述を追加

以下の内容を追加します。

■ meta-data<br>
バージョン3.22.0以降のアドフリくんSDKでは、AdMobから割り当てられたアプリIDを設定する必要があります。<br>
以下のコードを AndroidManifest.xml に追加し、`ca-app-pub-xxxxxxxxxxxxxxxx~yyyyyyyyyy`を<br>
実際のアプリIDに置き換えてください。アプリIDの取得方法は[公式マニュアル](https://support.google.com/admob/answer/7356431?hl=ja)をご参照ください。
```
<meta-data
    android:name="com.google.android.gms.ads.APPLICATION_ID"
    android:value="ca-app-pub-xxxxxxxxxxxxxxxx~yyyyyyyyyy"/>
```

#### AdMobを利用しない場合
上記の記述は不要です。<br>
代わりに、`root/app/libs/adfurikunsdk-support-androidx.gradle`に記載されている<br>
`com.google.android.gms:play-services-ads`の依存関係を以下のようにコメントアウトしてください。
```
dependencies {
    // implementation 'com.google.android.gms:play-services-ads:23.2.0'
}
```

### ③ ProGuardの設定

```
-keep class com.google.ads.** { *; }
-keep class com.google.android.gms.ads.** { *; }
```

### 参考資料
- [AdMob公式マニュアル: スタートガイド](https://developers.google.com/admob/android/quick-start?hl=ja)