# 災害復旧（DR）設計規約

Azure 環境における災害復旧の設計・実装に関する必須ルール。RTO/RPO 設定、DR パターン、バックアップ戦略、フェイルオーバー手順に適用する。

実装例（DR パターンの構成図、SQL Failover Group、Geo 冗長ストレージ、Front Door のフェイルオーバー、Azure Backup と長期保持、フェイルオーバー Runbook、Chaos Studio、DR 用 tfvars）は `~/.claude/skills/iac-disaster-recovery/examples.md` にある。DR 構成やバックアップを実装・レビューするとき、フェイルオーバー手順を書くときに読む。

---

## 1. DR 設計パターン

| パターン | RTO | RPO | コスト | 複雑性 | 用途 |
|---------|-----|-----|--------|--------|------|
| **Active-Active** | ~0 分 | ~0 分 | 非常に高い | 高 | ミッションクリティカル |
| **Active-Passive (Hot Standby)** | 数分 | 数分 | 高い | 中-高 | 業務継続重要システム |
| **Active-Passive (Warm Standby)** | 30 分-2 時間 | 15 分-1 時間 | 中程度 | 中 | 一般的な業務システム |
| **Pilot Light** | 2-8 時間 | 1-4 時間 | 低い | 低-中 | コスト重視の DR |
| **Backup & Restore** | 8-24 時間 | 24 時間 | 最低 | 低 | 非本番環境、低優先度 |

構成例では、プライマリを Japan East、DR サイト（セカンダリ）を Japan West に置く。

| パターン | 構成 |
|---------|------|
| Active-Active | Azure Front Door（グローバルロードバランサー）の下で両リージョンが稼働する。Azure SQL は Failover Group（自動フェイルオーバー、読み取りレプリカ） |
| Pilot Light | DR サイトの App Service は停止しておき、SQL は Geo レプリケーション、Storage は GRS（DR 側は RA-GRS）で同期する。DR 発動時は、App Service をスケールアップ・起動 → SQL Failover Group をフェイルオーバー → DNS を DR サイトに切り替える |

## 2. RTO/RPO の設定

### 2.1 サービスティア別の目標値

| ティア | サービス例 | RTO 目標 | RPO 目標 | DR パターン |
|--------|-----------|---------|---------|------------|
| Tier 1（ミッションクリティカル） | 決済システム、認証基盤 | < 5 分 | < 1 分 | Active-Active |
| Tier 2（業務重要） | 顧客ポータル、API 基盤 | < 1 時間 | < 15 分 | Active-Passive (Hot) |
| Tier 3（業務支援） | 社内ツール、レポート | < 4 時間 | < 1 時間 | Warm Standby |
| Tier 4（開発・テスト） | 開発環境、検証環境 | < 24 時間 | < 24 時間 | Backup & Restore |

### 2.2 Azure サービス別の DR 機能

| サービス | DR 機能 | RPO | RTO | 設定 |
|----------|---------|-----|-----|------|
| Azure SQL | Failover Group | ~5 秒 | ~30 秒 | Geo レプリケーション |
| Cosmos DB | Multi-Region Write | ~0 | ~0 | Multi-Region 有効化 |
| Azure Storage | RA-GRS | ~15 分 | ~1 時間 | GRS/RA-GRS/GZRS |
| Key Vault | Geo レプリケーション | ~数秒 | 自動 | 自動（Premium） |
| App Service | Traffic Manager + 複数リージョン | ~数分 | ~数分 | デプロイスロット |
| AKS | 複数リージョンクラスタ | ~数分 | ~数分 | GitOps で同期 |
| Redis Cache | Geo レプリケーション | ~数秒 | ~数分 | Premium SKU |

## 3. Azure サービスの DR 実装

| 対象 | 設定 |
|------|------|
| Azure SQL Failover Group | DR リージョンにセカンダリ SQL Server を置き、両方に Entra ID 管理者を設定する。読み書きエンドポイントは `mode = "Automatic"`、`grace_minutes = 60`。読み取り専用エンドポイントのフェイルオーバーを有効にする |
| Storage | 本番は `GZRS`（Geo 冗長）、非本番は `LRS`。Blob のバージョニングを有効にし、Blob とコンテナの削除の保持はともに 30 日 |
| Front Door | `Premium_AzureFrontDoor`。オリジングループの負荷分散は `sample_size = 4`・`successful_samples_required = 3`・`latency_in_milliseconds = 50`。ヘルスプローブは `/health` に HTTPS・`HEAD`・30 秒間隔。セッションアフィニティは無効。プライマリ（Japan East）を `priority = 1`、セカンダリ（Japan West）を `priority = 2` とし、証明書の名前チェック（`certificate_name_check_enabled`）を有効にする |

## 4. バックアップ戦略

### 4.1 バックアップ対象と方法

| リソース | バックアップ方法 | 保持期間 | 頻度 |
|----------|----------------|---------|------|
| Azure SQL | 自動バックアップ（PITR） | 7-35 日 | 継続的 |
| Azure SQL (長期) | Long-Term Retention (LTR) | 最大 10 年 | 週次/月次/年次 |
| VM ディスク | Azure Backup | 30-90 日 | 日次 |
| Azure Files | Azure Backup | 30 日 | 日次 |
| Blob Storage | Blob バージョニング + Soft Delete | 30 日 | 継続的 |
| AKS (etcd) | Velero | 30 日 | 日次 |
| Key Vault | Soft Delete + Purge Protection | 90 日 | 自動 |
| Cosmos DB | 自動バックアップ | 30 日 | 継続的 |

