# FAN Custom Component連携について
### 動画ネイティブ広告
広告が表示されるAdfurikunMovieNativeAdを使う方法以外にもUIを構成するComponentを利用してアプリケーションのUIと合わせて広告表示をCustomizeすることが出来ます。

#### Custom Component情報取得

次のパラメータで取得した広告情報からCustom Componentがサポートされているか否かを判断することが出来ます。

**AdfurikunMovieNativeAdInfo.parts**

結果nullではないの場合、結果をObjectからFanPartsにキャストしますと、Custom Component情報になります。
```java
// adInfoはコールバックonNativeAdLoadFinishで返すAdfurikunMovieNativeAdInfoのインスタンスです
val result : Object = adInfo.parts
if (result != null) {
    val components = result as FanParts

    // FANのComponents情報を取る
    val nativeAd : NativeAd = components.detail as NativeAd
}
```
#### Custom Componentの組立て
Custom Component情報から画面を構成するパーツを使ってCustomizeすることが出来ます。
詳しくはFacebook Audience Networkの公式ドキュメントをご参照ください https://developers.facebook.com/docs/audience-network/android-native<br>
<span style="color:red;">※アドフリくんのViewable Impressionを発生させるためにFanPartsの```setVimpTargetView```に広告ビューをセットアップする必要があります。</span>
```java
    fun fanRegisterView(context: Context, fanParts: FanParts, adfNativeAd: AdfurikunMovieNativeAd): View {
        val parent = LayoutInflater.from(context).inflate(R.layout.fan_native_ad_template, null)
        val nativeAd = fanParts.detail as NativeAd
        // タイトル
        val title = nativeAd.advertiserName
        if (!title.isNullOrBlank()) {
            val titleView: TextView = parent.findViewById(R.id.native_ad_title)
            titleView.text = title
        }
        // 本文
        val body = nativeAd.adBodyText
        if (!body.isNullOrBlank()) {
            val bodyView: TextView = parent.findViewById(R.id.native_ad_body)
            bodyView.text = body
        }
        // AdChoices
        val adChoicesView = AdChoicesView(context, nativeAd, true)
        adChoicesView.layoutParams = FrameLayout.LayoutParams(ViewGroup.LayoutParams.MATCH_PARENT, ViewGroup.LayoutParams.MATCH_PARENT)
        val choicesFrame = parent.findViewById<FrameLayout>(R.id.native_ad_choices_frame)
        choicesFrame.addView(adChoicesView)
        // AdCallToAction
        val clickableViews = ArrayList<View>()
        val adCallToAction = nativeAd.adCallToAction
        if (nativeAd.hasCallToAction() && !adCallToAction.isNullOrBlank()) {
            val callToActionButton = parent.findViewById<TextView>(R.id.native_ad_call_to_action)
            callToActionButton.setText(adCallToAction)
            clickableViews.add(callToActionButton)
        }
        // 動画ビュー
        val mediaFrame = parent.findViewById<RelativeLayout>(R.id.native_ad_media_frame)
        mediaFrame.addView(fanParts.mediaView)
        // 広告アイコン
        val adIconView = parent.findViewById<AdIconView>(R.id.native_ad_icon_view)
        nativeAd.unregisterView()
        nativeAd.registerViewForInteraction(parent, fanParts.mediaView, adIconView, clickableViews)
        // メディア表示するビューのサイズ設定
        fanParts.setMediaViewSize(fanParts.mediaViewWidth, fanParts.mediaViewHeight)
        // アドフリくんのViewable Impressionを発生させるための広告ビューを設定する
        fanParts.setVimpTargetView(parent)
        // メディア動作リスナーを準備（AdfurikunLightNativeAdを利用した時には設定が必要なし）
        fanParts.prepareVideoListener(adfNativeAd)
        return parent
    }

```
詳しい内容は、SDK Sample（KotlinSample）ProjectにあるNativeAdUtils.ktを参考してください。

### レクタングル広告
広告が表示されるAdfurikunRectangleを使う方法以外にもUIを構成するComponentを利用してアプリケーションのUIと合わせて広告表示をCustomizeすることが出来ます。

#### Custom Component情報取得

次のパラメータで取得した広告情報からCustom Componentがサポートされているか否かを判断することが出来ます。

**AdfurikunRectangleAdInfo.parts**

結果nullではないの場合、結果をObjectからFanPartsにキャストしますと、Custom Component情報になります。
```java
// adInfoはコールバックonNativeAdLoadFinishで返すAdfurikunRectangleAdInfoのインスタンスです
val result : Object = adInfo.parts
if (result != null) {
    val components = result as FanParts

    // FANのComponents情報を取る
    val nativeBannerAd : NativeBannerAd = components.detail as NativeBannerAd
}
```
#### Custom Componentの組立て
Custom Component情報から画面を構成するパーツを使ってCustomizeすることが出来ます。
詳しくはFacebook Audience Networkの公式ドキュメントをご参照ください https://developers.facebook.com/docs/audience-network/android-native-banner<br>
<span style="color:red;">※アドフリくんのViewable Impressionを発生させるためにFanPartsの```setVimpTargetView```に広告ビューをセットアップする必要があります。</span>
```java
    fun fanRegisterView(context: Context, fanParts: FanParts, adfRectangle: AdfurikunRectangle): View {
        val parent = LayoutInflater.from(context).inflate(R.layout.fan_native_banner_ad_template, null)
        val nativeBannerAd = fanParts.detail as NativeBannerAd

        // タイトル
        val title: String? = nativeBannerAd.advertiserName
        if (!title.isNullOrBlank()) {
            val titleView: TextView = parent.findViewById(R.id.native_ad_title)
            titleView.text = title
        }

        // Social
        val social = nativeBannerAd.adSocialContext
        if (!social.isNullOrBlank()) {
            val socialView: TextView = parent.findViewById(R.id.native_ad_social_context)
            socialView.text = social
        }

        // Choice button
        val choiceLayout: RelativeLayout = parent.findViewById<RelativeLayout>(R.id.ad_choices_container)
        val adOptionsView = AdOptionsView(context, nativeBannerAd, null)
        adOptionsView.gravity = Gravity.RIGHT
        choiceLayout.removeAllViews()
        choiceLayout.addView(adOptionsView, 0)

        // AdCallToAction
        val clickableViews = ArrayList<View>()
        val adCallToAction = nativeBannerAd.adCallToAction
        if (nativeBannerAd.hasCallToAction() && !adCallToAction.isNullOrBlank()) {
            val callToActionButton = parent.findViewById<TextView>(R.id.native_ad_call_to_action)
            callToActionButton.setText(adCallToAction)
            clickableViews.add(callToActionButton)
        }

        // 広告アイコン
        val adIconView = parent.findViewById<AdIconView>(R.id.native_icon_view)
        nativeBannerAd.unregisterView()
        nativeBannerAd.registerViewForInteraction(parent, adIconView, clickableViews)
        // アドフリくんのViewable Impressionを発生させるための広告ビューを設定する
        fanParts.setVimpTargetView(parent)
        // メディア動作リスナーを準備（AdfurikunLightRectangleを利用した時には設定が必要なし）
        fanParts.prepareVideoListener(adfRectangle)
        return parent
    }
```
詳しい内容は、SDK Sample（KotlinSample）ProjectにあるRectangleAdUtils.ktを参考してください。