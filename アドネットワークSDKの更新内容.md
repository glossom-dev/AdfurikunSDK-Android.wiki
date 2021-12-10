# アドネットワークSDKの更新内容

## Adfurikun 3.12.0

### AppLovin

#### 10.3.5
* Increase stability of users being granted AppLovin rewards.
* Increase stability of test mode.
* Other bug fixes and stability improvements.

#### 10.3.4
* Un-deprecate AppLovin MREC API.
* Memory leak fixes.

### AdColony

#### 4.6.5
* AD_ID permission support for Android 12.
* Various internal, edge case bugfixes that have not been publicly reported by publishers.

### Maio

#### 1.1.16
* zip パス トラバーサルエラー修正

### Five

#### 20211029
* FIVE Android SDK の大幅なアップデートを行いました。 今回のアップデートはAPI変更を含んでおり、コードの修正が必要となります。 詳細は下記マイグレーションガイドをご覧ください。 https://cdn.fivecdm.com/release-sdk/document/MigrationGuide-20211029-FIVE-Android-SDK-Major-Update.html
* 2021年のGoogle Play開発者サービスの更新に対応するため、Five Android SDKはライブラリマニフェストで、AD_ID取得権限の宣言を行うようになりました。詳細は以下のリンク及びマイグレーションガイドを参照ください。 https://support.google.com/googleplay/android-developer/answer/6048248
* 対象 API レベル30に対応しました。
* (Maven を使わずに Five Android SDK をインポートしている方向け) jar ファイル公開から aar ファイル公開へ移行しました。 今までの Five Android SDK は jar ファイルの形式で配布していましたが、このバージョンから aar ファイルの形式で配布するよう変更しました。 build.gradle の書き換え等をお願いします。

### Nend

#### 8.0.1
* 依存性について、軽微な修正

#### 8.0.0
* 内部処理を Android 12 向けに最適化
* 動画ネイティブ広告にて、全画面で動画の再生終了後にクリックによってLPへ画面遷移した際、描画が残る

### Facebook

#### 6.7.0
* Added a new method NativeAdsManager.nextNativeAd() to allow specifying a listener for Native Ads.
* Performance improvements

### Pangle

#### 4.1.1.4
* その他のバグが修正されました

#### 4.1.1.2
* 4.1.1.0から、必ずAndroidManifest.xml内にあるTTMultiProviderの設定を削除してください。そうしないとビルド失敗する恐れがあります。
* 詳しい情報は、Help Center->Android->Integrate Pangle SDK for Android->Update your AndroidManifest.xmlをご参考ください。
* その他のバグが修正されました

#### 4.1.1.1
* 4.1.1.0から、必ずAndroidManifest.xml内にあるTTMultiProviderの設定を削除してください。そうしないとビルド失敗する恐れがあります。
* 詳しい情報は、Help Center->Android->Integrate Pangle SDK for Android->Update your AndroidManifest.xmlをご参考ください。
* Android App Bundle の機能モジュールモジュールをサポートするためにTTAdConfigに`setPackageName`を追加
* QUERY_ALL_PACKAGESのロジックを削除
* manifest内のproviderを不要に
* マルチプロセッサ時に動画再生されない問題の修正
* IV広告のスキップボタン無効問題の修正
* IV＆RV動画のローディング時間の短縮
* SDKのコンプライアンス強化
* 動画コンポーネントの改善
* その他のバグが修正されました

#### 4.0.1.4
* 広告レンダリング時のNullPointerException問題の修正
* IV広告のスキップボタン無効問題の修正

#### 4.0.1.3
* マルチプロセスの場合にBanner dislikeの閉じるボタンの不具合を修正
* その他のバグが修正されました

#### 4.0.1.1
* webview nativeのクラッシュ問題修正
* QUERY_ALL_PACKAGES取得ロジックの削除
* 他の既知クラッシュ問題の修正

### AdMob

#### 20.5.0
* Added support for Android 12 devices for apps targeting API 31.
* Added support for app set ID for use cases such as reporting and fraud prevention.

## Adfurikun 3.11.0

### AppLovin

#### 10.3.2
* Add support for fixing edge case where endcards turn black after clicking.
* Minor bug fixes and stability improvements.

#### 10.3.3
* Add MaxAd#getNetworkPlacement() API.
* Minor bug fixes and stability improvements.

### AdColony

#### 4.6.4
* Improved JSON synchronization to fix edge case ConcurrentModificationException.

#### 4.6.3
* Altered user agent retrieval logic to avoid issues with WebView reported during initialization.

#### 4.6.2
* Fixed NullPointerException exposed in 4.6.0.

#### 4.6.1
* Fix NullPointerException and NoClassDefFoundError exposed by 4.6.0 on devices below API 19.

#### 4.6.0
* Note: Potentially requires Gradle Plugin version updates. See this blog post for more information.
* Internal communication adjustments to improve CPU usage and battery life
* Threading optimization to minimize number of concurrent threads and memory usage
* Additional ad request safety to avoid potential timeouts
* Fixed issue where interstitial ad show attempts would fail without feedback when a network filter mismatch occurred
* Added support for app install demand from additional stores
* Fixed edge case ANR on Unity
* Fixed edge case ConcurrentModificationException
* Optimized data returned via collectSignals()
* Various other bug fixes and performance improvements

