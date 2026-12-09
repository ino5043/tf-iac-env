# コンプライアンスベースライン規約

Azure 環境のセキュリティ・コンプライアンスに関する必須ルール。CIS Benchmark、Azure Policy、Defender for Cloud、Intune コンプライアンス、監査ログに適用する。

実装例（CIS コントロールを満たす Storage / SQL / Key Vault、Policy Initiative の割り当て、カスタムポリシー、Defender for Cloud の有効化、Activity Log と診断設定、Log Analytics の保持期間、コンプライアンス確認の CLI）は `~/.claude/skills/iac-compliance-baseline/examples.md` にある。セキュリティ・コンプライアンスに関わるリソースやポリシーを実装・レビューするときに読む。

---

## 1. CIS Microsoft Azure Foundations Benchmark

### 1.1 重要コントロール一覧

CIS Microsoft Azure Foundations Benchmark v2.1 の重要コントロールと Azure サービスの対応。

| CIS セクション | コントロール | Azure サービス | 実装方法 |
|---------------|-------------|---------------|---------|
| 1.1 | 全ユーザーに MFA を要求 | Entra ID | Conditional Access |
| 1.2 | Conditional Access で MFA 強制 | Entra ID | Conditional Access Policy |
| 1.3 | ゲストユーザーの定期レビュー | Entra ID | Access Reviews |
| 1.4 | レガシー認証のブロック | Entra ID | Conditional Access Policy |
| 2.1 | Defender for Cloud の有効化 | Defender for Cloud | Security posture |
| 2.2 | Secure Score の監視 | Defender for Cloud | 定期レビュー |
| 3.1 | Storage Account の安全な転送 | Storage Account | `enable_https_traffic_only` |
| 3.2 | Storage Account のパブリックアクセス無効化 | Storage Account | `allow_blob_public_access = false` |
| 3.3 | Storage Account の暗号化 | Storage Account | デフォルト有効 |
| 4.1 | SQL Server の監査有効化 | Azure SQL | Auditing |
| 4.2 | SQL Server の TDE 有効化 | Azure SQL | Transparent Data Encryption |
| 4.3 | SQL Server のファイアウォールルール | Azure SQL | Private Endpoint |
| 5.1 | Activity Log の診断設定 | Monitor | Diagnostic Settings |
| 5.2 | Log Analytics への集約 | Monitor | Log Analytics Workspace |
| 6.1 | NSG フローログの有効化 | Network Watcher | Flow Logs |
| 6.2 | RDP/SSH のインターネット公開禁止 | NSG | Security Rules |
| 7.1 | Key Vault の論理削除有効化 | Key Vault | `soft_delete_enabled` |
| 7.2 | Key Vault の Purge Protection | Key Vault | `purge_protection_enabled` |
| 8.1 | リソースロックの適用 | Management | Resource Locks |

### 1.2 CIS コントロールを満たす設定値

| リソース | 設定 |
|---------|------|
| Storage Account | `min_tls_version = "TLS1_2"`、`https_traffic_only_enabled = true`（CIS 3.1）、`allow_nested_items_to_be_public = false`（CIS 3.2）、`public_network_access_enabled = false`（Private Endpoint のみ）、`network_rules` は `default_action = "Deny"`・`bypass = ["AzureServices"]`、Blob のバージョニングを有効にし、削除の保持は 30 日。例ではレプリケーションを `GRS` にしている |
| SQL Server | `minimum_tls_version = "1.2"`、`public_network_access_enabled = false`、Entra ID 管理者を設定し `azuread_authentication_only = true`（SQL 認証を無効化）。TDE はデフォルト有効（CIS 4.2） |
| SQL Auditing（CIS 4.1） | 拡張監査ポリシーを設定し、保持は 90 日、`log_monitoring_enabled = true` |
| Key Vault（CIS 7.1, 7.2） | `enable_rbac_authorization = true`、`soft_delete_retention_days = 90`、`purge_protection_enabled = true`、`public_network_access_enabled = false`、`network_acls` は `default_action = "Deny"`・`bypass = "AzureServices"` |

## 2. Azure Policy

### 2.1 Built-in Policy Initiative（推奨）

| Initiative | ID | 用途 | 対象 |
|-----------|-----|------|------|
| CIS Microsoft Azure Foundations Benchmark v2.1 | `06f19060-9e68-4070-92ca-f15cc126059e` | CIS 準拠 | 全サブスクリプション |
| Azure Security Benchmark v3 | `1f3afdf9-d0c9-4c3d-847f-89da613e70a8` | Azure セキュリティベースライン | 全サブスクリプション |
| ISO 27001:2013 | `89c6cddc-1c73-4ac1-b19c-54d1a15a42f2` | ISO 27001 準拠 | 規制要件あり |
| NIST SP 800-53 Rev. 5 | `179d1daa-458f-4e47-8086-2a68d0d6c38f` | NIST 準拠 | 政府系要件 |
| SOC 2 Type 2 | `4054785f-702b-4a98-9215-009571ef153b` | SOC 2 準拠 | SaaS 提供者 |

