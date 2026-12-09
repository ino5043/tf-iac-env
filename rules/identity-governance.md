# ID ガバナンス・アクセス管理規約

Microsoft Entra ID (Azure AD) による認証・認可・ガバナンスの必須ルール。Conditional Access、PIM、RBAC、Managed Identity に適用する。

実装例（管理グループ階層の図、Conditional Access ポリシー、App Registration、RBAC のロール割り当てとカスタムロール、Managed Identity とパスワードレス接続）は `~/.claude/skills/iac-identity-governance/examples.md` にある。Entra ID、RBAC、Managed Identity を実装・レビューするときに読む。

---

## 1. Entra ID アーキテクチャ

| 原則 | 説明 |
|------|------|
| シングルテナント | 1 組織 = 1 テナントを基本とする |
| 管理グループ階層 | Root → Organization → Platform / Landing Zones → 環境別 |
| 特権アクセスの分離 | 管理者アカウントと日常業務アカウントを分離する |
| ゼロトラスト | 「常に検証、決して信頼しない」を基本方針とする |

Root Management Group の下の構成:

| 管理グループ | 配下 |
|-------------|------|
| Platform | Identity（Entra ID, DNS）、Management（Log Analytics, Automation）、Connectivity（Hub VNet, Firewall, VPN） |
| Landing Zones | Production、Staging、Development（それぞれにサブスクリプションを置く） |
| Sandbox | サンドボックス用のサブスクリプション |
| Decommissioned | 廃止予定のサブスクリプション |

## 2. Conditional Access（条件付きアクセス）

すべてのテナントで以下の Conditional Access ポリシーを構成する。

| ポリシー名 | 対象 | 条件 | 制御 |
|-----------|------|------|------|
| CA-001: MFA 必須（全ユーザー） | 全ユーザー | すべてのクラウドアプリ | MFA 必須 |
| CA-002: 管理者 MFA 強制 | 管理者ロール | すべてのアプリ | MFA 必須 + 準拠デバイス |
| CA-003: レガシー認証ブロック | 全ユーザー | レガシー認証クライアント | ブロック |
| CA-004: リスクベースサインイン | 全ユーザー | サインインリスク Medium 以上 | MFA 必須 |
| CA-005: デバイスコンプライアンス | 全ユーザー | 社内アプリ | 準拠デバイス必須 |
| CA-006: 場所ベース制限 | 全ユーザー | 信頼できない場所 | MFA 必須 |
| CA-007: ゲストアクセス制限 | ゲストユーザー | すべてのアプリ | MFA 必須 + 利用規約同意 |

全ユーザーを対象にするポリシー（CA-001）からは、Break Glass アカウントを除外する。CA-005 は、除外グループ（`ca_exclusion_group`）のメンバーと Linux プラットフォームを対象から外す。

Conditional Access の「準拠デバイス」要件は Intune のコンプライアンスポリシーと連動する。

| Intune コンプライアンス項目 | Windows | iOS/Android |
|---------------------------|---------|-------------|
| OS 最小バージョン | Windows 11 23H2 以上 | iOS 17+ / Android 14+ |
| BitLocker / デバイス暗号化 | 必須 | 必須 |
| ウイルス対策 | Microsoft Defender 必須 | - |
| ファイアウォール | 有効 | - |
| パスコード / PIN | 6桁以上 | 6桁以上 |
| 脱獄 / Root 検出 | - | ブロック |
| Microsoft Defender リスクスコア | Medium 以下 | Medium 以下 |

## 3. PIM（Privileged Identity Management）

- **Just-In-Time (JIT)**: 特権ロールは常時有効にしない。必要時にアクティベーションする
- **最小特権**: 必要最小限のロールのみ割り当てる
- **承認ワークフロー**: 高特権ロールのアクティベーションには承認を必須とする
- **定期レビュー**: アクセスレビューで不要な権限を定期的に棚卸しする

| ロール | 最大有効期間 | 承認要否 | MFA 要否 | 理由必須 |
|--------|-----------|---------|---------|---------|
| Global Administrator | 1 時間 | 必須 | 必須 | 必須 |
| Privileged Role Administrator | 2 時間 | 必須 | 必須 | 必須 |
| Security Administrator | 4 時間 | 必須 | 必須 | 必須 |
| Subscription Owner | 4 時間 | 必須 | 必須 | 必須 |
| Subscription Contributor | 8 時間 | 不要 | 必須 | 必須 |
| User Administrator | 4 時間 | 必須 | 必須 | 必須 |

| アクセスレビューの項目 | 設定値 |
|------|--------|
| レビュー頻度 | 四半期に 1 回 |
| レビュアー | ロールの管理者またはマネージャー |
| 期間 | 14 日間 |
| 無応答時の動作 | アクセスを削除 |
| 推奨事項の表示 | 有効（非アクティブユーザーを推奨削除） |

## 4. App Registration（アプリ登録）

