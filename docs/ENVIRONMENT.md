# Environment / 検証環境

| Component / 項目 | Observed / 確認内容 |
|---|---|
| Date / 日付 | 2026-12-11 JST |
| Device / 端末 | iPhone 15 Pro (iPhone16,1) |
| OS | iOS 27.2.1 (24B156) |
| Computer | Windows 11 |
| iloader | 2.4.3 |
| GestaltX | IPA filename GestaltX_1.1.1.ipa |
| Combined host | LC 3.8.15-Release (main/5e25b29) |
| Embedded SideStore | 0.7.0-20261107.512+044bd72a |
| Standalone SideStore record | 0.7.0-20260911.328+6032424a (exception log; may be stale) |
| Apple account | Free Developer Account |
| Tunnel | LocalDevVPN |
| Time zone | JST (UTC+09:00) |

The combined host build is read directly from the setup and My Apps screenshots. iloader's Nightly option was used during the incident; the displayed host label was nevertheless Release. No claim is made that it was the latest upstream build. The standalone version is a database field, not independently verified binary metadata.

統合版のビルドは画面表示から確認。Nightlyの選択後も本体表記はReleaseであり、最新ビルドとの同一性は未確認。単体版の値はデータベースに記録された値で、実行ファイル自体の検証ではない。最終構成にはGestaltXも存在していたが、署名状態は最終確認していない。

## Evidence labels / 証拠区分

- O: observed in screenshot or supplied log / 画像・ログで確認
- R: operator reported / 利用者の報告
- P: proposed intervention, completion not recorded / 提案のみ、実施不明
- H: hypothesis / 仮説
- D: documented upstream guidance / 公式資料

