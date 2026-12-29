---
description: Terraform コードをレビューし、優先度別の指摘と修正案、適用時の影響を返すコマンド。
argument-hint: "[対象や気にしている点]"
---

# Terraform コードレビューコマンド

`terraform-code-reviewer-agent` に次の依頼をそのまま渡してレビューを委任し、返ってきた指摘を省略や要約をせずに利用者へ示す。依頼が空なら、作業ツリー全体のレビューを委任する。ファイルの修正は、利用者が求めるまで行わない。

依頼: $ARGUMENTS
