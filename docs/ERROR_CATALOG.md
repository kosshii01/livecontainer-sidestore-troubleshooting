# Error catalog / エラー一覧

| ID | Error / 表示 | Interpretation / 解釈 | Response and result / 対応 |
|---|---|---|---|
| E01 | Untrusted Developer | Developer trust not granted / 信頼未設定 | iOS trust flow; app subsequently opened |
| E02 | ADI native error (-45063), ADIProvisioningStart failed (Pending ADI session) | Anisette provisioning session issue / 認証セッション | Remote Anisette configuration/reset proposed; verification prompt reached |
| E03 | SideStore could not determine this device's UDID | Device connectivity/identity lookup failure | Pairing replacement advised; login subsequently succeeded |
| E04 | Repository could not save notification. Source is not authorized. | Notification permission is a plausible cause, consistent with upstream #1421 | Enable notifications; operator reported success |
| E05 | You do not appear to be connected to VPN | Local connection check failed, not proof tunnel was off | Reconnect VPN and check pairing; later login error |
| E06 | The data couldn't be read because it isn't in the correct format. | Unexpected/unparseable response; precise source unknown | Server change attempted; no reliable fix from this alone |
| E07 | kCFErrorDomainCFNetwork error -1001 | Network timeout / 通信タイムアウト | Mac server failed; New server timed out; combined build changed |
| E08 | The pairing file format is ambiguous | Both Remote Pairing and Lockdown credentials in input | Official workaround: generate Remote Pairing file for iOS ≥17.4; exact performed steps unrecorded |
| E09 | ADIOTPRequest failed (Device not provisioned (-45061)) | ADI state not provisioned, not proof of device registration failure alone | Account page also showed registration/certificate pending; reset/login attempted |
| E10 | There was a bad response from the server. | Authentication server response failure, source unknown | Account transfer suggested; later partial success |
| E11 | You are not signed in. | No usable authenticated session | Resolve login before refresh |
| E12 | Could not locate signing certificate for 'SideStore'. | Missing certificate lookup or wrong bundle path; upstream docs discuss latter | Source reinstall attempt associated with crash; direct IPA approach proposed; later reported success |
| E13 | Illegal attempt to establish a relationship 'releaseTrack' between objects in different contexts | Core Data cross-context relationship exception | Avoid source/channel path; [sanitized log](../logs/coredata-release-track.txt) |
| E14 | Pairing Required: No valid pairing file has been loaded | Shortcut's purple standalone action could not load pairing | Use combined host action after consolidation |
| E15 | The signing certificate used to install ... was revoked on the Apple Developer portal. | SideStore reports revoked certificate; not independently verified against portal | Resign failed; iloader overwrite restored host display |
| E16 | Failed to refresh 1 app. | Stale standalone record remained after app removal | Delete the obsolete standalone record in My Apps; success reported |

E15 does not establish that uninstalling an app revokes a certificate. E13 proves an exception occurred, not that the whole database was corrupted. E12 and E13 may be related, but causality is unknown.

E15は削除操作が証明書を失効させた証明ではない。E13はCore Dataの実装上の例外で、データベース全体の破損までは示さない。E12との因果関係も未確定。

See [references](REFERENCES.md) for upstream guidance; labels and outcomes are specific to this case.

## December 12 follow-up / 追加エラー

| ID | Error | Interpretation and observed response |
|---|---|---|
| E17 | App signed with latest certificate, but code signature invalid | Hosted app launch failure; check JIT-less diagnostics |
| E18 | lc.signer.latestCertificateInvalidErr | Diagnostic test library failed; old certificate marked invalid; new SideStore certificate and activation followed by resign/import guidance resolved diagnostic test |
| E19 | Certificate retrieval failed with saved account (iloader-cert-export) | Generic retrieval failure; iloader itself authenticated successfully; exact internal error unknown |
| E20 | No active local certificate found / Active signing certificate pending | No usable local identity selected after deactivation; new certificate created and activated |

See [follow-up report](../reports/jitless-certificate-recovery-2026-12-12.md) for evidence and limitations.
