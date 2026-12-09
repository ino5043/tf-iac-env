---
name: iac-network-security
description: Azure network security examples - Hub-Spoke topology, VNet, subnets and peering, NSG rules and anti-patterns, Private Endpoint with Private DNS Zone, WAF policy, DDoS Protection, NSG flow logs and traffic flow diagrams. Use when implementing or reviewing VNets, NSGs, Private Endpoints or WAF.
---

# ネットワークセキュリティ パターン

Hub-Spoke の VNet、NSG、Private Endpoint、WAF を Terraform で実装するコード例と構成図。

常時読み込まれるルール `.claude/rules/network-security.md` は、原則・基準・チェックリストだけを持つ。このスキルは、その原則を実装するときの具体例を提供する（TFSE-014）。

## 使い方

1. まず `.claude/rules/network-security.md` の原則とチェックリストを確認する
2. 実装・レビューで具体例が必要になったら、同じフォルダの `examples.md` から該当する節を読む
3. NSG ルールを書くときは 2 節の GOOD / BAD の対比を、PaaS を閉域化するときは 3 節を読む

examples.md は、軽量化する前のルールの全文である。基準値や必須事項が食い違うときは、ルール `network-security.md` を正とする。

## examples.md の内容

| 節 | 内容 |
|----|------|
| 1 | VNet 設計 |
| 2 | NSG（ネットワークセキュリティグループ） |
| 3 | Private Endpoint |
| 4 | WAF（Web Application Firewall） |
| 5 | DDoS Protection |
| 6 | NSG フローログと監視 |
| 7 | ネットワークフロー設計パターン |
| - | チェックリスト（ルールと同じ） |
