# Cloudflare Workers

パッチノート・メンテナンス情報の通知Workerは `workers/discord-bot` に配置しています。

## 対象

| 対象 | 内容 |
| --- | --- |
| LoL | パッチノート |
| TFT | パッチノート |
| OW | パッチノート |
| PoE2 | パッチノート |
| FF14 | パッチノート |
| FF14メンテナンス | 全ワールドメンテナンス情報 |
| 原神 | 告知 / お知らせ |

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

## 色と表示

- FF14メンテナンスだけ赤系にします。
- それ以外の通知はDiscord標準に近い青系で統一します。
- 画像が取得できる通知はEmbed画像として表示します。
