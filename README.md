# X Intelligence

X（Twitter）のいいねデータを起点に、トレンド分析・インサイト抽出を自動化する Claude Code ツールキット。

## 機能

| コマンド | 説明 | 必要なAPI |
|---------|------|----------|
| `/x-likes-digest` | いいね投稿を増分取得し、週次ファイルに蓄積 | X API |
| `/x-likes-insights` | いいねデータからインサイトを抽出、Grokでトレンド補完 | X API + xAI API |
| `/x-trend-scan` | いいね動向から5テーマ抽出、並列でトレンドスキャン | X API + xAI API |

### ワークフロー

```
/x-likes-digest     いいね取得・蓄積（週次）
       ↓
/x-likes-insights   インサイト抽出 + トレンド統合
/x-trend-scan       広範なトレンドスキャン
```

## インストール

### 前提条件

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) がインストール済み
- Python 3.10+
- Git

### Step 1: リポジトリのクローン

プロジェクトディレクトリ内で:

```bash
git clone https://github.com/bytask/x-intelligence.git
cd x-intelligence
```

### Step 2: Claude Code でセットアップ

```bash
claude
```

Claude Code が起動したら:

```
/setup
```

対話形式でセットアップが進みます。以下が自動的に設定されます:

1. X API 認証情報（OAuth 1.0a）
2. x-mcp MCPサーバーの接続
3. X ユーザーIDの取得
4. xAI APIキー（オプション: トレンド分析用）
5. コンテキストファイル（オプション: 分析精度向上）
6. .gitignore の設定

---

## 手動セットアップ

`/setup` を使わず手動で設定する場合の手順です。

### 1. X API 認証情報の取得

#### X Developer Portal でアプリを作成

1. https://developer.x.com/en/portal/dashboard にアクセス
2. 新しいアプリを作成（または既存のアプリを使用）
3. 「User authentication settings」で **OAuth 1.0a** を有効化
4. App permissions を **Read** に設定
5. Callback URL に `http://127.0.0.1:8976/oauth/callback` を登録
6. 「Keys and tokens」タブで以下を取得:
   - **API Key** (Consumer Key)
   - **API Secret** (Consumer Secret)
   - **Access Token**
   - **Access Token Secret**

> Access Token / Secret は「Read」権限で生成してください。
> これらは **あなたのXアカウントに紐づく** 認証情報です。

### 2. x-mcp のインストール

X API v2 の MCP サーバー（[xdevplatform/xmcp](https://github.com/xdevplatform/xmcp)）をセットアップします:

```bash
# クローン
git clone https://github.com/xdevplatform/xmcp.git .claude/tools/x-mcp-upstream

# Python仮想環境を作成して依存をインストール
cd .claude/tools/x-mcp-upstream
python3 -m venv .venv
.venv/bin/pip install -e .
cd ../../..
```

### 3. .env の作成

`.claude/tools/x-mcp/.env` を作成:

```bash
mkdir -p .claude/tools/x-mcp
cat > .claude/tools/x-mcp/.env << 'EOF'
# X API OAuth1
X_OAUTH_CONSUMER_KEY=your_consumer_key
X_OAUTH_CONSUMER_SECRET=your_consumer_secret
X_OAUTH_ACCESS_TOKEN=your_access_token
X_OAUTH_ACCESS_TOKEN_SECRET=your_access_token_secret

# Tool filtering
X_API_TOOL_ALLOWLIST=getUsersLikedPosts,getUsersById,getUsersByUsername,getUsersMe
X_API_DEBUG=1

# xAI (optional — required for /x-likes-insights and /x-trend-scan)
# Get from https://console.x.ai/
# XAI_API_KEY=your_xai_api_key
EOF
```

### 4. .mcp.json の作成

プロジェクトルートに `.mcp.json` を作成:

```json
{
  "mcpServers": {
    "x-mcp": {
      "type": "stdio",
      "command": ".claude/tools/x-mcp-upstream/.venv/bin/python",
      "args": [".claude/tools/x-mcp-upstream/src/xmcp/server.py", "--stdio"]
    }
  }
}
```

> `.args` のパスは x-mcp のリポジトリ構造に合わせて調整してください。
> `ls .claude/tools/x-mcp-upstream/src/` で確認できます。

### 5. X ユーザーID の設定

Claude Code を起動し、MCP接続を確認:

```
getUsersMe を呼んで自分のユーザーIDを教えて
```

取得したIDを `CLAUDE.md` の `x_user_id` に設定:

```markdown
- `x_user_id`: 123456789
```

### 6. .gitignore の設定

```bash
cat >> .gitignore << 'EOF'

# Credentials
.env
.env.*

# MCP upstream repos
.claude/tools/x-mcp-upstream/

# Python
.venv/
__pycache__/
EOF
```

### 7. 動作確認

```
/x-likes-digest
```

いいね投稿が取得され、`logs/x-likes/YYYY-WXX.md` に保存されれば成功です。

---

## 設定リファレンス

### CLAUDE.md の設定値

| 設定 | 説明 | 必須 |
|------|------|:---:|
| `x_user_id` | XアカウントのユーザーID | Yes |
| `logs_dir` | ログ保存先（デフォルト: `logs/x-likes`） | No |
| `xai_search_path` | search.py のパス | No |
| `context_files` | 分析時に参照するファイル一覧 | No |

### 環境変数（.env）

| 変数 | 説明 | 必須 |
|------|------|:---:|
| `X_OAUTH_CONSUMER_KEY` | X API Consumer Key | Yes |
| `X_OAUTH_CONSUMER_SECRET` | X API Consumer Secret | Yes |
| `X_OAUTH_ACCESS_TOKEN` | X API Access Token | Yes |
| `X_OAUTH_ACCESS_TOKEN_SECRET` | X API Access Token Secret | Yes |
| `XAI_API_KEY` | xAI APIキー | insights/trend のみ |
| `XAI_MODEL` | Grokモデル（デフォルト: `grok-4-1-fast`） | No |
| `X_API_TOOL_ALLOWLIST` | 有効にするAPIエンドポイント | No |

---

## 出力ファイル

すべて `logs/x-likes/` に保存されます:

| ファイル | 生成元 | 内容 |
|---------|--------|------|
| `YYYY-WXX.md` | `/x-likes-digest` | 週次いいねダイジェスト |
| `YYYY-WXX-insights.md` | `/x-likes-insights` | インサイト分析レポート |
| `YYYY-WXX-trends.md` | `/x-trend-scan` | トレンドスキャンレポート |
| `.last_liked_id` | `/x-likes-digest` | 増分取得用の最終ID |

---

## トラブルシューティング

### x-mcp が接続できない

```
MCPサーバーに接続できません
```

- `.mcp.json` のパスが正しいか確認
- `python3 .claude/tools/x-mcp-upstream/src/xmcp/server.py --stdio` を手動実行してエラーを確認
- `.env` の認証情報が正しいか確認

### getUsersLikedPosts が 403 を返す

- X Developer Portal でアプリの権限が「Read」以上になっているか確認
- Access Token を「Read」権限で再生成
- Free tier の場合、いいね取得APIに制限がある場合があります

### xAI API がエラーを返す

- `XAI_API_KEY` が `.claude/tools/x-mcp/.env` に設定されているか確認
- https://console.x.ai/ でAPIキーが有効か確認
- レート制限に達していないか確認

---

## ライセンス

MIT
