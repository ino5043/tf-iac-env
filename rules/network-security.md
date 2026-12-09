# ネットワークセキュリティ規約

Azure ネットワーク設計とセキュリティの必須ルール。VNet 設計、NSG、Private Endpoint、WAF に適用する。

実装例（Hub-Spoke の構成図、VNet / サブネット / Peering、NSG ルール、Private Endpoint と Private DNS Zone、WAF ポリシー、DDoS Protection、NSG フローログ、トラフィックフローの図）は `~/.claude/skills/iac-network-security/examples.md` にある。ネットワークや NSG、Private Endpoint、WAF を実装・レビューするときに読む。

---

## 1. VNet 設計

### 1.1 Hub-Spoke トポロジ

Hub VNet（`10.0.0.0/16`）に共通基盤（Azure Firewall `10.0.1.0/26`、VPN Gateway `10.0.2.0/27`、Bastion `10.0.3.0/26`。Application Gateway は `10.0.4.0/24`）を置き、環境ごとの Spoke VNet（アプリ、DB、Private Endpoint のサブネットを持つ）を Hub と Peering で接続する。

### 1.2 アドレス空間設計

| VNet | CIDR | 用途 |
|------|------|------|
| Hub | `10.0.0.0/16` | 共通基盤（FW, GW, Bastion） |
| Spoke Dev | `10.1.0.0/16` | 開発環境 |
| Spoke Stg | `10.2.0.0/16` | ステージング環境 |
| Spoke Prod | `10.3.0.0/16` | 本番環境 |
| オンプレミス | `172.16.0.0/12` | VPN/ExpressRoute 接続先 |

**原則**:
- アドレス空間の重複を絶対に避ける
- 将来の拡張を見据えて十分な空間を確保する（`/16` 推奨）
- サブネットは最小 `/27`（32 IP、Azure 予約 5 IP を考慮）

### 1.3 サブネット設計

| サブネット | CIDR サイズ | 用途 | 備考 |
|-----------|-----------|------|------|
| `AzureFirewallSubnet` | `/26` | Azure Firewall | 最小 `/26` 必須 |
| `GatewaySubnet` | `/27` | VPN/ER Gateway | 最小 `/27` 推奨 |
| `AzureBastionSubnet` | `/26` | Bastion | 最小 `/26` 必須 |
| `snet-app` | `/24` | アプリケーション | 251 ホスト |
| `snet-db` | `/24` | データベース | 251 ホスト |
| `snet-pe` | `/24` | Private Endpoint | 251 ホスト |
| `snet-aks` | `/21` | AKS ノードプール | 2043 ホスト |
| `snet-agw` | `/24` | Application Gateway | 251 ホスト |

### 1.4 VNet Peering

Peering は双方向に設定する。

| 方向 | 名前 | 設定 |
|------|------|------|
| Hub → Spoke | `peer-hub-to-<spoke>` | `allow_forwarded_traffic`、`allow_gateway_transit`、`allow_virtual_network_access` を `true` |
| Spoke → Hub | `peer-<spoke>-to-hub` | `allow_forwarded_traffic`、`use_remote_gateways`、`allow_virtual_network_access` を `true` |

## 2. NSG（ネットワークセキュリティグループ）

### 2.1 基本原則

- **Deny-by-Default**: 明示的に許可しないトラフィックはすべて拒否
- **Least Privilege**: 必要最小限のポート・プロトコル・送信元のみ許可
- **Service Tag の活用**: IP アドレスの直接指定を避ける

### 2.2 標準 NSG ルール構成

アプリケーションサブネット用 NSG の標準構成:

| 優先度 | ルール | 内容 |
|-------|--------|------|
| 100 | `AllowHTTPSFromAGW` | Application Gateway のサブネットからの TCP 443 だけを許可する |
| 110 | `AllowAzureLoadBalancerHealthProbe` | `AzureLoadBalancer` からのヘルスプローブを許可する |
| 4096 | `DenyAllInbound` | 明示的にすべてのインバウンドを拒否する（ログ記録用） |

### 2.3 NSG ルールの優先度割り当て

| 優先度範囲 | 用途 |
|-----------|------|
| 100-199 | アプリケーション固有の許可ルール |
| 200-299 | 管理アクセス（Bastion, JumpBox） |
| 300-399 | Azure サービス連携 |
| 400-499 | モニタリング・診断 |
| 4096 | 明示的 Deny All（ログ記録用） |

### 2.4 Service Tag 一覧（頻出）

| Service Tag | 説明 |
|-------------|------|
| `Internet` | インターネット全体 |
| `VirtualNetwork` | VNet 内 + Peering 先 |
| `AzureLoadBalancer` | Azure Load Balancer ヘルスプローブ |
| `AzureCloud` | Azure データセンター全体 |
| `AzureCloud.JapanEast` | 東日本リージョンの Azure IP |
| `Storage.JapanEast` | 東日本の Azure Storage |
| `Sql.JapanEast` | 東日本の Azure SQL |
| `AzureKeyVault` | Key Vault サービス |
| `AzureMonitor` | Azure Monitor サービス |
| `AzureActiveDirectory` | Entra ID サービス |

### 2.5 禁止事項（アンチパターン）

| 禁止 | 内容 |
|------|------|
| すべてのポートの開放 | 送信元 `*`・宛先ポート `*` の Allow ルール（全世界から許可）を作らない |
| RDP / SSH のインターネット公開 | RDP（3389）・SSH（22）を `Internet` から許可しない |

管理アクセス（SSH / RDP）は、Bastion のサブネット（`10.0.3.0/26`）からだけ許可する（優先度 200 番台）。

