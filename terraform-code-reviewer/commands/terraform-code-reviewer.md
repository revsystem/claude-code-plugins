---
name: terraform-code-reviewer
description: Terraform コードをレビューし、優先度別の指摘と修正案、適用時の影響を返すコマンド。
argument-hint: "[--file <path>] [--focus security|cost|performance|best-practices] [--level strict|normal|quick] [補足の依頼]"
---

# Terraform コードレビューコマンド

`terraform-code-reviewer-agent` に次の引数をそのまま渡してレビューを委任し、返ってきた指摘を省略や要約をせずに利用者へ示す。ファイルの修正は、利用者が求めるまで行わない。

引数: $ARGUMENTS

## 使用方法

```bash
# 全体をレビューする
/terraform-code-reviewer

# ファイルを指定する
/terraform-code-reviewer --file main.tf

# 観点を絞る（security / cost / performance / best-practices）
/terraform-code-reviewer --focus security

# 報告する優先度を変える（quick: 高のみ / normal: 高と中、既定 / strict: 低も含む）
/terraform-code-reviewer --level strict
```

引数の扱い、確認の方法、レポート形式は agent 側で定義している。