### Pangle

#### 3.9.0.5
* その他のバグが修正されました

#### 3.9.0.3
* テンプレート広告のレンダリングタイムアウトロジック改善
* Nativeビデオの手動再生機能の追加
* テンプレートバナーのクローズ仕様の改善
* バナーのプレイアブル機能の追加
* インフィードシーン内のバナー回収ロジックの修正
* 一つのActivity内にバナーとインタースティシャルを同時に表示する時のクラッシュ問題の修正
* エンドーカード上のクリック無効問題の修正

#### 3.8.1.1
* 報酬広告とインタースティシャル広告でダイナミックネイティブレンダリングをサポートする
* 入札初期プロセスでチェックを追加
* 更新再生可能モジュール
* debugモードでは、広告要求と広告から返された情報を出力します、インターフェイスの追加 Builder.debugLog(int debugLog) and setDebugLog(int debugLog)
* SDKフルスクリーン、インセンティブシーンでのビデオスケール表示調整
* SDK の初期化時に警告を修正
* 偶々問題が解決する

### Facebook

#### 6.6.0
* Bug fixes
* Fixed: incorrect width on native carousel ads

#### 6.7.0
* Performance improvements

### AdMob

#### 20.3.0
* Deprecated the AdRequest.Builder.addNetworkExtras() method. Use AdRequest.Builder.addNetworkExtrasBundle() instead.
* Native ads: AdLoader.Builder.forCustomFormatAd() now accepts a nullable OnCustomClickListener.
* Mediation adapters: Fixed nullability annotation for the mediationExtras parameter in all mediation adapter load calls.

#### 20.4.0
* Added the onAdClicked() callback to FullScreenContentCallback.
* Enabled the onAdClicked() callback in the AdListener class for native ad format.

## Adfurikun 3.10.1

### AppLovin

#### 10.2.0
* Fix callbacks of different instances of fullscreen ads (inter/rv) mixing up in specific integrations.
* Minor bug fixes and stability improvements.

#### 10.2.1
* ANR fixes.
* Mediation Debugger improvements.

#### 10.3.0
* Update error callback APIs to return first-class MaxError object. This is a breaking change on native Android. The new callback will be void onAdLoadFailed(final String adUnitId, final MaxError error)
* Add new void onAdRevenuePaid(final MaxAd ad) callback for all MAX ad listeners.
* Creative Debugger improvements. Check out related docs for more info: https://dash.applovin.com/documentation/mediation/android/testing-networks/creative-debugger.
* Fix MediaPlayer._setVolume crash.

#### 10.3.1
* Move the onAdRevenuePaid() callback into a separate MaxAdRevenueListener interface. You can set the listener via the setRevenueListener() method of each ad class.
* Fix AppLovinBroadcastReceiver NPE crash.

### UnityAds

#### 3.7.2
* Setup Maven Central deployment for android binary.
* Fix crash related to IllegalStateException when showing ad
* Fix issue with attempting to load multiple ads at the same time causing load error

#### 3.7.4
* Fix a crash that can occur when re-initializing with null gameId

#### 3.7.5
* No changes from 3.7.4

### Tapjoy

#### 12.8.1
* EasyApp サンプルアプリのプロジェクトをアップデートしました (target API を 30にし、Play Services の依存を 17.0.0 以降としました)。
* play-services-ads-identifier:17.0.0 をSDKの maven dependency として追加しました。
* SDK は Android API 30 でビルドされるようになりました。
* SDK がサーバに送るリクエストのパラメータを追加しました。 Tapjoyにどのような情報が送信されるか以下を参照して下さい。
  * https://dev.tapjoy.com/jp/support/Info-sent-to-Tapjoy
* バグ修正と機能の向上

### Five

#### 20210514
* サンプルアプリのライブラリ依存方法をローカルバイナリからMaven Centralへ切り替えました 。

### Nend

#### 7.1.0
* SDK内部に新たに依存性を追加
* 位置情報の取得を廃止

### Pangle

#### 3.7.1.1
* ユーザーがネイティブ広告で再生可能な広告を閉じたときに自動リダイレクトを修正
* ユーザーがネイティブ広告の動画をクリックした後に動画再生エラーを修正する
* 修正セットデータディレクトリ接尾辞の問題
* フィックスのエンドカードは、報奨ビデオ広告で動画を再生せずに直接表示されます

#### 3.7.1.3
* Playable adsロードタイムアウトエラーの修正(5sを超える)

### Facebook

#### 6.4.0
* Performance improvements

#### 6.5.0
* Added support for Android 12 (Target API 31)
* Performance improvements

#### 6.5.1
* Fix IllegalStateException in Android MediaPlayer
* Fix bug preventing Rewarded Video ads closing

### AdMob

#### 2.1.0
* Adaptive Banner: Added AdSize.getInlineAdaptiveBannerAdSize() to request inline adaptive banner ads with a maximum height.
* Added AdError.toString() for easier logging.

#### 2.2.0
* Added ad inspector (Beta) support for Google Ad Manager publishers.
