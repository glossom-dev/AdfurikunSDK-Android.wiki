gradleの以下記載のバージョンが20.4.0未満の場合(アドフリくんSDK3.11.0未満)は、
```
implementation 'com.google.android.gms:play-services-ads:
```

AndroidManifest.xmlに以下パーミッションを追加する必要があります。
```
<uses-permission android:name="com.google.android.gms.permission.AD_ID" />
```
