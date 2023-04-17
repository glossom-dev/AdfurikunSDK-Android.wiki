# AdfurikunDebugUtility

---

```Kotlin
fun forceSendEvent()
```

デバッグ時、分析用イベント送信を設定します。

---

```Kotlin
fun setAdNetworkInformation(appId: String, adNetworkInformation: HashMap<String, Int>)
```
パラメータ | 説明
:--- | :---
`appId` | 広告枠ID
`adNetworkInformation` | アドネットワーク比率情報（アドネットワークキー、比率値）

```Kotlin
// AppLovinとUnityAdsの比率情報を設定した場合
val adNetworkInformation = hashMapOf<String, Int>()
adNetworkInformation["6000"] = 1000
adNetworkInformation["6001"] = 900
AdfurikunDebugUtility.setAdNetworkInformation(広告枠ID, adNetworkInformation)
```

デバッグ時、アドネットワークの比率情報を設定します。
