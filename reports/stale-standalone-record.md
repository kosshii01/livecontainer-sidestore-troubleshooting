# Developer report: standalone record remains after uninstall

Local draft, not an upstream issue.

## Observed sequence
- Combined My Apps listed both LiveContainer and standalone SideStore.
- Standalone was removed from iOS. Both entries initially showed REVOKED.
- Resign failed. An iloader overwrite brought the LiveContainer entry back to 7 DAYS.
- SideStore remained REVOKED and Refresh All reported one failure.
- Long-pressing the obsolete SideStore record exposed Delete App.
- Operator reported successful removal and normal shortcut execution.

## Expected behavior
After uninstalling a separately installed app, the host should reconcile its managed-app list or clearly distinguish missing/stale records and offer safe cleanup without affecting host data.

## Caveats
The timing does not establish that uninstalling caused a certificate revocation. No developer portal inspection or proof of actual profile state. The host was reinstalled during the sequence. This report is about stale record handling and the observed UI, not a verified upstream bug.

日本語：削除済み単体版の管理記録が残って更新を妨げた事例。統合版の上書きと残存記録の削除後に成功報告。削除が証明書失効を直接引き起こしたとは断定しない。
