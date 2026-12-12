# LiveContainer + SideStore: JIT-less signing certificate recovery (2026-12-12)

[日本語・詳細時系列](jitless-certificate-recovery-2026-12-12.ja.md) | [Recovery guide](../docs/JITLESS_RECOVERY.md) | [Sanitized log](../logs/iloader-certificate-injection-2026-12-12.txt)

## Summary
After restoring the combined host and refresh shortcut on Dec 11, hosted apps failed to launch on Dec 12. LiveContainer's JIT-less diagnostics reported an invalid certificate and its test library failed to load. iloader could sign and install the host using its existing identity, yet embedded SideStore did not show the corresponding private key. A new development certificate created locally by embedded SideStore, activated and followed by the recommended host resign/certificate-import flow, resolved the JIT-less test failure. The operator subsequently reported completion of the final checks and successful hosted-app launches. No existing remote certificate had to be explicitly revoked in the successful sequence.

## Environment
iPhone 15 Pro / iOS 27.2.1 (24B156); Windows 11 / PowerShell 5.1; iloader 2.4.3; LC 3.8.15-Release (main/5e25b29); embedded SS 0.7.0-20261107.512+044bd72a; free developer account; LocalDevVPN; 23 hosted apps listed. Export tool: iloader-cert-export v1.0.4.

## Findings
The diagnostic error was `lc.signer.latestCertificateInvalidErr`. App group access and certificate/password detection were positive. The older certificate expired nominally on 2027-06-29 but was already marked invalid. Reimporting changed its last-update timestamp without correcting the invalid state. Certificate Management showed the old local identity with a private key and the remote iloader identity with only its public key available there.

| Identity | Issued | Local state before final repair |
|---|---|---|
| Old iPhone Developer | 2026-06-29 | Active, public + private, invalid in JIT-less diagnostics; no (R) label |
| iloader | 2026-12-11 | Remote, public only in embedded SideStore |
| SideStore - iPhone | 2026-12-12 | Newly created with public + private; initially inactive, then activated |

## Diagnostic sequence (JST)
| Time | Event |
|---|---|
| 06:32–37 | Hosted app failure, diagnostic failure; certificate reimport did not resolve invalid status |
| 06:40–42 | Two identities found; a revocation dialog appeared when the iloader row was tapped; cancellation advised |
| Afternoon | iloader-cert-export repeatedly failed certificate retrieval; Anisette client_info request returned HTTP 200; iloader certificate listing succeeded |
| 15:57 | iloader authentication and developer session creation succeeded |
| 15:59 | Existing private key and matching certificate found; certificate injection logged; provisioning, signing and installation completed |
| 16:08 | Overwrite did not update embedded SideStore's active certificate |
| 16:18–20 | Old local certificate deactivated; no active local certificate after restart |
| 16:29 | Another overwrite after deactivation did not import the private key; TEMP search for ALTCertificate.p12 returned no results |
| 16:35–43 | New iOS App Development certificate created in SideStore; both remote identities remained listed |
| 16:47 | Long-press > Activate confirmed by matching active serial and green check |
| 16:50 | JIT-less test passed, status valid, expiry 2027-12-12 16:33:28 |
| Later | Operator reported completing the final checks and launching apps successfully |

The exact intermediate Resign/import screens were not captured. The operator confirmed success after those instructions; the diagnostic pass is direct screenshot evidence, not a separately captured trace of every action.

## Log evidence and unsuccessful approaches
The original startup log had 261 lines; the installation log had 490,904 lines in the file reader. Relevant ranges were re-read for this report. Messages record retrieval of an existing private key, matching certificate, certificate injection, provisioning, signing and completion. See the [selected log lines](../logs/iloader-certificate-injection-2026-12-12.txt). These prove the logged steps occurred, not that the injected material was independently validated or consumed by the app.

Certificate reimport, the third-party export tool, overwriting before and after local deactivation, restarting and a TEMP search did not resolve the problem. The generic exporter error cannot identify its root cause. An HTTP 200 from a single Anisette endpoint is not a full authentication test. No exact IPA inspection, controlled code reproduction, or independent portal audit was performed.

## Successful approach and implications
See the [step-by-step guide](../docs/JITLESS_RECOVERY.md). A new local SideStore identity can coexist with the previous iloader identity in this specific free-account case; this is not a general guarantee of certificate quota. The new private key was recognized locally, and JIT-less diagnostics passed after activation and the recommended resign/import flow. A one-year certificate lifetime does not eliminate the free-account seven-day provisioning cycle.

![Actual cropped and monochrome diagnostic pass screenshot](../screenshots/jitless-success-2026-12-12.png)

## Limits and related work
Manual checks and successful launches were reported, but no per-app log for all 23 apps, cryptographic host profile verification, locked scheduled test, or post-expiry observation was provided. The internal cause of the failed import, the exporter failure, and the initial Dec 11 incident remains undetermined. Related reports: [SideStore #1371](https://github.com/SideStore/SideStore/issues/1371) (certificate creation/activation/resign advice; this case preserved the existing remote identity), [iloader #1092](https://github.com/nab138/iloader/issues/1092) (missing private key after successful installation), [combined installation guide](https://livecontainer.github.io/docs/installation/lc_sidestore). No upstream issue submitted. Raw logs, identities and private signing material are excluded.
