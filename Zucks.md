## Zucks

#### 利用可能な広告種類

- リワード広告
- インタースティシャル広告
- バナー広告
- レクタングル広告

#### 導入手順

公式手順
https://ms.zucksadnetwork.com/media/sdk/manual/android/

##### ① Zucks SDKをアプリのプロジェクトへ導入

build.gradleに下記の内容を追加してください。

■ build.gradle

```groovy
repositories {
    maven { url 'https://github.com/zucks/ZucksAdNetworkSDK-Maven/raw/master/' }
}

dependencies {
    implementation 'net.zucks:zucks-ad-network-sdk:4.8.6'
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
