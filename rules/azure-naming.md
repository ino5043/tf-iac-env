# Azure リソース命名規約

Azure Cloud Adoption Framework (CAF) に準拠したリソース命名の必須ルール。すべての Azure リソースに適用する。

実装例（命名モジュールの variables / locals / outputs と使用例、ハイフン不可のリソースと VM コンピュータ名の生成、命名のアンチパターン）は `~/.claude/skills/iac-azure-naming/examples.md` にある。命名モジュールを実装・レビューするときに読む。

---

## 1. 命名パターン

```
<org>-<env>-<region>-<resource_type>-<workload>-<instance>
```

| セグメント | 説明 | 例 |
|-----------|------|-----|
| `org` | 組織コード（2-4文字） | `tf`, `contoso` |
| `env` | 環境コード | `dev`, `stg`, `prod` |
| `region` | リージョンコード | `jpe`, `jpw`, `eus2` |
| `resource_type` | リソース種別の略称 | `rg`, `vnet`, `kv` |
| `workload` | ワークロード・用途 | `app`, `shared`, `hub` |
| `instance` | インスタンス番号（省略可） | `001`, `01` |

例: `tf-prod-jpe-rg-networking-001`、`tf-prod-jpe-vnet-hub-001`、`tf-prod-jpe-kv-app-001`、`tf-prod-jpe-app-api-001`

## 2. 環境コードとリージョンコード

| 環境コード | 環境 | 用途 |
|--------|------|------|
| `dev` | 開発 | 開発者の日常作業 |
| `stg` | ステージング | リリース前の検証 |
| `prod` | 本番 | 本番稼働環境 |
| `sandbox` | サンドボックス | 実験・PoC |
| `shared` | 共有 | 全環境で共有するリソース |

| リージョンコード | Azure リージョン | 用途 |
|--------|-----------------|------|
| `jpe` | Japan East（東日本） | プライマリリージョン |
| `jpw` | Japan West（西日本） | DR リージョン |
| `eus2` | East US 2 | グローバル展開時 |
| `weu` | West Europe | ヨーロッパ展開時 |
| `sea` | Southeast Asia | アジア展開時 |
| `gbl` | Global（リージョン非依存） | Front Door, DNS Zone 等 |

## 3. リソース種別の略称

「文字」の列は使用可能文字を表す。

| 記号 | 使用可能文字 |
|------|-------------|
| A | 英数字、ハイフン、アンダースコア、ピリオド |
| B | 英数字、ハイフン |
| C | 小文字英数字、ハイフン |
| D | 英数字、ハイフン、アンダースコア |
| E | **英数字のみ**（ハイフン不可） |
| F | **小文字英数字のみ** |

| 分類 | 略称 | リソース種別 | 最大文字数 | 文字 |
|------|------|-------------|-----------|------|
| 基盤 | `rg` | Resource Group | 90 | A |
| 基盤 | `mg` | Management Group | 90 | A |
| 基盤 | `sub` | Subscription | 64 | B |
| ネットワーク | `vnet` | Virtual Network | 64 | A |
| ネットワーク | `snet` | Subnet | 80 | A |
| ネットワーク | `nsg` | Network Security Group | 80 | A |
| ネットワーク | `asg` | Application Security Group | 80 | A |
| ネットワーク | `rt` | Route Table | 80 | A |
| ネットワーク | `pip` | Public IP Address | 80 | A |
| ネットワーク | `lb` | Load Balancer | 80 | A |
| ネットワーク | `agw` | Application Gateway | 80 | A |
| ネットワーク | `fw` | Azure Firewall | 80 | A |
| ネットワーク | `vgw` | VPN Gateway | 80 | A |
| ネットワーク | `er` | ExpressRoute Circuit | 80 | A |
| ネットワーク | `bas` | Bastion Host | 80 | A |
| ネットワーク | `nic` | Network Interface | 80 | A |
| ネットワーク | `pe` | Private Endpoint | 64 | A |
| ネットワーク | `pls` | Private Link Service | 80 | A |
| ネットワーク | `dns` | Private DNS Zone | 63 | B |
| ネットワーク | `afd` | Front Door | 64 | B |
| コンピュート | `vm` | Virtual Machine | 15 (Windows), 64 (Linux) | B |
| コンピュート | `vmss` | VM Scale Set | 64 | B |
| コンピュート | `aks` | Azure Kubernetes Service | 63 | B |
| コンピュート | `ca` | Container App | 32 | C |
| コンピュート | `cae` | Container App Environment | 60 | B |
| コンピュート | `acr` | Container Registry | 50 | E |
| コンピュート | `aci` | Container Instance | 63 | C |
| コンピュート | `func` | Function App | 60 | B |
| コンピュート | `app` | App Service | 60 | B |
| コンピュート | `asp` | App Service Plan | 40 | B |
| データ | `sql` | Azure SQL Server | 63 | C |
| データ | `sqldb` | SQL Database | 128 | D |
| データ | `cosmos` | Cosmos DB Account | 44 | C |
| データ | `redis` | Azure Cache for Redis | 63 | B |
| データ | `psql` | PostgreSQL Flexible Server | 63 | C |
| データ | `mysql` | MySQL Flexible Server | 63 | C |
| データ | `st` | Storage Account | 24 | F |
| データ | `dls` | Data Lake Storage | 24 | F |
| セキュリティ・監視 | `kv` | Key Vault | 24 | B |
| セキュリティ・監視 | `id` | Managed Identity | 128 | D |
| セキュリティ・監視 | `log` | Log Analytics Workspace | 63 | B |
| セキュリティ・監視 | `appi` | Application Insights | 255 | A |
| セキュリティ・監視 | `ag` | Action Group | 12 (短縮名) | 英数字 |
| セキュリティ・監視 | `alert` | Alert Rule | 260 | D |

