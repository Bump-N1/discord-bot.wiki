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
/mfh-search keyword:Dagger
```

カテゴリを絞る場合。

```text
/mfh-search keyword:Serpent category:武器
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
ローカル辞書がある場合は、GameDB側の英語名に日本語名と別名を紐付けて検索・表示します。
ローカル辞書がない環境では、英語名またはGameDB上の表記で検索します。
辞書にないデータ名や説明文はGameDBの表記をそのまま表示します。

## 日本語検索

ゲーム本体に含まれるローカライズJSONを抽出できる場合、以下のファイルを作成すると日本語名で検索しやすくなります。
この辞書がない状態で日本語名を入力した場合、Botはローカル辞書が未生成であることを案内します。

```text
data/mfh-localization.local.json
```

抽出済みJSONから生成する場合。

```powershell
npm run mfh:build-localization -- --input "D:\Game\Steam\steamapps\common\Mistfall Hunter" --output data/mfh-localization.local.json
```

`--input` にはゲーム本体そのものではなく、FModelなどで抽出済みの `I18NText.json` やアイテム定義JSONが存在するフォルダを指定します。
`MFH_LOCALIZATION_PATH` を指定すると、別の場所に置いた辞書も読み込めます。
ゲーム本文由来の辞書はGit管理外に置き、リポジトリへ含めません。

## データ取得

公開APIではなく、Mistfall Hunter GameDBのHTMLから必要な情報を取得します。
初回取得後は30分間メモリキャッシュするため、毎回外部サイトへ大量アクセスする作りではありません。

## 注意点

- GameDB側のHTML構造が大きく変わると取得できなくなる可能性があります。
- pak / IoStoreからの抽出自体はBotでは行いません。FModelなどで取り出したJSONを変換して使います。
