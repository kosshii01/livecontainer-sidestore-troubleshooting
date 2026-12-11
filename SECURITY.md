# Security and privacy / セキュリティ・個人情報

Do not publish pairing records, MobileGestalt backups, account exports, Apple Account details, signing keys, certificates, device identifiers, provisioning profiles, authentication codes, raw dumps or unrelated screenshots. Treat pairing files and account exports like credentials. Redact account/team-specific suffixes, persistent object IDs and fingerprints from logs. Do not rely on blur for sensitive text; use opaque redaction or crop and re-encode without metadata.

This repository documents a personal incident, not a distribution channel for third-party IPA files. It does not provide account credentials or modification binaries. Before sharing additional evidence inspect both rendered pixels and metadata. If credentials were ever committed, deletion in a later commit does not remove them from Git history; rotate/revoke compromised credentials as appropriate and follow GitHub's sensitive-data removal instructions.

日本語：認証・端末固有ファイルは非公開。画像は必要部分の切出しまたは完全塗り潰し、メタデータ除去を行う。誤公開時はコミット履歴に残る点に注意。証明書失効は他アプリに影響し得るので慎重に判断する。

No upstream issue was submitted from this repository. No license is imposed without the owner's decision; upstream software retains its own licenses.
