## Tapjoy

#### 利用可能な広告種類

- リワード広告
- インタースティシャル広告

#### 導入手順

公式手順
https://dev.tapjoy.com/ja/sdk-integration/android/getting-started-guide-publishers-android/

##### ① Tapjoy SDKをアプリのプロジェクトへ導入

build.gradleに下記の内容を追加してください。

■ build.gradle

```groovy
repositories {
    maven { url "https://sdk.tapjoy.com/" }
}

dependencies {
    implementation 'com.tapjoy:tapjoy-android-sdk:12.11.1'
}
```

##### ② AndroidManifest.xmlに記述を追加 <a id="setting-permission"></a>

以下の内容を追加します。

■ uses-permission

```xml
AAR内で定義されていますので、実行時にマージされて有効になります。
```

- <span style="color:red;">2.11.1より前のバージョンのマニュアルに記載してある"WRITE_EXTERNAL_STORAGE"は不要のため、必須パーミッションから削除しました</span>
- <span style="color:red;">uses-permission 内の他のSDKにて記述済の設定は省略して下さい。</span>

■ uses-permission(optional)<br>
Tapjoy 12.9.0 は play-services-ads v17.1.0 を含みます。 このバージョンの play-services-ads は AD_ID パーミッションを含みますが、このパーミッションは Google Play ファミリー向けプログラム に加入している場合には削除しなければなりません。

マニフェストに以下の記述を追加すれば、このパーミッションを排除できます。

```xml
<uses-permission android:name="com.google.android.gms.permission.AD_ID" tools:node="remove"/>
```

■ activity

```xml
AAR内で定義されていますので、実行時にマージされて有効になります。
```

##### ③ ProGuardの設定

proguard-rules.proに以下の内容を追加します。

```
-keep class com.tapjoy.** { *; }
-keep class com.moat.** { *; }
-keepattributes JavascriptInterface
-keepattributes *Annotation*
-keep class * extends java.util.ListResourceBundle {
protected Object[][] getContents();
}
-keep public class com.google.android.gms.common.internal.safeparcel.SafeParcelable {
public static final *** NULL;
}
-keepnames @com.google.android.gms.common.annotation.KeepName class *
-keepclassmembernames class * {
@com.google.android.gms.common.annotation.KeepName *;
}
-keepnames class * implements android.os.Parcelable {
public static final ** CREATOR;
}
-keep class com.google.android.gms.ads.identifier.** { *; }
-dontwarn com.tapjoy.**
```
