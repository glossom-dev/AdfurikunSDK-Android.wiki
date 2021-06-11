# AdfurikunSdk

```Kotlin
var userAge: Int
```

アプリユーザーの年齢を設定します。

---


```Kotlin
var userGender: AdfurikunSdk.Gender
```
パラメータ | 説明
:--- | :---
`OTHER` | その他
`MALE` | 男性
`FEMALE` | 女性

アプリユーザーの性別を設定します。

---

```Kotlin
var hasUserConsent: Boolean
```
パラメータ | 説明
:--- | :---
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

# AdfurikunEventSender

```Kotlin
fun sendApplicationLog(log: String, appId: String?)
```
パラメータ | 説明
:--- | :---
`log ` | イベント内容
`appId ` | イベントを送信する広告枠ID

アプリケーションの情報、アクションなどをアドフリくんのイベントとして送信することができます。