## 3. Private Endpoint

### 3.1 必須ポリシー

以下の PaaS サービスには **必ず** Private Endpoint を構成する。パブリックアクセスを無効化する。

| サービス | Private Link Sub-Resource | Private DNS Zone |
|----------|--------------------------|-----------------|
| Azure SQL | `sqlServer` | `privatelink.database.windows.net` |
| Azure Storage (Blob) | `blob` | `privatelink.blob.core.windows.net` |
| Azure Storage (Table) | `table` | `privatelink.table.core.windows.net` |
| Azure Storage (Queue) | `queue` | `privatelink.queue.core.windows.net` |
| Azure Storage (File) | `file` | `privatelink.file.core.windows.net` |
| Key Vault | `vault` | `privatelink.vaultcore.azure.net` |
| Cosmos DB | `Sql` | `privatelink.documents.azure.com` |
| Container Registry | `registry` | `privatelink.azurecr.io` |
| PostgreSQL Flexible | `postgresqlServer` | `privatelink.postgres.database.azure.com` |
| Redis Cache | `redisCache` | `privatelink.redis.cache.windows.net` |

### 3.2 構成

| 項目 | ルール |
|------|--------|
| 接続 | 自動承認（`is_manual_connection = false`）で、Private DNS Zone グループを付ける |
| Private DNS Zone | Hub VNet のリソースグループに集中管理する。Hub VNet と各 Spoke VNet にリンクし、自動登録（`registration_enabled`）は `false` |
| パブリックアクセス | 対象リソースで `public_network_access_enabled = false` にする |

## 4. WAF（Web Application Firewall）

### 4.1 WAF 配置の選択基準

| 要件 | 推奨サービス | 理由 |
|------|-------------|------|
| グローバル分散 + SSL オフロード | **Front Door + WAF** | CDN 統合、DDoS 保護 |
| リージョン内 L7 LB | **Application Gateway + WAF v2** | VNet 統合、Private Link 対応 |
| API 保護 | **API Management + WAF** | レート制限、認証統合 |

### 4.2 WAF ポリシー設定

| 項目 | 設定 |
|------|------|
| モード | 本番（`prod`）は `Prevention`、それ以外は `Detection` |
| リクエストボディ | 検査を有効にする。最大 128 KB、ファイルアップロードの上限 100 MB |
| マネージドルール | OWASP 3.2 ルールセットと Bot 保護（`Microsoft_BotManagerRuleSet` 1.0）を有効にする |
| ルールの除外 | 誤検知が多いルールのみ除外し、除外の根拠を記録する |
| レート制限 | 許可した IP 範囲以外の送信元を、1 分間に 100 リクエストを超えたらブロックする |
| Geo ブロック | 日本（`JP`）と米国（`US`）以外からのアクセスをブロックする |

## 5. DDoS Protection

| プラン | コスト | 機能 | 推奨ケース |
|--------|------|------|-----------|
| DDoS Infrastructure Protection | 無料 | L3/L4 基本保護 | 小規模環境、コスト重視 |
| DDoS Network Protection | ~$2,944/月 | L3/L4 高度保護、メトリクス、SLA | 本番環境、規制要件あり |

DDoS Protection Plan は組織で 1 つ作り、変数（`enable_ddos_protection`）で有効にしたときに Hub VNet に関連付ける。

## 6. NSG フローログと監視

NSG フローログを有効にする。

| 項目 | 設定 |
|------|------|
| バージョン | 2 |
| 保持期間 | 90 日 |
| Traffic Analytics | 有効。Log Analytics ワークスペースに送り、集計間隔は 10 分 |

## 7. ネットワークフロー設計パターン

| フロー | 経路 |
|--------|------|
| インバウンド | Internet → Front Door / Application Gateway（WAF）→ NSG（`snet-agw`、Front Door の Service Tag を許可）→ Application Gateway / Load Balancer → NSG（`snet-app`、AGW サブネットのみ許可）→ App Service / Container App / VM → Private Endpoint（`snet-pe`）→ Azure SQL / Storage / Key Vault |
| 管理アクセス | 管理者 PC → Azure Bastion（SSH/RDP over TLS）→ NSG（`snet-app` / `snet-db`、Bastion サブネットのみ許可）→ 管理対象 VM |

## チェックリスト

### VNet 設計時
- [ ] Hub-Spoke トポロジを採用しているか
- [ ] アドレス空間に重複がないか
- [ ] サブネットのサイズが用途に対して適切か（Azure 予約 5 IP を考慮）
- [ ] VNet Peering が双方向で設定されているか
- [ ] Gateway Transit / Remote Gateway が正しく設定されているか

### NSG 設定時
- [ ] Deny-by-Default 原則に従っているか
- [ ] RDP (3389) / SSH (22) がインターネットに公開されていないか
- [ ] Service Tag を使用しているか（IP ハードコードを避ける）
- [ ] ルールの優先度が規約に従っているか
- [ ] NSG フローログが有効化されているか

### Private Endpoint 設定時
- [ ] 対象 PaaS サービスに Private Endpoint を構成したか
- [ ] パブリックアクセスを無効化したか
- [ ] Private DNS Zone を Hub VNet にリンクしているか
- [ ] Spoke VNet にも DNS Zone をリンクしているか

### WAF 設定時
- [ ] 本番環境では Prevention モードになっているか
- [ ] OWASP ルールセットを有効化しているか
- [ ] ルール除外には根拠を記録しているか
- [ ] レート制限を設定しているか
- [ ] Geo ブロックを検討したか
