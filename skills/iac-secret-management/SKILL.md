---
name: iac-secret-management
description: Azure Key Vault secret management examples - Key Vault with Private Endpoint and diagnostics, secret rotation and expiry notifications, App Service Key Vault references, AKS CSI Secret Store driver, GitHub Actions OIDC, random_password, .gitignore and unauthorized access alerts. Use when implementing or reviewing code that handles secrets, keys or certificates.
---

# シークレット管理 パターン

Key Vault によるシークレット・鍵・証明書の管理と、アプリケーションへの統合を実装するコード例。

常時読み込まれるルール `.claude/rules/secret-management.md` は、原則・基準・チェックリストだけを持つ。このスキルは、その原則を実装するときの具体例を提供する（TFSE-014）。

## 使い方

1. まず `.claude/rules/secret-management.md` の原則とチェックリストを確認する
2. 実装・レビューで具体例が必要になったら、同じフォルダの `examples.md` から該当する節を読む
3. アプリからシークレットを読むときは 4 節を、やってはいけない書き方は 5 節を読む

examples.md は、軽量化する前のルールの全文である。基準値や必須事項が食い違うときは、ルール `secret-management.md` を正とする。

## examples.md の内容

| 節 | 内容 |
|----|------|
| 1 | Key Vault 設計原則 |
| 2 | シークレットの種類と管理 |
| 3 | シークレットのライフサイクル |
| 4 | アプリケーション統合パターン |
| 5 | アンチパターン |
| 6 | .gitignore 設定 |
| 7 | 監査とモニタリング |
| - | チェックリスト（ルールと同じ） |
