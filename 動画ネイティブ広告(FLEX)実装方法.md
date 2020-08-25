# 動画ネイティブ広告(FLEX)広告

## 実装準備
プロジェクトにSDKを追加していない場合、以下のいずれかの方法でSDKを追加してください。
* [[SDKの組み込み]]



## 動画ネイティブ広告(FLEX)の初期化
`AdfurikunNativeAdFlex `クラスのインスタンスを生成します。<br>
“アドフリくん管理画面で発行された広告枠 ID” 、広告を表示するActivityを引数に指定して下さい。<br>
`AdfurikunNativeAdFlex `インスタンスの内部状態はActivityのライフサイクルに合わせて管理する為、それぞれのライフサイクルに合わせて関数を実装して下さい。

<details open>
<summary><u><b>Kotlin</b></u></summary>

```Kotlin
//AdfurikunNativeAdFlex インスタンス変数を定義
private var mNativeAdFlex: AdfurikunNativeAdFlex? = null
//リスナーを定義
private val mListener = object : AdfurikunMovieNativeAdFlexListener {
    override fun onPrepareSuccess() {
        // 広告の準備完了直後に実行する処理を記述してください
    }

    override fun onPrepareFailure(error: AdfurikunMovieError?) {
        // 広告の準備失敗直後に実行する処理を記述してください
    }

    override fun onStartPlaying(data: MovieNativeAdFlexData) {
        // 動画の再生開始直後に実行する処理を記述してください        
    }

    override fun onFinishedPlaying(data: MovieNativeAdFlexData) {
        // 広告の再生が完了した時に実行する処理を記述してください
    }

    override fun onFailedPlaying(data: MovieNativeAdFlexData) {
        // 動画の再生に失敗した時に実行する処理を記述してください
    }

    override fun onAdClose(data: MovieNativeAdFlexData) {
        // 動画の画面を閉じた時に実行する処理を記述してください
    }
}

override fun onCreate(savedInstanceState: Bundle?) {
    super.onCreate(savedInstanceState)
    // 広告枠ID・Activityを指定し、動画ネイティブ広告(FLEX)のインスタンスを生成
    mNativeAdFlex = AdfurikunNativeAdFlex(広告枠ID, this)
}

protected void onStart() {
    super.onStart()
    mNativeAdFlex.onStart()
}

override fun onResume() {
    mNativeAdFlex?.onResume()
    super.onResume()
}

override fun onPause() {
    mNativeAdFlex?.onPause()
    super.onPause()
}

override fun onDestroy() {
    mNativeAdFlex?.onDestroy()
    super.onDestroy()
}
```

</details>

<details>
<summary><u><b>Java</b></u></summary>

```Java

//AdfurikunNativeAdFlex インスタンス変数を定義
AdfurikunNativeAdFlex mNativeAdFlex;

//リスナーを定義
AdfurikunMovieNativeAdFlexListener mListener = new AdfurikunMovieNativeAdFlexListener(){
    @Override
    public void onPrepareSuccess() {
    // 動画の再生が可能になりました。
    // 状態をフラグなどで管理してください
    }

    @Override
    public void onPrepareFailure(AdfurikunMovieError error) {
    // 広告の読み込みが失敗になりました。
    // もう一度広告の読み込みしてください。
    }

    @Override
    public void onStartPlaying(MovieNativeAdFlexData data) {
        // 動画の再生を開始します。
        // 各アドネットワークが用意したActivityが起動して、動画再生が始まります。
    }

    @Override
    public void onFinishedPlaying(MovieNativeAdFlexData data) {
        // 動画の再生が完了しました。
        // リワード 付与など、ユーザへの対応を行ってください。
    }

    @Override
    public void onFailedPlaying(MovieNativeAdFlexData data) {
        // 動画の再生が失敗しました。
        // 再生開始時にネットワークへ接続していない場合も、失敗として通知します。
    }

    @Override
    public void onAdClose(MovieNativeAdFlexData data) {
        // 動画広告のActivityが終了しました。
        // アプリのActivityが復帰します。
    }
}

@Override
protected void onCreate(Bundle bundle) {
    // 広告枠ID・Activityを指定し、動画ネイティブ広告(FLEX)のインスタンスを生成
    mNativeAdFlex = new AdfurikunNativeAdFlex(広告枠ID, this);
}

@Override
protected void onStart() {
    super.onStart();
    mNativeAdFlex.onStart();
}

@Override
protected void onResume() {
    super.onResume();
    mNativeAdFlex.onResume();
}

@Override
protected void onPause() {
    mNativeAdFlex.onPause();
    super.onPause();
}

@Override
protected void onStop() {
    mNativeAdFlex.onStop();
    super.onStop();
}

@Override
protected void onDestroy() {
    mNativeAdFlex.onDestroy();
    super.onDestroy();
}
```

</details>



## 動画ネイティブ広告(FLEX)のロード
`load`メソッドを呼ぶことで各アドネットワークへの表示準備を開始します。<br>

<details open>
<summary><u><b>Kotlin</b></u></summary>

```Kotlin

mNativeAdFlex.load()
```

</details>

<details>
<summary><u><b>Java</b></u></summary>

```Java
mNativeAdFlex.load();
```

</details>


## 動画ネイティブ広告(FLEX)の表示
`isPrepared`メソッドで広告準備が完了したかを確認し、`play`メソッドで広告を表示します。

<details open>
<summary><u><b>Kotlin</b></u></summary>

```Kotlin
if ( mNativeAdFlex.isPrepared() ) {
    // 再生開始
    mNativeAdFlex.play()
}
```

</details>

<details>
<summary><u><b>Java</b></u></summary>

```Java
if ( mNativeAdFlex.isPrepared() ) {
    // 再生開始。
    mNativeAdFlex.play();
}
```

</details>



・再生準備が完了したアドネットワークの中から、1つ動画が選択されます。<br>
・再生が完了(あるいは失敗)したアドネットワークは、自動的に次の動画読み込みが行われます。