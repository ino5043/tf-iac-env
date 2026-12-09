# CLAUDE.md — tf-iac-env

## Project Overview

IaC/クラウドインフラ開発向けの Claude Code 標準環境パッケージ。
tf-standard-env（共通コア）の上に、Terraform/Bicep/Azure 固有のエージェント・ルール・スキル・コマンドを追加する。

## Prerequisites

- tf-standard-env >= 2.0.0 がインストール済みであること

## Install

```bash
# 共通コアが未インストールの場合
cd ../10_tf-standard-env && npm run install:env

# IaC パッケージをインストール（agents / commands / skills を ~/.claude/ に配置）
npm run install:env

# プロジェクトに CLAUDE.md を初期化し、ルールを <project>/.claude/rules/ に配置
npm run install:env -- --project /path/to/iac-project
```

> **ルールはプロジェクト単位で配布します**（TFSE-009）。
> `npm run install:env` だけでは領域ルールは読み込まれません。対象プロジェクトごとに `--project` を実行してください。
> 旧方式で `~/.claude/rules/` に入った領域ルールは、`npm run install:env` 実行時に自動で削除されます。

インストーラは、配布したファイルを `~/.claude/.tfse/tf-iac-env.json` に記録します（TFSE-013）。

- このパッケージが配らなくなったファイルは、次のインストールで `~/.claude/` からも削除されます。自分で編集したファイルは削除されず、警告が表示されます。
- `npm run install:env -- --uninstall` は、記録に載っているファイルだけを削除します。共通コアやほかのパッケージのファイルは残ります。`--dry-run` を付けると、削除されるファイルの確認だけを行います。
- `scripts/lib/` の 2 ファイルは、tf-standard-env の同名ファイルのコピーです。直すときは tf-standard-env 側を直してからコピーし直します。
- インストーラのテストは `npm test` で実行します。一時フォルダを使うので、実際の `~/.claude/` は変更しません。

## Components

| カテゴリ | 数 | 内容 |
|---------|---|------|
| Agents | 5 | iac-architect, security-hardener, cost-optimizer, compliance-auditor, deployment-orchestrator |
| Rules | 10 | terraform-standards, azure-naming, network-security, identity-governance, secret-management, state-management, tagging-policy, disaster-recovery, cost-governance, compliance-baseline |
| Skills | 16 | terraform-scaffold, landing-zone, entra-id-setup, intune-policy, web-api-infra, monitoring-setup, iac-terraform-patterns, iac-terraform-state, iac-azure-naming, iac-network-security, iac-identity-governance, iac-secret-management, iac-tagging-policy, iac-disaster-recovery, iac-cost-governance, iac-compliance-baseline |
| Commands | 4 | /infra-review, /security-scan, /cost-check, /drift-detect |

ルールはプロジェクトの全セッションで常時読み込まれるため、原則・基準・チェックリストに絞っています（TFSE-014）。コード例は、対応するスキルの `examples.md` にあります。ルールの冒頭に、その場所が書かれています。

| ルール | コード例のあるスキル |
|--------|---------------------|
| terraform-standards | iac-terraform-patterns |
| azure-naming | iac-azure-naming |
| network-security | iac-network-security |
| identity-governance | iac-identity-governance |
| secret-management | iac-secret-management |
| state-management | iac-terraform-state |
| tagging-policy | iac-tagging-policy |
| disaster-recovery | iac-disaster-recovery |
| cost-governance | iac-cost-governance |
| compliance-baseline | iac-compliance-baseline |

ルールが指すコード例は `~/.claude/skills/` にあるため、`--project` だけでなく、`npm run install:env`（グローバル）も実行してください。

## Key Principles

1. **Security by Default**: Entra ID, Conditional Access, Key Vault, Defender をコード化
2. **Terraform First**: HCL をメイン IaC 言語とし、Bicep を Azure ネイティブの補完に
3. **コスト意識**: Infracost 連携でデプロイ前にコスト見積もり
4. **コンプライアンス**: CIS Benchmarks, Azure Policy による継続的監査

## Claude Code の支援範囲

| レベル | 対象 |
|--------|------|
| 最適 | Terraform HCL, Bicep, CI/CD YAML, Policy JSON |
| 可能 | モジュール設計, セキュリティレビュー, コスト分析 |
| 限定的 | Azure Portal 設定の確認（CLI/API 経由） |
| 不可 | Azure Portal GUI 操作, ライセンス購入 |
