---
name: iac-azure-naming
description: Azure resource naming examples following CAF - naming pattern, environment and region codes, resource type abbreviations, special constraints, Terraform naming module and anti-patterns. Use when naming Azure resources or writing or reviewing a naming module.
---

# Azure 命名パターン

Azure Cloud Adoption Framework（CAF）に沿ったリソース命名のコード例と一覧表。

常時読み込まれるルール `.claude/rules/azure-naming.md` は、原則・基準・チェックリストだけを持つ。このスキルは、その原則を実装するときの具体例を提供する（TFSE-014）。

## 使い方

1. まず `.claude/rules/azure-naming.md` の原則とチェックリストを確認する
2. 実装・レビューで具体例が必要になったら、同じフォルダの `examples.md` から該当する節を読む
3. 命名モジュールを書くときは 6 節、ハイフンや文字数に制約のあるリソースは 5 節を読む

examples.md は、軽量化する前のルールの全文である。基準値や必須事項が食い違うときは、ルール `azure-naming.md` を正とする。

## examples.md の内容

| 節 | 内容 |
|----|------|
| 1 | 命名パターン |
| 2 | 環境コード |
| 3 | リージョンコード |
| 4 | リソース種別の略称 |
| 5 | 特殊な命名制約 |
| 6 | Terraform での命名実装 |
| 7 | 命名のアンチパターン |
| 8 | サブネット命名の追加ルール |
| - | チェックリスト（ルールと同じ） |
