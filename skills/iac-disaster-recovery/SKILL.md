---
name: iac-disaster-recovery
description: Azure disaster recovery examples - DR pattern diagrams, SQL Failover Group, geo-redundant storage, Front Door failover, Azure Backup and long-term retention, failover runbook, Chaos Studio experiments and DR tfvars. Use when designing or implementing DR, backups or failover procedures.
---

# 災害復旧（DR）パターン

DR パターンの構成図と、フェイルオーバー・バックアップ・復旧を Terraform と CLI で実装するコード例。

常時読み込まれるルール `.claude/rules/disaster-recovery.md` は、原則・基準・チェックリストだけを持つ。このスキルは、その原則を実装するときの具体例を提供する（TFSE-014）。

## 使い方

1. まず `.claude/rules/disaster-recovery.md` の原則とチェックリストを確認する
2. 実装・レビューで具体例が必要になったら、同じフォルダの `examples.md` から該当する節を読む
3. フェイルオーバー手順書を書くときは 5 節の Runbook を、DR リージョンへの再構築は 6 節を読む

examples.md は、軽量化する前のルールの全文である。基準値や必須事項が食い違うときは、ルール `disaster-recovery.md` を正とする。

## examples.md の内容

| 節 | 内容 |
|----|------|
| 1 | DR 設計パターン |
| 2 | RTO/RPO の設定 |
| 3 | Azure サービスの DR 実装 |
| 4 | バックアップ戦略 |
| 5 | フェイルオーバーテスト |
| 6 | インフラストラクチャの復旧 |
| 7 | 監視とアラート |
| - | チェックリスト（ルールと同じ） |
