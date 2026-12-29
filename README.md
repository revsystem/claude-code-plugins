# Claude Code Plugins - ドキュメント・コードレビュープラグイン

[![Claude Code](https://img.shields.io/badge/Claude%20Code-Plugins-blue)](https://docs.claude.com/en/docs/claude-code/plugins)
[![License](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)
[![Version](https://img.shields.io/badge/version-0.0.13-orange.svg)](.claude-plugin/marketplace.json)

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

1. Githubリポジトリにあるマーケットプレイスを追加する

```bash
/plugin marketplace add revsystem/claude-code-plugins
```

2. プラグインをインストールする

技術記事レビュープラグイン

```bash
/plugin install document-reviewer@document-and-code-reviewer
```

Terraformコードレビュープラグイン

```bash
/plugin install terraform-code-reviewer@document-and-code-reviewer
```

3. プラグインを有効化する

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

1. リポジトリをクローンする

```bash
git clone https://github.com/revsystem/claude-code-plugins.git
cd claude-code-plugins
```

2. ローカルマーケットプレイスとして追加

```bash
/plugin marketplace add ./claude-code-plugins
```

3. プラグインをインストール

技術記事レビュープラグイン

```bash
/plugin install document-reviewer@document-and-code-reviewer
```

Terraformコードレビュープラグイン

```bash
/plugin install terraform-code-reviewer@document-and-code-reviewer
```

4. プラグインを有効化する

前述の、Githubマーケットプレイスを追加する場合の手順を参照してください。

## 使用方法

### 1. document-reviewer - 技術記事レビュー

#### 基本的な使用方法

```bash
# 記事全体をレビュー
/document-reviewer @your_article.md
```

```bash
# 見てほしい範囲や観点を文章で添える
/document-reviewer @your_article.md 「設定手順」の節だけ見て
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
このままの公開は勧めません。SQS の上限値が古く、Lambda のメモリの値が2か所で食い違っています。

著者への質問
1. Lambda のメモリの当初の値は、512 MB と 256 MB のどちらですか（21行、57行）。

## 高

### article.md:31 SQS のメッセージの最大サイズが古い

現在の文: SQS のメッセージの最大サイズは 256 KB なので、画像そのものではなく S3 のオブジェクトキーを送ります。
修正案: SQS のメッセージの最大サイズは 1 MiB です。5 MB の画像は入らないので、画像そのものではなく S3 のオブジェクトキーを送ります。
理由: 2025年8月に 1 MiB へ引き上げられた。
参照: https://docs.aws.amazon.com/AWSSimpleQueueService/latest/SQSDeveloperGuide/quotas-messages.html

## 中

### article.md:23 比喩でキューの役割が分からない

現在の文: キューは単なるバッファではありません。システムの心臓です。キューを挟むことで、（略）結合をほどくことができます。
修正案: キューを挟むことで、アップロード処理とサムネイル生成を切り離せます。
理由: 「心臓」が何の役割を指すのか決まらず、伝えたい内容は最後の文で足りる。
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

terraform-code-reviewer の `--level` は、報告する優先度の下限を表します。document-reviewer にオプションは無く、すべての優先度を報告します。

- quick: 高だけを報告する
- normal（既定）: 高と中を報告する
- strict: 低も含めて報告する

### カスタマイズ

各エージェントの設定は、対応するMarkdownファイルを編集することで変更できます：

- `agents/article-reviewer.md`: 文章校正ルールの調整
- `agents/official-document-checker.md`: 技術検証ルールの調整
- `agents/terraform-code-reviewer.md`: Terraformコードレビュールールの調整
- `agents/resources/terminology-standards.md`: 用語規約の調整

## 参考にした資料

document-reviewer の校正の観点は、次の2つの資料の考え方を参考にして書いています。文面は転載していません。

- [coji/natural-japanese](https://github.com/coji/natural-japanese)（MIT License）
- [認知リズムを生むための日本語ライティング規範](https://gist.github.com/k16shikano/eb2929f13ed19c97188393d297be8432)（k16shikano）

## ライセンス

このプロジェクトは [MIT License](LICENSE) の下で公開されています。
