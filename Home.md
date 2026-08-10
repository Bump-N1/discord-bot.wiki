# discord-bot Wiki

個人用Discord Botの説明書です。
READMEは概要だけにして、詳しい使い方・運用手順・注意点はこのWikiにまとめます。

## まず見るところ

| ページ | 内容 |
| --- | --- |
| [[コマンド一覧]] | 使えるスラッシュコマンドの早見表 |
| [[募集]] | FF14 / LoL / OWの募集作成とWeb操作 |
| [[戦績確認]] | LoL / OWの戦績確認 |
| [[ARK]] | ARKサーバーの案内、設定変更、再起動、バックアップ |
| [[PoE2相場]] | PoE2相場画像、表示アイテム編集、定期投稿 |
| [[MFH]] | Mistfall HunterのGameDB検索 |
| [Cloudflare Workers](https://github.com/Bump-N1/discord-bot/wiki/Cloudflare-Workers) | パッチノート・メンテナンス通知Worker |
| [[運用]] | ローカル起動、Oracle Cloud、PM2、環境変数 |
| [[開発]] | テスト、CI、PR前の確認 |

## 機能マップ

| カテゴリ | できること | 入口 |
| --- | --- | --- |
| 募集 | Discord投稿とWeb画面で参加者を自動編成する | [[募集]] |
| 戦績 | LoL / OWの戦績をAPIから取得してEmbed表示する | [[戦績確認]] |
| ARK | Nitradoサーバーの状態確認、設定編集、再起動、バックアップを行う | [[ARK]] |
| PoE2 | 選択したアイテムの相場画像を定期投稿する | [[PoE2相場]] |
| MFH | Mistfall Hunterの装備・スキル・アイテムなどを検索する | [[MFH]] |
| 通知Worker | ゲーム公式ニュースの更新をDiscordへ通知する | [Cloudflare Workers](https://github.com/Bump-N1/discord-bot/wiki/Cloudflare-Workers) |
| 開発基盤 | PR時にBotテストとWorker dry-runを自動実行する | [[開発]] |

## 設計方針

- ユーザーに見える文言は日本語で統一します。
- Discord内で完結しづらい操作はWeb画面へ逃がします。
- 秘密情報、サーバーIP、トークン、APIキーはWikiに記載しません。
- 環境変数の詳細はリポジトリの `.env.example` を正とします。
- Oracle Cloud上の配置先とPM2プロセス名は `discord-bot` で統一します。

## 関連リンク

- [GitHubリポジトリ](https://github.com/Bump-N1/discord-bot)
- [[運用]]
