問い合わせ時など、詳細なデバッグログが必要の際は、以下方法で出力をお願いします。

### アドフリくんSDK 3.19.3以上の場合

1. アドフリくんの各広告種類のインスタンスを生成する前に、以下の実装を追加します。

```
AdfurikunSdk.setDebugMode(mode);
AdfurikunSdk.setDetailLog(mode);
```

### アドフリくんSDK 3.19.3未満の場合

1. Manifestファイルに以下を追記します。

```
<meta-data
    android:name="adfurikun_detail_log"
    android:value="true" />
<meta-data
    android:name="adfurikun_test"
    android:value="true" />
```

### アドフリくんの詳細なデバッグログの内容
実行すると、以下のようなログが出力されます。出力されたログを「adfurikun」で絞り込みするとアドフリくんのDebugLogのみ確認出来ます。
```
12-08 10:00:15.315 11831 11831 V adfurikun: start: SetupWorkerTask
12-08 10:00:15.317 11831 11831 D adfurikun: AdNetworkWorker_ workerName[jp.tjkapp.adfurikunsdk.moviereward.AdNetworkWorker_Five]
```