### 2.2 Policy Initiative の割り当て

- CIS Benchmark と Azure Security Benchmark の Initiative をサブスクリプションに割り当てる。割り当てにはマネージド ID（`SystemAssigned`）を付ける
- 監査モード（Audit）で開始し、問題を特定してから Deny に変更する

### 2.3 カスタムポリシー

| ポリシー | 効果 | 内容 |
|---------|------|------|
| パブリック IP の作成禁止 | `deny` | セキュリティ要件により、パブリック IP アドレス（`Microsoft.Network/publicIPAddresses`）の直接作成を禁止する |
| App Service の HTTPS 強制 | `deny` | `httpsOnly` が `true` でない App Service を拒否する |
| TLS 1.2 以上の強制 | `deny` | Storage Account の `minimumTlsVersion` が `TLS1_2` でないもの、SQL Server の `minimalTlsVersion` が `1.2` でないものを拒否する |

## 3. Microsoft Defender for Cloud

### 3.1 有効化すべきプラン

| プラン | 対象 | 推奨 | コスト |
|--------|------|------|--------|
| Defender for Servers | VM, VMSS | 必須（本番） | $15/サーバー/月 |
| Defender for App Service | App Service | 必須 | $15/インスタンス/月 |
| Defender for Storage | Storage Account | 必須 | トランザクション量に依存 |
| Defender for SQL | Azure SQL | 必須 | $15/サーバー/月 |
| Defender for Key Vault | Key Vault | 必須 | $0.02/10,000 トランザクション |
| Defender for Containers | AKS, ACR | 推奨 | $7/vCore/月 |
| Defender for DNS | DNS | 推奨 | $0.70/100万クエリ |
| CSPM (Cloud Security Posture Management) | 全体 | 必須 | 無料（基本） |

各プランは `tier = "Standard"` で有効にする。例では Servers を `P2`、Storage を `DefenderForStorageV2` のサブプランにしている。あわせて次を設定する。

- 自動プロビジョニングを `On` にする
- セキュリティ連絡先（メール・電話）を設定し、アラート通知（`alert_notifications`）と管理者への通知（`alerts_to_admins`）を有効にする

### 3.2 Secure Score の目標

| スコア範囲 | 評価 | 対応 |
|-----------|------|------|
| 80-100% | 良好 | 維持・改善 |
| 60-79% | 要改善 | 30 日以内に High 推奨事項を対応 |
| 40-59% | 不十分 | 14 日以内に Critical/High を対応 |
| 0-39% | 危険 | 即時対応必須 |

## 4. Intune コンプライアンス

### 4.1 デバイスコンプライアンスポリシー

Conditional Access の「準拠デバイス」要件と連動するコンプライアンス設定。

| コンプライアンス項目 | Windows 11 | macOS | iOS | Android |
|--------------------|-----------|-------|-----|---------|
| OS 最小バージョン | 23H2 | 14.0 | 17.0 | 14.0 |
| デバイス暗号化 | BitLocker 必須 | FileVault 必須 | 自動 | 必須 |
| パスコード要求 | 6桁以上、英数字 | 6桁以上 | 6桁以上 | 6桁以上 |
| ウイルス対策 | Defender 必須 | - | - | - |
| ファイアウォール | 有効 | 有効 | - | - |
| 脱獄/Root 検出 | - | - | ブロック | ブロック |
| Defender リスクスコア | Medium 以下 | Medium 以下 | - | - |
| 非アクティブロック | 5 分 | 5 分 | 5 分 | 5 分 |

### 4.2 非準拠時のアクション

| 経過時間 | アクション |
|---------|-----------|
| 即時 | ユーザーに通知（メール + ポータル） |
| 1 日後 | リソースアクセスをブロック（Conditional Access 連携） |
| 7 日後 | デバイスを非準拠としてマーク（レポートに表示） |
| 30 日後 | デバイスをリモートワイプ候補としてフラグ |

## 5. 規制マッピング

