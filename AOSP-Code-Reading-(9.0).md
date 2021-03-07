## 結論
大枠は同じなので、おそらく8.1と大差ないはず。
[[AOSP-Code-Reading-(8.1)]]


### initUninstallButtons

* 場所が大きく変わっている
https://github.com/aosp-mirror/platform_packages_apps_settings/blob/android-cts-9.0_r11/src/com/android/settings/applications/appinfo/AppActionButtonPreferenceController.java
* 関数の大枠は8.1と同じ。タイポが直っている initUnintsallButtonForUserApp

### handleDisableable

以下の差分はあるものの、処理自体は同じ
* setButton1Positive()を呼ぶようになった
* isDisabledUntilUsed()の処理がベタ書きになった

### Utils#isSystemPackage

https://android.googlesource.com/platform/frameworks/base/+/refs/tags/android-9.0.0_r11/packages/SettingsLib/src/com/android/settingslib/Utils.java#270

## その他
以下、飽きたので省略。だいたい同じだと思う
