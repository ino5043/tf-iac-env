---
name: iac-tagging-policy
description: Azure tagging examples - required tags via locals, variable validation, Azure Policy for required tags (deny), inheritance from resource groups and value validation, cost center budgets, ExpiryDate and CreatedDate handling. Use when applying tags or writing or reviewing tag policies.
---

# タグ付けポリシー パターン

必須タグの適用、タグ値の検証、Azure Policy によるタグの強制を Terraform で実装するコード例。

常時読み込まれるルール `.claude/rules/tagging-policy.md` は、原則・基準・チェックリストだけを持つ。このスキルは、その原則を実装するときの具体例を提供する（TFSE-014）。

## 使い方

1. まず `.claude/rules/tagging-policy.md` の原則とチェックリストを確認する
2. 実装・レビューで具体例が必要になったら、同じフォルダの `examples.md` から該当する節を読む
3. タグを強制するポリシーを書くときは 4 節を読む

examples.md は、軽量化する前のルールの全文である。基準値や必須事項が食い違うときは、ルール `tagging-policy.md` を正とする。

## examples.md の内容

| 節 | 内容 |
|----|------|
| 1 | 必須タグ |
| 2 | タグ値の標準化 |
| 3 | Terraform 実装 |
| 4 | Azure Policy によるタグ強制 |
| 5 | コスト配賦 |
| 6 | タグのライフサイクル管理 |
| 7 | タグ対象外のリソース |
| - | チェックリスト（ルールと同じ） |
