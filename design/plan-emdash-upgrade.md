# EmDash の更新

NewConnect の EmDash の版を上げたときの記録。

## 1.8.0（2026-12-16）

`emdash` と `@emdash-cms/cloudflare` を 1.7.0 から 1.8.0 に上げた（PR #1、`b973aaf`）。`npx upgrade-emdash@latest --yes` だけで済んだ。

### 変えたこと

- `package.json` と `package-lock.json` の EmDash の版と、EmDash のスキル。
- コードの変更はない。`src/worker.ts` は `EmDashWorker` を継承しているので、型エラーは出ない。

### 影響がないと確かめたこと

- `weekly-digest` は `ctx.content.create()` に `status` を渡さず、公開は `ctx.content.publish()` で行う。1.8 で厳しくなったプラグインの決まりに合っている。
- 外部プラグイン（rss-feed、bluesky-feed）も、記事の項目だけを渡して保存し、公開は `publish()` で行う。
- ログイン用のクッキーの名前が `__Host-` 付きに変わる。このサイトには、クッキーの名前で動きを変える設定（キャッシュの除外や WAF）がない。

### マイグレーション

`100_options_prefix_index`、`101_verify_setup_owner_email`、`102_comments_content_order_index` の 3 つ。表を変えるものはなく、索引 2 つと、持ち主のメールを確認済みにする 1 行だけ。デプロイ直後に自動で行われた（2026-12-16 03:14:54 UTC）。

### デプロイ

2026-12-16 03:14 UTC（版 `19546660`）。

### 戻すとき

デプロイ前の bookmark は記録していない。D1 の Time Travel は 30 日以内なら時刻で戻せるので、デプロイ前の時刻を指定する。

```
npx wrangler d1 time-travel restore newconnect --timestamp=2026-12-16T03:10:00Z
```

コードも 1.7.0 のコミット `3462356` に戻してデプロイする。どちらか片方だけ戻してはいけない。

### 本番で確かめたこと（2026-12-16）

- マイグレーション：3 つとも適用済み。
- 主なページ（`/`、`/posts`、`/rss.xml`）が 200。存在しない記事は 404。管理画面はログインへ 302。`new-connects.com` は www 付きへ 301。
- ページに `<meta name="generator" content="EmDash 1">` が出ている。
- cron：6 回とも `outcome: ok`、例外 0。
- 管理画面：持ち主がログインし、編集できた。

### まだ確かめていないこと

- 12 月 19 日（土）9:00 の週刊まとめ：記事の公開、キャッシュの切り替わり、Discord と Bluesky への投稿。1.8.0 の本番での最初の確認になる。
- Notion To EmDash の送信（1.8.0 では、まだ実際のページを送っていない）。

## 1.7.0（2026-12-03）

1.6 から 1.7.0 に上げた（`3462356`）。`src/worker.ts` を `EmDashWorker` を継承する形にした。マイグレーション `099_editorial_comments` が 1 つ増え、デプロイ後に自動で行われた（09:47:13 UTC）。戻す地点は D1 の bookmark `000000ad-00000163-00005136-c1e71a572aac505013a160f8b44255b6` とコード `5891fe1`。管理画面の編集、Notion To EmDash の下書きの送信と自動サムネイルも確認した。
