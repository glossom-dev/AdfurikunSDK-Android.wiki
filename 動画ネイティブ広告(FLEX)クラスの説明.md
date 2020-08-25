# AdfurikunNativeAdFlex

## コンストラクタ

```Kotlin
AdfurikunNativeAdFlex(String appId, Activity activity)
```

パラメータ | 説明
:--- | :---
`appId ` | 広告枠ID
`activity` | 広告を表示するActivity


## プロパティ

```Kotlin
val isPrepared: Boolean
```
広告が準備完了したかを返します。

---

```Kotlin
val isTestMode: Boolean
```
テストモードかを返します。

---

## インスタンスメソッド

```Kotlin
fun setAdfurikunNativeFlexListener(listener: AdfurikunMovieNativeAdFlexListener?)
```

パラメータ | 説明
:--- | :---
`listener ` | リスナーオブジェクト

---

```Kotlin
fun load()
```
各アドネットワークの広告ロードを開始します。

---
```Kotlin
fun play()
fun play(customParams: Map<String, String>?)
```

パラメータ | 説明
:--- | :---
`customParams ` | イベントにcustomParams情報が送信されます

広告を表示します。再生準備が完了したアドネットワークの中から、1つ動画が選択されます。

---

```Kotlin
fun onStart()
```
状態管理の初期化、動画広告の準備を開始します。 ActivityのonStart()で実行してください。

---

```Kotlin
fun onResume()
```
状態管理の再開、動画の再開などを行います。 ActivityのonResume()で実行してください。

---

```Kotlin
fun onPause()
```
状態管理の一時停止、動画の一時停止などを行います。 ActivityのonPause()で実行してください。

---

```Kotlin
fun onStop()
```
状態管理の停止、動画の停止または破棄などを行います。 ActivityのonStop()で実行してください。

---

```Kotlin
fun onDestroy()
```
状態管理の破棄を行います。 ActivityのonDestroy()、もしく 明示的に破棄したい時に実行してください。実行後に再開することはできません。必ず動画リワードインスタンスを破棄してください。

---

# AdfurikunMovieNativeAdFlexListener

```Kotlin
fun onPrepareSuccess()
```

広告のロード成功時に呼ばれます。

---

```Kotlin
fun onStartPlaying(data: MovieNativeAdFlexData)
```
パラメータ | 説明
:--- | :---
`data ` | データ

広告の再生開始時に呼ばれます。

#### MovieRewardData

プロパティ | 説明
:--- | :---
`adnetworkKey ` | アドネットワークキー
`adnetworkName` | アドネットワーク名


---

```Kotlin
fun onFinishedPlaying(data: MovieNativeAdFlexData)
```
パラメータ | 説明
:--- | :---
`data ` | データ

広告を最後まで視聴した時に呼ばれます。(アドネットワークによって呼ばれるタイミングが異なる場合がございます)

---

```Kotlin
fun onAdClose(data: MovieNativeAdFlexData)
```
パラメータ | 説明
:--- | :---
`data ` | データ

広告を閉じた時に呼ばれます。

---

```Kotlin
fun onPrepareFailure(error: AdfurikunMovieError?)
```

パラメータ | 説明
:-- | :--
`error` | エラー情報

タイプ | コード | 内容
:-- | :-- | :--
NO_AD | 0 | 広告の在庫がない場合
NO_NETWORK | 1 | オフラインまたはフライトモードの場合
LOADING | 2 | 広告読み込み中の場合

広告ロード失敗時に呼ばれます。

---

```Kotlin
fun onFailedPlaying(data: MovieNativeAdFlexData)
```
パラメータ | 説明
:--- | :---
`data ` | データ

動画の再生が失敗した場合に呼ばれます。
