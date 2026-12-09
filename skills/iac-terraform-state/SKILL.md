---
name: iac-terraform-state
description: Terraform state management examples - azurerm backend settings, state storage bootstrap (Storage Account, locks, RBAC), state splitting by layer, terraform_remote_state, workspaces, import and moved blocks, state recovery commands and GitHub Actions plan/apply pipelines. Use when setting up backends, splitting state or operating on state.
---

# Terraform State 管理 パターン

Terraform State の保管・分割・運用を、Terraform・CLI・GitHub Actions で実装するコード例。

常時読み込まれるルール `.claude/rules/state-management.md` は、原則・基準・チェックリストだけを持つ。このスキルは、その原則を実装するときの具体例を提供する（TFSE-014）。

## 使い方

1. まず `.claude/rules/state-management.md` の原則とチェックリストを確認する
2. 実装・レビューで具体例が必要になったら、同じフォルダの `examples.md` から該当する節を読む
3. State を操作するコマンド（import、mv、rm）は 5 節を、壊れた State の復旧は 6 節を読む

examples.md は、軽量化する前のルールの全文である。基準値や必須事項が食い違うときは、ルール `state-management.md` を正とする。

## examples.md の内容

| 節 | 内容 |
|----|------|
| 1 | State 基礎 |
| 2 | State バックエンド基盤の構築 |
| 3 | State 分割戦略 |
| 4 | Workspace 戦略 |
| 5 | State 操作 |
| 6 | 災害復旧 |
| 7 | CI/CD 統合 |
| - | チェックリスト（ルールと同じ） |
