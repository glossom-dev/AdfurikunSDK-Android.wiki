# KPI集計について

アドフリくんSDKでは、アプリケーションで特定のアクションが発生した際、<br>
その情報を分析用データとしてアドフリくんのサーバーに送信し、KPI分析に活用することができます。<br>
こちらの機能の詳細については、サポートにお問い合わせください。

## Method説明
```Kotlin
AdfurikunApplicationLogSender object

fun sendApplicationLog(log: ApplicationLog, appId: String)
```

`AdfurikunApplicationLogSender`オブジェクトに`sendApplicationLog`という関数があります。<br>
`enum class ApplicationLog`で定義されたアクションが発生した際、<br>
対応する値をパラメータとして指定して関数を呼び出すことで、アドフリくんSDKがKPI集計のための分析用データを送信します。

### アプリケーションアクションの定義について

|ApplicationLog|説明|
| :--: | :-- |
|SHOW_CM_POPUP|広告を再生するボタンが表示された時|
|CLICK_CM_POPUP|ユーザーが再生ボタンをタッチした時|
|NOT_READY_ALERT|広告の準備が間に合わなくて、アプリケーションの方でユーザーに広告の準備ができなかったことをポップアップで表示した時|
|REWARD_COMPLETED|広告再生完了後、アプリケーションで報酬付与を成功した時|
|REWARD_ERROR|広告再生完了後、アプリケーションで報酬付与を失敗した時|
|PAGE_BEFORE_SHOW_CM |広告視聴するポップアップが表示される1つ前の画面（Activity）が表示された時|
|PAGE_ON_SHOW_CM|アプリ側で広告設置しているページが表示された時|


### 実装例
広告を再生するボタンが表示された際に、以下の処理が行われるように実装します。
```Kotlin
AdfurikunApplicationLogSender.sendApplicationLog(
        AdfurikunApplicationLogSender.ApplicationLog.SHOW_CM_POPUP,
        appId
)
```

## 再生時の追加情報送信

広告の再生関数を呼ぶ際、アプリのユーザー情報などの追加情報を`customParams`引数に渡すことで、<br>
アドフリくんのサーバーに送信され、KPI分析を行う際により正確・多様な分析ができるようになります。

```Kotlin
 val customParam = mapOf<String, String>("user_hash" to "abcdef")
 movieReward.play(customParam)
```

`customParams`引数はMapタイプで、キーは別途決められたものはありませんので、<br>
実装の前にGlossomの担当者とご相談下さい。また、よく使われるキーは以下の通りです。

|キー|説明|
| :--: | :-- |
|user_hash|アプリケーションに登録されているユーザーID、またはそれに相当するHash値|

## DAUの計測

アプリケーション起動時に`AdfurikunSdk.logApplicationLaunched`関数を呼び出す事で、より正確なDAUを計測できます。

```Kotlin
    val appIdList = mutableListOf("000000000", "111111111", "222222222")
    val userId = "test_user_id"
    AdfurikunSdk.logApplicationLaunched(appIdList, userId)
```

|パラメータ|説明|
| :--: | :-- |
|appIdList|DAUを計測する全ての広告枠IDを含む配列|
|userId|アプリケーション側で発行する、ユーザーを一意に識別するID。<br>`null`を指定した場合は、アドフリくんSDK側で自動的に発行されるIDが使用されます|
