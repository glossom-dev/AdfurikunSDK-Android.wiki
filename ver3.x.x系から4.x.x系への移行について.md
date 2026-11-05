# ver3.x.x系から4.x.x系への移行について
ver3.x.x系から4.x.x系への移行に際して、一部のAPIが変更または廃止されました。<br>
以下の内容を確認し、必要に応じてコードの修正を行ってください。

## 全広告タイプ
### 廃止されるAPI
* `AdfurikunMovieReward`
* `AdfurikunInter`
* `AdfurikunAppOpenAd`
* `AdfurikunNativeAd`
* `AdfurikunBanner`
* `AdfurikunRectangle`

上記のクラスで下記のAPIが廃止になります。
アプリ側で呼び出している場合は、ソースコードから除去してください。

- `onStart()`
- `onResume()`
- `onPause()`
- `onStop()`

## 動画リワード広告
### 変更されるAPI
`AdfurikunMovieReward`
- `onAdClose(data: MovieRewardData, isRewarded: Boolean)`
  - 報酬付与の有無を示す`isRewarded`パラメータが追加されました。
  - 詳細は[[動画リワード広告クラスの説明|リワード広告クラスの説明]]をご参照ください。

## バナー広告
### 廃止されるAPI
`AdfurikunBanner`
- `pause()`
  - 廃止になりました。
- `resume()`
  - 廃止になりました。
- `remove()`
  - 代わりに同じクラスの`onDestroy()`を使用してください。

## 共通クラス
### 廃止されるAPI
`AdfurikunSdk`
- `setDebugMode()`
- `setDetailLog()`
  - 代わりに同じクラスの`setLogLevel(logLevel: LogLevel)`を使用してください。
  - 詳細は([DebugLogの出力方法])をご参照ください。

`AdfurikunEventSender`
- `sendApplicationLog()`
  - 代わりに`AdfurikunApplicationLogSender`クラスの同名の関数を使用してください。

