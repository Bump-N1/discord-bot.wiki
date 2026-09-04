# Cloudflare Workers

ゲーム公式サイトの更新情報を定期確認し、Discord Webhookへ通知するWorkerです。Bot本体とは別にCloudflare上で動作します。

## 対象通知

| 通知先 | 対象 |
| --- | --- |
| LoL | パッチノート |
| TFT | パッチノート |
| OW | パッチノート |
| PoE2 | パッチノート |
| FF14 | パッチノート |
| FF14メンテナンス | 全ワールド / データセンター系のメンテナンス情報 |
| 原神 | 告知 / お知らせ |

## 仕組み

- Cron Triggerで15分ごとに確認します。
- 新着記事だけをDiscordへ投稿し、投稿済み履歴と多重実行ロックをKVへ保存します。
- 初回実行では、既存記事を過去記事として記録し、通常は一斉投稿しません。
- 初回から投稿したい場合だけ、Workerの変数 `POST_ON_FIRST_RUN=true` を設定します。
- 取得先の一時障害や応答遅延で、他の通知処理まで長時間止まらないようタイムアウトを設定しています。

## Cloudflare設定

設定ファイルは [`workers/discord-bot/wrangler.jsonc`](https://github.com/Bump-N1/discord-bot/blob/main/workers/discord-bot/wrangler.jsonc) が正本です。

| 設定 | 値 |
| --- | --- |
| Worker名 | `discord-bot` |
| Root directory | `workers/discord-bot` |
| Deploy command | `npx wrangler deploy` |
| KV Binding | `PATCHNOTE_KV` |
| Cron Trigger | `*/15 * * * *` |
| Compatibility Date | `2026-04-30` |

Git連携を利用する場合は、Root directoryとDeploy commandを上記のとおり指定します。

## Webhook Secret

以下はCloudflare上のSecretとして登録します。値はリポジトリ、Wiki、ログへ保存しません。

```bash
npx wrangler secret put DISCORD_WEBHOOK_URL_LOL
npx wrangler secret put DISCORD_WEBHOOK_URL_TFT
npx wrangler secret put DISCORD_WEBHOOK_URL_OW
npx wrangler secret put DISCORD_WEBHOOK_URL_POE2
npx wrangler secret put DISCORD_WEBHOOK_URL_FF14
npx wrangler secret put DISCORD_MAINTENANCE_FF14
npx wrangler secret put DISCORD_WEBHOOK_URL_GENSHIN_NOTICE
npx wrangler secret put DISCORD_WEBHOOK_URL_GENSHIN_NEWS
```

Webhookが未設定の対象は、その対象だけスキップされます。

## 取得時の補正

- LoL / TFTは日本語ページの本文と一覧タイトルを優先し、英語メタ情報だけが通知本文に出ないようにします。
- OWは日本語版と英語版を確認します。日本語版の反映が遅い場合も、公開日を補正して日本語タイトルで通知します。
- OWは同じURLの内容が更新されるため、CDNキャッシュを回避し、URLだけに依存しない形で新旧を判定します。
- FF14メンテナンスは通常メンテナンスに加えて、全ワールド / データセンター系の緊急メンテナンスも検出します。
- FF14メンテナンスは他ゲーム通知より先に確認し、詳細ページの取得が遅い場合は一覧タイトルも利用します。
- 原神は通知リンクに公式記事URLを優先し、YouTubeリンクだけを記事URLとして投稿しないようにします。
- 原神の画像は記事本文の公式画像を優先し、YouTubeサムネイルやページ全体のスクリーンショットを避けます。

## ローカル確認

リポジトリのルートから実行します。

```bash
npm --prefix workers/discord-bot ci
npm --prefix workers/discord-bot run check
```

`check` はCloudflareへのdry-runです。Workerをローカル起動する場合は、必要な値を記載した `workers/discord-bot/.dev.vars` を用意して実行します。

```bash
npm --prefix workers/discord-bot run dev
```

公開URLへアクセスすると、手動確認用のJSONレスポンスを取得できます。

## デプロイ後の確認

1. Cloudflareのデプロイ結果が成功していることを確認する
2. KV Binding `PATCHNOTE_KV` がWorkerに紐付いていることを確認する
3. Webhook Secretが対象ごとに登録されていることを確認する
4. Workerの実行ログで対象ごとの結果とエラーを確認する

KVを削除すると投稿済み履歴が失われ、既存記事を新着として扱う可能性があります。履歴を消す操作は、通知の再投稿が必要な場合だけ行ってください。
