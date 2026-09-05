# Mistfall Hunter

Mistfall HunterのGameDBを参照して、装備・スキル・タレント・アイテムなどをDiscordから検索できます。

## コマンド

| コマンド | 用途 | 主な引数 |
| --- | --- | --- |
| `/mfh-search` | Mistfall Hunterのデータをキーワード検索する | `keyword`, `category` |
| `/mfh-item` | 指定したMistfall Hunterデータの詳細を表示する | `name` |

## `/mfh-search`

装備名、スキル名、クラス名、レアリティ、カテゴリなどで検索します。

```text
/mfh-search keyword:天金鉱
```

カテゴリを絞る場合。

```text
/mfh-search keyword:うねる蛇の舌 category:武器
```

## `/mfh-item`

指定したデータの詳細をEmbedで表示します。
`name` は入力補完に対応しています。
入力候補はローカルの日本語辞書から即時表示し、GameDBの一覧はBot起動後にバックグラウンドで更新します。

```text
/mfh-item name:うねる蛇の舌
```

## 検索対象

- 武器
- 防具
- スキル
- タレント
- アイテム
- ジェム

## 表記

Botの項目名、カテゴリ、レアリティ、クラス名、入手先、用途などは日本語で表示します。
ゲーム本体の静的データから生成した公式日本語辞書を同梱し、GameDB側の英語名や説明値に日本語を紐付けて検索・表示します。
日本語名と英語名のどちらでも検索できます。
詳細表示では、カテゴリと種類を分け、入手先や用途のような長い項目は横幅いっぱいに表示します。
公式辞書に対訳がない値だけはGameDBの表記をそのまま表示します。

## 日本語検索

同梱辞書を更新する場合は、抽出済みの `I18NText.json` とアイテム・スキル定義JSONが存在するディレクトリを指定します。

```powershell
npm run mfh:build-localization -- --input "<抽出済みデータのディレクトリ>"
```

生成先は `src/data/mfh-localization-ja.json` です。
`MFH_LOCALIZATION_PATH` を指定すると、同梱辞書に追加して別の辞書も読み込めます。

## データ取得

公開APIではなく、Mistfall Hunter GameDBのHTMLから必要な情報を取得します。
取得済みデータは30分間メモリキャッシュし、期限後も表示に使いながらバックグラウンドで更新します。

## 注意点

- GameDB側のHTML構造が大きく変わると取得できなくなる可能性があります。
- pak / IoStoreからの抽出自体はBotの実行処理には含めていません。抽出済みJSONを静的に変換して使います。
