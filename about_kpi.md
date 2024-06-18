# KPI集計について

アドフリくんでは、アプリケーションのアクションをEventとして送信して、KPI分析のデータとして活用することができます。下記の機能についての詳細内容はお問い合わせください。

## Method説明
```Kotlin
AdfurikunEventSender object

fun sendApplicationLog(log: ApplicationLog, appId: String)
```

ADFEventSenderオブジェクトのMethodとして**sendApplicationLog**という関数があります。enum typeのApplicationLog Typeで定義されているアプリケーションのアクションをパラメータとして呼び出すとアドフリくんSDKはKPI分析用のEventを送信します。

ApplicationLogについては下記のテーブルをご参考ください。

### アプリケーションアクションの定義について

|ApplicationLog|説明|
| :--: | :-- |
|SHOW_CM_POPUP|広告を再生するボタンが表示された時|
|CLICK_CM_POPUP|ユーザが再生ボタンをタッチした時|
|NOT_READY_ALERT|広告の準備が間に合わなくて、アプリケーションの方でユーザに広告の準備ができなかったことをポップアップで表示した時|
|REWARD_COMPLETED|広告再生完了後、アプリケーションで報酬付与を成功した時|
|REWARD_ERROR|広告再生完了後、アプリケーションで報酬付与を失敗した時|
|PAGE_BEFORE_SHOW_CM |広告視聴するポップアップが表示される1つ前の画面（Activity）が表示された時|
|PAGE_ON_SHOW_CM|アプリ側で広告設置しているページが表示された時|


## Sample Code

```Kotlin
AdfurikunEventSender.sendApplicationLog(
        AdfurikunEventSender.ApplicationLog.SHOW_CM_POPUP,
        appId
)
```

## 再生時の追加情報送信

 再生情報の中にアプリケーションのユーザ情報など追加情報を設定することでKPI分析を行う際により正確・多様な分析ができるようになります。

 再生関数のCustom Parameterという引数を使って追加情報送信ができます。

 ```Kotlin
   val customParam = mapOf<String, String>("user_hash" to "abcdef")
    movieReward.play(customParam)
 ```

 Custom ParameterはDictionaryタイプでキーは別途決められたものはありませんので、実装の前にGlossomの担当者とご相談下さい。また、よく使われるキーは下記になります。

 |キー|説明|
 | :--: | :-- |
 |user_hash|アプリケーションに登録されているユーザID、またはそれに相当するHash値|
