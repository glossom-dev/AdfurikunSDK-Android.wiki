問い合わせ時など、詳細なデバッグログが必要の際は、以下の方法で出力をお願いします。

### アドフリくんSDK 3.19.3以上の場合

アドフリくんの各広告種類のインスタンスを生成する前に、以下の実装を追加します。

```
AdfurikunSdk.setDebugMode(true);
AdfurikunSdk.setDetailLog(true);
```

### アドフリくんSDK 3.19.3未満の場合

Manifestファイルに以下を追記します。

```
<meta-data
    android:name="adfurikun_detail_log"
    android:value="true" />
<meta-data
    android:name="adfurikun_test"
    android:value="true" />
```

> [!CAUTION]
> 本ページに記載した機能は、開発中の使用のみを想定したものです。<br>
> 本番のリリースビルド時には、必ず削除やコメントアウトをお願いいたします。

### アドフリくんの詳細なデバッグログの内容
アプリを起動すると、Android StudioのLogcatタブに以下のようなログが出力されます。<br>
出力されたログを「adfurikun」で絞り込みすることで、アドフリくん関連のログのみを抽出できます。
```
12-08 10:00:15.315 11831 11831 V adfurikun: start: SetupWorkerTask
12-08 10:00:15.317 11831 11831 D adfurikun: AdNetworkWorker_ workerName[jp.tjkapp.adfurikunsdk.moviereward.AdNetworkWorker_Five]
```
