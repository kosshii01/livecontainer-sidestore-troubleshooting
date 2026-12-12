# References / 参考資料

Checked on 2026-12-11. External reports are related cases, not evidence that this device had the same root cause.

## Official guides
- [LiveContainer + SideStore installation](https://livecontainer.github.io/docs/installation/lc_sidestore) — combined host, certificate import, shortcut action substitution.
- [SideStore common issues](https://docs.sidestore.io/docs/troubleshooting/common-issues) — VPN/pairing, ambiguous pairing format, missing signing certificate, Anisette login errors; cautions against relying on Nightly support.
- [SideStore](https://github.com/SideStore/SideStore) — upstream project.
- [LiveContainer](https://github.com/LiveContainer/LiveContainer) — upstream project.
- [iloader](https://github.com/nab138/iloader) — PC sideloading tool.
- [idevice_pair](https://github.com/jkcoxson/idevice_pair) — pairing utility referenced by SideStore docs.
- [GestaltX](https://github.com/huami1314/GestaltX) — MobileGestalt editor.
- [Apple developer account overview](https://developer.apple.com/help/account/basics/about-your-developer-account) — developer account and Personal Team context.

## Related reports
- [LiveContainer #1759](https://github.com/LiveContainer/LiveContainer/issues/1759): reporter described silent refresh failure and eventual resolution after reinstalling the combined IPA within SideStore; not independently replicated here.
- [SideStore #1421](https://github.com/SideStore/SideStore/issues/1421): report matching the notification repository error.
- [Original Japanese article by Feni](https://note.com/phoeni/n/n6d65138c93f0): starting point of GestaltX procedure.

日本語：公式マニュアルを優先し、Issueは類似事例として扱う。今回のセッションにおける原因を外部Issueのみで確定しない。

## December 12 follow-up references (checked 2026-12-12)
- [SideStore #1371](https://github.com/SideStore/SideStore/issues/1371): certificate creation, activation and resign advice; this case preserved the existing remote certificate instead of following the remote removal steps.
- [iloader #1092](https://github.com/nab138/iloader/issues/1092): similar report of successful signing/installation with missing local private key, not proof of the same internal cause.
- [iloader-cert-export](https://github.com/Star-Trails/iloader-cert-export): independent Windows export utility attempted unsuccessfully in this case. Do not assume its binary or dependencies have been security audited.