### 4.2 Azure Backup の設定値

| 対象 | 設定 |
|------|------|
| Recovery Services Vault | SKU `Standard`、`soft_delete_enabled = true`、`storage_mode_type = "GeoRedundant"` |
| VM のバックアップポリシー | タイムゾーン `Tokyo Standard Time`、毎日 02:00。保持は日次 30、週次 12（日曜）、月次 6（第 1 日曜） |
| SQL Database の長期保持（LTR） | 週次 `P4W`（4 週間）、月次 `P12M`（12 ヶ月）、年次 `P5Y`（5 年、年次バックアップは第 1 週） |
| SQL Database の短期保持 | `retention_days = 35`、`backup_interval_in_hours = 12` |

## 5. フェイルオーバーテスト

### 5.1 テスト計画

| テスト種別 | 頻度 | 範囲 | 所要時間 |
|-----------|------|------|---------|
| DR 訓練（机上演習） | 四半期 | 全システム | 2-4 時間 |
| コンポーネントフェイルオーバー | 月次 | SQL Failover Group, Storage | 30 分-1 時間 |
| 完全フェイルオーバーテスト | 年 1 回 | 全システム DR 切替 | 4-8 時間 |
| バックアップリストアテスト | 月次 | DB, ファイル | 1-2 時間 |
| Chaos Engineering | 週次 | Azure Chaos Studio | 1 時間 |

### 5.2 フェイルオーバー Runbook

SQL Failover Group のフェイルオーバー手順を Runbook にしておく。前提は Azure Portal / CLI へのアクセス権限と Failover Group 管理者ロール。

| 手順 | 内容 |
|------|------|
| 1. 状態確認 | `az sql failover-group show` で現在の状態を確認する |
| 2. 計画的フェイルオーバー（テスト時） | `az sql failover-group set-primary` でセカンダリをプライマリにする |
| 3. 強制フェイルオーバー（障害時） | `--allow-data-loss` を付けて `set-primary` を実行する。障害時に使う |
| 4. フェイルオーバー後の確認 | アプリケーションの接続、データ整合性、監視アラートを確認する |
| 5. フェイルバック（復旧後） | 元のプライマリサーバーで `set-primary` を実行する |

### 5.3 Chaos Engineering

Azure Chaos Studio で障害を注入する（例: VM のシャットダウンを 10 分間）。実験にはマネージド ID（`SystemAssigned`）を付ける。

## 6. インフラストラクチャの復旧

IaC で管理されたインフラストラクチャは、コードから再構築可能である。DR 発動時は次の順で復旧する。

1. DR 用 State バックエンドが利用可能か確認する（GRS レプリケーションにより DR リージョンで利用可能）
2. DR 用の tfvars で plan する（`terraform plan -var-file="dr.tfvars"`）
3. DR リージョンにリソースをデプロイする（`terraform apply -var-file="dr.tfvars"`）
4. データを復元する（SQL Failover Group / Storage GRS / Backup Restore）
5. DNS / Front Door を切り替える（`terraform apply` で DNS レコードを変更）
6. CI/CD パイプラインを DR リージョン向けに実行し、アプリケーションをデプロイする

DR 用 tfvars（`dr.tfvars`）は、`location = "japanwest"`、`region_code = "jpw"`、`environment = "dr"`、`is_dr_site = true` とし、DR リージョンの VNet のアドレス空間を定義する（例: `10.10.0.0/16`）。例では DR サイトの SKU（App Service `P1v3`、SQL `S2`）をプライマリと同等以上にしている。コスト最適化が可能な場合は DR サイトの SKU を見直してよい。

## 7. 監視とアラート

| アラート | 条件 | 重要度 | 対応 |
|---------|------|--------|------|
| SQL Failover Group レプリケーション遅延 | lag > 5 秒 | Warning | ネットワーク確認 |
| Storage GRS レプリケーション遅延 | lag > 15 分 | Warning | Azure サポートに確認 |
| ヘルスプローブ失敗 | 3 回連続失敗 | Critical | フェイルオーバー検討 |
| バックアップ失敗 | ジョブ失敗 | Critical | 原因調査・再実行 |
| DR サイト可用性 | ヘルスチェック失敗 | Warning | DR サイト確認 |

## チェックリスト

### DR 設計時
- [ ] サービスティアに基づいて RTO/RPO 目標を設定したか
- [ ] 目標に合致する DR パターンを選択したか
- [ ] コストと復旧要件のトレードオフを文書化したか（ADR 推奨）
- [ ] Azure サービスの DR 機能を確認したか

### DR 実装時
- [ ] SQL Failover Group を構成したか（Tier 1-2）
- [ ] Storage を GRS / RA-GRS / GZRS で構成したか
- [ ] Front Door / Traffic Manager で DR サイトを構成したか
- [ ] Recovery Services Vault でバックアップを構成したか
- [ ] Key Vault の Geo レプリケーションを確認したか
- [ ] Terraform State のバックエンドが GRS であるか

### DR テスト時
- [ ] フェイルオーバーテストのスケジュールが設定されているか
- [ ] フェイルオーバー Runbook が最新か
- [ ] バックアップリストアテストを実施したか
- [ ] テスト結果を記録・報告したか

### 復旧手順時
- [ ] Terraform コードから DR リージョンにデプロイ可能か
- [ ] DR 用 tfvars が準備されているか
- [ ] データ復元手順が文書化されているか
- [ ] DNS / Front Door 切り替え手順が文書化されているか
- [ ] フェイルバック手順が文書化されているか
