以下の２点以外は [[AOSP Code Reading (8.0)]] と同じ。

* 8.0だと initUnintsallButtonForUserApp() に切り出された処理が initUninstallButtons()に直に書かれている
* 8.0にはある ```AppUtils.isInstant(mPackageInfo.applicationInfo)```の判定がない

