---
name: setup
description: X Intelligenceの初回セットアップを対話的に進めるスキル。
  X API認証情報の設定、xAI APIキーの設定、MCP接続確認を行う。
---

# X Intelligence セットアップ

利用者と対話しながら、X Intelligenceの初回セットアップを完了させる。

## 実行手順

### Step 1: 環境チェック

以下を確認し、結果を報告する:

1. **Python**: `python3 --version` を実行。3.10以上が必要
2. **uv（推奨）**: `uv --version` を実行。なければpip/venvで代替
3. **.env ファイル**: `.claude/tools/x-mcp/.env` が存在するか確認
4. **.mcp.json**: プロジェクトルートに存在するか確認
5. **logs ディレクトリ**: `logs/x-likes/` が存在するか確認

不足しているものがあれば、次のステップで作成する。

### Step 2: x-mcp セットアップ

ユーザーに以下を案内する:

> **X API の認証情報が必要です。**
>
> 1. https://developer.x.com/en/portal/dashboard にアクセス
> 2. アプリを作成（または既存アプリを使用）
> 3. 「User authentication settings」で OAuth 1.0a を有効化
> 4. Callback URL に `http://127.0.0.1:8976/oauth/callback` を登録
> 5. 「Keys and tokens」タブから以下の4つの値を取得:
>    - API Key (Consumer Key)
>    - API Secret (Consumer Secret)
>    - Access Token
>    - Access Token Secret
>
> 準備できたら、4つの値を教えてください。

ユーザーから値を受け取ったら:

1. `.claude/tools/x-mcp/.env` を作成（ディレクトリがなければ作成）:

```env
X_OAUTH_CONSUMER_KEY=（ユーザー入力値）
X_OAUTH_CONSUMER_SECRET=（ユーザー入力値）
X_OAUTH_ACCESS_TOKEN=（ユーザー入力値）
X_OAUTH_ACCESS_TOKEN_SECRET=（ユーザー入力値）
X_API_TOOL_ALLOWLIST=getUsersLikedPosts,getUsersById,getUsersByUsername,getUsersMe
X_API_DEBUG=1
```

2. x-mcp のインストール:

```bash
# リポジトリをクローン
git clone https://github.com/xdevplatform/xmcp.git .claude/tools/x-mcp-upstream

# venv作成と依存インストール
cd .claude/tools/x-mcp-upstream
python3 -m venv .venv
.venv/bin/pip install -e .
```

注: x-mcp-upstream ディレクトリにクローンし、.env は `.claude/tools/x-mcp/` に配置する。
server.py のパスは `.claude/tools/x-mcp-upstream/` 配下になる。

3. `.mcp.json` を作成または更新:

```json
{
  "mcpServers": {
    "x-mcp": {
      "type": "stdio",
      "command": ".claude/tools/x-mcp-upstream/.venv/bin/python",
      "args": [".claude/tools/x-mcp-upstream/src/xmcp/server.py", "--stdio"],
      "env": {
        "X_OAUTH_CONSUMER_KEY": "（値）",
        "X_OAUTH_CONSUMER_SECRET": "（値）",
        "X_OAUTH_ACCESS_TOKEN": "（値）",
        "X_OAUTH_ACCESS_TOKEN_SECRET": "（値）",
        "X_API_TOOL_ALLOWLIST": "getUsersLikedPosts,getUsersById,getUsersByUsername,getUsersMe"
      }
    }
  }
}
```

注: x-mcp-upstream のリポジトリ構造に合わせてパスを調整すること。
`ls .claude/tools/x-mcp-upstream/src/` でserver.pyの実際のパスを確認する。

### Step 3: XユーザーID取得

MCP接続が完了したら、`mcp__x-mcp__getUsersMe` を呼び出してユーザーIDを取得する。

取得したIDを `CLAUDE.md` の `x_user_id` に書き込む。

```
- `x_user_id`: 取得したID
```

### Step 4: xAI API セットアップ（オプション）

ユーザーに以下を案内する:

> **トレンド分析機能（/x-likes-insights, /x-trend-scan）を使う場合、xAI APIキーが必要です。**
>
> 1. https://console.x.ai/ にアクセス
> 2. APIキーを発行
> 3. キーを教えてください
>
> スキップする場合は「スキップ」と入力してください。
> （後から設定することもできます）

ユーザーからキーを受け取ったら:

1. `.claude/tools/x-mcp/.env` に追記:
```env
XAI_API_KEY=（ユーザー入力値）
```

2. xai-search の動作確認:
```bash
python3 .claude/tools/xai-search/search.py "test" --from $(date -v-7d +%Y-%m-%d)
```

### Step 5: コンテキストファイル設定（オプション）

ユーザーに以下を案内する:

> **分析の精度を高めるコンテキストファイルを設定できます。**
>
> 事業ポートフォリオ、戦略文書、関心領域をまとめたファイルなど、
> いいね分析やトレンドスキャン時に参照したいファイルがあれば、
> パスを教えてください（カンマ区切りで複数指定可）。
>
> スキップする場合は「スキップ」と入力してください。

ユーザーから値を受け取ったら、`CLAUDE.md` の `context_files` セクションに書き込む:

```markdown
<!-- context_files -->
- `path/to/portfolio.md`
- `path/to/strategy.md`
<!-- end context_files -->
```

### Step 6: .gitignore 設定

以下のエントリを `.gitignore` に追加する（存在しなければ作成）:

```gitignore
# Credentials
.env
.env.*

# MCP upstream repos
.claude/tools/x-mcp-upstream/

# Python
.venv/
__pycache__/

# Logs (optional: remove if you want to track digest files)
# logs/x-likes/.last_liked_id
```

### Step 7: セットアップ完了確認

以下のチェックリストを表示し、全項目を確認する:

- [ ] x-mcp がMCP接続済み（getUsersMeが応答する）
- [ ] x_user_id が CLAUDE.md に設定済み
- [ ] xAI API キーが設定済み（またはスキップ）
- [ ] .gitignore に機密ファイルが追加済み

全項目OKなら以下を報告:

> セットアップが完了しました。以下のコマンドが利用可能です:
>
> - `/x-likes-digest` — いいね投稿の取得・蓄積
> - `/x-likes-insights` — インサイト抽出（xAI API必要）
> - `/x-trend-scan` — トレンドスキャン（xAI API必要）

## エラーハンドリング

- **x-mcp接続エラー**: OAuth認証情報を確認するよう案内。Developer Portalでのアプリ設定（権限レベル: Read）を再確認
- **getUsersMe失敗**: Access Token/Secretの再生成を案内
- **xAI API接続エラー**: APIキーの有効性を確認するよう案内
- **Python バージョン不足**: pyenv またはシステムPythonのアップデートを案内
