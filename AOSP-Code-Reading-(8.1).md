無効化ボタンを押せる条件を、AOSPのコードを読んで整理したときのメモ。

## 共通

* 読んだコード
https://github.com/aosp-mirror/platform_packages_apps_settings/ 
* タグ
android-cts-8.1_r1
* 設定画面は InstalledAppDetails.java
* initUninstallButtons() が見るべきコード

https://github.com/aosp-mirror/platform_packages_apps_settings/blob/android-cts-8.1_r1/src/com/android/settings/applications/InstalledAppDetails.java

## 結論

メモを参考に、順番に再現すればほぼ実現できるはず。
再現率をあげるためにはリフレクションを多用する必要がある。

## コードを読んだ時のメモ

* isBandleを判定  
条件は、ApplicationInfo.flagsにFLAG_SYSTEMが立っていること。  
要するに、システムアプリかどうか、ってことのはず。
```java
        final boolean isBundled = (mAppEntry.info.flags & ApplicationInfo.FLAG_SYSTEM) != 0;
```
* isBandleがtrueならhandleDisableable(Button)、falseならinitUnintsallButtonForUserApp()で、enableの初期値を決定する  
※ enableは、この後も何度か更新される、最終的に押せる押せないを持つboolean。
    + handleDisableable(Button)
        * if 「mHomePackagesにパッケージ名が含まれる」または「Utils.isSystemPackage(〜)がtrueを返す」なら、ボタン文言をR.string.disable_textにする  
        関数の戻り値はfalse（＝無効化できない）。
        * else if「ApplicationInfo.enabledがtrue」かつ「isDisabledUntilUsed()の戻り値がfalse」なら、ボタン文言をR.string.disable_textにする  
        mApplicationFeatureProvider.getKeepEnabledPackages()にパッケージ名が含まれなければ、関数の戻り値はtrue（＝無効化できる）になる。　**再現が必要**
        * else  
        ボタン文言をR.string.enable_textにする。  
        関数の戻り値はtrue（＝無効化できる。ただしすでに無効化済み）。
    + initUnintsallButtonForUserApp()  
        Aplinでやるとしたら「アンインストールボタンが押せるか？」くらいだが、あまり必要性を感じないので再現は不要かな。
        + ボタン文言はどのif文でもR.string.uninstall_textになる。
        + if ApplicationInfo.flagsにFLAG_INSTALLEDが立っていて、ユーザー数が２以上なら、関数の戻り値をfalse（＝アンインストールできない）にする。
        + else if AppUtils.isInstant(ApplicationInfo)の戻り値がtrueなら、関数の戻り値をfalse（＝アンインストールできない）にして、アンインストールボタン自体を非表示にする。
        + else 関数の戻り値はtrue（＝アンインストールできる）

<br>

* isBundledがtrueで、 mDpm.packageHasActiveAdmins(String pkg)がtrueなら、enabledをfalseに上書きする

コメント曰く
> If this is a device admin, it can't be uninstalled or disabled.
> We do this here so the text of the button is still set correctly.

http://tools.oesf.biz/android-8.1.0_r1.0/xref/frameworks/base/core/java/android/app/admin/DevicePolicyManager.java#1626
この辺りを見る限り、DevicePolicyManager#packageHasActiveAdmins(String)をリフレクションで呼べば良いことがわかる。

<br>

* Utils.isProfileOrDeviceOwner(〜)がtrueなら、enabledをfalseに上書きする

コメント曰く、
> We don't allow uninstalling DO/PO on *any* users, because if it's a system app, "uninstall" is actually "downgrade to the system version + disable", and "downgrade" will clear data on all users.

https://github.com/aosp-mirror/platform_packages_apps_settings/blob/android-cts-8.1_r1/src/com/android/settings/Utils.java
isDeviceOwnerAppOnAnyUser() と getProfileOwnerAsUser() を使っている。
isDeviceOwnerAppOnAnyUser() は ```isDeviceOwnerAppOnAnyUserInner(packageName, /* callingUserOnly =*/ false);```となっていて、callingUserOnly=trueならisDeviceOwnerApp(String)が等価。
callingUserOnlyがfalseでも動くのであれば isDeviceOwnerAppOnAnyUser() をリフレクション、ダメならisDeviceOwnerApp(String)を使うことになる。
getProfileOwnerAsUser()のほうは、自分限定ならgetProfileOwner()で良いのでこれで代用かなぁ。

