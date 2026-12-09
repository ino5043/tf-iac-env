---
name: iac-identity-governance
description: Microsoft Entra ID governance examples - management group hierarchy, Conditional Access policies, PIM, App Registration, RBAC role assignments and custom roles, Managed Identity and passwordless connections, break glass accounts. Use when implementing or reviewing authentication, authorization or identity configuration.
---

# ID ガバナンス パターン

Entra ID の Conditional Access、App Registration、RBAC、Managed Identity を Terraform で実装するコード例。

常時読み込まれるルール `.claude/rules/identity-governance.md` は、原則・基準・チェックリストだけを持つ。このスキルは、その原則を実装するときの具体例を提供する（TFSE-014）。

## 使い方

1. まず `.claude/rules/identity-governance.md` の原則とチェックリストを確認する
2. 実装・レビューで具体例が必要になったら、同じフォルダの `examples.md` から該当する節を読む
3. ロール割り当てを書くときは 5 節を、アプリからのパスワードレス接続は 6 節を読む

examples.md は、軽量化する前のルールの全文である。基準値や必須事項が食い違うときは、ルール `identity-governance.md` を正とする。

## examples.md の内容

| 節 | 内容 |
|----|------|
| 1 | Entra ID アーキテクチャ |
| 2 | Conditional Access（条件付きアクセス） |
| 3 | PIM（Privileged Identity Management） |
| 4 | App Registration（アプリ登録） |
| 5 | RBAC（ロールベースアクセス制御） |
| 6 | Managed Identity |
| 7 | Break Glass アカウント |
| - | チェックリスト（ルールと同じ） |
