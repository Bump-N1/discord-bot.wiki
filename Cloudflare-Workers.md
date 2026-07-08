# Cloudflare Workers

パッチノート・メンテナンス情報の通知Workerは `workers/discord-bot` に配置しています。

## 対象

- LoL
- TFT
- OW
- PoE2
- FF14
- FF14メンテナンス
- 原神

## 動作

各公式ページやAPIを定期確認し、新着があった場合のみDiscord Webhookへ投稿します。

投稿済み履歴と多重実行防止には `PATCHNOTE_KV` を使用します。

## Cloudflare設定

```text
Worker名: discord-bot
Root directory: workers/discord-bot
Deploy command: npx wrangler deploy
```

Discord Webhook URLはCloudflare上のSecretとして管理し、リポジトリには記載しません。
