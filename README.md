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
