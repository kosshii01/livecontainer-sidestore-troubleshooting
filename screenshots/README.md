# Screenshot evidence / 画面証拠索引

The source screenshots were inspected for this report. This index is a textual transcription. The two linked PNGs below are cropped, monochrome conversions of actual captures; they are not reconstructed UI. Identity-bearing images and unrelated home-screen content are excluded. No final success screenshot was provided. See [timeline](../docs/TIMELINE.md) for chronology.

| Evidence | Time JST | Visible content / 画面内容 |
|---|---|---|
| S01 | 15:05 | iloader 2.4.3, USB device selected; account signed in |
| S02 | 15:08 | untrusted developer dialog |
| S03 | 15:14 | GestaltX connected; supported iOS; CacheExtra 82 |
| S04 | 15:17 | local document review; J→LL |
| S05 | 15:28 | ADI -45063 pending session |
| S06 | 15:32 | verification method prompt |
| S07 | 15:33 | UDID error |
| S08 | 15:38 | notification authorization failure |
| S09 | 15:43 | combined list, VPN failure |
| S10 | 15:45 | incorrect data format |
| S11 | 15:47 | older settings layout |
| S12 | 15:49–50 | Anisette server list, SteX selected |
| S13 | 15:54 | -1001 timeout |
| S14 | 15:58 | new setup wizard, build metadata |
| S15 | 16:01 | ambiguous pairing format |
| S16 | 16:06 | -45061; signing and registration pending |
| S17 | 16:13 | bad server response, not signed in |
| S18 | 16:16/22 | missing signing certificate for SideStore |
| S19 | 16:25 | original shortcut, both refresh actions and repeated VPN toggles |
| S20 | 16:33 | missing pairing on purple action |
| S21 | 16:39 | both records REVOKED |
| S22 | 16:41 | Resign error history |
| S23 | 16:41 | LiveContainer 7 DAYS, standalone REVOKED |
| S24 | 16:43 | standalone long-press menu including Delete App |

Each entry describes observed evidence, not a synthetic screenshot. The complete error wording is in [error catalog](../docs/ERROR_CATALOG.md).

## Selected image evidence

**S23 — host restored, obsolete record still revoked:**

![Actual monochrome crop showing SideStore REVOKED and LiveContainer 7 DAYS](host-restored-crop.png)

**S24 — Delete App action on the obsolete SideStore record:**

![Actual monochrome crop of Delete App](delete-obsolete-record-crop.png)

The menu crop is only evidence of the available action, not proof that deletion succeeded. Final success was reported by the operator. Other image evidence is indexed above; original captures are not distributed here.

## December 12 follow-up (JST)

| Evidence | Time | Screen |
|---|---|---|
| S25 | 06:32 | Hosted app invalid code signature |
| S26 | 06:34–37 | JIT-less test failure and invalid certificate; update time changed, validity unchanged |
| S27 | 06:41 | Old local certificate active, iloader remote public key only |
| S28 | 06:42 | Revoke confirmation, not performed as part of successful sequence |
| S29 | 16:08 | Same state after overwrite |
| S30 | 16:18–29 | No active local certificate after deactivation, restart and overwrite |
| S31 | 16:35 | New Certificate type selection |
| S32 | 16:43 | New SideStore identity with public + private, both remote entries listed |
| S33 | 16:47 | Activate menu and new active identity |
| S34 | 16:50 | JIT-less test pass, certificate valid, expiration 2027-12-12 16:33:28 |

![S34 actual diagnostic pass screenshot, cropped and converted to monochrome](jitless-success-2026-12-12.png)

S34 is an actual capture, not a reconstructed screen. Only the diagnostic dialog and status/expiry region are included, without account identifiers. Other new screens are indexed as text, not distributed. The final hosted-app launches are operator-reported rather than captured in this image.
