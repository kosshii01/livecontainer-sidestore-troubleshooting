# GestaltX initial task / 発端の作業

The incident began with a user following [Feni's article](https://note.com/phoeni/n/n6d65138c93f0) about the region-code setting. GestaltX 1.1.1 IPA was installed via iloader; developer trust was required. The app displayed iPhone 15 Pro, iOS 27.2.1 supported, connected, and CacheExtra count 82.

A MobileGestalt plist was exported as a backup. A later review screen showed exactly one proposed field change, region code J to LL. The screen explicitly described saving a local document, not writing system files. A separate device application/restoration is required; the operator then reported success. No screenshot of the final write or camera test was supplied.

RegionCode and Sales Region are separate controls. This case did not intend to change sales region, model or unrelated capabilities. System configuration editing carries risk; follow the upstream version-specific documentation and back up before changing settings. Respect privacy and applicable rules when using camera functions.

The free-account app signature lifetime and persistence of a modified system setting are different. Persistence after app expiry, uninstall, restart or OS update was not tested here. The backup is not published; restoration was not tested. No third-party IPA is redistributed.

日本語：GestaltXでJ→LLへの変更確認画面を記録。ローカル保存だけではシステムに適用されない点に注意。利用者は成功を報告したが、実機への最終書込み手順、カメラ検証画面、署名切れ後の設定維持は未確認。元のplistは端末固有情報を含み得るため非公開。
