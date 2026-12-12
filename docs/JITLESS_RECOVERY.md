# JIT-less certificate recovery / JITレス証明書復旧ガイド

[Case report (EN)](../reports/jitless-certificate-recovery-2026-12-12.md) | [詳細報告（日本語）](../reports/jitless-certificate-recovery-2026-12-12.ja.md)

## Applicability / 対象
The combined host opens but hosted apps fail with invalid code signature; JIT-less test fails; embedded SideStore has no valid active local identity or uses an obsolete certificate. This is a version-specific, single-device recovery, not a universal prescription.

統合版本体が開けるにもかかわらず内部アプリのコード署名が無効で、JITレス診断も失敗する場合の手順。アカウント認証・ペアリング・VPNの問題は別途切り分ける。

## Procedure / 手順
1. Back up hosted app data and preserve a working PC recovery path. Do not uninstall the combined host. / 内部データをバックアップし、PCで復旧できる状態を維持。本体を削除しない。
2. In LiveContainer Settings, open JIT-Less Mode Diagnose and inspect the certificate status. In embedded SideStore, open Settings > Certificate Management. / 両画面を確認。
3. If an invalid obsolete local certificate is selected and the current usable key is not available, consider **Deactivate Locally** on the obsolete identity. This can remove the local key/identity, not merely deselect it. Preserve any needed private backup before doing so. Do not revoke the remote iloader certificate. / 不要と確認できた旧証明書のみローカル解除。必要な鍵は事前に安全に保存。Revokeとは別。
4. In Certificate Management choose +, then **iOS App Development** (IOS_DEVELOPMENT), machine name SideStore - iPhone, Create. If the account refuses a new certificate or prompts for revocation, stop and reassess. / 新規発行。上限・取り消し要求時は中断。
5. Verify the new identity is registered and has public + private keys. Long-press it and select **Activate**. Verify Active Signing Certificate identifies the new certificate. / 長押し→Activate、選択状態を確認。
6. Connect LocalDevVPN on Wi-Fi. In embedded SideStore My Apps, long-press the actual LiveContainer host entry, then **Resign** (not only Refresh). Allow it to complete and reopen the host. / 本体を新証明書で再署名。
7. In LiveContainer Settings, use Import/Refresh Certificate from SideStore as available in the installed build; recheck diagnostics and run the JIT-less mode test. If import fails, consult the official guide's manual certificate transfer procedure; keep .p12 and password private. / 証明書取り込みとJITレステスト。
8. Verify previously failing apps and representative hosted apps, their data, a manual Refresh All, the shortcut, and app launch after the shortcut. If diagnostics pass but only a particular app fails, troubleshoot that app separately before considering any per-app resign. / 起動・データ・更新・ショートカットを確認。

Do not assume each step is necessary or harmless on a different build. The case's old local identity disappeared after deactivation; do not treat this as a reversible toggle. No Revoke action, new IPA download or deletion of all hosted apps is required by the successful sequence.

## Verification / 検証
- Active SideStore certificate matches the newly created identity; both remote identities may coexist.
- JIT-less diagnostics show a valid certificate and a passing test.
- Actual hosted apps launch. Do not use the host's 7 DAYS indicator as a substitute.
- Compare provisioning expiry timestamps before/after refresh and later run the automation while locked. Confirm launch beyond the previous expiry.
- The certificate's validity and the free-account seven-day provisioning profile are separate.

See [verification](VERIFICATION.md) for evidence status, and [upstream documentation](https://livecontainer.github.io/docs/installation/lc_sidestore) for certificate import. [SideStore #1371](https://github.com/SideStore/SideStore/issues/1371) contains relevant certificate-activation and resign advice, but the case deliberately did not follow its remote-revocation steps.
