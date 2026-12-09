---
name: iac-cost-governance
description: Azure cost governance examples - budget alerts, environment-based SKU selection, unused resource audit policies, storage lifecycle, VM auto-shutdown, spot instances, Infracost CI and policies, cost dashboards. Use when implementing or reviewing budgets, SKU choices or cost checks in CI.
---

# コストガバナンス パターン

予算アラート、リソース最適化、Infracost の CI を Terraform と GitHub Actions で実装するコード例。

常時読み込まれるルール `.claude/rules/cost-governance.md` は、原則・基準・チェックリストだけを持つ。このスキルは、その原則を実装するときの具体例を提供する（TFSE-014）。

## 使い方

1. まず `.claude/rules/cost-governance.md` の原則とチェックリストを確認する
2. 実装・レビューで具体例が必要になったら、同じフォルダの `examples.md` から該当する節を読む
3. CI に Infracost を組み込むときは 7 節を読む

examples.md は、軽量化する前のルールの全文である。基準値や必須事項が食い違うときは、ルール `cost-governance.md` を正とする。

## examples.md の内容

| 節 | 内容 |
|----|------|
| 1 | 予算アラート |
| 2 | Reserved Instances / Savings Plans |
| 3 | リソースの Right-sizing |
| 4 | 未使用リソースの検出 |
| 5 | ストレージ最適化 |
| 6 | Dev/Test コスト最適化 |
| 7 | Infracost 統合 |
| 8 | コストレビュー体制 |
| - | チェックリスト（ルールと同じ） |
