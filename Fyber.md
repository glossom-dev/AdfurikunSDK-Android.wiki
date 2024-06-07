## Fyber

#### 利用可能な広告種類

- リワード広告
- インタースティシャル広告
- バナー広告
- レクタングル広告

#### 導入手順

公式手順
https://developer.digitalturbine.com/hc/en-us/articles/360010822437-Integrating-the-Android-SDK

##### ① Fyber SDKをアプリのプロジェクトへ導入

build.gradleに下記の内容を追加してください。

■ build.gradle

```groovy
repositories {
    mavenCentral()
}

dependencies {
    implementation 'com.fyber:marketplace-sdk:8.2.7'
}
```

##### ② AndroidManifest.xmlに記述を追加

以下の内容を追加します。

■ uses-permission

```xml
AAR内で定義されていますので、実行時にマージされて有効になります。
```

- <span style="color:red;">uses-permission 内の他のSDKにて記述済の設定は省略して下さい。</span>

■ activity

```xml
AAR内で定義されていますので、実行時にマージされて有効になります。
```

##### ③ ProGuardの設定

proguard-rules.proに以下の内容を追加します。

```
AARに含まれています。
```

#### 実装に関しての注意点

- <span style="color:red;">targetSdkVersionを34以上に設定する場合は、build.gradleバージョン7.2.0以上に設定してください。</span>
