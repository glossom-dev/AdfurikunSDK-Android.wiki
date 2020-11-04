# MoPubメディエーションを利用した実装方法

MoPubメディエーションを利用してアドフリくんの広告を表示することができます。<br>
実装手順に従い、各広告を導入してください。<br>
追加情報については、[MoPub公式ガイド](https://developers.mopub.com/publishers/ui/networks/#add-a-custom-unsupported-network)を参照してください。


## MoPubメディエーション作成 <a id="mopub-01"></a> ##

![MoPub](images/mopub/MoPubMediation1.png)　
<br>
① メニューから「Orders」→ 「Create Order」を選択します。<br>
② Order name、Advertiserを設定し、「Save & create line item」を選択します。<br>
③ 「Type & priority」で「Network line item」を選択、「Network」で「Custom SDK network」を選択します。<br>
④ 「Custom SDK network」、「Custom event data」を以下表を参考に設定します。<br>

### 広告種類によるMoPubの広告フォーマット

|広告種類|MoPubの広告フォーマット|
| :-: | :-: |
|動画リワード|リワード|
|インタースティシャル|インタースティシャル|
|ネイティブ|ネイティブアドバンス|
|レクタングル|バナー|
|モバイルバナー|バナー|

### 広告種類によるClass nameとParameter

|広告種類|Class name|Parameter|
| :-: | :-: | :-: |
|動画リワード|jp.tjkapp.adfurikunsdk.moviereward.AdfurikunMoPubReward|{"appid": "アドフリくんの広告ID"}|
|インタースティシャル|jp.tjkapp.adfurikunsdk.moviereward.AdfurikunMoPubInterstitial|{"appid": "アドフリくんの広告ID"}|
|ネイティブ|jp.tjkapp.adfurikunsdk.moviereward.AdfurikunMoPubNativeAd|{"appid": "アドフリくんの広告ID"}|
|レクタングル|jp.tjkapp.adfurikunsdk.moviereward.AdfurikunMoPubRectangle|{"appid": "アドフリくんの広告ID"}|
|モバイルバナー|jp.tjkapp.adfurikunsdk.moviereward.AdfurikunMoPubBanner|{"appid": "アドフリくんの広告ID"}|

## 各広告の実装例

① 動画リワード<a id="mopub-02"></a>
```java
MoPubRewardedVideoListener rewardedVideoListener;
// 状態通知リスナーを定義
rewardedVideoListener = new MoPubRewardedVideoListener() {
	@Override
	public void onRewardedVideoLoadSuccess(String adUnitId) {
		// 広告読み込み完了時に呼ばれる。
	}
	@Override
	public void onRewardedVideoLoadFailure(String adUnitId, MoPubErrorCode errorCode) {
		// 広告読み込み失敗時に呼ばれる。
	}

	@Override
	public void onRewardedVideoStarted(String adUnitId) {
		// 広告表示時に呼ばれる。
	}

	@Override
	public void onRewardedVideoPlaybackError(String adUnitId, MoPubErrorCode errorCode) {
		// 広告の開始が失敗しました。
	}

	@Override
	public void onRewardedVideoClicked(@NonNull String adUnitId) {
		// 広告をクリックした時に呼ばれる。
	}

	@Override
	public void onRewardedVideoClosed(String adUnitId) {
		// 広告を閉じた時に呼ばれる。
	}

	@Override
	public void onRewardedVideoCompleted(Set<String> adUnitIds, MoPubReward reward) {
		// 広告再生完了時に呼ばれる。
	}
};

@Override
protected void onCreate(Bundle bundle) {
	●動画リワードのインスタンス生成と通知リスナーの設定
	MoPub.onCreate(this);
	// 状態通知リスナーを設定
	MoPubRewardedVideos.setRewardedVideoListener(rewardedVideoListener);
}
```

```java
●広告の読み込みを開始する
MoPubRewardedVideos.loadRewardedVideo(広告ユニットID)

●広告の再生開始する
MoPubRewardedVideos.showRewardedVideo(広告ユニットID)
```

```java
●Activityのライフサイクルに合わせて状態を管理
@Override
    public void onCreate(Bundle savedInstanceState) {
       super.onCreate(savedInstanceState);
       MoPub.onCreate(this);
    }

    @Override
    public void onPause() {
        super.onPause();
        MoPub.onPause(this);
    }

    @Override
    public void onStop() {
        super.onStop();
        MoPub.onStop(this);
    }

    @Override
    public void onResume() {
        super.onResume();
        MoPub.onResume(this);
    }

    @Override
    public void onStart() {
        super.onStart();
        MoPub.onStart(this);
    }

    @Override
    public void onRestart() {
        super.onRestart();
        MoPub.onRestart(this);
    }

    @Override
    public void onStop() {
        super.onStop();
        MoPub.onStop(this);
    }

    @Override
    public void onDestroy() {
        super.onDestroy();
        MoPub.onDestroy(this);
    }

    @Override
    public void onBackPressed() {
        super.onBackPressed();
        MoPub.onBackPressed(this);
    }
```


<br>
② インタースティシャル<a id="mopub-03"></a><br>

```java
// InterstitialAdインスタンス変数を定義
MoPubInterstitial mMoPubInterstitial;
// 状態通知リスナーを定義
interstitialAdListener = new MoPubInterstitial.InterstitialAdListener() {
	// InterstitialAdListener methods
	@Override
	public void onInterstitialLoaded(MoPubInterstitial interstitial) {
		// 広告読み込み完了時に呼ばれる。
	}

	@Override
	public void onInterstitialFailed(MoPubInterstitial interstitial, MoPubErrorCode errorCode) {
		// 広告読み込み失敗時に呼ばれる。
	}

	@Override
	public void onInterstitialShown(MoPubInterstitial interstitial) {
		// 広告表示時に呼ばれる
	}

	@Override
	public void onInterstitialClicked(MoPubInterstitial interstitial) {
		// 広告をクリックした時に呼ばれる。
	}

	@Override
	public void onInterstitialDismissed(MoPubInterstitial interstitial) {
		// 広告を閉じた時に呼ばれる。
	}
};

@Override
protected void onCreate(Bundle bundle) {
	●インタースティシャルのインスタンス生成と通知リスナーの設定
	// インタースティシャルのインスタンスを生成
	mMoPubInterstitial = new MoPubInterstitial(this, 広告ユニットID);
	// 状態通知リスナーを設定
	mMoPubInterstitial.setInterstitialAdListener(this);
}
```

```java
●広告の読み込みを開始する
mMoPubInterstitial.load();

●広告の再生開始する
if (mMoPubInterstitial.isReady()) {
	mMoPubInterstitial.show();
}
```
```java
@Override
protected void onDestroy() {
	mMoPubInterstitial.destroy();
	super.onDestroy();
}
```
<br>

③ ネイティブ<a id="mopub-04"></a><br>

```java
// AdLoaderインスタンス変数を定義
MoPubNative mMoPubNative;
View mRenderView;

// 広告読み込み状態通知リスナーを定義
moPubNativeNetworkListener = new MoPubNative.MoPubNativeNetworkListener() {
	@Override
	public void onNativeLoad(final NativeAd nativeAd) {
		// 広告読み込み成功
		AdapterHelper adapterHelper = new AdapterHelper(this, 0, 2);
		mRenderView = adapterHelper.getAdView(null, null, nativeAd, new ViewBinder.Builder(0).build());
		nativeAd.setMoPubNativeEventListener(moPubNativeEventListener);
		// 広告を表示するビューを設定する
		containerView.addView(mRenderView)
	}
	@Override
	public void onNativeFail(NativeErrorCode errorCode) {
		// 広告読み込み失敗
	}
};

// 広告表示状態通知リスナーを定義
moPubNativeEventListener = new NativeAd.MoPubNativeEventListener() {
	@Override
	public void onImpression(View view) {
		// 広告表示時に呼ばれる。
	}

	@Override
	public void onClick(View view) {
		// 広告をクリックした時に呼ばれる。
	}
};

@Override
protected void onCreate(Bundle bundle) {
	●ネイティブのインスタンス生成と通知リスナーの設定
	AdfurikunMoPubNativeRender adfurikunMoPubNativeAdRender = new AdfurikunMoPubNativeRender(
		// 広告を表示するレイアウトを設定する
		new AdfurikunMoPubNativeRender.ViewBinder.Builder(YOUR_R_LAYOUTID).build()
	);
	// ネイティブのインスタンスを生成
	mMoPubNative = new MoPubNative(this, mAdUnitId, moPubNativeNetworkListener)
	mMoPubNative.registerAdRenderer(adfurikunMoPubNativeAdRender)
}
```

```java
@Override
protected void onDestroy() {
	mMoPubNative.destroy();
	super.onDestroy();
}
```

```java
●広告の読み込みを開始する
Map<String, String> adSizeMap = new HashMap<>();
adSizeMap.put(AdfurikunMoPubNativeAd.CUSTOM_EVENT_KEY_WIDTH, 320)
adSizeMap.put(AdfurikunMoPubNativeAd.CUSTOM_EVENT_KEY_HEIGHT, 250)
mMoPubNative.setLocalExtras(adSizeMap)
RequestParameters mRequestParameters = new RequestParameters.Builder().build();
mMoPubNative.makeRequest(mRequestParameters)
```
<span style="color:red;">※ネイティブは読み込み時に広告サイズをアダプター側に渡す必要があります。</span><br><br>

④ レクタングル・バナー<a id="mopub-05"></a><br>

```java
// MoPubViewインスタンス変数を定義
MoPubView mMoPubView;

// 状態通知リスナーを定義
MoPubView.BannerAdListener mAdListener = new MoPubView.BannerAdListener() {
	@Override
	public void onBannerLoaded(MoPubView banner) {
		// 広告読み込み完了時に呼ばれる。
	}

	@Override
	public void onBannerFailed(MoPubView banner, MoPubErrorCode errorCode) {
		// 広告読み込み失敗時に呼ばれる。
	}

	@Override
	public void onBannerClicked(MoPubView banner) {
		// 広告をクリックした時に呼ばれる。
	}

	@Override
	public void onBannerExpanded(MoPubView banner) {}

	@Override
	public void onBannerCollapsed(MoPubView banner) {}
};

@Override
protected void onCreate(Bundle bundle) {
	●レクタングル・バナーのインスタンス生成と通知リスナーの設定
	// レクタングル・バナーのインスタンスを生成
	mMoPubView = new MoPubView(context);
	// 広告サイズを設定（レクタングル：MoPubView.MoPubAdSize.HEIGHT_250、バナー：MoPubView.MoPubAdSize.HEIGHT_50）
	mMoPubView.setAdSize(広告サイズ);
	// 広告ユニットIDを設定
	mMoPubView.setAdUnitId(広告ユニットID);
	// 状態通知リスナーを設定
	mMoPubView.setBannerAdListener(mListener);
	// レクタングル・バナービューを貼る
	containerView.addView(mMoPubView);
```

```java
@Override
protected void onDestroy() {
	mMoPubView.destroy();
	super.onDestroy();
}
```

```java
●広告の読み込みを開始する
mMoPubView.loadAd();
```
