# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [0.0.14] - 2026-12-29

### Removed
- **terraform-code-reviewer: options**: Removed `--file`, `--focus`, and `--level`. A model interprets them, so they never selected the review scope or strictness deterministically. Describe the target or concern in plain words after the command instead. The report always contains high- and medium-priority findings, and the low priority is gone.

### Fixed
- **terraform-code-reviewer: read the provider documentation of the locked version**: The agent was told to read the documentation on the provider's `main` branch, so a project locked to 5.x was checked against the documentation of a newer major version. It now uses the tag of the version in `.terraform.lock.hcl` and falls back to `main` only when there is no lock file.
- **terraform-code-reviewer: unsupported settings**: Removed `autoApprove` from the MCP server config and `name` from the command frontmatter. Claude Code documents neither for these files.

## [0.0.13] - 2026-12-29

### Changed
- **document-reviewer: keep only what changes the review**: Removed the emoji templates, the letter grade, the step-by-step processes, and the proofreading checklists. On a sample article with planted problems, a current model without any guidance already found most of them. The agents now hold what the model does not do reliably by itself.
- **document-reviewer: suggested rewrites stay within the article**: A rewrite may no longer add facts, opinions, or advice that the author did not write, or change how certain a statement is. Missing information becomes a question to the author.
- **document-reviewer: new proofreading points**: Vague metaphors and literal translations, sentences that talk about the article instead of its subject, negations of things nobody said, questions and promises left unanswered, and measurements without conditions. The ideas come from coji/natural-japanese and k16shikano's writing guideline, credited in the README.
- **document-reviewer: the 50-character sentence limit is gone**: Splitting by length alone tended to drop conditions.
- **Terminology standards**: Reduced to the choices that official spellings do not settle. Removed "Invoke API", which is not an Amazon Bedrock API name.

### Removed
- **document-reviewer: `--level` and `--section`**: The options were only text for the model to interpret, so their effect was not deterministic. The review now reports every priority. To narrow the review, describe the scope in plain words after the file name.

### Fixed
- **document-reviewer command**: Referred to `article-reviewer-agent`, which does not exist; the agent is `qiita-article-reviewer-agent`. Removed the unsupported `tools` frontmatter field and passed the arguments through explicitly.
- **Terminology standards path**: The agent looked for the file relative to the article's directory and had to search for it. It now uses `${CLAUDE_PLUGIN_ROOT}`.
- **official-document-checker agent tools**: Denied `NotebookEdit` and `Agent` in addition to `Write` and `Edit`.
- **document-reviewer MCP config**: Removed `autoApprove`, which is not in the Claude Code MCP documentation.

## [0.0.12] - 2026-12-23

### Changed
- **terraform-code-reviewer: keep only what changes the review**: Removed the four-perspective checklist and the generic "do not flag" items. On a sample configuration with planted problems, Sonnet without any guidance already covered those perspectives and invented nothing about the settings that were already correct. The agent now holds only what the model does not do by itself: the review scope and options, the ban on running `terraform`, where to verify claims, and the report format.
- **terraform-code-reviewer: report the impact of applying each fix**: Every finding now states whether the fix replaces, deletes, or interrupts existing resources, and whether the problem comes from the current change or already existed.
- **terraform-code-reviewer: verification sources**: Provider behavior is checked against the provider documentation on GitHub, because `aws-knowledge-mcp-server` does not cover it. Only pages that were actually opened may be cited.
- **terraform-code-reviewer: `--level` now has a defined meaning**: `quick` reports high priority only, `normal` (default) high and medium, `strict` everything. Low-priority findings are therefore no longer reported by default.

### Fixed
- **terraform-code-reviewer agent tools**: Denied `NotebookEdit` and `Agent` in addition to `Write` and `Edit`, so the reviewer cannot edit notebooks or delegate the review again.
- **terraform-code-reviewer command**: Removed the unsupported `tools` frontmatter field (it listed `Write` and `Edit` but had no effect), added `argument-hint`, and passed the arguments to the agent explicitly.
- **README output example**: Replaced the example that called an instance oversized without usage data.

## [0.0.11] - 2026-07-26

### Removed
- **aws-cost-analyst plugin**: Removed the plugin entirely (agent, MCP server configs, and its marketplace.json entry). The plugin held no proprietary logic — it was two official AWS Labs MCP servers (`awslabs.billing-cost-management-mcp-server`, `awslabs.aws-pricing-mcp-server`) wrapped in a 152-line agent prompt. AWS now ships the same capability officially: the `aws-core` plugin from the `agent-toolkit-for-aws` marketplace bundles the remote `aws-mcp` server (`call_aws` / `run_script` reach Cost Explorer, Pricing, Compute Optimizer, and Budgets through standard AWS CLI syntax) together with the `aws-billing-and-cost-management` skill, which covers Savings Plans and RI evaluation, right-sizing, CUR/Athena, anomaly detection, and Free Tier across 15 reference documents. Keeping the wrapper only cost maintenance: the upstream `awslabs.cost-explorer-mcp-server` package was yanked from PyPI, the agent's MCP tool identifiers were invalid, and its prompt body drifted from the configured server and tool names. Users should install `aws-core@agent-toolkit-for-aws` instead. Note that `analyze_terraform_project` has no direct equivalent — Terraform cost estimation now means reading the `.tf` files and pricing each resource through `call_aws`.

