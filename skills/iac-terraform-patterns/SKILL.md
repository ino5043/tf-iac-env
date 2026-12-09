---
name: iac-terraform-patterns
description: Terraform coding examples - version constraints, module structure, variable and output definitions, count vs for_each, data sources, depends_on, lifecycle, formatting and static analysis commands, backend settings and locals. Use when writing or reviewing Terraform code.
---

# Terraform コーディング パターン

Terraform コーディング規約を満たす書き方のコード例。GOOD / BAD の対比を含む。

常時読み込まれるルール `.claude/rules/terraform-standards.md` は、原則・基準・チェックリストだけを持つ。このスキルは、その原則を実装するときの具体例を提供する（TFSE-014）。

## 使い方

1. まず `.claude/rules/terraform-standards.md` の原則とチェックリストを確認する
2. 実装・レビューで具体例が必要になったら、同じフォルダの `examples.md` から該当する節を読む
3. count と for_each の使い分け、lifecycle の書き方は 5 節を読む

examples.md は、軽量化する前のルールの全文である。基準値や必須事項が食い違うときは、ルール `terraform-standards.md` を正とする。

## examples.md の内容

| 節 | 内容 |
|----|------|
| 1 | バージョン管理 |
| 2 | モジュール構造 |
| 3 | 命名規約 |
| 4 | 変数定義のルール |
| 5 | ベストプラクティス |
| 6 | コードフォーマット |
| 7 | State 管理の基本 |
| 8 | 出力値のルール |
| 9 | ローカル値の活用 |
| - | チェックリスト（ルールと同じ） |
