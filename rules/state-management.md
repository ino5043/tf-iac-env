# Terraform State 管理規約

Terraform State の保管・分割・運用に関する必須ルール。リモートバックエンド、State 分割戦略、災害復旧に適用する。

実装例（バックエンド設定、State 基盤の構築と Bootstrap 手順、State の構成、`terraform_remote_state`、Workspace、`import` / `moved` ブロック、State の復旧コマンド、GitHub Actions のパイプライン）は `~/.claude/skills/iac-terraform-state/examples.md` にある。バックエンドの構築、State の操作・復旧、パイプラインの設計をするときに読む。

---

## 1. State 基礎

| ローカル State の問題 | リモート State の利点 |
|---------------------|---------------------|
| チーム共有不可 | 共有ストレージで全員がアクセス |
| ロックなし（同時実行で破損） | State ロック（排他制御） |
| 暗号化なし | Server-Side Encryption |
| バックアップなし | バージョニング・バックアップ |
| CI/CD 連携困難 | パイプラインから直接アクセス |

**原則**: ローカル State の使用は禁止する。すべての環境でリモートバックエンドを使用する。

バックエンドは Azure Storage（`backend "azurerm"`）とし、`use_azuread_auth = true`（Managed Identity / Entra ID 認証）を設定する。`key` は `<環境>/<レイヤー>.tfstate`（例: `prod/networking.tfstate`）とする。

## 2. State バックエンド基盤

### 2.1 Storage Account の要件

| 設定項目 | 値 | 理由 |
|---------|-----|------|
| レプリケーション | `GRS`（Geo 冗長） | 災害復旧 |
| アクセスティア | `Hot` | 頻繁なアクセス |
| Blob バージョニング | 有効 | State 履歴の保持 |
| Soft Delete | 有効（14 日） | 誤削除防止 |
| パブリックアクセス | 無効 | Private Endpoint のみ |
| 暗号化 | Microsoft マネージドキー | デフォルト有効 |
| ネットワーク制限 | 信頼された Azure サービス + CI/CD IP | 最小限のアクセス |
| RBAC | `Storage Blob Data Contributor` | アクセスキー不使用 |

上の表に加えて、次を設定する。

| 設定 | 値 |
|------|-----|
| `min_tls_version` | `TLS1_2` |
| `allow_nested_items_to_be_public` | `false` |
| コンテナの Soft Delete（`container_delete_retention_policy`） | 14 日 |
| コンテナのアクセス（`container_access_type`） | `private` |
| `lifecycle` | State 用のリソースグループと Storage Account に `prevent_destroy = true` |
| Management Lock | State 用のリソースグループと Storage Account に `CanNotDelete` |
| ロール割り当て | Terraform の実行者に `Storage Blob Data Contributor` を付与する |
| タグ | State 用のリソースグループに `Environment = "shared"`、`ManagedBy = "terraform-bootstrap"`、`Purpose = "terraform-state-storage"` を付け、Storage Account にも同じタグを付ける |

### 2.2 Bootstrap

State 基盤自体は Terraform で管理する（鶏と卵問題のため、初回のみローカル State → リモートに移行）。

1. State 基盤をローカル State で初期構築する（`terraform init` → `terraform apply`）
2. `backend.tf` を追加してから `terraform init -migrate-state` でリモートに移行する
3. ローカルの State ファイル（`terraform.tfstate`、`terraform.tfstate.backup`）を削除する

## 3. State 分割戦略

| 分割軸 | 用途 | 例 |
|--------|------|-----|
| 環境別 | 環境間の独立性 | `dev/`, `stg/`, `prod/` |
| レイヤー別 | 変更頻度・責任の分離 | `networking/`, `security/`, `compute/` |
| コンポーネント別 | 大規模環境での管理 | `aks/`, `database/`, `monitoring/` |

推奨する State の構成（`tfstate` コンテナ内）:

| プレフィックス | State ファイル |
|--------------|---------------|
| `shared/` | `networking-hub.tfstate`（Hub VNet, Firewall, VPN）、`dns.tfstate`（Private DNS Zones）、`monitoring.tfstate`（Log Analytics, Action Groups） |
| `dev/`、`stg/`、`prod/` | `networking.tfstate`（Spoke VNet, NSG, Peering）、`security.tfstate`（Key Vault, RBAC）、`compute.tfstate`（App Service, AKS）、`data.tfstate`（SQL, Storage） |

レイヤー間の依存は一方向とし、番号の大きいレイヤーが小さいレイヤーの出力を `terraform_remote_state` で参照する（例: Layer 2 Security が Layer 1 Networking の出力を参照する）。逆向きの参照はしない。

| レイヤー | 内容 | 変更頻度 |
|---------|------|---------|
| 1 | Networking | 低 |
| 2 | Security | 低-中 |
| 3 | Data | 中 |
| 4 | Compute | 高 |
| 5 | Application Config | 高 |

## 4. Workspace 戦略

