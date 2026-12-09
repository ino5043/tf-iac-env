---
name: iac-compliance-baseline
description: Azure compliance implementation examples - CIS Benchmark controls in Terraform (Storage, SQL, Key Vault), Policy Initiative assignment, custom deny policies, Defender for Cloud plans, Activity Log and diagnostic settings, Log Analytics retention and compliance CLI. Use when implementing or reviewing security baselines, Azure Policy or audit logging.
---

# コンプライアンスベースライン パターン

CIS Benchmark、Azure Policy、Defender for Cloud、監査ログを Terraform で実装するコード例。

常時読み込まれるルール `.claude/rules/compliance-baseline.md` は、原則・基準・チェックリストだけを持つ。このスキルは、その原則を実装するときの具体例を提供する（TFSE-014）。

## 使い方

1. まず `.claude/rules/compliance-baseline.md` の原則とチェックリストを確認する
2. 実装・レビューで具体例が必要になったら、同じフォルダの `examples.md` から該当する節を読む
3. ポリシーは Audit モードで割り当ててから Deny に切り替える。2 節のコード例もその前提で読む

examples.md は、軽量化する前のルールの全文である。基準値や必須事項が食い違うときは、ルール `compliance-baseline.md` を正とする。

## examples.md の内容

| 節 | 内容 |
|----|------|
| 1 | CIS Microsoft Azure Foundations Benchmark |
| 2 | Azure Policy |
| 3 | Microsoft Defender for Cloud |
| 4 | Intune コンプライアンス |
| 5 | 規制マッピング |
| 6 | 監査ログ |
| 7 | コンプライアンスレポート |
| - | チェックリスト（ルールと同じ） |