| 規制コントロール | 要件 | Azure サービス | Terraform リソース |
|----------------|------|-------------|------------------|
| ISO 27001 A.9.4.1 | アクセス制御ポリシー | Entra ID + RBAC | `azurerm_role_assignment` |
| ISO 27001 A.10.1.1 | 暗号化ポリシー | Key Vault + TDE | `azurerm_key_vault` |
| ISO 27001 A.12.4.1 | イベントログ | Log Analytics | `azurerm_monitor_diagnostic_setting` |
| ISO 27001 A.13.1.1 | ネットワーク制御 | NSG + Firewall | `azurerm_network_security_group` |
| SOC 2 CC6.1 | 論理アクセス制御 | Entra ID + CA | `azuread_conditional_access_policy` |
| SOC 2 CC6.6 | ネットワークセキュリティ | NSG + WAF | `azurerm_web_application_firewall_policy` |
| SOC 2 CC7.2 | セキュリティイベント監視 | Defender for Cloud | `azurerm_security_center_*` |
| SOC 2 CC8.1 | 変更管理 | Azure DevOps / GitHub | CI/CD パイプライン |
| NIST AC-2 | アカウント管理 | Entra ID + PIM | Access Reviews |
| NIST AU-6 | 監査レビュー | Log Analytics | KQL クエリ |
| NIST SC-28 | データ保護（保存時） | Storage Encryption + TDE | デフォルト有効 |
| NIST SC-8 | データ保護（転送時） | TLS 1.2+ | `min_tls_version` |

## 6. 監査ログ

### 6.1 Activity Log の集約

サブスクリプションの Activity Log を、診断設定で Log Analytics に送信する。対象カテゴリは `Administrative`、`Security`、`Alert`、`Policy`、`Autoscale`、`ResourceHealth`、`Recommendation`、`ServiceHealth` の 8 つ。

### 6.2 リソース診断設定の標準化

診断設定は共通モジュールにまとめ、すべてのリソース（Key Vault、SQL Server、Storage Account、App Service、NSG など）に適用する。ログのカテゴリに加え、`AllMetrics` を Log Analytics に送信する。

### 6.3 Log Analytics の保持期間

| データ種別 | 保持期間 | 理由 |
|-----------|---------|------|
| セキュリティログ | 365 日 | コンプライアンス要件 |
| 監査ログ | 90 日 | 運用調査 |
| パフォーマンスログ | 30 日 | トラブルシューティング |
| アプリケーションログ | 30 日 | デバッグ |

ワークスペースの既定の保持期間は 90 日（SKU は `PerGB2018`）とし、セキュリティログ（`SecurityEvent` テーブル）はテーブル単位で 365 日に延ばす。

## 7. コンプライアンスレポート

Azure Policy のコンプライアンス状態（Initiative ごとの準拠・非準拠・除外の件数、非準拠のリソース）と、Defender for Cloud の Secure Score・未対応の推奨事項を定期的に確認する。

## チェックリスト

### CIS Benchmark 準拠
- [ ] 全ユーザーに MFA を要求しているか（CIS 1.1）
- [ ] レガシー認証をブロックしているか（CIS 1.4）
- [ ] Storage Account でセキュア転送を強制しているか（CIS 3.1）
- [ ] Storage Account のパブリックアクセスを無効化しているか（CIS 3.2）
- [ ] SQL Server の監査を有効化しているか（CIS 4.1）
- [ ] Activity Log を Log Analytics に集約しているか（CIS 5.1）
- [ ] NSG フローログを有効化しているか（CIS 6.1）
- [ ] Key Vault の Soft Delete と Purge Protection を有効化しているか（CIS 7.1, 7.2）

### Azure Policy
- [ ] CIS Benchmark Initiative を割り当てたか
- [ ] Azure Security Benchmark を割り当てたか
- [ ] カスタムポリシー（パブリック IP 禁止、TLS 1.2 強制等）を設定したか
- [ ] ポリシーのコンプライアンス状態を定期的に確認しているか

### Defender for Cloud
- [ ] 必要なプラン（Servers, App Service, Storage, SQL, Key Vault）を有効化したか
- [ ] セキュリティ連絡先を設定したか
- [ ] Secure Score が目標値（80% 以上）を達成しているか
- [ ] High/Critical の推奨事項に対応したか

### Intune コンプライアンス
- [ ] デバイスコンプライアンスポリシーを設定したか
- [ ] OS 最小バージョン要件を設定したか
- [ ] デバイス暗号化を必須にしたか
- [ ] Conditional Access と連携してデバイス準拠を要求しているか
- [ ] 非準拠時のアクション（通知、ブロック）を設定したか

### 監査ログ
- [ ] Activity Log を Log Analytics に送信しているか
- [ ] 各リソースの診断設定が有効か
- [ ] セキュリティログの保持期間が 365 日以上か
- [ ] コンプライアンスレポートを定期的に生成しているか

### 定期レビュー
- [ ] 月次で Secure Score を確認しているか
- [ ] 四半期で Policy コンプライアンスをレビューしているか
- [ ] 年次でコンプライアンス監査を実施しているか
