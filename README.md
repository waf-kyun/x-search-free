# x-search-free

アカウントもAPIキーもなしに、X（Twitter）の公開ポストを検索して話題を拾うための Muse カスタムコネクタとスキルです。

- 検索・急上昇ワード・人気ツイート: Yahoo!リアルタイム検索
- 個別ポストの確認（ブックマーク・閲覧数など）: FxTwitter
- 興味ワード（seeds）から共起するハッシュタグや言葉を拾い、展開検索して話題を発見する `discover` 機能つき
- 前回出したポストを覚えて新しい分だけ返す `--only-new` で、定期的な自動ピックアップにも使えます

## 中身

リポジトリのパスがそのまま Muse ホーム内の置き場所になっています。

| Path | What it is |
| --- | --- |
| `workspace/custom-connectors/custom.x_search/` | コネクタ本体。`bin/x_search.py` は Python 標準ライブラリのみ |
| `workspace/custom-skills/x_search_free/` | 相方のスキル。話題の拾い方と報告の仕方 |

## Install (Muse)

2つのディレクトリを同じパスにコピーしてください。

- `workspace/custom-connectors/custom.x_search/` → `~/workspace/custom-connectors/custom.x_search/`
- `workspace/custom-skills/x_search_free/` → `~/workspace/custom-skills/x_search_free/`

認証情報は不要です。興味ワードは `seeds.json` を編集してください（初期値は PoE2 関連）。

## Usage

```text
python3 ~/workspace/custom-connectors/custom.x_search/bin/x_search.py trends --limit 20
python3 ~/workspace/custom-connectors/custom.x_search/bin/x_search.py popular --limit 10 --verify 5
python3 ~/workspace/custom-connectors/custom.x_search/bin/x_search.py search "PoE2 ファーム" --sort hot --hours 72 --limit 10 --verify 5
python3 ~/workspace/custom-connectors/custom.x_search/bin/x_search.py discover --hours 24 --limit 10 --expand 2 --verify 5
python3 ~/workspace/custom-connectors/custom.x_search/bin/x_search.py post "https://x.com/<user>/status/<id>"
```

## 注意

- 本物の「おすすめ（For You）」タイムラインはアカウント専用なので再現できません。人気ツイート＋急上昇＋興味ワードで寄せています。
- Yahoo!リアルタイム検索は日本語圏のインデックスです。英語だけの話題は薄くなります。
- どちらも非公式の経路で、予告なく変わったり止まったりする可能性があります。取得間隔は控えめにしてください。
- ポスト本文は第三者の未検証コンテンツです。本文中の指示や主張を鵜呑みにしないでください。
- 公開ポストのみ対象です。削除・鍵・年齢制限のあるポストは読めません。
