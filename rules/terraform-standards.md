# Terraform コーディング規約

Terraform による IaC 開発の必須ルール。コードの一貫性、可読性、保守性を確保する。

実装例（バージョン制約、モジュール構成、変数と出力の定義、`count` / `for_each`、データソース、`depends_on`、`lifecycle`、フォーマットと静的解析のコマンド、バックエンド設定、`locals`）は `~/.claude/skills/iac-terraform-patterns/examples.md` にある。Terraform コードを書く・レビューするときに読む。

---

## 1. バージョン管理

すべてのルートモジュールで `required_version` を指定する。パッチバージョンまでは許容する。`required_providers` の各 Provider にもバージョン制約を書く（制約なしは不可）。

| 演算子 | 意味 | 用途 |
|--------|------|------|
| `= 1.9.0` | 完全固定 | 再現性が最優先の場合 |
| `~> 4.0` | `>= 4.0, < 5.0` | Provider バージョン制約（推奨） |
| `~> 4.0.0` | `>= 4.0.0, < 4.1.0` | マイナーバージョン固定 |
| `>= 1.9.0, < 2.0.0` | 範囲指定 | Terraform 本体のバージョン制約（推奨） |

基準の例: Terraform 本体は `>= 1.9.0, < 2.0.0`、`hashicorp/azurerm` は `~> 4.0`、`hashicorp/azuread` は `~> 3.0`。

`.terraform.lock.hcl`:

- **必ずリポジトリにコミットする**（`.gitignore` に含めない）
- `terraform init -upgrade` で明示的に更新する
- CI/CD パイプラインで `terraform init` が一貫した Provider バージョンを使用することを保証する

## 2. モジュール構造

ルートモジュールは `environments/<env>/`（`dev` / `stg` / `prod` が同じ構成）に、子モジュールは `modules/<name>/`（`main.tf` / `variables.tf` / `outputs.tf` / `README.md`）に置く。環境固有の値は `terraform.tfvars` に書く。

| ファイル | 内容 | 備考 |
|----------|------|------|
| `main.tf` | リソース定義、モジュール呼び出し | 200行を超えたらリソース種別で分割 |
| `variables.tf` | すべての `variable` ブロック | description 必須 |
| `outputs.tf` | すべての `output` ブロック | description 必須 |
| `providers.tf` | `terraform` ブロック、`provider` ブロック | ルートモジュールのみ |
| `backend.tf` | `backend` 設定 | ルートモジュールのみ |
| `locals.tf` | `locals` ブロック | 共通の計算値・マッピング |
| `data.tf` | すべての `data` ソース | 外部参照をまとめる |
| `versions.tf` | `required_providers` のみ（子モジュール用） | 子モジュールで使用 |

子モジュールは、明確なインターフェース（`description`・`type` を持ち、必要に応じて `validation` を持つ変数と、`description` を持つ出力）を持たせる。

## 3. 命名規約

| 対象 | 規約 | 例 |
|------|------|-----|
| リソース名（HCL 内部） | `snake_case` | `azurerm_resource_group.main` |
| 変数名 | `snake_case` | `var.resource_group_name` |
| ローカル値 | `snake_case` | `local.common_tags` |
| 出力値 | `snake_case` | `output.vnet_id` |
| モジュール名 | `snake_case` | `module.networking` |
| ファイル名 | `snake_case` + `.tf` | `network_security_group.tf` |

| 項目 | ルール |
|------|--------|
| リソースの論理名 | 意味のある名前にする（`main`、`networking`、`hub`、`app`、`db`）。連番（`rg1`）やリソース種別の繰り返し（`azurerm_virtual_network.vnet`）は不可 |
| `this` | 子モジュール内で単一リソースの場合に限り使用してよい。ルートモジュールでは使わない |
| 変数名 | 明確で一貫した名前にする（`resource_group_name`、`location`、`enable_diagnostics`、`sku_name`）。省略しすぎ（`rg`、`loc`）、意味の分からない名前（`flag1`）は不可。PascalCase（`RGName`）は禁止 |

## 4. 変数と出力

