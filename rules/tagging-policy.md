# タグ付けポリシー規約

Azure リソースのタグ管理に関する必須ルール。コスト管理、運用管理、コンプライアンスの基盤となるタグ戦略を定義する。

実装例（`default_tags` と `locals` によるタグ適用、変数のバリデーション、Azure Policy による必須タグの Deny・継承・値の検証、コストセンター別の予算アラート、`ExpiryDate` / `CreatedDate` の扱い）は `~/.claude/skills/iac-tagging-policy/examples.md` にある。タグの適用やタグポリシーを実装・レビューするときに読む。

---

## 1. 必須タグ

すべての Azure リソースに以下のタグを付与する。タグが欠落している場合、Azure Policy で拒否する。

| タグキー | 説明 | 値の例 | 形式 |
|---------|------|--------|------|
| `Environment` | デプロイ環境 | `dev`, `stg`, `prod`, `sandbox` | Enum（小文字） |
| `CostCenter` | コストセンター/予算コード | `CC-1001`, `CC-2003` | `CC-NNNN` |
| `Owner` | 責任者のメールアドレス | `tanaka@example.com` | メールアドレス |
| `Project` | プロジェクト名 | `customer-portal`, `data-platform` | 小文字、ハイフン区切り |
| `ManagedBy` | 管理方法 | `terraform`, `bicep`, `manual` | Enum（小文字） |
| `CreatedDate` | 作成日 | `2026-03-11` | ISO 8601 日付 |

## 2. 推奨タグ

必須ではないが、運用管理に有用なタグ。

| タグキー | 説明 | 値の例 | 形式 |
|---------|------|--------|------|
| `ExpiryDate` | リソースの有効期限 | `2026-12-31` | ISO 8601 日付 |
| `DataClassification` | データ分類 | `public`, `internal`, `confidential`, `restricted` | Enum |
| `Compliance` | 適用される規制 | `iso27001`, `soc2`, `hipaa` | Enum |
| `Application` | アプリケーション名 | `web-api`, `batch-processor` | 小文字、ハイフン区切り |
| `Team` | 担当チーム名 | `platform-team`, `app-team` | 小文字、ハイフン区切り |
| `Criticality` | ビジネス重要度 | `high`, `medium`, `low` | Enum |
| `SLA` | SLA ティア | `99.99`, `99.9`, `99` | 数値 |

## 3. タグ値の標準化

| ルール | 説明 | 例 |
|--------|------|-----|
| 小文字統一 | タグ値はすべて小文字 | `prod`（`Prod` や `PROD` は不可） |
| スペース不使用 | ハイフンで区切る。タグキーにもスペースを入れない | `data-platform`（`data platform` は不可） |
| Enum 値の固定 | 定義済みの値のみ使用 | `Environment` は `dev/stg/prod/sandbox` のみ |
| 日付フォーマット | ISO 8601 | `2026-03-11`（`2026/03/11` は不可） |
| メールアドレス | 組織ドメイン | `tanaka@example.com` |

`Environment` タグの Enum 定義:

| 値 | 環境 | 用途 |
|----|------|------|
| `dev` | 開発 | 開発者の日常作業環境 |
| `stg` | ステージング | リリース前の検証環境 |
| `prod` | 本番 | エンドユーザーが使用する環境 |
| `sandbox` | サンドボックス | 実験・PoC 用の一時環境 |
| `shared` | 共有 | 全環境で共有するリソース |
| `dr` | 災害復旧 | DR サイトのリソース |

## 4. Terraform での実装

