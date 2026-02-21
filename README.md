# Claude Code × Figma MCP

Claude Code から Figma MCP（Model Context Protocol）サーバーに接続し、Figma デザインを参照しながらコードを生成するための設定・検証リポジトリです。

## 概要

Figma MCP サーバーを使うと、Claude Code が Figma のデザインファイルを直接参照できるようになります。デザインのコンテキストを AI に渡すことで、ピクセル精度の高いコンポーネント実装が可能になります。

**できること:**
- Figma デザインから React / HTML などのコンポーネントを生成
- デザイントークン（色・フォント・スペーシング等）の抽出
- デザインシステムの整合性を保ったコード生成
- フレームやレイヤー単位で設計を参照しながら実装

## 前提条件

- [Claude Code](https://claude.ai/code) がインストール済みであること (`npm install -g @anthropic-ai/claude-code`)
- Figma アカウント（**Full または Dev シート**が必要。それ以外のシートは利用制限あり）
- 対象の Figma ファイルに対して **閲覧権限以上**を持っていること

## セットアップ

接続方法は **リモートMCPサーバー** と **デスクトップMCPサーバー** の2種類があります。

---

### 方法1: リモート MCP サーバー（推奨）

Figma デスクトップアプリ不要。Figma ファイルのリンクさえあれば接続できます。

**1. MCP サーバーを追加する**

プロジェクトローカルに追加する場合:
```bash
claude mcp add --transport http figma https://mcp.figma.com/mcp
```

全プロジェクトで使う場合（ユーザースコープ）:
```bash
claude mcp add --scope user --transport http figma https://mcp.figma.com/mcp
```

**2. Claude Code を再起動する**

**3. 認証する**

Claude Code 内で `/mcp` コマンドを実行し、`figma` サーバーを選択して **Authenticate** → **Allow Access** をクリックします。

```
/mcp
```

接続に成功すると `"Authentication successful. Connected to figma."` と表示されます。

---

### 方法2: デスクトップ MCP サーバー

Figma デスクトップアプリ経由でローカルに接続します。

**1. Figma デスクトップアプリで MCP サーバーを有効化する**

`Figma メニュー` → `Preferences` → `Enable Local MCP Server` をオンにします。

ローカルサーバーの URL が表示されます（例: `http://127.0.0.1:3845/mcp`）。

**2. Claude Code の設定ファイルに追加する**

プロジェクトルートに `.claude/mcp.json` を作成し、以下を記述します:

```json
{
  "mcpServers": {
    "figma-desktop": {
      "url": "http://127.0.0.1:3845/mcp"
    }
  }
}
```

**3. Claude Code を再起動し、`/mcp` で接続を確認する**

---

### VS Code で使う場合

`mcp.json` に以下を追加します:

```json
{
  "servers": {
    "figma": {
      "url": "https://mcp.figma.com/mcp",
      "type": "http"
    }
  }
}
```

---

## 使い方

### デザインのリンクを取得する

リモートMCPサーバーはリンクベースで動作します。Figma 上でフレームやレイヤーを選択し、リンクをコピーします。

- レイヤーを右クリック → **Copy link to selection**
- またはブラウザのアドレスバーから URL をコピー

### Claude Code に指示する

コピーしたリンクをプロンプトに貼り付けて指示します:

```
このFigmaデザインをReactコンポーネントとして実装してください:
https://www.figma.com/design/xxxxxxxxxx/...?node-id=xxx
```

```
このデザインのカラートークンとタイポグラフィをCSSカスタムプロパティで出力してください:
https://www.figma.com/design/xxxxxxxxxx/...
```

---

## 対応エディタ

| エディタ | サポート |
|---|---|
| Claude Code | ✅ |
| VS Code | ✅ |
| Cursor | ✅ |
| Windsurf | ✅ |

---

## 参考リンク

- [Figma Blog: Introducing Claude Code to Figma](https://www.figma.com/blog/introducing-claude-code-to-figma/)
- [Figma Help: リモート MCP サーバーのセットアップ](https://help.figma.com/hc/en-us/articles/35281350665623-Figma-MCP-collection-How-to-set-up-the-Figma-remote-MCP-server)
- [Figma Developer Docs: Remote Server Installation](https://developers.figma.com/docs/figma-mcp-server/remote-server-installation/)
- [Figma Developer Docs: Desktop Server Installation](https://developers.figma.com/docs/figma-mcp-server/local-server-installation/)
- [Guide to the Figma MCP Server](https://help.figma.com/hc/en-us/articles/32132100833559-Guide-to-the-Figma-MCP-server)
