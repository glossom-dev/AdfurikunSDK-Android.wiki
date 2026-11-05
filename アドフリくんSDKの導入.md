# SDKの導入方法
以下に記載したファイル名やフォルダ名はあくまで例ですので、実際の環境に合わせて正しく設定してください。<br>
また、`root`はアプリケーションのルートフォルダを指します。

## 1. 事前準備

### AARファイルを使用して導入する場合 (推奨)

- アドフリくん管理画面の[ダウンロードページ](https://adfurikun.jp/adfurikun/download)から<br>
  `adfurikunSDK_Android_jointed_{バージョン番号}.zip`をダウンロードしてください。
- ダウンロードしたzipを解凍し、格納されていた`libs`フォルダを、<br>
  アプリの`root/app`直下にドラッグ&ドロップしてください。
- `root/app/build.gradle`に以下の記述を追加してください。<br>
  ※ 'x.y.z' の部分は、使用するアドフリくんのバージョン番号と一致するように書き換えが必要です。
```
    dependencies {
        implementation files('libs/adfurikunMovieRewardSDK-x.y.z.aar')
    }
```

### Mavenを使用して導入する場合

- `root/build.gradle`に以下の記述を追加してください。
```
    allprojects {
        repositories {
            maven { url 'https://github.com/glossom-dev/AdfurikunSDK-Android/raw/master' }
        }
    }
```
- `root/app/build.gradle`に以下の記述を追加してください。<br>
   ※ 'x.y.z' の部分は、使用するアドフリくんのバージョン番号と一致するように書き換えが必要です。
```
    dependencies {
        implementation 'jp.adfully:adfurikunsdk:x.y.z'
    }
```
## 2. アドネットワークの導入

- `root/app/build.gradle`に以下の記述を追加して下さい。
```
    apply from: 'libs/adfurikunsdk-adnw-maven.gradle'
```

### 「1. 事前準備」でAARファイルを使用して導入した場合
- `root/app/libs`内に`adfurikunsdk-adnw-maven.gradle`が存在する事を確認してください。<br>
  ※存在しない場合は「1. 事前準備」からやり直してください。

### 「1. 事前準備」でMavenを使用して導入した場合
- `root/app/libs`内に`adfurikunsdk-adnw-maven.gradle`を作成し、<br>
  導入したアドフリくんSDKのバージョンに応じて、[こちら](アドネットワークSDKの導入・更新方法)の内容を記載してください。


## 3. AndroidX Support Libraryの導入

- `root/app/build.gradle`に以下の記述を追加して下さい。
```
    apply from: 'libs/adfurikunsdk-support-androidx.gradle'
```

- `root/gradle.properties`に以下の記述を追加して下さい。（既に記述済みの場合は不要です）
```
android.useAndroidX=true
android.enableJetifier=true
```

### 「1. 事前準備」でAARファイルを使用して導入した場合
- `root/app/libs`内に`adfurikunsdk-support-androidx.gradle`が存在する事を確認してください。<br>
  ※存在しない場合は「1. 事前準備」からやり直してください。

### 「1. 事前準備」でMavenを使用して導入した場合
- `root/app/libs`内に`adfurikunsdk-support-androidx.gradle`を作成し、<br>
  導入したアドフリくんSDKのバージョンに応じて、[こちら](AndroidX_Support_Libraryの導入・更新方法)の内容を記載してください。

## 4. AdMob関連の設定

### AdMobを利用する場合
AndroidManifest.xml の`<meta-data>`にAdMobから割り当てられたアプリIDを設定する必要があります。<br>
以下のコードを AndroidManifest.xml に追加し、`ca-app-pub-xxxxxxxxxxxxxxxx~yyyyyyyyyy`を<br>
実際のアプリIDに置き換えてください。アプリIDの取得方法は[公式マニュアル](https://support.google.com/admob/answer/7356431?hl=ja)をご参照ください。
```
<meta-data
    android:name="com.google.android.gms.ads.APPLICATION_ID"
    android:value="ca-app-pub-xxxxxxxxxxxxxxxx~yyyyyyyyyy"/>
```

### AdMobを利用しない場合
上記の記述は不要です。<br>
代わりに、`root/app/libs/adfurikunsdk-adnw-maven.gradle`に記載されている<br>
`com.google.android.gms:play-services-ads`の依存関係を以下のようにコメントアウトしてください。
```
dependencies {
    // implementation 'com.google.android.gms:play-services-ads:25.4.0'
}
```

## 5. ProGuardの設定

アプリ側でProGuardを使用する場合は、[[ProGuardの設定]]をご確認ください。

## 6. アドフリくんの初期化

Applicationを継承したクラスのonCreate内で`AdfurikunSdk.init(context:)`を呼び出します。

```kotlin
class SampleApplication : Application() {
    override fun onCreate() {
        super.onCreate()
        AdfurikunSdk.init(this) //アドフリくんの初期化
    }
}
```
> [!WARNING]
> 上記の実装を行わなかった場合、アプリがバックグラウンド状態でも広告の読み込みが行われる事があります。<br>
> そうなった場合、通信量や端末への負荷が増大してしまいます。<br>
> 必ず上記の実装をお願いいたします。<br>

## 付録 ##

### A. minSdkVersion / compileSdkVersionの設定 <a id="appendix-B"></a> ###

- `minSdkVersion`(または`minSdk`)は、アプリがサポートする最小限のAndroid OSバージョンを指定します。<br>
  詳しくは[Android公式ドキュメント](https://developer.android.com/studio/publish/versioning?hl=ja#minsdkversion)をご参考にしてください。

- `compileSdkVersion`(または`compileSdk`)は、<br>
  アプリのコンパイル時に使用するAndroid SDKのバージョンを指定します。<br>
  通常は最新バージョンを使用することが推奨されます。