## 4. 特殊な命名制約

### 4.1 グローバルに一意が必要なリソース

以下のリソースは Azure 全体で一意である必要がある。

| リソース | 対策 |
|----------|------|
| Storage Account | 組織コード + ランダムサフィックス: `sttfprodapp001` |
| Key Vault | 組織コード + 環境 + 用途: `kv-tf-prod-app-001` |
| Container Registry | 組織コード + 環境: `acrtfprod001` |
| App Service | 組織コード + 環境 + 用途: `tf-prod-jpe-app-api-001` |
| SQL Server | 組織コード + 環境: `tf-prod-jpe-sql-main-001` |

### 4.2 標準フォーマットを使えないリソース

| リソース | 制約 | パターン | 例 |
|----------|------|---------|-----|
| Storage Account | 小文字英数字のみ、3-24文字 | `st<org><env><workload><instance>` | `sttfprodapp001` |
| Container Registry | 英数字のみ、5-50文字 | `acr<org><env><instance>` | `acrtfprod001` |
| Windows VM のコンピュータ名 | 最大15文字 | `<env><role><instance>`（instance は3桁ゼロ埋め） | `prodweb001` |
| Linux VM のコンピュータ名 | 最大64文字 | `<org>-<env>-<role>-<instance>` | `tf-prod-web-001` |

### 4.3 Azure が名前を強制するサブネット

| サブネット用途 | 必須名 | 備考 |
|---------------|--------|------|
| Azure Firewall | `AzureFirewallSubnet` | 名前変更不可 |
| Azure Firewall Management | `AzureFirewallManagementSubnet` | 名前変更不可 |
| VPN Gateway | `GatewaySubnet` | 名前変更不可 |
| Bastion | `AzureBastionSubnet` | 名前変更不可 |
| Route Server | `RouteServerSubnet` | 名前変更不可 |
| その他 | 命名規約に従う | `snet-app`, `snet-db` 等 |

## 5. Terraform での実装

| 項目 | ルール |
|------|--------|
| 命名モジュール | リソース名は命名モジュール（`modules/naming`）で生成し、`module.naming.names.<resource>` で参照する。リソース名をハードコードしない |
| 入力の検証 | `environment` は `validation` ブロックで `dev` / `stg` / `prod` / `sandbox` / `shared` に限定する |
| リージョンコード | Azure リージョン名（`japaneast` 等）からリージョンコード（`jpe` 等）へのマッピングを命名モジュールの `locals` に持つ |
| ハイフン不可のリソース | Storage Account と Container Registry は、標準のプレフィックスを使わず 4.2 のパターンで生成する |

## 6. 禁止する命名

| 禁止 | 例 | 理由 |
|------|-----|------|
| PascalCase、略称・環境のない名前 | `MyResourceGroup` | 規約のセグメントを持たない |
| 情報量が少なすぎる名前 | `vnet1` | 環境・用途が分からない |
| ハイフン不可のリソースにハイフンを使う | `my-storage-account` | Storage Account は小文字英数字のみ |
| 環境・組織の区別がない名前 | `keyvault` | 環境間・組織間で区別できない |

---

## チェックリスト

### リソース作成時
- [ ] 命名パターン `<org>-<env>-<region>-<resource_type>-<workload>-<instance>` に従っているか
- [ ] リソース種別の略称が正しいか（上記表参照）
- [ ] 環境コードが正しいか（dev / stg / prod）
- [ ] リージョンコードが正しいか（jpe / jpw 等）
- [ ] 文字数制限を超えていないか
- [ ] 使用可能文字の制約を満たしているか（特に Storage Account, ACR）
- [ ] グローバル一意性が必要なリソースで一意になっているか

### 命名モジュール使用時
- [ ] 命名モジュールを使用してリソース名を生成しているか
- [ ] ハードコードされたリソース名がないか
- [ ] Azure 強制名のサブネット（GatewaySubnet 等）を正しく処理しているか

### レビュー時
- [ ] 同一環境内で命名パターンが一貫しているか
- [ ] 略称が組織内で統一されているか
- [ ] 新しいリソース種別の略称がドキュメントに追加されているか
