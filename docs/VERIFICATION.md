# Verification and limitations / 検証結果・限界

| Check / 項目 | Status / 状態 | Evidence |
|---|---|---|
| GestaltX launch and read | Observed | Supported and connected screenshot |
| RegionCode J→LL staged | Observed | Review Changes screenshot |
| Camera shutter outcome | Reported success | User report; no final capture |
| Standalone login | Observed | My Apps and user report |
| Standalone manual refresh | Reported success | After notification advice |
| Combined app launch | Observed | Setup/My Apps screens |
| Combined manual refresh | Reported success | Partial refresh then final cleanup |
| Host 7 DAYS after PC overwrite | Observed | Screenshot at 16:41 |
| Obsolete standalone removal | Reported success | Delete App menu and user confirmation |
| Shortcut after cleanup | Reported success | User confirmation |
| Locked-device scheduled run | NOT VERIFIED | No evidence |
| Actual profile expiry advanced | NOT VERIFIED | Rounded UI / database only |
| Launch beyond original expiry | NOT VERIFIED | Follow-up required |
| JIT-less diagnostics final state (Dec 12) | Observed PASS | 16:50 screenshot, valid certificate |
| New SideStore certificate activation | Observed | 16:47 active serial matched new certificate; both remote records listed |
| Hosted apps launch after repair | Reported success | Operator final confirmation; no per-app log for all 23 |
| Post-repair manual refresh and shortcut checks | Reported success | Operator confirmed all final checks; no exact timestamps |
| GestaltX persistence after expiry | NOT VERIFIED | No later test |
| Root cause of original expiry | UNKNOWN | No historical logs from original automation |

The exception log contains a recorded refresh timestamp of 2026-12-11 07:19:42 UTC and expiry of 2026-12-18 07:19:42 UTC. These are database values for the standalone record, not a cryptographic validation of the host profile.

## Follow-up template / 追試用記録

| Date/time JST | Trigger | Locked? | Refresh history | Actual host expiry before/after | Launch result |
|---|---|---|---|---|---|
| Pending | Scheduled automation | Pending | Pending | Pending | Pending |

No controlled reproduction, packet trace, Apple portal audit, or source-code debugging of the failing import was performed. The Dec 11 checks were not sufficient to establish hosted-app launch; see the [Dec 12 report](../reports/jitless-certificate-recovery-2026-12-12.md). Root causes attributed in the conversation are hypotheses unless supported by direct observation. 
単一端末・単一セッションの事例であり、複数操作の影響を分離できていない。最終結果の長期検証は未実施。
