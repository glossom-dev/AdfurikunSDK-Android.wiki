### targetSdkVersion 34以上のアプリでビルドエラーが発生する場合

### 対象アプリ

targetSdkVersionが34で、かつ以下のライブラリを導入しているアプリ

```
・<androidPackage spec="net.zucks:zucks-ad-network-sdk:6.0.0"/>               <!-- Zucks -->
・<androidPackage spec="com.fyber:marketplace-sdk:8.2.3"/>                    <!-- Fyber -->
```

### 対応方法
上記ライブラリ記述の削除をお願いします。

