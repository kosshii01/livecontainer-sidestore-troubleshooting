# Incident timeline / 作業時系列

All times are JST, 2026-12-11, approximately as shown in screenshots. O = screenshot/log; R = operator report; P = proposed but not confirmed. See [environment](ENVIRONMENT.md).

| Time | Event / 観測・作業 | Evidence |
|---|---|---|
| 15:05 | iloader 2.4.3 recognized USB device; account already signed in. Existing SideStore/LiveContainer unusable. / 端末認識、既存アプリ起動不能 | O/R |
| 15:08 | GestaltX installation followed by untrusted developer prompt. / 開発者信頼要求 | O |
| 15:14 | GestaltX connected, CacheExtra 82, iOS supported. / 接続と読込成功 | O |
| 15:17 | RegionCode J → LL; review explicitly indicated local-document save only. / ローカル編集 | O |
| after 15:17 | Operator reported GestaltX success; exact final write/restart not captured. / 成功報告、適用詳細未記録 | R |
| 15:28 | Standalone SideStore reinstalled; ADI -45063 during login. / 認証失敗 | O |
| 15:32 | Verification method prompt after Anisette troubleshooting. / 二要素認証段階へ | O |
| 15:33 | UDID unavailable; pairing replacement advised. / UDID取得失敗 | O |
| 15:38 | Login successful; notification repository error on refresh. / ログイン成功、通知関連エラー | O/R |
| after 15:38 | Notification permission enabled per advice; operator reported success. / 通知許可後に成功報告 | R |
| 15:43 | Combined host reinstalled; embedded My Apps lists two records; VPN error. / 統合版でVPNエラー | O |
| 15:45 | Embedded login failed: incorrect data format. / 認証応答形式エラー | O |
| 15:47–50 | Embedded settings differ from standalone; server list shows SteX selected. / 設定画面差、SteX選択 | O |
| 15:54 | jkcoxson Mac server failed; SideStore (New) advanced but timed out (-1001). / サーバー変更も未解決 | O/R |
| 15:58 | After Nightly selection, setup wizard displays LC 3.8.15 / SS 20261107 build. / 初期設定画面 | O |
| 16:01 | Pairing file contains both Remote Pairing and Lockdown credentials; ambiguous format. / 形式競合 | O |
| 16:06 | Login account visible but signing certificate/device registration pending; two refreshes fail -45061. / 認証後の登録未完了 | O |
| 16:13 | Bad server response, then not signed in. / 再認証失敗 | O |
| 16:16 | Only standalone SideStore fails: signing certificate not found. / 失敗対象が1件に減少 | O |
| 16:19 | Core Data cross-context relationship exception concerning releaseTrack; old standalone record. / 例外発生 | O |
| 16:22 | Operator confirmed LiveContainer refresh works; standalone target still fails inside embedded SideStore. / 個別更新成功 | O/R |
| 16:25 | Original shortcut reviewed: repeated VPN toggles, two Refresh All Apps actions. / 旧構成確認 | O |
| after 16:25 | Direct IPA overwrite proposed instead of source/channel reinstall; operator reported success without specifying all steps. / 直接IPA上書き提案後、成功報告 | P/R |
| 16:33 | Purple standalone shortcut action failed with missing valid pairing file. / 単体版アクションで停止 | O |
| 16:39 | Standalone deleted from home screen; both records marked REVOKED. / 削除直後の失効表示 | O/R |
| 16:40–41 | Resign failed; iloader overwrite restored host display to 7 DAYS; stale standalone record remains REVOKED. / 本体復旧、残存記録 | O/R |
| 16:43 | Long-press standalone record, choose Delete App. / 管理記録削除 | O/R |
| after 16:43 | Operator confirms success and shortcut works; built-in SideStore retained. / 手動・ショートカット成功報告 | R |

## Important distinctions / 留意点

- Server changes, pairing changes, account import advice, and reinstall advice were interleaved; not every proposed step was confirmed. No single-variable causal test.
- The account export/import operation was suggested before partial refresh success, but its completion was not explicitly reported.
- idevice_pair Remote pairing was recommended; the precise action performed before the next screenshot was not recorded.
- The original loss of access preceded GestaltX completion. Its cause is not established.
- No final screenshot of the success state or independent on-disk profile verification was supplied.

各操作が独立して何を直したかは断定しない。最終状態は利用者報告であり、最終画面や実際のプロファイルの計測結果は未提出。

## 2026-12-12 follow-up / 翌日の追加調査
The Dec 11 endpoint was only a partial recovery. Hosted app launch failure appeared the next morning. See the [full Dec 12 timeline](../reports/jitless-certificate-recovery-2026-12-12.ja.md#時系列) and [English report](../reports/jitless-certificate-recovery-2026-12-12.md). New SideStore certificate activation was observed at 16:47, diagnostic pass at 16:50, and successful hosted-app launch subsequently reported. The exact intermediate resign/import screens were not captured.
