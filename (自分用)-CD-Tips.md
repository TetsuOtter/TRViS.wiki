## iOS 公開

(準備中)

## Mac Catalyst Publishing Secrets

参考: https://learn.microsoft.com/en-us/dotnet/maui/mac-catalyst/deployment/publish-app-store

### PROVISIONING_PROFILE_MAC

使用するProvisioning ProfileをBASE64で文字列化したもの
(Profileは、`CODESIGN_PROVISION_NAME_MAC` で指定したもの)

※ 拡張子はiOSと違って `.provisionprofile` なので注意

### P12_FILE_MAC_BASE64

使用するCertificateをまとめてP12形式にパックしたもの をBASE64で文字列化したもの

含めるCertificateは、次の二つ
- 3rd Party Mac Developer Application (`CODESIGN_KEY_NAME_MAC` で指定したもの)
- 3rd Party Mac Developer Installer (`PACKAGE_SIGN_KEY_NAME_MAC` で指定したもの)

### P12_PASSWORD_MAC

`P12_FILE_MAC_BASE64` のP12ファイルで使用したパスワード

### CODESIGN_KEY_NAME_MAC

`Mac App Distribution` タイプで作成したCertificateの名前

例: `3rd Party Mac Developer Application: Taro Tanaka (XXXXXX)`

### CODESIGN_PROVISION_NAME_MAC

Mac App StoreへのDistributionとして作成した、Provisioning Profileの名前。
なお、Profile Typeは「Mac Catalyst」ではなく「Mac」を選択すること。
また、使用するCertificateは、上の `CODESIGN_KEY_NAME_MAC` で指定したものを使用すること (`Taro Tanaka (Mac App Distribution)` と表示される)

スペースが入るとバグるかもしれない?

例: `TRViS_Mac_Provisioning`

### PACKAGE_SIGN_KEY_NAME_MAC

`Mac App Installer` タイプで作成したCertificateの名前

例: `3rd Party Mac Developer Installer: Taro Tanaka (XXXXXX)`

