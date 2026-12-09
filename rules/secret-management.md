# シークレット管理規約

Azure Key Vault によるシークレット・鍵・証明書管理の必須ルール。アプリケーション統合とローテーション運用に適用する。

実装例（Key Vault 本体・Private Endpoint・診断設定、ローテーションと期限切れ通知、App Service の Key Vault 参照、AKS の CSI Secret Store Driver、GitHub Actions の OIDC、`random_password`、`.gitignore`、不正アクセスのアラート）は `~/.claude/skills/iac-secret-management/examples.md` にある。Key Vault やシークレットを扱うコードを実装・レビューするときに読む。

---

## 1. Key Vault 設計原則

### 1.1 分離戦略

| 分離単位 | 用途 | 例 |
|---------|------|-----|
| 環境別 | 環境間のシークレット漏洩防止 | `kv-tf-dev-app-001`, `kv-tf-prod-app-001` |
| ワークロード別 | 責任範囲の明確化 | `kv-tf-prod-api-001`, `kv-tf-prod-batch-001` |
| 共有 | 環境横断の証明書・鍵 | `kv-tf-shared-cert-001` |

**原則**: 1 環境 + 1 ワークロードにつき 1 Key Vault を基本とする。

### 1.2 RBAC vs アクセスポリシー

| 項目 | RBAC（推奨） | アクセスポリシー（レガシー） |
|------|-------------|--------------------------|
| 認可モデル | Azure RBAC 統一 | Key Vault 独自 |
| きめ細かさ | ロール + スコープ | テナント + オブジェクト単位 |
| 条件付きアクセス | 対応 | 非対応 |
| 監査 | Azure Activity Log 統合 | Key Vault ログのみ |
| **推奨** | **新規構築はすべて RBAC** | 既存環境の互換性のみ |

### 1.3 Key Vault の必須設定

| 設定 | 値 | 目的 |
|------|-----|------|
| `enable_rbac_authorization` | `true` | RBAC モデルを使用する |
| `purge_protection_enabled` | `true` | 論理削除後の完全削除を防止する |
| `soft_delete_retention_days` | `90` | 論理削除の保持期間 |
| `public_network_access_enabled` | `false` | Private Endpoint のみにする |
| `network_acls` | `default_action = "Deny"`、`bypass = "AzureServices"` | 既定で拒否する |
| `lifecycle` | `prevent_destroy = true` | 誤削除防止 |
| Private Endpoint | サブリソース `vault`、Private DNS Zone グループを付ける | 閉域で接続する |
| 診断設定 | `AuditEvent`、`AzurePolicyEvaluationDetails`、`AllMetrics` を Log Analytics に送信する | 監査 |

## 2. シークレットの種類と管理

| 種類 | Key Vault タイプ | 例 | ローテーション |
|------|-----------------|-----|-------------|
| パスワード・接続文字列 | Secret | DB パスワード、API キー | 90 日 |
| 暗号化鍵 | Key | データ暗号化、署名 | 1 年 |
| TLS/SSL 証明書 | Certificate | HTTPS 証明書 | 自動更新 |
| Managed Identity トークン | (Key Vault 不要) | Azure AD 認証 | 自動 |

### 2.1 Managed Identity ファースト

**原則**: パスワード・接続文字列の使用を最小化し、Managed Identity による認証を最優先する。

パスワードレス接続の優先度:

1. Managed Identity（最優先）
2. Workload Identity Federation（外部 IdP 連携）
3. 証明書認証
4. Key Vault 参照経由のシークレット
5. 環境変数のシークレット（最終手段）

ハードコードされたパスワードは絶対禁止。

| サービス | 従来の認証 | Managed Identity 認証 |
|----------|-----------|---------------------|
| Azure SQL | SQL 認証（ID/PW） | Entra ID 認証 |
| Azure Storage | アクセスキー | Storage Blob Data ロール |
| Azure Service Bus | SAS キー | Azure Service Bus Data ロール |
| Azure Event Hub | SAS キー | Azure Event Hub Data ロール |
| Azure Cosmos DB | マスターキー | Cosmos DB ロール |
| Azure Key Vault | アクセスポリシー | Key Vault ロール |
| Azure Container Registry | Admin ユーザー | AcrPull / AcrPush ロール |

## 3. シークレットのライフサイクル

| シークレット種別 | ローテーション間隔 | 通知タイミング | 自動化 |
|----------------|------------------|-------------|--------|
| API キー | 90 日 | 有効期限 30 日前 | Event Grid + Function |
| DB パスワード | 90 日 | 有効期限 30 日前 | Event Grid + Function |
| Storage アクセスキー | 90 日 | 有効期限 30 日前 | 自動ローテーション |
| TLS 証明書 | 12 ヶ月 | 有効期限 60 日前 | Let's Encrypt / App Service 自動更新 |
| 暗号化鍵 | 12 ヶ月 | 有効期限 90 日前 | Key Vault 自動ローテーション |