| 項目 | Workspace | 分離 State ファイル |
|------|-----------|-------------------|
| 環境分離 | 同一コード + workspace で切替 | ディレクトリで完全分離 |
| 設定の違い | `terraform.workspace` で条件分岐 | `.tfvars` で環境固有値 |
| 誤操作リスク | workspace の切り替え忘れ | 低い（ディレクトリ移動が明確） |
| CI/CD 統合 | `terraform workspace select` が必要 | ディレクトリ指定のみ |
| **推奨** | **小規模・同一構成の環境** | **本番推奨（環境間差異がある場合）** |

分離 State では、`environments/<env>/` ごとに `backend.tf`（`key = "<env>/main.tfstate"`）と `terraform.tfvars` を置く。

## 5. State 操作

| 操作 | コマンド | 危険度 | 用途 |
|------|---------|--------|------|
| State の確認 | `terraform state list` | 低 | リソース一覧の確認 |
| State の詳細確認 | `terraform state show <resource>` | 低 | リソースの詳細属性確認 |
| リソースの Import | `terraform import <resource> <id>` | 中 | 既存リソースの取り込み |
| リソースの移動 | `terraform state mv` | 高 | リファクタリング時 |
| リソースの除外 | `terraform state rm` | 高 | State からの除外（リソースは残る） |
| taint（再作成） | `terraform taint` (deprecated) | 高 | `-replace` を使用する |
| State のリフレッシュ | `terraform refresh` (deprecated) | 中 | `terraform apply -refresh-only` を使用する |
| ロックの強制解除 | `terraform force-unlock <id>` | 高 | ロック残留時のみ |

| 項目 | ルール |
|------|--------|
| Import | `import` ブロック（Terraform 1.5+）を推奨する。`terraform plan` で差分を確認してから apply する |
| リソース名の変更 | `moved` ブロック（Terraform 1.1+）で State の連続性を維持する |
| 操作前 | 必ずバックアップを取得する（`terraform state pull > state-backup-<日時>.tfstate`） |
| 操作後 | `terraform plan` で "No changes" になることを確認する |
| `force-unlock` | 他のユーザー・パイプラインが実行中でないことを必ず確認してから、ロック ID を指定して解除する |

## 6. 災害復旧

| 方法 | 設定 | 復旧時間 |
|------|------|---------|
| Blob バージョニング | 自動（有効化済み） | 分単位 |
| GRS レプリケーション | 自動 | 時間単位 |
| 手動バックアップ | `terraform state pull` | 即時 |
| Azure Backup | Blob バックアップポリシー | 日単位 |

State の復旧手順:

1. 最新の State をダウンロードする（`terraform state pull`、正常な場合）
2. Blob のバージョンから復元する（`az storage blob download --version-id ...`）
3. 復元した State をアップロードする（`terraform state push`）
4. `terraform plan` で "No changes" になることを確認する

State ファイルを完全に失った場合は、すべてのリソースを再 Import する必要がある（リソース ID の列挙 → `import` ブロックの作成 → plan で差分を確認 → apply で State を再構築）。完全復旧には時間がかかるため、バックアップは必須である。

## 7. CI/CD 統合

| 項目 | ルール |
|------|--------|
| 認証 | OIDC（`permissions: id-token: write`）で Azure にログインする |
| ワークフローの権限 | `permissions` は `id-token: write`、`contents: read`、`pull-requests: write` に限る |
| Plan | プルリクエストで `terraform plan -out=tfplan -lock=true` を実行し、結果を PR にコメントする |
| Apply | `main` への push のときだけ実行する。承認ゲート付きの environment（`production`）で、`-lock=true` を付けて実行する |
| Terraform のバージョン | パイプラインで指定する（例: `1.9.x`） |

---

## チェックリスト

### State 基盤構築時
- [ ] Azure Storage Account を GRS で作成したか
- [ ] Blob バージョニングを有効化したか
- [ ] Soft Delete を有効化したか（14 日以上）
- [ ] パブリックアクセスを無効化したか
- [ ] RBAC（`Storage Blob Data Contributor`）で認可しているか（アクセスキー不使用）
- [ ] Management Lock で誤削除を防止したか
- [ ] `use_azuread_auth = true` を設定したか

### State 分割時
- [ ] 環境別に State を分離したか
- [ ] レイヤー別に State を分割したか（変更頻度に基づく）
- [ ] `terraform_remote_state` でレイヤー間参照を設定したか
- [ ] 循環参照がないか確認したか

### State 操作時
- [ ] 操作前にバックアップ（`terraform state pull`）を取得したか
- [ ] 操作後に `terraform plan` で "No changes" を確認したか
- [ ] `moved` ブロック（1.1+）/ `import` ブロック（1.5+）を使用しているか
- [ ] `force-unlock` は他の実行が存在しないことを確認してから使用したか

### CI/CD 統合時
- [ ] State ロック（`-lock=true`）を有効にしているか
- [ ] OIDC 認証（Workload Identity Federation）を使用しているか
- [ ] Plan 結果を PR にコメントしているか
- [ ] Apply は承認ゲート付きの environment で実行しているか
