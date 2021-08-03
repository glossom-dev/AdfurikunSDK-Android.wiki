# アドネットワークSDKの更新内容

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
