# X Intelligence

X（Twitter）のいいねデータを起点に、トレンド分析・インサイト抽出を自動化するClaude Codeツールキット。

## セットアップ状態

初回セットアップが完了していない場合は `/setup` コマンドを実行してください。

## 設定値

以下の値はセットアップ時に設定されます。スキルはこれらの値を参照します。

<!-- x-intelligence config -->
- `x_user_id`: （未設定 — /setup で設定）
- `logs_dir`: `logs/x-likes`
- `xai_search_path`: `.claude/tools/xai-search/search.py`
<!-- end config -->

### context_files（オプション）

インサイト・トレンド分析時に参照するコンテキストファイル。
事業ポートフォリオや戦略文書など、分析の精度を高めるために設定する。

<!-- context_files -->
<!-- end context_files -->

## 利用可能なコマンド

| コマンド | 説明 | 必要なAPI |
|---------|------|----------|
| `/x-likes-digest` | いいね投稿を取得・蓄積 | X API (x-mcp) |
| `/x-likes-insights` | いいねからインサイト抽出 | xAI API (Grok) |
| `/x-trend-scan` | トレンドスキャン | xAI API (Grok) |
| `/setup` | 初回セットアップ | — |

## ワークフロー

```
/x-likes-digest → 週次ファイル蓄積 → /x-likes-insights → インサイト生成
                                    → /x-trend-scan    → トレンドレポート
```

## ディレクトリ構造

```
x-intelligence/
├── CLAUDE.md                    # この設定ファイル
├── README.md                    # インストールガイド
├── .claude/
│   ├── skills/                  # スキル定義
│   │   ├── x-likes-digest/
│   │   ├── x-likes-insights/
│   │   ├── x-trend-scan/
│   │   └── setup/
│   ├── commands/                # スラッシュコマンド
│   │   ├── x-likes-digest.md
│   │   ├── x-likes-insights.md
│   │   ├── x-trend-scan.md
│   │   └── setup.md
│   └── tools/
│       └── xai-search/          # Grok x_search CLIツール
│           └── search.py
├── logs/
│   └── x-likes/                 # いいねデータ・分析結果
│       ├── .last_liked_id
│       ├── YYYY-WXX.md
│       ├── YYYY-WXX-insights.md
│       └── YYYY-WXX-trends.md
└── .mcp.json                    # MCP設定
```

## 外部依存

- **x-mcp**: https://github.com/xdevplatform/xmcp — X API v2 MCPサーバー
- **xai-search**: xAI Responses API CLIツール（本パッケージに同梱）
