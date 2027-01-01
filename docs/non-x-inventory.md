# X 以外のチャンネルの棚卸し：kaito（@cu30rry_）

X 以外の一次チャンネルの棚卸し記録。件数は実測したものだけを書き、未測定は未測定と明記する。測定方法と測定日を必ず添える。情報源の登録は `data/sources.json` が正であり、この文書は件数と状態の記録である。

## GitHub（sc30gsw）

- 測定: 2027-01-01、GitHub API（GET /users/sc30gsw/repos）で列挙。公開リポジトリ18件（うち fork 1件）。
- 台帳化の要否: 深掘り工程で `data/github-ledger.jsonl` を起こし、全件を台帳化する。実質的なもの（AI エージェント開発・TanStack 関連）は README を精読する。背景（学習用クローン等）は棚卸しに留める。
- 一覧（更新日順、API 実測）:

| リポジトリ | fork | 言語 | Star | 最終更新（UTC） |
| --- | --- | --- | --- | --- |
| plan-trip | いいえ | Rust | 0 | 2026-12-12 |
| osechi-ui | いいえ | TypeScript | 0 | 2026-12-04 |
| threadbear | はい | - | 0 | 2026-11-23 |
| cairn | いいえ | TypeScript | 0 | 2026-11-09 |
| space-x-changelogs | いいえ | TypeScript | 1 | 2026-11-08 |
| ai-dashboard-with-generative-ui | いいえ | JavaScript | 0 | 2026-11-05 |
| tanstack-rpc-comparison | いいえ | TypeScript | 0 | 2026-11-05 |
| organized-kindle-record | いいえ | TypeScript | 0 | 2026-11-05 |
| fate-hono-turso-sample | いいえ | TypeScript | 0 | 2026-11-04 |
| doggy-path | いいえ | TypeScript | 0 | 2026-10-27 |
| claude-code-customes | いいえ | Python | 11 | 2026-10-24 |
| sc30gsw | いいえ | - | 0 | 2026-08-25 |
| resume | いいえ | - | 1 | 2026-05-18 |
| next15-slack-clone | いいえ | TypeScript | 0 | 2025-04-03 |
| react-native-memo-app | いいえ | TypeScript | 0 | 2025-01-18 |
| next13-airbnb-clone | いいえ | TypeScript | 2 | 2024-05-08 |
| fullstack-remix-app | いいえ | TypeScript | 0 | 2024-03-07 |
| netflix-clone | いいえ | TypeScript | 0 | 2023-09-01 |

## Zenn（sc30gsw）

- 測定: プロフィールの実在と相互リンクは2027-01-01に直接確認。件数は検索索引による参考値（記事99・書籍2・スクラップ2、2026-12-29頃のクロール）であり、直接測定は未実施（oq-005）。
- 書籍: 日本語版「Cursor pstack AIエージェントに開発を任せる環境をつくる」（2026-10-02公開、無料）と英語版の存在を検索索引で確認。本文の精読は深掘り工程。
- 台帳化の要否: 深掘り工程で記事一覧を直接測定し、AI エージェント開発に関する実質的な記事・書籍を台帳化する。

## Speaker Deck（sc30gsw）・connpass 登壇

- 測定: 検索で登壇資料2件を確認（2027-01-01）。RPC導入（2026-04-23）、Better Auth（2026-08-04登壇）。全資料の棚卸しは未実施。
- connpass: Offers DeepDive の Better Auth 回（2026-08-04）と TypeScript RPC 回の登壇者記載を検索で確認。開催日の直接確認は一部未実施。
- 台帳化の要否: 深掘り工程で Speaker Deck の全資料と connpass 登壇歴を棚卸しする。

## Qiita（@curry__30）

- 測定: 検索索引で確認（投稿70件、2026-12-20頃のクロール）。プロフィールに記事は Zenn に移行したと明記。直接測定は未実施。
- 台帳化の要否: 背景として棚卸しに留める。AI 関連の実質的な記事があれば個別に登録する。

## GitHub 以外のリポジトリ・成果物置き場

- TanStack Source: 本人の利用を投稿で確認済み（2026-12-28）。アカウント名・リポジトリ名・URL と公開閲覧可否は未確認（oq-001）。到達できない範囲として記録し、無いと断定しない。
- GitLab、Hugging Face、npm、Grok Bot テンプレート共有等: プロフィール・直近投稿・リンク先と X 検索の範囲では本人のアカウントへのリンクは見つかっていない。未確認であり、無いとは断定しない（oq-002）。
- 発見時の手順: X 遡行と Zenn 精読で言及・リンクを見つけたら、その場で `data/sources.json` へ登録し、この棚卸しへ反映する（手順の正は `docs/x-sweep-procedure.md` のリンク先の扱い）。
