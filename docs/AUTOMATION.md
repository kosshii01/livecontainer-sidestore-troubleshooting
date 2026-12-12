# Shortcuts automation / 自動署名更新

## Original observed shortcut / 旧構成
The screenshots show Wi-Fi enabled, multiple LocalDevVPN connect/disconnect operations and waits, then consecutive Refresh All Apps actions from standalone SideStore (purple) and LiveContainer (blue), followed by a short wait and two disconnects. A 23:55 time action was visible; the actual personal-automation trigger settings were not supplied.

At 16:33 the purple standalone action failed because it could not load a valid pairing file. That failure can prevent later actions from running. The combined action itself was not the one highlighted by the error.

## Consolidated proposed shortcut / 一本化後の推奨構成

```mermaid
flowchart TD
  A[Personal automation: daily at 23:55] --> B[Wi-Fi on]
  B --> C[Wait 10 s]
  C --> D[Connect LocalDevVPN]
  D --> E[Wait 10 s]
  E --> F[LiveContainer: Refresh All Apps]
  F --> G[Wait for refresh completion]
  G --> H[Disconnect LocalDevVPN if desired]
```

Use the blue LiveContainer action, not the standalone SideStore action. Upstream combined documentation confirms the action substitution. Ten-second waits and a 30-second post-action buffer were suggestions, not requirements. A fixed delay cannot prove asynchronous completion; keep VPN connected while a refresh is still running. Do not turn off a VPN required for other purposes inadvertently.

In iOS Shortcuts, set a personal time automation to run immediately if supported; ensure required permissions are granted. The actual final shortcut settings and locked execution were not captured. A completion notification is not proof of successful signing.

## Verification matrix / 検証
- Manual host refresh: operator reported success.
- Shortcut manual run: operator reported normal operation after cleanup.
- Scheduled time trigger with device locked: not verified.
- Actual refreshed profile expiration and launch beyond previous expiry: not verified.

Check the refresh attempt log and host profile expiration before and after a test; compare actual timestamps, not just rounded 7 DAYS. If the old profile expired on 2026-12-18, confirm operation beyond that original expiry. See upstream #1759 for a reported silent failure despite a shortcut appearing to run.

日本語：紫の単体版アクションを削除し、青のLiveContainer用だけにする。VPNは更新完了まで維持。23:55は推奨例で、実際の定時オートメーション設定は未確認。成功表示だけでなく実際の署名期限を検証する。

## December 12 follow-up
The operator reported completing the post-repair checks, including manual refresh, shortcut and hosted app launch. The JIT-less diagnostic pass is directly observed in a screenshot; the other final checks are operator-reported. The locked scheduled trigger and actual profile expiration advance still need verification. After any future signing repair, test hosted app launch before and after the shortcut as well as the host refresh. See [JIT-less recovery](JITLESS_RECOVERY.md).
