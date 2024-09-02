## Pangle

#### 利用可能な広告種類

- リワード広告
- インタースティシャル広告
- ネイティブ広告
- レクタングル広告
- バナー広告
- アプリ起動時広告

#### 導入手順

##### ① Pangle SDKをアプリのプロジェクトへ導入

build.gradleに下記の内容を追加してください。

■ build.gradle

```groovy
repositories {
    maven {url 'https://artifact.bytedance.com/repository/pangle' }
}

dependencies {
    implementation 'com.pangle.global:ads-sdk:6.1.0.9'
}
```

##### ② AndroidManifest.xmlに記述を追加

以下の内容を追加します。

■ uses-permission

```xml
AAR内で定義されていますので、実行時にマージされて有効になります。
```

■ activity

```
AAR内で定義されていますので、実行時にマージされて有効になります。
```

■ provider
```
// 4.1.1.0より低いバージョンの場合、追加する必要があります。
<provider
    android:name="com.bytedance.sdk.openadsdk.multipro.TTMultiProvider"
    android:authorities="${applicationId}.TTMultiProvider"
    android:exported="false" />
```

##### ③ ProGuardの設定

proguard-rules.proに以下の内容を追加します。

```
-keep class com.bytedance.sdk.** { *; }
-keep class com.pgl.sys.ces.* {*;}
```
