# AdMobメディエーション実装方法

AdMobメディエーションを実装するための手順です。<br>
詳細な仕様については、[AdMob公式ガイド](https://developers.google.com/admob/android/mediate)も併せてご参照ください。

## 1. AdMob管理画面でのメディエーション作成

[AdMob管理画面でメディエーションを作成](https://github.com/glossom-dev/AdfurikunSDK-iOS/wiki/AdMob管理画面でメディエーションを作成) のページを参考に、配信枠の作成と設定を行ってください。

## 2. AdMob SDKの実装

アプリケーションへのAdMob SDKの導入は、公式のマニュアルに沿って実施してください。<br>
参考: [AdMobの実装マニュアル](https://developers.google.com/admob/android/quick-start?hl=ja)

---

> [!NOTE]
> 以降の手順（3、4、およびテストモードの補足）は、AdMobメディエーションにアドフリくんを連携する場合のみ対応してください。<br>
> アドフリくんを連携しない場合は、実施不要です。

## 3. AdMob MCMでのアドネットワーク導入（アドフリくんを連携する場合のみ）

[[AdMobMCMでのアドネットワーク導入手順]]のページを参考に、AdMob MCMでのアドネットワークの追加と設定を行ってください。<br>
同ページの手順を実施することで、以下の必要なSDK・アダプタの導入がすべて完了します。
- アドフリくんSDK
- 各アドネットワークSDK（および メディエーションアダプタ）

## 4. 広告のロード（アドフリくんを連携する場合のみ）

### ① オプションの生成とリクエストへの付与

`AdManagerAdRequest.Builder` を用意し、生成した `AdfurikunAdMobOptions` のインスタンスを付与します。この際、広告のフォーマットごとに対応するAdapterClassを指定してください。

```kotlin
val builder = AdManagerAdRequest.Builder()
val options = AdfurikunAdMobOptions()

// ※各プロパティの個別設定は任意です（詳細は手順②を参照）
// options.setLoadTimeout(3.0f)

// リクエストビルダーへBundleを追加する（例：動画リワード広告の場合）
builder.addNetworkExtrasBundle(AdfurikunAdMobReward::class.java, options.createExtrasBundle())
```

**フォーマット別のAdapterClass**

| 広告種類             | 対応AdapterClass                         |
| :------------------- | :--------------------------------------- |
| 動画リワード         | `AdfurikunAdMobReward::class.java`       |
| インタースティシャル | `AdfurikunAdMobInterstitial::class.java` |
| アプリ起動時広告     | `AdfurikunAdMobAppOpenAd::class.java`    |
| ネイティブ           | `AdfurikunAdMobNativeAd::class.java`     |
| レクタングル         | `AdfurikunAdMobRectangle::class.java`    |
| モバイルバナー       | `AdfurikunAdMobBanner::class.java`       |

### ② 拡張プロパティの設定（任意）

アドフリくん独自の機能（プライバシー設定やデバッグモードなど）を利用する場合は、生成した `AdfurikunAdMobOptions` インスタンスに対して以下のパラメータを任意で設定してください。

<details>
<summary><u><b>利用可能なプロパティ一覧</b></u></summary>

```kotlin
fun setDebugMode(isDebugMode: Boolean)
```
Debug Logの出力有無を設定します。アドフリくんの動作を確認する際は `true` に設定してください。<br>
※ 本番のリリースビルド時には、必ず削除やコメントアウトをお願いいたします。

```kotlin
fun setLoadTimeout(timeout: Float)
```
広告読み込みのタイムアウト時間を設定します（単位：秒）。

```kotlin
fun setHasUserConsent(hasUserConsent: Boolean)
```
GDPR関連の設定を行います。EU圏内のユーザーにのみ設定が必要で、それ以外の場合は設定不要または `null` を指定します。
- `true`：個人情報の使用に同意している
- `false`：個人情報の使用に同意していない

```kotlin
fun setChildDirected(isChildDirected: Boolean)
```
COPPA関連の設定を行います。対応が必要な場合のみ設定してください。
- `true`：COPPAに準拠し、個人情報を使用せずに広告を配信する
- `false`：COPPAの対象外として、個人情報を利用した広告配信が可能

```kotlin
fun setGoogleFamiliesPolicy(isGoogleFamiliesPolicy: Boolean)
```
Google Families Policy関連の設定を行います。対応が必要な場合のみ設定してください。
- `true`：ポリシーに準拠し、個人情報を使用せずに広告を配信する（13歳未満、または全てのユーザー向けアプリ）
- `false`：対象外として、個人情報を利用した広告配信が可能

```kotlin
fun setUserIsMinor(userIsMinor: Boolean)
```
未成年（18歳未満）ユーザーに対する広告配信制限を設定します。<br>
`true` に設定すると、各アドネットワークの利用規約に従って配信を制限、または無効化します。<br>
詳しくは[[こちら | Privacy設定について#未成年ユーザーに対する特定アドネットワークの配信制限無効化について]]を参照してください。
```kotlin
fun setCustomParams(customParams: Map<String, String>?)
```
再生時に送信する分析用データを設定します。ご利用の際はアドフリくん担当者までご相談ください。

```kotlin
fun setSoundState(soundState: Boolean)
```
広告の音声出力について設定します。<br>
※ デフォルトでは動画リワード・インタースティシャルは「音あり」、ネイティブは「音なし」です。
- `true`：再生時にミュート状態にする
- `false`：音が出るようにする

```kotlin
fun setNativeAdSize(width: Int, height: Int)
```
ネイティブ広告のサイズ（横幅・縦幅）を設定します。

```kotlin
fun setAdNetworkInformation(adNetworkInformation: HashMap<String, Int>)
```
広告枠に設定済みのアドネットワークのうち、指定したものだけを指定した比率で配信します。<br>
[[開発サポート機能|開発サポート機能#アドネットワーク配信設定の変更機能]]の `AdfurikunDebugUtility.setAdNetworkInformation` を、AdMobメディエーション経由で利用するためのものです。<br>
指定した値の意味や反映条件は同ページをご確認ください。ここでは、AdMobメディエーション経由で利用する場合の差分のみ記載します。

- 広告枠IDの指定は不要です（AdMob管理画面でメディエーションに設定した広告枠が対象になります）。
- AdMob側がテストモードで動作している場合（テストリクエスト時）のみ有効です。
- ※ 本番のリリースビルド時には、必ず削除やコメントアウトをお願いいたします。

```kotlin
// AppLovin(6000)とUnityAds(6001)を指定する場合
// 比率の広告枠では 1:2 の比率、ウォーターフォールの広告枠では UnityAds → AppLovin の順になります
val adNetworkInformation = hashMapOf<String, Int>()
adNetworkInformation["6000"] = 10
adNetworkInformation["6001"] = 20
options.setAdNetworkInformation(adNetworkInformation)
```

</details>

### ③ パラメータを利用した広告の読み込み

手順①でオプションが付与された `AdManagerAdRequest`（`builder.build()`）を利用して、広告のロード処理を行います。
広告フォーマットに合わせて、AdMobの各広告クラスの読み込み処理にこのリクエストを渡してください。

**各パラメータの補足:**
- `context`: 実行環境の `Context` または `Activity` のインスタンスを指定します。
- `AD_UNIT_ID`: AdMob管理画面上で発行された、配信対象の「広告ユニットID」を指定します。
- `listener` (`loadListener`, `adListener`など): 広告のロード成功・失敗状態の検知や、ユーザーのアクション（クリック等）のイベントを受け取るためのコールバック／リスナーです。AdMob側の仕様に沿って実装したものを渡してください。

以下は各フォーマットでの読み込みの例です。

```kotlin
// 例: 動画リワード広告の読み込み
RewardedAd.load(context, AD_UNIT_ID, builder.build(), listener)

// 例: インタースティシャル広告の読み込み
InterstitialAd.load(context, AD_UNIT_ID, builder.build(), listener)

// 例: アプリ起動時広告の読み込み
AppOpenAd.load(context, AD_UNIT_ID, builder.build(), listener)

// 例: ネイティブ広告の読み込み
val adLoader = AdLoader.Builder(context, AD_UNIT_ID)
    .forNativeAd(loadListener)
    .withAdListener(adListener)
    .build()
adLoader.loadAd(builder.build())

// 例: レクタングル広告の読み込み
val rectAdView = AdManagerAdView(context).apply {
    setAdSizes(AdSize.MEDIUM_RECTANGLE)
    adUnitId = AD_UNIT_ID
    adListener = listener
}
rectAdView.loadAd(builder.build())

// 例: バナー広告の読み込み
val bannerAdView = AdManagerAdView(context).apply {
    setAdSizes(AdSize.BANNER)
    adUnitId = AD_UNIT_ID
    adListener = listener
}
bannerAdView.loadAd(builder.build())
```

## テストモードに関する補足（アドフリくんを連携する場合のみ）
AdMob側がテストモードで動作している場合、アドフリくん側のSDKも自動的に連動してテストモードとして動作する仕様になっています。
