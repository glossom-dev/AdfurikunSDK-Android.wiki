# AdMobメディエーションを利用した実装方法
AdMobメディエーションを利用してアドフリくんの広告を表示することができます。<br>
実装手順に従い、各広告を導入してください。<br>
追加情報については、[AdMob公式ガイド](https://developers.google.com/admob/android/mediate)を参照してください。


## AdMobメディエーション作成 <a id="admob-01"></a> ##
① メニューからメディエーションを選択して「メディエーショングループを作成」を行います。<br>
![AdMob](images/admob/AdMobMediation1.png)

② 広告フォーマットとプラットフォームを選択します。
![AdMob](images/admob/AdMobMediation2.png)
### 広告種類によるAdMobの広告フォーマット

|広告種類|AdMobの広告フォーマット|
| :-: | :-: |
|動画リワード|リワード|
|インタースティシャル|インタースティシャル|
|アプリ起動時広告|アプリ起動|
|ネイティブ|ネイティブアドバンス|
|レクタングル|バナー|
|モバイルバナー|バナー|


③ 広告のソースから「カスタムイベントを追加」を行います。
![AdMob](images/admob/AdMobMediation3.png)

④ カスタムイベントの「ラベル」と「eCPM」を設定します。
![AdMob](images/admob/AdMobMediation4.png)

⑤ 以下の「広告種類によるClass nameとParameter」を参考に、広告ユニットのマッピングから「Class name」と「Parameter」を設定します。
### 広告種類によるClass nameとParameter

* Class nameは[iOS](https://github.com/glossom-dev/AdfurikunSDK-iOS/wiki/AdMobメディエーション実装方法#広告種類によるclass-nameとparameter)と異なるのでご注意下さい。

|広告種類|Class name|Parameter|
| :-: | :-: | :-: |
|動画リワード|jp.tjkapp.adfurikunsdk.moviereward.AdfurikunAdMobReward|アドフリくんの広告枠ID|
|インタースティシャル|jp.tjkapp.adfurikunsdk.moviereward.AdfurikunAdMobInterstitial|アドフリくんの広告枠ID|
|アプリ起動時広告|jp.tjkapp.adfurikunsdk.moviereward.AdfurikunAdMobAppOpenAd|アドフリくんの広告枠ID|
|ネイティブ|jp.tjkapp.adfurikunsdk.moviereward.AdfurikunAdMobNativeAd|アドフリくんの広告枠ID|
|レクタングル|jp.tjkapp.adfurikunsdk.moviereward.AdfurikunAdMobRectangle|アドフリくんの広告枠ID|
|モバイルバナー|jp.tjkapp.adfurikunsdk.moviereward.AdfurikunAdMobBanner|アドフリくんの広告枠ID|

![AdMob](images/admob/AdMobMediation5.png)

## AdMobの実装

AdMobの実装方法通りにアプリケーションの方で実装をしてください。<br>
[AdMobの実装マニュアル](https://developers.google.com/admob/android/quick-start?hl=ja)<br>

## アドフリくんSDKの機能設定

AdMobメディエーションでアドフリくんSDKがサポートする機能を使う場合には、AdfurikunAdnetworkExtra Classを使うことで実装ができます。

1. AdfurikunAdMobOptions Objectを生成して必要なPropertyを設定します。

```Kotlin
val adfAdMobRequest = AdfurikunAdMobOptions()
adfAdMobRequest.setDebugMode(true)
adfAdMobRequest.setLoadTimeout(3.0f)
```

アドフリくんの機能とPropertyは次のようになっています。

---

```Kotlin
fun setDebugMode(isDebugMode: Boolean)
```
Debug Log出力有無を設定します。アドフリくんの動作を確認するためにはTrueに設定してください。

---

```Kotlin
fun setLoadTimeout(timeout: Float)
```
広告読み込みのタイムアウトを設定します。単位は秒になっています。

---

```Kotlin
fun setHasUserConsent(hasUserConsent: Boolean)
```
GDPR関連の設定を行います。EU圏内のユーザーの場合のみ設定が必要で、それ以外の地域では設定を行わないか、null を指定してください。

パラメータ | 説明
 :--- | :---
 `true` | EU 圏内のユーザーが個人情報の使用に同意している
 `false` | EU 圏内のユーザーが個人情報の使用に同意していない

---

```Kotlin
fun setChildDirected(isChildDirected: Boolean)
```
COPPA関連内容を設定します。COPPA対応が必要な場合のみ設定をしてください。

パラメータ | 説明
:--- | :---
`true` | COPPA に準拠し、個人情報を使用せずに広告を配信する
`false` | COPPA の対象外として、個人情報を利用した広告配信が可能になる

---

```Kotlin
fun setGoogleFamiliesPolicy(isGoogleFamiliesPolicy: Boolean)
```
Google Families Policy関連内容を設定します。Google Families Policy対応が必要な場合のみ設定をしてください。

パラメータ | 説明
:--- | :---
`true` | Google Families Policy に準拠し、個人情報を使用せずに広告を配信する<br>（13 歳未満の子供向け、または子供を含むすべてのユーザー向けアプリ）
`false` | Google Families Policy の対象外として、個人情報を利用した広告配信が可能になる

---

```Kotlin
fun setApplicationForChild(isApplicationForChild: Boolean)
```
アプリケーションが子供向けの場合、特定のAdnetworkが動作しないようにします。

現在のアドフリくんSDKでは次のアドネットワークが対象になります。

停止されるアドネットワーク | 
:--- | 
AppLovin | 

---

```Kotlin
fun setCustomParams(customParams: Map<String, String>?)
```
再生時に送信する分析用のデータを設定します。設定が必要な場合は、アドフリくん担当者と相談のうえでご利用ください。

---

```Kotlin
fun setSoundState(soundState: Boolean)
```
広告の音を出力設定をします。デフォルト設定ではリワード、インタースティシャルは音有り、ネイティブは音無しです。

パラメータ | 説明
:--- | :---
`true` | 再生時にMute状態にする
`false` | 音が出るようにする

---

```Kotlin
fun setNativeAdSize(width: Int, height: Int)
```
ネイティブ広告のサイズ設定をします。

パラメータ | 説明
:--- | :---
`width` | 広告の横幅
`height` | 広告の縦幅

---

AdMobがTest Modeとして動作すると、アドフリくんも同じくTest Modeとして動作します。Test Modeをオンにする方法についてはAdMobのマニュアルを参考してください。

2. 生成したObjectをAdManagerAdRequest Objectに設定します。

前の手順で生成したAdfurikunAdMobOptions ObjectをGADRequest Objectに設定します。

```Kotlin
val builder = AdManagerAdRequest.Builder()
val adfAdMobRequest = AdfurikunAdMobOptions()
builder.addNetworkExtrasBundle(AdfurikunAdMobReward::class.java, adfAdMobRequest.createExtrasBundle())
```

広告種類 | AdapterClass
:--- | :---
動画リワード | AdfurikunAdMobReward::class.java
インタースティシャル | AdfurikunAdMobInterstitial::class.java
アプリ起動時広告 | AdfurikunAdMobAppOpenAd::class.java
ネイティブ | AdfurikunAdMobNativeAd::class.java
レクタングル | AdfurikunAdMobRectangle::class.java
モバイルバナー | AdfurikunAdMobBanner::class.java

3. 各広告タイプの読み込みを行う際にAdManagerAdRequestをパラメータとして設定します。

広告の読み込みを行うときのパラメータとしてAdManagerAdRequestを設定します。

```Kotlin
RewardedAd.load(context, adUnitId, builder.build(), loadCallback)
```