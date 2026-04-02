# claude-code
claude code のあれこれまとめたい

## MCP サーバー一覧

`.mcp.json` で設定しているプロジェクトレベルの MCP サーバーです。

| MCP | 用途 | 公式サイト | 必要な環境変数 |
|-----|------|-----------|---------------|
| **draw.io** | ダイアグラム作成・編集 | [draw.io](https://github.com/jgraph/drawio-mcp) | なし |
| **Serena** | コードベース理解・シンボル操作 | [Serena](https://github.com/oraios/serena) | なし |
| **GitHub** | リポジトリ操作・Issue/PR管理 | [GitHub MCP](https://github.com/github/github-mcp-server) | なし (OAuth 自動認証) |
| **Figma** | Figma デザインデータ取得 | [Figma MCP](https://github.com/GLips/Figma-Context-MCP) | `FIGMA_API_KEY` |
| **PostgreSQL** | データベース参照・スキーマ確認 | [PostgreSQL MCP](https://github.com/modelcontextprotocol/servers-archived/tree/main/src/postgres) | `POSTGRES_CONNECTION_STRING` |
| **Chrome DevTools** | ブラウザ操作・コンソールログ取得 | [BrowserTools MCP](https://github.com/AgentDeskAI/browser-tools-mcp) | なし ※1 |
| **Playwright** | ブラウザ自動操作・E2E テスト | [Playwright MCP](https://github.com/microsoft/playwright-mcp) | なし |
| **Tavily** | AI 向け Web 検索 | [Tavily](https://tavily.com) | `TAVILY_API_KEY` |
| **Exa** | セマンティック Web 検索 | [Exa](https://exa.ai) | `EXA_API_KEY` |
| **Context7** | ライブラリドキュメント参照 | [Context7](https://context7.com) | `CONTEXT7_API_KEY` |
| **Storybook** | Storybook コンポーネント管理・UI 開発支援 | [Storybook MCP](https://github.com/storybookjs/mcp) | なし |

### 環境変数の設定

API キーが必要な MCP は環境変数で管理しています。シェルの設定ファイル (`~/.zshrc` など) に追記してください。

```sh
export FIGMA_API_KEY="your-figma-api-key"
export POSTGRES_CONNECTION_STRING="postgresql://user:password@localhost:5432/mydb"
export TAVILY_API_KEY="your-tavily-api-key"
export EXA_API_KEY="your-exa-api-key"
export CONTEXT7_API_KEY="your-context7-api-key"
```

各 API キーの取得先:
- **Figma**: Figma の設定 > Personal access tokens
- **Tavily**: [app.tavily.com](https://app.tavily.com)
- **Exa**: [dashboard.exa.ai](https://dashboard.exa.ai)
- **Context7**: [context7.com](https://context7.com)
- **PostgreSQL**: 接続先 DB の認証情報を使用

### 注意事項

> ※1 **Chrome DevTools (BrowserTools)** は MCP サーバーとは別に、ローカルで Node.js サーバーを起動する必要があります。
> ```sh
> npx @agentdeskai/browser-tools-server@latest
> ```
> また、Chrome 拡張機能のインストールも必要です。詳細は[公式ドキュメント](https://browsertools.agentdesk.ai)を参照してください。

---

## Sub-agents 一覧

`.claude/agents/` に定義されているプロジェクトレベルのサブエージェントです。

### Spec-Driven Development

spec-driven development の各フェーズを担当する専門エージェント群です。

| エージェント | 用途 |
|-------------|------|
| `spec-driven-prep` | 事前準備フェーズ — タスク概要から `./docs/specs/` のディレクトリ構造を作成 |
| `spec-driven-requirements` | 要件定義フェーズ — 機能要件・非機能要件・受け入れ基準を含む要件定義書を作成 |
| `spec-driven-design` | 設計フェーズ — アーキテクチャ・API・データ・セキュリティ設計をドキュメント化 |
| `spec-driven-implementation-planner` | 実装計画フェーズ — 段階的実装手順・テスト計画を含む詳細な実装計画を作成 |

### コード品質・レビュー

| エージェント | 用途 |
|-------------|------|
| `quality-controller` | Lint・フォーマット・型エラー・テスト失敗を体系的に修正 |
| `pr-description-generator` | 作業ブランチの変更を分析し、構造化された PR 説明文を日本語で生成 |

---

## Skills 一覧

`.agents/skills/` および Superpowers プラグインで提供されるスキルです。

### 開発ワークフロー (Superpowers)

| スキル | 用途 |
|--------|------|
| `superpowers:using-superpowers` | セッション開始時のスキル利用ガイド |
| `superpowers:brainstorming` | 実装前のブレインストーミング・要件整理 |
| `superpowers:writing-plans` | 実装計画の作成 |
| `superpowers:executing-plans` | 実装計画の実行（レビューチェックポイント付き） |
| `superpowers:subagent-driven-development` | 並列サブエージェントによる実装 |
| `superpowers:dispatching-parallel-agents` | 独立タスクの並列エージェント分散 |
| `superpowers:systematic-debugging` | バグ・テスト失敗時の体系的デバッグ |
| `superpowers:test-driven-development` | TDD での機能実装・バグ修正 |
| `superpowers:verification-before-completion` | 完了宣言前の検証実行 |
| `superpowers:requesting-code-review` | コードレビューの依頼 |
| `superpowers:receiving-code-review` | コードレビューフィードバックの受け取り・対応 |
| `superpowers:finishing-a-development-branch` | 開発ブランチの完了処理（マージ/PR判断） |
| `superpowers:using-git-worktrees` | Git Worktree による作業環境の分離 |
| `superpowers:writing-skills` | 新規スキルの作成・編集・検証 |

### Claude Code 設定

| スキル | 用途 |
|--------|------|
| `update-config` | `settings.json` の設定・フック・パーミッション変更 |
| `keybindings-help` | キーボードショートカットのカスタマイズ |
| `loop` | 定期インターバルでのコマンド繰り返し実行 |
| `schedule` | リモートエージェントの cron スケジュール管理 |
| `find-skills` | 新しいスキルの検索・インストール支援 |

### フロントエンド / UI・UX

| スキル | 用途 |
|--------|------|
| `frontend-design:frontend-design` | 高品質な UI コンポーネント・ページの実装 |
| `ui-ux-pro-max` | UI/UX デザイン実装（67スタイル・96パレット対応） |
| `baseline-ui` | Tailwind CSS プロジェクトの UI 品質検証 |
| `vercel-react-best-practices` | React / Next.js パフォーマンス最適化 |
| `vercel-composition-patterns` | React コンポジションパターンの設計 |
| `vercel-react-view-transitions` | View Transitions API によるページアニメーション |
| `vercel-react-native-skills` | React Native / Expo のモバイルアプリ開発 |

### Web 品質・パフォーマンス

| スキル | 用途 |
|--------|------|
| `web-quality-audit` | パフォーマンス・アクセシビリティ・SEO の総合監査 |
| `web-design-guidelines` | Web インターフェースガイドライン準拠レビュー |
| `performance` | ページ読み込み速度の最適化 |
| `core-web-vitals` | LCP・INP・CLS の改善 |
| `seo` | 検索エンジン最適化 |
| `accessibility` | WCAG 2.2 準拠のアクセシビリティ改善 |
| `best-practices` | セキュリティ・互換性・コード品質のベストプラクティス |
| `fixing-accessibility` | ARIA・キーボードナビゲーション・フォーカス管理の修正 |
| `fixing-metadata` | メタタグ・OGP・構造化データの修正 |
| `fixing-motion-performance` | アニメーションパフォーマンスの監査・修正 |

### Figma 連携

| スキル | 用途 |
|--------|------|
| `figma:figma-implement-design` | Figma デザインからプロダクションコードを生成 |
| `figma:figma-generate-design` | コードから Figma 画面・レイアウトを生成 |
| `figma:figma-generate-library` | Figma デザインシステム・コンポーネントライブラリの構築 |
| `figma:figma-create-design-system-rules` | プロジェクト用デザインシステムルールの生成 |
| `figma:figma-code-connect` | Figma Code Connect テンプレートの作成・管理 |
| `figma:figma-use` | Figma Plugin API の書き込み操作（必須前提スキル） |

### デプロイ

| スキル | 用途 |
|--------|------|
| `deploy-to-vercel` | Vercel へのアプリデプロイ |
| `vercel-cli-with-tokens` | トークン認証による Vercel CLI 操作 |

### コードレビュー・品質

| スキル | 用途 |
|--------|------|
| `code-review:code-review` | Pull Request のコードレビュー |
| `simplify` | 変更コードのリファクタリング・品質改善 |

### Claude API

| スキル | 用途 |
|--------|------|
| `claude-api` | Claude API / Anthropic SDK を使ったアプリ構築 |
