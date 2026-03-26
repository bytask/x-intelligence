---
name: x-likes-digest
description: Xでいいねした投稿を増分取得し、週次ファイルに蓄積するスキル。
  手動実行またはスケジュール実行を想定。
---

# Xいいね蓄積スキル

Xでいいねした投稿を増分取得し、週次ダイジェストファイルに蓄積する。
オプションでインサイト分析も実行する。

## 前提条件

- x-mcp が接続済み（`getUsersLikedPosts` が利用可能）
- CLAUDE.md の `x_user_id` が設定済み

## 実行手順

### Step 1: 設定読み込み

プロジェクトルートの `CLAUDE.md` から以下の設定値を読み取る:

- `x_user_id` — XアカウントのユーザーID
- `logs_dir` — ログ保存ディレクトリ（デフォルト: `logs/x-likes`）

`logs/x-likes/.last_liked_id` を読む。

- ファイルが存在すれば、中身を `since_id` として使用する
- 存在しなければ初回実行として扱い、`since_id` は省略する

### Step 2: いいね投稿の増分取得

`mcp__x-mcp__getUsersLikedPosts` を呼び出す。パラメータ:

- `id`: CLAUDE.mdの `x_user_id` の値
- `max_results`: `100`
- `tweet.fields`: `created_at,author_id,text,public_metrics,entities,note_tweet`
- `expansions`: `author_id`
- `user.fields`: `username,name`
- `since_id`: Step 1で取得したID（初回は省略）

`meta.next_token` がレスポンスに含まれる場合、`pagination_token` に設定して再度呼び出す。最大5ページ（500件）まで取得する。

レスポンスの `data` が空または存在しない場合、「新規いいねなし」としてユーザーに報告して終了する。

### Step 3: 週次ファイルに追記

ISO週番号を算出し、`logs/x-likes/YYYY-WXX.md` のパスを決定する。

#### ファイルが存在しない場合 — 新規作成

以下のテンプレートで作成する:

```markdown
---
week: YYYY-WXX
period: YYYY-MM-DD ~ YYYY-MM-DD
---

# X Likes Digest: YYYY-WXX
```

`period` は該当ISO週の月曜〜日曜の日付を記入する。

#### 追記フォーマット

ファイル末尾に以下を追記する:

```markdown

---

## YYYY-MM-DD 取得 (N件)

| Date | Author | Post | Likes | RT | Link |
|------|--------|------|-------|----|------|
| MM-DD | @username (表示名) | テキスト（200字まで） | 567 | 34 | [→](https://x.com/username/status/ID) |
```

- `Date`: 投稿の `created_at` から `MM-DD` 形式
- `Author`: `@username (name)` — `includes.users` から `author_id` で引く
- `Post`: `text` を200文字でカット。`note_tweet.text` があればそちらを優先
- `Likes`: `public_metrics.like_count`
- `RT`: `public_metrics.retweet_count`
- `Link`: `https://x.com/{username}/status/{tweet_id}`

投稿は `created_at` の新しい順（降順）で記載する。

### Step 4: 状態更新

取得した全投稿の中で最大の tweet ID を `logs/x-likes/.last_liked_id` に書き込む（プレーンテキスト、改行なし）。

### Step 5: インサイト生成（オプション）

ユーザーが「インサイトも生成して」と要求した場合は、`/x-likes-insights` スキルを続けて実行する。

## フォールバック: 重複防止

`since_id` が正しく機能しない場合（APIの制限等）:

1. 既存の週次ファイルから全ての tweet ID を抽出（Link列のURLからパース）
2. 取得した投稿の中から、既存IDと重複するものを除外
3. 残った投稿のみを追記する

## 注意事項

- 1回の実行で取得するのは最大500件（100件×5ページ）
- 取得件数が0件の場合はファイル更新しない
- `.last_liked_id` は常に最新のIDで上書きする（追記ではない）
