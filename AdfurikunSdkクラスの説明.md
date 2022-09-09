# AdfurikunSdk

---

```Kotlin
var hasUserConsent: Boolean?
```
パラメータ | 説明
:--- | :---
`null` | 未設定
`true` | 同意する
`false` | 同意しない

アプリユーザーのGDPR同意をを設定します。

---

```Kotlin
fun setAdfurikunMovieSoundState(state: Boolean)
```
パラメータ | 説明
:--- | :---
`ture` | 音有り
`false` | 音無し

広告の音を出力設定をします。デフォルト設定ではリワード、インタースティシャルは音有り、ネイティブは音無しです。

---

```Kotlin
var isAdNetworkTestMode: Boolean
```
パラメータ | 説明
:--- | :---
`ture` | テストモード
`false` | 本番モード

広告をテストモードで配信するかを設定します。アプリをリリースする時は`false`にして下さい。

---

```Kotlin
var region: AdfurikunSdk.Region
```
パラメータ | 説明
:--- | :---
`AdfurikunSdk.Region.DEVICE` | 端末の設定を使う、Default値
`AdfurikunSdk.Region.JAPAN` | 地域を日本として設定する
`AdfurikunSdk.Region.FOREIGN` | 地域を海外として設定する

アドフリくんSDKは端末の言語設定を見て地域情報を判断して配信情報で使っています。[FAQ](https://support.adfurikun.jp/hc/ja/articles/360023114033-アドフリくんのSDKについて-iOS-Android-)<br>
ただ、端末の設定によって国内のみ配信されるアプリケーションで地域を海外だと判断されて想定している配信情報が動作しないケースなどがあります。<br>

このように、アプリケーションが配信される地域が国内のみ、または海外のみの場合には端末の設定ではなくてアプリケーションで設定することで配信情報が正常に動くようになります。

---

# AdfurikunEventSender

```Kotlin
fun sendApplicationLog(log: String, appId: String?)
```
パラメータ | 説明
:--- | :---
`log ` | イベント内容
`appId ` | イベントを送信する広告枠ID

アプリケーションの情報、アクションなどをアドフリくんのイベントとして送信することができます。
