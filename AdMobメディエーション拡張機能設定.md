# AdMobメディエーション拡張機能設定
AdMobメディエーション経由でもアドフリくん独自の機能（テストモードやプライバシー設定など）を利用する場合、`AdfurikunAdMobOptions` クラスを使用してパラメータを渡すことができます。
## ① オプションオブジェクトの生成とプロパティ設定
`AdfurikunAdMobOptions` のインスタンスを生成し、必要なプロパティを設定します。
```kotlin
val adfAdMobRequest = AdfurikunAdMobOptions()
adfAdMobRequest.setDebugMode(true) // 例: デバッグモードを有効にする
adfAdMobRequest.setLoadTimeout(3.0f) // 例: 広告の読み込みタイムアウトを3秒に設定する
```
<details>
<summary><u><b>利用可能なプロパティ一覧</b></u></summary>

```kotlin
fun setDebugMode(isDebugMode: Boolean)
```
Debug Logの出力有無を設定します。アドフリくんの動作を確認する際は `true` に設定してください。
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
`true` に設定すると、利用規約で未成年の利用を禁止している以下のアドネットワークの動作を無効化します。（AdMob / AppLovin / Fyber / InMobi / IronSource / Mintegral / Pangle / UnityAds / Vungle）
```kotlin
fun setCustomParams(customParams: Map<String, String>?)
```
再生時に送信する分析用データを設定します。ご利用の際はアドフリくん担当者までご相談ください。
```kotlin
fun setSoundState(soundState: Boolean)
```
広告の音声出力について設定します。<br>
※ デフォルトではリワード・インタースティシャルは「音あり」、ネイティブは「音なし」です。
- `true`：再生時にミュート状態にする
- `false`：音が出るようにする
```kotlin
fun setNativeAdSize(width: Int, height: Int)
```
ネイティブ広告のサイズ（横幅・縦幅）を設定します。
</details>

## ② 生成したオブジェクトをリクエストに付与
手順①で生成した `AdfurikunAdMobOptions` オブジェクトを、`AdManagerAdRequest` の追加パラメーターとして設定します。この際、広告のフォーマットごとに対応するAdapterClassを指定してください。
```kotlin
val builder = AdManagerAdRequest.Builder()
val adfAdMobRequest = AdfurikunAdMobOptions()
// 例: リワード広告の場合
builder.addNetworkExtrasBundle(AdfurikunAdMobReward::class.java, adfAdMobRequest.createExtrasBundle())
```
**フォーマット別のAdapterClass**
| 広告種類 | 対応AdapterClass |
|:---|:---|
| 動画リワード | `AdfurikunAdMobReward::class.java` |
| インタースティシャル | `AdfurikunAdMobInterstitial::class.java` |
| アプリ起動時広告 | `AdfurikunAdMobAppOpenAd::class.java` |
| ネイティブ | `AdfurikunAdMobNativeAd::class.java` |
| レクタングル | `AdfurikunAdMobRectangle::class.java` |
| モバイルバナー | `AdfurikunAdMobBanner::class.java` |
## ③ パラメータを利用した広告の読み込み
オプションが追加された `AdManagerAdRequest`（`builder.build()`）を利用して、各フォーマットの広告ロード処理を行います。
具体的なロードや再生の実装については、各広告タイプの実装例ページをご参照ください。

## テストモードに関する補足
AdMob側のテストモード（テストデバイス設定など）を利用してアプリの開発・検証を行う場合、アドフリくん側のSDKも自動的にテストモードとして連動する仕様になっています。
そのため、テスト広告を表示するために、AdfurikunAdMobOptions等を利用して個別の設定を追加する必要はありません。
