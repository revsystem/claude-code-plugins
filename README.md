# Claude Code Plugins - ドキュメント・コードレビュープラグイン

[![Claude Code](https://img.shields.io/badge/Claude%20Code-Plugins-blue)](https://docs.claude.com/en/docs/claude-code/plugins)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-0.0.12-orange.svg)](.claude-plugin/marketplace.json)

技術記事レビューとTerraformコードレビューを提供するClaude Code Pluginsです。文章校正、AWS公式ドキュメント検証、Terraformコードレビューを組み合わせ、高品質な技術文書とインフラの作成をサポートします。

## プラグイン一覧

| プラグイン | 概要 | 使い方 | モデル |
|-----------|------|--------|-------|
| `document-reviewer` | 技術記事の文章校正とAWS公式ドキュメント検証 | `/document-reviewer @article.md` | inherit |
| `terraform-code-reviewer` | Terraformコードのセキュリティ・コスト・ベストプラクティスレビュー | `/terraform-code-reviewer` | sonnet |

`inherit` は Claude Code の実行モデルを継承します。`sonnet` はコスト効率を考慮した明示指定です。

## インストール

### 前提条件
- [Claude Code](https://docs.claude.com/en/docs/claude-code/overview) がインストールされていること

### インストール手順

#### Githubマーケットプレイスを追加する場合

1. **Githubリポジトリにあるマーケットプレイスを追加する**

```bash
/plugin marketplace add revsystem/claude-code-plugins
```

2. **プラグインをインストールする**

**技術記事レビュープラグイン**

```bash
/plugin install document-reviewer@document-and-code-reviewer
```

**Terraformコードレビュープラグイン**

```bash
/plugin install terraform-code-reviewer@document-and-code-reviewer
```

3. **プラグインを有効化する**

```bash
/plugin enable
```

`document-and-code-reviewer` を選択してEnterキーを押します。

```bash
╭─────────────────────────────╮
│ Manage plugins                                           │
│ Select a marketplace to manage plugins:                  │
│                                                          │
│ ❯ document-and-code-reviewer                             │
│   2 plugins installed · 2 disabled                       │
╰─────────────────────────────╯
```

有効にしたいプラグインを選択して `Enable plugin` を選択してEnterキーを押します。

```bash
╭─────────────────────────────╮
│ document-and-code-reviewer › Manage plugins              │
│                                                          │
│ ❯ ◯ document-reviewer                                   │
│     Review blog articles. · v0.0.4                       │
│                                                          │
│   ◯ terraform-code-reviewer                             │
│     Review Terraform code. · v0.0.4                      │
╰─────────────────────────────╯
```

```bash
╭─────────────────────────────╮
│ ❯ Enable plugin                                          │
│   Mark for update                                        │
│   Mark for uninstallation                                │
│   Update now                                             │
│   Uninstall now                                          │
│   Back to plugin list                                    │
╰─────────────────────────────╯
```

#### ローカルマーケットプレイスを追加する場合

1. **リポジトリをクローンする**

```bash
git clone https://github.com/revsystem/claude-code-plugins.git
cd claude-code-plugins
```

2. **ローカルマーケットプレイスとして追加**

```bash
/plugin marketplace add ./claude-code-plugins
```

3. **プラグインをインストール**

**技術記事レビュープラグイン**

```bash
/plugin install document-reviewer@document-and-code-reviewer
```

**Terraformコードレビュープラグイン**

```bash
/plugin install terraform-code-reviewer@document-and-code-reviewer
```

4. **プラグインを有効化する**

前述の、Githubマーケットプレイスを追加する場合の手順を参照してください。

## 使用方法

### 1. document-reviewer - 技術記事レビュー

#### 基本的な使用方法

```bash
# 記事全体をレビュー
/document-reviewer @your_article.md
```

```bash
# 特定のセクションをレビュー
/document-reviewer --section "設定手順" @your_article.md
```

```bash
# レビューレベルの指定 (strict/normal/quick)
/document-reviewer --level strict @your_article.md
```

### 2. terraform-code-reviewer - Terraformコードレビュー

#### 基本的な使用方法

```bash
# Terraformコード全体をレビュー
/terraform-code-reviewer
```

```bash
# 特定のファイルをレビュー
/terraform-code-reviewer --file main.tf
```

```bash
# 特定の観点でレビュー (security/cost/performance/best-practices)
/terraform-code-reviewer --focus security
```

```bash
# 報告する優先度の指定 (quick: 高のみ / normal: 高と中、既定 / strict: 低も含む)
/terraform-code-reviewer --level strict
```

レビューの目的や観点を指定することで、より詳細なレビューが得られます。

```bash
# レビュー対象のファイルを指定
/terraform-code-reviewer --level strict Terraformのコードをレビューして。ALBのセキュリティレベルを向上させたい。
```

### 出力例

#### document-reviewer の出力例

```text
📊 レビュー結果サマリー
- 重大な問題: 3件
- 推奨修正: 7件
- 追加提案: 4件
- 総合評価: B+ (良好、一部改善推奨)

🔴 重大な問題
❌ **技術的誤り**: API エンドポイントの記述が不正確
- 現在の記載: "https://api.example.com/v1"
- 正しい情報: "https://api.example.com/v2"
- 参照先: https://docs.aws.amazon.com/...
- 修正理由: 古いバージョンのAPIを使用しているため

🟡 推奨修正
⚠️ **表現の改善**: より読みやすい文章への修正
- 現在の表現: "この機能を使用することにより..."
- 推奨表現: "この機能を使うと..."
- 改善理由: より簡潔で理解しやすい表現
```

#### terraform-code-reviewer の出力例

```text
このまま適用しないでください。テーブルのリソース名の変更に moved ブロックが無く、稼働中のテーブルが作り直されます。

## 高

### data.tf:29 リソース名の変更でテーブルが作り直される（今回の変更）

理由: Terraform は旧アドレスの削除と新アドレスの作成として扱うため、データが失われる。
修正:
  # 現在
  resource "aws_dynamodb_table" "session_store" { ... }
  # 修正後（追加）
  moved {
    from = aws_dynamodb_table.sessions
    to   = aws_dynamodb_table.session_store
  }
適用時の影響: moved があれば state のアドレスが変わるだけで、置き換えは起きない。
参照: 未確認
```

## アーキテクチャ

### プラグイン構成

```console
claude-code-plugins/
├── .claude-plugin/
│   └── marketplace.json                   # マーケットプレイス設定
├── document-reviewer/                     # 技術記事レビュープラグイン
│   ├── agents/
│   │   ├── article-reviewer.md                # 文章校正エージェント
│   │   ├── official-document-checker.md       # AWS公式ドキュメント検証エージェント
│   │   └── resources/
│   │       └── terminology-standards.md       # 用語規約リソース
│   ├── commands/
│   │   └── document-reviewer.md               # 技術記事統合レビューコマンド
│   └── mcps/
│       └── aws-knowledge-mcp-server.json      # AWSナレッジベース検索
└── terraform-code-reviewer/               # Terraformコードレビュープラグイン
    ├── agents/
    │   └── terraform-code-reviewer.md         # Terraformコードレビューエージェント
    ├── commands/
    │   └── terraform-code-reviewer.md         # Terraformコードレビューコマンド
    └── mcps/
        └── aws-knowledge-mcp-server.json      # AWSナレッジベース検索
```

> MCP サーバーの重複（`aws-knowledge-mcp-server`）は Claude Code の自動重複排除機能により、ランタイムで1インスタンスのみ起動されます。各プラグインの自己完結性を優先し、意図的に重複を許容しています。

## 設定

### レビューレベル

document-reviewer のレベルは次のとおりです。terraform-code-reviewer では報告する優先度の下限を表し、quick は高のみ、normal（既定）は高と中、strict は低も含めて報告します。

- **strict**: 最も厳格なレビュー（本格的な公開前）
- **normal**: 標準的なレビュー（日常的な使用）
- **quick**: 簡易レビュー（素早い確認）

### カスタマイズ

各エージェントの設定は、対応するMarkdownファイルを編集することで変更できます：

- `agents/article-reviewer.md`: 文章校正ルールの調整
- `agents/official-document-checker.md`: 技術検証ルールの調整
- `agents/terraform-code-reviewer.md`: Terraformコードレビュールールの調整
- `agents/resources/terminology-standards.md`: 用語規約の調整

## ライセンス

このプロジェクトは [MIT License](LICENSE) の下で公開されています。