<br>

* Utils.isDeviceProvisioningPackage()がtrueなら、enabledをfalseに上書きする

コメント曰く
> Don't allow uninstalling the device provisioning package.

http://tools.oesf.biz/android-8.1.0_r1.0/xref/frameworks/base/packages/SettingsLib/src/com/android/settingslib/Utils.java#268
com.android.internal.R.string.config_deviceProvisioningPackage とパッケージ名が一致しているかを見れば良いらしい。


<br>


* mDpm.isUninstallInQueue(String pkg)がtrueなら、enabledをfalseに上書きする

コメント曰く、
> If the uninstall intent is already queued, disable the uninstall button

これは普通にリフレクションで呼べば良さそう。
だけど、アンインストール待ちのタイミングでAplinを読み込む可能性はそんなに高くないし、再現しなくて良いかな。


<br>



* enabledがtrueで、mHomePackagesにパッケージ名が含まれる場合
    * if isBandledがtrueなら、enabledをfalseに上書きする
    * else
        * if mPm.getHomeActivities()の戻り値がnullなら、enabledを「mHomePackagesが２つ以上ならtrue、１つならfalse」に上書きする
        * else  
        mPm.getHomeActivities()の戻り値（＝デフォルトのホームアプリ）とパッケージ名が一致していればenabledをfalseに上書きする。  
        （要するに、既定のホームアプリは無効化できない、ということ）


<br>


* mAppsControlDisallowedBySystem がtrueなら、enabledをfalseに上書きする。  

これも別にサポートしなくて良いかなぁ。


<br>




* IWebviewUpdateService.isFallbackPackage(String pkg)がtrueなら、enabledをfalseに上書きする。  




<br>


* ここまでで決まったenabledをボタンの押せる押せない状態として確定する


<br>
<br>

ということで、システムアプリのうち、数々の条件を判定した上でenabledがfalseにならなかったアプリだけが、無効化ボタンを押せる。
謎の変数・関数がいくつか出てきたので、順に追っていく。

* mHomePackages
    * 型はHashSet<String>
    * refreshUi()で更新される模様
        *  mPm.getHomeActivitiesの戻り値でホームアプリを取得している
        *  それだけではなく、ActivityManager.META_HOME_ALTERNATEもチェックしている。なんだこれ？ よくわからないけど真似すれば良いのでは感。

* packageHasActiveAdmins()
    * hideな関数なので、正確に再現するにはリフレクションを使うしかなさそう。

* Utils.isSystemPackage()

https://github.com/aosp-mirror/platform_frameworks_base/blob/android-cts-8.1_r1/packages/SettingsLib/src/com/android/settingslib/Utils.java#L226

```java
        return (sSystemSignature[0] != null
                        && sSystemSignature[0].equals(getFirstSignature(pkg)))
                || pkg.packageName.equals(sPermissionControllerPackageName)
                || pkg.packageName.equals(sServicesSystemSharedLibPackageName)
                || pkg.packageName.equals(sSharedSystemSharedLibPackageName)
                || pkg.packageName.equals(PrintManager.PRINT_SPOOLER_PACKAGE_NAME)
                || isDeviceProvisioningPackage(resources, pkg.packageName);
```
だいたい再現済み。

<br>



* isDisabledUntilUsed()
    * ApplicationInfo.enabledSettingがPackageManager.COMPONENT_ENABLED_STATE_DISABLED_UNTIL_USEDならtrue
    * enabledSettingはhideなので、リフレクションを使わないと取得できない。

<br>

* AppUtils.isInstant(ApplicationInfo)

調査省略（バンドルアプリではこの関数は呼ばれない＝無効化ボタンとは関係ないので）



