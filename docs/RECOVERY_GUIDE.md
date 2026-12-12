# Recovery guide / 復旧ガイド

This is a conservative decision tree derived from a single incident, not a universal recipe. Read [verification](VERIFICATION.md) before relying on it.

## 1. Preserve data / データ保全
Back up LiveContainer's documents and app data before changing installation or signing. Preserve pairing and account exports privately if needed. Never delete the combined host merely because a stale record is visible. Use the same signing account/team and intended app identity for an overwrite; if an unexpected replacement or revocation prompt appears, stop and assess other apps.

## 2. Restore the host / 本体復旧
If the host no longer opens, connect USB, unlock the phone and select the matching combined build in iloader. Prefer a supported stable build when possible; the case switched to Nightly after repeated auth failures, but that is not generally recommended. Overwrite rather than uninstall. Confirm developer trust and that existing hosted apps/data remain available.

## 3. Resolve pairing and network / 接続
Connect Wi-Fi and LocalDevVPN. Restart the app/tunnel first. If UDID or pairing is invalid, replace the pairing file using official tools. For ambiguous format, follow SideStore's documented Remote Pairing procedure for modern iOS. Use the correct combined-app directory and keep the file private. See [official common issues](https://docs.sidestore.io/docs/troubleshooting/common-issues).

## 4. Resolve authentication / 認証
Use official Anisette guidance for the installed version. Older embedded builds may lack newer options. Change one setting at a time; record error and selected server. Avoid repeatedly resetting a working session. A 2FA prompt or visible account name alone does not prove signing is ready. If notification authorization blocks refresh, grant appropriate permissions and retry.

## 5. Refresh individual targets / 個別更新
Use the host's My Apps entry first. Check errors and refresh history; seven days on screen may only reflect the PC reinstall. If an installed app has missing signing certificate, upstream guidance describes reinstalling the app from its trusted IPA/source without deleting its data. In this case the source/channel path produced a Core Data exception; direct IPA overwrite was proposed as a workaround. Exact completion was not captured.

## 6. Consolidate only after verification / 一本化
If the combined host and built-in SideStore work and the standalone app is unnecessary, verify backups, app identity and a successful host refresh before removing standalone. The case removed standalone prematurely, encountered revoked status, then recovered the host by iloader overwrite. If a deleted standalone record remains, identify it by app name and independent bundle identity. In this case long-pressing the purple standalone entry and choosing Delete App removed the obsolete record. **Never choose the blue LiveContainer host entry.** Do not generalize this to all records or versions.

## 7. Check JIT-less operation / 内部アプリの検証
A working host or successful refresh does not establish that hosted apps can launch. Open JIT-less diagnostics, test the certificate and launch a previously failing hosted app. If the certificate is invalid or missing, see the [Dec 12 JIT-less recovery guide](JITLESS_RECOVERY.md). Do not revoke existing remote certificates casually.

## 8. Test automation / 自動更新
Remove the old standalone shortcut action and use LiveContainer's action. Test manual refresh, shortcut, then scheduled locked-device refresh. See [automation](AUTOMATION.md).

日本語要約：バックアップ→本体の上書き復旧→VPN・ペアリング→認証と通知→本体だけ個別更新→不要な単体版の削除→残存記録の除去→ショートカット検証。証明書の一括取り消しや統合版本体の削除は避ける。今回の成功手順を別の端末で再現できる保証はない。