| 項目 | ルール |
|------|--------|
| 有効期限 | Key Vault のシークレットには `expiration_date`（パスワードは 90 日）と `content_type` を設定する |
| 期限切れ通知 | Key Vault の Event Grid システムトピックで `SecretNearExpiry` / `SecretExpired` / `CertificateNearExpiry` / `CertificateExpired` を購読し、ローテーション用の Function に渡す |
| パスワードの生成 | `random_password` で生成して Key Vault に保存し、アプリは Key Vault 参照で読む（例: 24 文字、特殊文字あり、大文字・小文字・数字・特殊文字を各 2 文字以上）。ローテーション後の差分を無視するため `ignore_changes = [value, expiration_date]` を設定する |

## 4. アプリケーション統合パターン

| 実行環境 | 方式 | 要点 |
|---------|------|------|
| App Service / Function App | Key Vault 参照（`@Microsoft.KeyVault(SecretUri=...)`） | User-assigned Managed Identity を割り当て、`key_vault_reference_identity_id` に指定する。シークレットの URI はバージョンなし（`versionless_id`）を使う。SQL は `Authentication=Active Directory Default` で接続し、Key Vault 参照も不要にする |
| AKS | CSI Secret Store Driver（`key_vault_secrets_provider`） | `secret_rotation_enabled = true`（例の間隔は `5m`）。`SecretProviderClass` で Managed Identity を使う |
| GitHub Actions | OIDC（Workload Identity Federation） | Federated Credential の `issuer` は `https://token.actions.githubusercontent.com`、`audiences` は `api://AzureADTokenExchange`。`subject` でリポジトリとブランチ（`ref:refs/heads/main`）または `pull_request` に限定する |

## 5. 禁止事項

| 重大度 | 禁止 | 補足 |
|--------|------|------|
| CRITICAL | `.tfvars` にシークレットを含めてコミットする | `terraform.tfvars` は Git にコミットされるファイルである |
| CRITICAL | リソース定義にシークレットの値を直接書く | State ファイルに平文で記録される |
| BAD | `app_settings` などにシークレットを直接埋め込む | 平文のパスワード・API キーになる |
| BAD | `sensitive = true` なしでシークレットを出力する | 出力値として公開される |

Terraform State にはシークレットが平文で保存される。以下の対策を実施する。

| 対策 | 説明 |
|------|------|
| リモート State | Azure Storage Backend（暗号化済み） |
| State の暗号化 | Azure Storage の Server-Side Encryption（自動） |
| State アクセス制限 | RBAC で State Storage Account へのアクセスを制限 |
| シークレットの外部管理 | `random_password` + Key Vault で管理し、アプリは Key Vault 参照 |

## 6. .gitignore 設定

| 対象 | パターン |
|------|---------|
| シークレットが含まれる可能性のあるファイル | `*.tfvars`（`!*.tfvars.example` で例示用は除外）、`*.auto.tfvars` |
| 環境固有の設定 | `.env`、`.env.*` |
| Terraform State（ローカル State は禁止だが念のため） | `*.tfstate`、`*.tfstate.*`、`*.tfstate.backup` |
| SSH キー | `*.pem`、`*.key`、`id_rsa*` |

## 7. 監査とモニタリング

以下のイベントを Log Analytics に送信し、アラートを設定する。

| イベント | アラートレベル | 対応 |
|---------|-------------|------|
| SecretGet（大量） | Warning | 不正アクセスの可能性 |
| SecretSet（計画外） | Critical | 計画外の変更 |
| SecretDelete | Critical | 即時調査 |
| VaultAccessPolicyChange | Warning | アクセス制御の変更 |
| SecretNearExpiry | Warning | ローテーション準備 |
| SecretExpired | Critical | 即時ローテーション |

不正アクセスのアラートの例: `Forbidden` / `Unauthorized` が、同じ呼び出し元 IP・操作で 5 分間に 5 件を超えたら、重大度 1 で、Critical 用のアクショングループに通知する（5 分ごとに評価）。

---

## チェックリスト

### Key Vault 構成時
- [ ] RBAC 認可モデル（`enable_rbac_authorization = true`）を使用しているか
- [ ] Purge Protection が有効か
- [ ] Soft Delete が有効か（90 日保持推奨）
- [ ] パブリックアクセスを無効化し、Private Endpoint を構成したか
- [ ] 診断設定で AuditEvent を Log Analytics に送信しているか
- [ ] `prevent_destroy` ライフサイクルを設定したか

### シークレット管理時
- [ ] Managed Identity でパスワードレス接続を最優先しているか
- [ ] `.tfvars` にシークレットを含めていないか
- [ ] `.gitignore` にシークレット関連ファイルを追加したか
- [ ] シークレットの有効期限（`expiration_date`）を設定したか
- [ ] ローテーションの仕組み（Event Grid + Function）を構成したか

### アプリケーション統合時
- [ ] App Service は Key Vault 参照（`@Microsoft.KeyVault`）を使用しているか
- [ ] AKS は CSI Secret Store Driver を使用しているか
- [ ] CI/CD は OIDC（Workload Identity Federation）を使用しているか
- [ ] 接続文字列にパスワードが含まれていないか

### 監査時
- [ ] Key Vault 監査ログが有効か
- [ ] 不正アクセスのアラートが設定されているか
- [ ] シークレット期限切れのアラートが設定されているか
