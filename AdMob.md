## AdMob

#### 利用可能な広告種類

- リワード広告
- インタースティシャル広告
- ネイティブ広告
- レクタングル広告
- バナー広告
- アプリ起動時広告

#### 注意点

<span style="color:red;">「play-services-ads」のバージョンを17.2.0以上から提供するため、すでに導入している「play-services-ads」が下位バージョンの場合はアップデータする必要があります。</span>

#### 導入手順

公式手順
https://developers.google.com/admob/android/quick-start?hl=ja

##### ① AdMob SDKをアプリのプロジェクトへ導入

build.gradleに下記の内容を追加してください。

```groovy
repositories {
    mavenCentral()
}

dependencies {
    implementation 'com.google.android.gms:play-services-ads:23.2.0'
}
```

<span style="color:red;">20.5.0以上の場合、「com.android.tools.build:gradle」のバージョンを4.0.0に設定する必要があります。</span><br>

##### ② AndroidManifest.xmlに記述を追加 <a id="setting-permission"></a>

以下の内容を追加します。

■ uses-permission

```xml
AAR内で定義されていますので、実行時にマージされて有効になります。
```

■ activity

```
AAR内で定義されていますので、実行時にマージされて有効になります。
```

■ meta-data
<span style="color:red;">21.4.0以上からAPPLICATION_IDを設定する必要があります。AdMobを配信していない場合は21.3.0に戻してください。</span>
```
<meta-data
    android:name="com.google.android.gms.ads.APPLICATION_ID"
    android:value="ca-app-pub-xxxxxxxxxxxxxxxx~yyyyyyyyyy"/>
```


##### ③ ProGuardの設定

```
-keep class com.google.ads.** { *; }
-keep class com.google.android.gms.ads.** { *; }
```
