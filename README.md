# nekoos_vendor_neko-gapps

nekoOS 2.0 の GMS 同梱版が使う、最小 GMS（Google Play services / Play Store）の
**配線のみ** のリポジトリです。ツリーでは `vendor/neko-gapps` に配置します。

含まれるのは自作の定義ファイルだけです：

- `Android.mk` / `gapps.mk` — プリビルド定義と製品への組み込み
- `files/product/etc/permissions/*.xml` — privapp 許可リスト
- `files/product/etc/sysconfig/*.xml` — sysconfig / hiddenapi 許可リスト
- `files/product/etc/default-permissions/*.xml`
- `files/product/etc/init/gapps.rc`
- `files/system_ext/etc/permissions/*.xml`

**Google アプリの APK 実体は含まれません。**
ビルドする場合は、各自で入手した GApps パッケージのファイルを
`files/` 以下に Android.mk の定義に沿って配置してください。
配線は MindTheGapps-16.0.0-arm64-20261023_034858（build22 以降）のペイロードを想定しています。
（fsverity 用証明書などのペイロード側ファイルも同様に各自で配置してください。）

Google のアプリ・商標の権利は Google LLC に帰属します。