| 項目 | ルール |
|------|--------|
| 共通タグ | `default_tags`（provider）または `locals` の `common_tags` で必須タグを一括して定義する。Terraform で管理するリソースの `ManagedBy` は `terraform` とする |
| リソース固有タグ | `merge(local.common_tags, {...})` で共通タグとマージする |
| タグなしの禁止 | `tags` を設定しないリソースを作らない |
| `environment` の検証 | `validation` ブロックで `dev` / `stg` / `prod` / `sandbox` / `shared` / `dr` に限定する |
| `cost_center` の検証 | `^CC-[0-9]{4}$` |
| `owner` の検証 | 有効なメールアドレス（`^[a-z0-9._%+-]+@[a-z0-9.-]+\.[a-z]{2,}$`） |
| `project_name` の検証 | 小文字英数字とハイフンのみ（`^[a-z0-9-]+$`） |
| `CreatedDate` | 初回設定後は変更しない。値は変数で管理し、`lifecycle` の `ignore_changes = [tags["CreatedDate"]]` を設定する |
| `ExpiryDate` | Sandbox などの一時リソースに有効期限を設定する（例では作成の 30 日後）。期限切れリソースを自動削除する Azure Automation の Runbook と連携する |

## 5. Azure Policy によるタグ強制

| ポリシー | effect | 内容 |
|---------|--------|------|
| 必須タグの強制 | `deny` | 必須タグが欠落したリソースの作成を拒否する。タグごとにポリシーを割り当てる（例の割り当て対象は `Environment` / `CostCenter` / `Owner` / `Project` / `ManagedBy`） |
| リソースグループからのタグ継承 | `modify` | 子リソースにタグが無く、リソースグループにあるとき、その値を自動で継承する。割り当てにはマネージド ID（`SystemAssigned`）と、ポリシー定義の `roleDefinitionIds` に書いたロール（`Contributor`）が要る |
| `Environment` タグ値の検証 | `deny` | 値が `dev` / `stg` / `prod` / `sandbox` / `shared` / `dr` 以外なら拒否する |

以下のリソースタイプはタグをサポートしない。タグポリシーの除外対象として登録する。

| リソースタイプ | 備考 |
|---------------|------|
| `Microsoft.Network/virtualNetworks/subnets` | サブネットはタグ非対応 |
| `Microsoft.Network/networkSecurityGroups/securityRules` | NSG ルールはタグ非対応 |
| `Microsoft.Network/routeTables/routes` | ルートはタグ非対応 |
| `Microsoft.Authorization/roleAssignments` | ロール割り当てはタグ非対応 |
| `Microsoft.Authorization/policyAssignments` | ポリシー割り当てはタグ非対応 |

## 6. コスト配賦

Azure Cost Management で以下のタグをディメンションとして使用する。

| タグ | コスト分析の用途 |
|------|----------------|
| `CostCenter` | 部門別コスト配賦 |
| `Project` | プロジェクト別コスト追跡 |
| `Environment` | 環境別コスト比較（dev vs prod） |
| `Application` | アプリケーション別コスト |
| `Team` | チーム別コスト |
| `Owner` | 責任者別コスト（説明責任） |

コストセンター別の予算（月次）を `CostCenter` タグのフィルタで作り、実績が 80% と 100% に達したときに通知する。

---

## チェックリスト

### リソース作成時
- [ ] 必須タグ（Environment, CostCenter, Owner, Project, ManagedBy, CreatedDate）を設定したか
- [ ] タグ値が標準化されたフォーマットに従っているか（小文字、ハイフン区切り）
- [ ] `Environment` タグが許可された値（dev/stg/prod/sandbox/shared/dr）か
- [ ] `CostCenter` が `CC-NNNN` 形式か
- [ ] `Owner` が有効なメールアドレスか
- [ ] `ManagedBy` が `terraform` に設定されているか

### Terraform 設定時
- [ ] `default_tags` または `locals` で共通タグを定義しているか
- [ ] リソース固有タグは `merge()` で共通タグとマージしているか
- [ ] 変数のバリデーション（`validation` ブロック）を設定したか
- [ ] `CreatedDate` に `ignore_changes` を設定したか

### Azure Policy 設定時
- [ ] 必須タグの Deny ポリシーを割り当てたか
- [ ] タグ継承ポリシー（リソースグループ → 子リソース）を設定したか
- [ ] Environment タグ値のバリデーションポリシーを設定したか
- [ ] タグ非対応リソースを除外設定したか

### コスト管理時
- [ ] CostCenter タグでコスト配賦が正しく行われているか
- [ ] Project タグでプロジェクト別コストが追跡できるか
- [ ] コストセンター別の予算アラートを設定したか
