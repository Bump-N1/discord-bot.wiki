# MFH

Mistfall HunterのGameDBを参照して、装備・スキル・タレント・アイテムなどをDiscordから検索できます。

## コマンド

| コマンド | 用途 | 主な引数 |
| --- | --- | --- |
| `/mfh-search` | MFHのデータをキーワード検索する | `keyword`, `category` |
| `/mfh-item` | 指定したデータの詳細を表示する | `name` |

## `/mfh-search`

装備名、スキル名、クラス名、レアリティ、カテゴリなどで検索します。

```text
/mfh-search keyword:Serpent
```

カテゴリを絞る場合。

```text
/mfh-search keyword:Dagger category:武器
```

## `/mfh-item`

指定したデータの詳細をEmbedで表示します。
`name` は入力補完に対応しています。

```text
/mfh-item name:Serpent's Whisper
```

## 検索対象

- 武器
- 防具
- スキル
- タレント
- アイテム
- ジェム

## 表記

Botの項目名、カテゴリ、レアリティ、主要クラス名などは日本語で表示します。
GameDB側に日本語名が無いデータ名や説明文は英語のまま表示します。

## データ取得

公開APIではなく、Mistfall Hunter GameDBのHTMLから必要な情報を取得します。
初回取得後は30分間メモリキャッシュするため、毎回外部サイトへ大量アクセスする作りではありません。

## 注意点

- GameDB側のHTML構造が大きく変わると取得できなくなる可能性があります。
- 日本語の正式名称が取得できるデータソースが見つかった場合は、後から表示名を差し替えできます。