| 原則 | 説明 |
|------|------|
| 最小権限の API パーミッション | 必要な Microsoft Graph 権限のみ要求する |
| 証明書認証優先 | クライアントシークレットより証明書を優先する |
| シークレットの有効期限 | 最大 6 ヶ月（証明書は 12 ヶ月） |
| マルチテナント設計 | 必要な場合のみ。デフォルトはシングルテナント（`sign_in_audience = "AzureADMyOrg"`） |
| オーナーの設定 | 最低 2 名のオーナーを設定する |
| 暗黙フロー | 無効にする（`access_token_issuance_enabled` と `id_token_issuance_enabled` を `false`） |
| Service Principal | `app_role_assignment_required = true`（明示的な割り当てを必要とする） |
| アクセストークン | v2 を使う（`requested_access_token_version = 2`） |

有効期限の長いクライアントシークレット（例: 終了日が数年先）は作らない。

## 5. RBAC（ロールベースアクセス制御）

スコープは Management Group → Subscription → Resource Group → Resource の順に狭くなり、ロール割り当ては下位に継承される。

**原則**: **最も狭いスコープ**でロールを割り当てる。

| ロール | 用途 | 推奨スコープ |
|--------|------|-------------|
| Owner | フルアクセス + RBAC 管理 | 管理グループ（PIM 経由のみ） |
| Contributor | リソース作成・管理（RBAC 管理除く） | サブスクリプション |
| Reader | 読み取り専用 | サブスクリプション or リソースグループ |
| Key Vault Secrets Officer | Key Vault シークレット管理 | Key Vault リソース |
| Key Vault Secrets User | Key Vault シークレット読み取り | Key Vault リソース |
| Storage Blob Data Contributor | Blob データ読み書き | Storage Account |
| Storage Blob Data Reader | Blob データ読み取り | Storage Account |
| AcrPush | コンテナイメージ Push | Container Registry |
| AcrPull | コンテナイメージ Pull | Container Registry |
| Azure Kubernetes Service RBAC Writer | AKS RBAC 書き込み | AKS クラスター |

| 項目 | ルール |
|------|--------|
| 割り当て先 | 個人に直接割り当てず、グループ経由で割り当てる |
| 禁止 | サブスクリプション全体に対する Owner を個人に割り当てない（スコープが広すぎ、権限が強すぎる） |
| カスタムロール | Built-in ロールが要件を満たさない場合のみ作成する。`actions` は必要最小限にする |

## 6. Managed Identity

| 項目 | System-assigned | User-assigned |
|------|----------------|---------------|
| ライフサイクル | リソースと同じ | 独立管理 |
| 共有 | 不可（1:1） | 複数リソースで共有可 |
| 用途 | 単一リソース専用 | 複数リソース共通権限 |
| 管理の容易さ | 簡単（自動作成/削除） | やや複雑（明示的に管理） |
| **推奨ケース** | 単一 App Service, Function App | AKS Pod, 複数サービス共通 |

Managed Identity には、対象リソースのスコープで必要なロールだけを割り当てる（Key Vault は `Key Vault Secrets User`、Storage は `Storage Blob Data Contributor` など）。

接続文字列にパスワードを埋め込まない。SQL は Managed Identity で接続する（`Authentication=Active Directory Default`）。

## 7. Break Glass アカウント

| 項目 | 設定 |
|------|------|
| アカウント数 | 2 つ（冗長化） |
| MFA | FIDO2 セキュリティキー（SMS/電話を避ける） |
| Conditional Access | 除外する |
| PIM | 対象外（常時有効） |
| パスワード | 無期限、最低 24 文字 |
| 監視 | サインインログを即時アラート |
| テスト | 四半期に 1 回のサインインテスト |

---

## チェックリスト

### Conditional Access 設定時
- [ ] 全ユーザー MFA 必須ポリシーを有効化したか
- [ ] レガシー認証ブロックポリシーを有効化したか
- [ ] リスクベースのポリシーを構成したか
- [ ] Break Glass アカウントを除外したか
- [ ] デバイスコンプライアンスポリシー（Intune 連携）を設定したか

### RBAC 設定時
- [ ] 最も狭いスコープでロールを割り当てているか
- [ ] 個人ではなくグループに割り当てているか
- [ ] Built-in ロールで要件を満たせないか確認したか（カスタムロール作成前）
- [ ] Owner ロールは PIM 経由のみで使用しているか

### Managed Identity 設定時
- [ ] パスワード/シークレットの代わりに Managed Identity を使用しているか
- [ ] 複数リソース共通の場合は User-assigned を使用しているか
- [ ] 必要最小限のロールのみ割り当てているか
- [ ] 接続文字列にパスワードが含まれていないか

### App Registration 設定時
- [ ] 最小権限の API パーミッションのみ要求しているか
- [ ] シークレットではなく証明書認証を使用しているか
- [ ] シークレットの有効期限が 6 ヶ月以内か
- [ ] オーナーが最低 2 名設定されているか
- [ ] 暗黙フロー（Implicit Grant）を無効化しているか
