# AdMob Custom Component連携について
### ネイティブ広告
広告が表示されるAdfurikunNativeAdを使う方法以外にもUIを構成するComponentを利用してアプリケーションのUIと合わせて広告表示をCustomizeすることが出来ます。

#### Custom Component情報取得

次のパラメータで取得した広告情報からCustom Componentがサポートされているか否かを判断することが出来ます。

**AdfurikunNativeAdInfo.parts**

結果nullではないの場合、結果をObjectからAdMobPartsにキャストしますと、Custom Component情報になります。
```java
// adInfoはコールバックonNativeAdLoadFinishで返すAdfurikunNativeAdInfoのインスタンスです
val result : Object = adInfo.parts
if (result != null) {
    val components = result as AdMobParts

    // AdMobのComponents情報を取る
    val nativeAd : UnifiedNativeAd = components.detail as UnifiedNativeAd
}
```
#### Custom Componentの組立て
Custom Component情報から画面を構成するパーツを使ってCustomizeすることが出来ます。
詳しくはAdMobの公式ドキュメントをご参照ください https://developers.google.com/admob/android/native/advanced?hl=ja<br>
<span style="color:red;">※アドフリくんのViewable Impressionを発生させるためにAdMobPartsの```setVimpTargetView```に広告ビューをセットアップする必要があります。</span>
```java
    fun adMobRegisterViewFromNativeAd(context: Context, adMobParts: AdMobParts?, nativeAd: AdfurikunNativeAd? = null): View? {
        adMobParts?.let { parts ->
            (parts.detail as? UnifiedNativeAd)?.let { unifiedNativeAd ->
                val adView = LayoutInflater.from(context).inflate(R.layout.admob_custom_view, null) as UnifiedNativeAdView

                adView.mediaView = adView.findViewById(R.id.ad_media)
                adView.headlineView = adView.findViewById(R.id.ad_headline)
                adView.bodyView = adView.findViewById(R.id.ad_body)
                adView.callToActionView = adView.findViewById(R.id.ad_call_to_action)
                adView.iconView = adView.findViewById(R.id.ad_app_icon)
                adView.priceView = adView.findViewById(R.id.ad_price)
                adView.starRatingView = adView.findViewById(R.id.ad_stars)
                adView.storeView = adView.findViewById(R.id.ad_store)
                adView.advertiserView = adView.findViewById(R.id.ad_advertiser)

                // メディアサイズを設定する
                val width = Utils.convertDpToPx(context, 320)
                val height = Utils.convertDpToPx(context, 180)
                adView.mediaView.layoutParams = LinearLayout.LayoutParams(width, height)

                (adView.headlineView as TextView).text = unifiedNativeAd.headline ?: ""
                (adView.bodyView as TextView).text = unifiedNativeAd.body ?: ""

                unifiedNativeAd.callToAction?.let { callToAction ->
                    (adView.callToActionView as TextView).text = callToAction
                    adView.callToActionView.visibility = View.VISIBLE
                } ?: run {
                    adView.callToActionView.visibility = View.GONE
                }

                unifiedNativeAd.icon?.drawable?.let { icon ->
                    (adView.iconView as ImageView).setImageDrawable(icon)
                    adView.iconView.visibility = View.VISIBLE
                } ?: run {
                    adView.iconView.visibility = View.GONE
                }

                (adView.priceView as TextView).text = unifiedNativeAd.price ?: ""

                unifiedNativeAd.starRating?.let { starRating ->
                    (adView.starRatingView as RatingBar).rating = starRating.toFloat()
                    adView.starRatingView.visibility = View.VISIBLE
                } ?: run {
                    adView.starRatingView.visibility = View.GONE
                }

                (adView.storeView as TextView).text = unifiedNativeAd.store ?: ""

                (adView.advertiserView as TextView).text = unifiedNativeAd.advertiser ?: ""

                adView.setNativeAd(unifiedNativeAd)
                // アドフリくんのViewable Impressionを発生させるための広告ビューを設定する
                parts.setVimpTargetView(adView)
                parts.prepareVideoListener(nativeAd)
                return adView
            }
        }
        return null
    }

```
詳しい内容は、SDK Sample（KotlinSample）ProjectにあるNativeAdUtils.ktを参考してください。