## [0.0.10] - 2026-07-11

### Removed
- **tech-docs-searcher plugin**: Removed the plugin entirely (agent, MCP server configs, and its marketplace.json entry). Its bundled Context7 MCP server fully duplicated the official `context7` plugin, resulting in two `npx` processes when both were enabled; its agent prompt referenced `aws___recommend`, a tool that does not exist on `aws-knowledge-mcp-server`; and its documentation-search functionality is fully covered by the official `context7` plugin combined with `aws-documentation-mcp-server` and WebSearch. The plugin was already disabled in practice, so this removes dead weight rather than an in-use capability.

## [0.0.9] - 2026-07-11

### Removed
- **terraform-code-reviewer: dropped aws-documentation-mcp-server**: The agent only needs official-doc lookups and URL citation (`search_documentation` / `read_documentation`), which `aws-knowledge-mcp-server` already covers with better filtering (`topics=reference_documentation`) and broader sources (CDK / constructs.dev). `aws-documentation-mcp-server`'s distinguishing tools (`read_sections`, `recommend`) were unused by this agent, so the dependency was removed from `mcpServers` and the agent prompt now references only `aws-knowledge-mcp-server`. Bumped terraform-code-reviewer to 0.1.3.

## [0.0.8] - 2026-07-11

### Removed
- **document-reviewer: dropped aws-documentation-mcp-server**: The plugin's `official-document-checker-agent` verifies article content against AWS documentation using only `search_documentation` / `read_documentation`, both of which `aws-knowledge-mcp-server` already provides (with topic filtering and broader sources such as re:Post, Amplify, and CDK samples). `aws-documentation-mcp-server`'s distinguishing tools, `read_sections` and `recommend`, are unused by this agent, so the dependency was removed with no loss of capability.

## [0.0.7] - 2026-07-07

### Changed
- **terraform-code-reviewer rewrite for Sonnet-class models**: Ported the agent rewrite from claude-code-skills (c3046c2). Pinned `model: sonnet` so reviews run on Sonnet regardless of the orchestrating session's model, translated the description to English, and rewrote the 199-line body down to a scope / check-items / what-not-to-flag / report-format structure. The generic capability enumerations, emoji-based output templates, letter grading, and external-tools section constrained a capable model rather than guiding it.
- **terraform-code-reviewer command/README output examples**: Updated to the new priority-grouped report format (high/medium/low with file:line, code example, reason, and official documentation URL), replacing the emoji summary and letter-grade examples.

## [0.0.6] - 2026-05-25

### Fixed
- **Agent MCP tool grants**: Replaced the invalid single-underscore MCP identifiers (`mcp_<server>`) in agent `tools` fields, which did not match Claude Code's `mcp__<server>` naming and likely blocked MCP access. Agents now use the documented `disallowedTools: Write, Edit` denylist so they reliably inherit their plugin MCP servers (aws-cost-analyst, official-document-checker, terraform-code-reviewer, tech-docs-searcher).
- **aws-cost-analyst MCP reference**: Corrected the agent prompt from the removed `awslabs.cost-explorer-mcp-server` to the configured `awslabs.billing-cost-management-mcp-server`, including its actual tool names (cost-explorer, cost-comparison, cost-anomaly, etc.)

### Changed
- **Read-only reviewers**: Enforced read-only behavior by denying Write/Edit for terraform-code-reviewer, official-document-checker, and tech-docs-searcher, and restricting article-reviewer to `Read, Grep, Glob`. Reviewers now propose changes; the calling session applies them.
- **Agent descriptions**: Rewrote descriptions to trigger-condition style for more reliable automatic delegation.
- **document-reviewer orchestration**: Clarified that the two subagents run in parallel from a single message and do not communicate directly.

## [0.0.5] - 2026-05-14

### Fixed
- **terraform-code-reviewer MCP migration**: Migrated from the yanked `awslabs` Terraform MCP server to the AWS Documentation / Knowledge MCP servers.

## [0.0.4] - 2026-02-11

### Added
- **aws-cost-analyst plugin**: AWS cost analysis, investigation, and cost optimization
  - Cost breakdown and trend analysis for existing AWS resources
  - Anomalous cost investigation and remediation recommendations
  - Cost optimization suggestions (Reserved Instances, Savings Plans, Spot)
  - FinOps best practices with tag-based and regional pricing analysis