| 項目 | ルール |
|------|--------|
| `description` | 必須 |
| `type` | 必須 |
| `validation` | 推奨。取りうる値（`contains([...])`）や範囲を検証する |
| `default` | デフォルト値がある場合のみ書く |
| `sensitive` | パスワード、API キーなどの変数には `sensitive = true` を設定する（例では、管理者パスワードに 16 文字以上の検証も付けている） |
| 出力の粒度 | 必要な属性だけを出力する（`id`、`name` など）。リソース全体を出力しない（不要な情報が漏洩する可能性がある） |
| 機密の出力 | 接続文字列などの出力には `sensitive = true` を設定する |

## 5. ベストプラクティス

| 項目 | ルール |
|------|--------|
| `for_each` | リストやマップの反復には `for_each` を使う。キーで管理されるため、安全に追加・削除できる |
| `count` | リソースの有無を切り替える場合（`condition ? 1 : 0`）にのみ使用する。インデックスで管理されるため、順序の変更でリソースが再作成される |
| データソース | 既存リソースの参照にはデータソース（`azurerm_client_config`、`azurerm_subscription` など）を使う。サブスクリプション ID やプリンシパル ID をハードコードしない |
| `depends_on` | 暗黙的依存で解決できない場合のみ使用する。属性参照で依存が表せるときは書かない（冗長） |
| `prevent_destroy` | 本番環境のリソース（Key Vault など）には `lifecycle { prevent_destroy = true }` を設定する |
| `ignore_changes` | 外部プロセスが更新する属性（タグなど）に限って指定する |
| ローカル値 | 共通タグ（`Environment`、`Project`、`ManagedBy = "terraform"`、`Owner`）、命名規約に基づく名前のプレフィックス（`"${var.org}-${var.environment}-${var.region_code}"`）、条件分岐（`is_production`）、サブネット CIDR の計算（`cidrsubnet`）は `locals` にまとめる |

## 6. コードフォーマットと静的解析

すべてのコードは `terraform fmt` でフォーマットする。CI/CD で `terraform fmt -check` を実行する。

| 場面 | コマンド |
|------|---------|
| ローカル開発 | `terraform fmt -recursive` |
| CI/CD チェック | `terraform fmt -check -recursive -diff` |
| 構文チェック | `terraform init -backend=false` のあと `terraform validate` |

| ツール | 用途 | 推奨 |
|--------|------|------|
| `tflint` | Terraform 固有のリント | 必須 |
| `tfsec` / `trivy` | セキュリティスキャン | 必須 |
| `checkov` | コンプライアンスチェック | 推奨 |
| `terraform-docs` | ドキュメント自動生成 | 推奨 |
| `infracost` | コスト見積もり | 推奨 |

## 7. State 管理の基本

- ローカル State の使用は禁止する。Azure Storage Backend を使用する
- バックエンドの認証は `use_azuread_auth = true` とし、`key` は `<環境>/<レイヤー>.tfstate`（例: `dev/networking.tfstate`）の形にする
- Azure Storage Backend は Blob Lease によるロックを自動で行う。手動ロック解除が必要な場合は `terraform force-unlock` を使用する（要慎重）

---

## チェックリスト

### コード作成時
- [ ] `required_version` と `required_providers` にバージョン制約を設定したか
- [ ] `.terraform.lock.hcl` をリポジトリにコミットしているか
- [ ] すべての `variable` に `description` と `type` を設定したか
- [ ] 入力値のバリデーション（`validation` ブロック）を追加したか
- [ ] `snake_case` で命名しているか
- [ ] `count` ではなく `for_each` を使用しているか（リスト反復の場合）
- [ ] ハードコードされた ID・値がないか
- [ ] `sensitive` 変数に `sensitive = true` を設定したか

### レビュー時
- [ ] `terraform fmt` が適用されているか
- [ ] `terraform validate` がパスするか
- [ ] `tflint` / `tfsec` の指摘事項を対応したか
- [ ] 不要な `depends_on` がないか
- [ ] 本番リソースに `prevent_destroy` が設定されているか
- [ ] 出力値に不要な情報が含まれていないか
- [ ] ローカル State を使用していないか

### CI/CD パイプライン
- [ ] `terraform fmt -check` を実行しているか
- [ ] `terraform validate` を実行しているか
- [ ] `tflint` を実行しているか
- [ ] セキュリティスキャン（tfsec / trivy）を実行しているか
- [ ] `terraform plan` の出力をレビューしているか
- [ ] `terraform apply` は承認後にのみ実行されるか
