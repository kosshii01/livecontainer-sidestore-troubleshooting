# LiveContainer＋SideStore 障害調査・復旧記録

[English](README.md) / [復旧ガイド](docs/RECOVERY_GUIDE.md) / [エラー一覧](docs/ERROR_CATALOG.md)

2026年12月11日、iPhone 15 Pro（iOS 27.2.1）でGestaltXを導入した際、既存のSideStoreとLiveContainerが利用できないことが判明。Windows 11とiloader 2.4.3を用い、認証、ペアリング、通知権限、証明書、アプリ管理情報の問題を順次調査した単一端末の事例です。

## 12月12日の追加調査：JITレス復旧

前日の本体復旧後も内部アプリは起動できなかった。内蔵SideStoreの旧証明書とiloaderの署名環境の不整合を調査し、新規開発証明書の発行・有効化、再署名・取り込みの案内を経てJITレステストに合格、内部アプリ起動も利用者が確認した。[詳細レポート（日本語）](reports/jitless-certificate-recovery-2026-12-12.ja.md) / [復旧手順](docs/JITLESS_RECOVERY.md)

## 結果
- 単体版SideStoreを削除し、LiveContainer＋SideStore統合版へ一本化。
- 削除済み単体版の管理情報が残存したため更新が失敗。内蔵SideStoreのMy Appsから該当項目を削除した後、更新とショートカットの正常動作を利用者が報告。
- GestaltXによる地域コード変更も成功との報告あり。
- ロック中の定時実行、実際のプロビジョニング期限の延長、7日経過後の起動は未検証。

## 資料
| 資料 | 内容 |
|---|---|
| [環境](docs/ENVIRONMENT.md) | バージョン、機器 |
| [時系列](docs/TIMELINE.md) | 失敗を含む全主要工程 |
| [エラー一覧](docs/ERROR_CATALOG.md) | 症状、対処、確度 |
| [復旧ガイド](docs/RECOVERY_GUIDE.md) | 安全優先の手順 |
| [構造](docs/ARCHITECTURE.md) | 内蔵機能と独立アプリの違い |
| [自動更新](docs/AUTOMATION.md) | ショートカットと検証 |
| [GestaltX](docs/GESTALTX.md) | 発端の作業 |
| [JITレス復旧](docs/JITLESS_RECOVERY.md) | 12月12日の復旧ガイド |
| [追加調査報告](reports/jitless-certificate-recovery-2026-12-12.ja.md) | 証明書不整合、ログ、成功・失敗の記録 |
| [検証](docs/VERIFICATION.md) | 確認範囲と残課題 |
| [参考資料](docs/REFERENCES.md) | 公式資料・関連報告 |
| [ログ](logs/coredata-release-track.txt) | 匿名化した例外情報 |
| [開発者向け分析](reports/coredata-release-track.md) | 未投稿の技術報告 |
| [画像証拠索引](screenshots/README.md) | 画面記録の転記 |
| [セキュリティ](SECURITY.md) | 公開除外・注意事項 |

公式プロジェクトではありません。会話とスクリーンショットに基づく事後整理であり、各操作の独立した因果関係は証明されていません。認証情報や端末固有ファイルは配布しません。