- **MCP server integrations for cost analysis**:
  - aws-cost-explorer-mcp-server for cost data retrieval and forecasting
  - aws-pricing-mcp-server for pricing lookups and cost estimation
- **tech-docs-searcher plugin**: Technical documentation search and research
  - AWS Documentation and Knowledge MCP server integration for accurate AWS information
  - Multi-source verification across official docs, GitHub, and technical blogs
  - Support for frameworks, libraries, cloud services (AWS, GCP, Azure), and SaaS products

### Fixed
- **Agent model field**: Changed invalid `model: claude` to `model: inherit` in 5 files
  - agents/article-reviewer.md, agents/official-document-checker.md, agents/terraform-code-reviewer.md
  - commands/document-reviewer.md, commands/terraform-code-reviewer.md
- **Agent frontmatter format**: Fixed aws-cost-analyst.md tools field from YAML list to comma-separated string per official documentation
- **MCP server key consistency**: Aligned JSON server keys with filenames across all MCP configurations
- **Owner email**: Unified owner.email in marketplace.json to `tsuyoshi@rev-system.net`

### Changed
- **MCP server env config**: Use `${AWS_PROFILE:-default}` and `${AWS_REGION:-us-east-1}` environment variable expansion instead of hardcoded placeholders in aws-cost-explorer-mcp-server.json and aws-pricing-mcp-server.json
- Updated README.md with aws-cost-analyst plugin documentation
- Updated marketplace.json to register aws-cost-analyst as independent plugin

## [0.0.3] - 2026-02-07

### Added
- **Terminology standards resource**: Added comprehensive terminology standards file (`agents/resources/terminology-standards.md`)
  - Guidelines for AI/ML, AWS services, programming languages, and tools
  - Rules for proper capitalization, katakana notation, and service name usage
- **Article-reviewer agent enhancement**: Integrated terminology standards into the review process
  - Mandatory reference section for terminology standards
  - Preparation step for loading terminology standards before review
  - Updated terminology unification checklist to reference standards file
- **Enhanced proofreading rules**: Expanded common error corrections and article structure improvement process

### Changed
- **Plugin descriptions**: Updated marketplace.json descriptions to reflect new capabilities
  - document-reviewer: "Review blog articles with terminology standards and AWS documentation verification."
  - metadata: "Provide plugins for reviewing documents and code with terminology standards and official documentation verification."

## [0.0.2] - 2026-01-21

### Added
- **terraform-code-reviewer plugin**: Comprehensive Terraform code analysis and improvement suggestions
  - Security review for resource configurations
  - Best practices validation
  - Performance optimization recommendations
  - Cost optimization analysis

### Changed
- Renamed Terraform reviewer components to 'terraform-code-reviewer' for consistency
- Updated README.md with detailed terraform-code-reviewer documentation

### Fixed
- Package reference in aws-documentation-mcp-server.json (corrected to 'awslabs.aws-documentation-mcp-server')

## [0.0.1] - Initial Release

### Added
- **document-reviewer plugin**: Technical article review functionality
  - Japanese proofreading agent (qiita-article-reviewer-agent)
  - AWS official documentation verification agent (official-document-checker-agent)
  - Integrated review command combining both agents
- **MCP server integrations**:
  - aws-knowledge-mcp-server for AWS service recommendations
  - aws-documentation-mcp-server for official AWS documentation access
- Initial project structure and documentation

[0.0.14]: https://github.com/revsystem/claude-code-plugins/compare/v0.0.13...v0.0.14
[0.0.13]: https://github.com/revsystem/claude-code-plugins/compare/v0.0.12...v0.0.13
[0.0.12]: https://github.com/revsystem/claude-code-plugins/compare/v0.0.11...v0.0.12
[0.0.11]: https://github.com/revsystem/claude-code-plugins/compare/v0.0.10...v0.0.11
[0.0.10]: https://github.com/revsystem/claude-code-plugins/compare/v0.0.9...v0.0.10
[0.0.9]: https://github.com/revsystem/claude-code-plugins/compare/v0.0.8...v0.0.9
[0.0.8]: https://github.com/revsystem/claude-code-plugins/compare/v0.0.7...v0.0.8
[0.0.7]: https://github.com/revsystem/claude-code-plugins/compare/v0.0.6...v0.0.7
[0.0.6]: https://github.com/revsystem/claude-code-plugins/compare/v0.0.5...v0.0.6
[0.0.5]: https://github.com/revsystem/claude-code-plugins/compare/v0.0.4...v0.0.5
[0.0.4]: https://github.com/revsystem/claude-code-plugins/compare/v0.0.3...v0.0.4
[0.0.3]: https://github.com/revsystem/claude-code-plugins/compare/v0.0.2...v0.0.3
[0.0.2]: https://github.com/revsystem/claude-code-plugins/compare/v0.0.1...v0.0.2
[0.0.1]: https://github.com/revsystem/claude-code-plugins/releases/tag/v0.0.1
