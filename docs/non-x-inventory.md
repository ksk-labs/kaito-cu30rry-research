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

### 現在到達できない本人のリポジトリ（2026年3月分遡行で発見）

- vsdd-claude-code（2026-03-28公開告知）: 2027-01-01確認時点で404（GitHub APIでも404）。検索では sc30gsw/vcsdd-claude-code がスキル共有サイト複数に掲載され2026年9月頃の検索索引にも残るが、そちらも2027-01-01時点で API 404。改名（vsdd→vcsdd）の可能性を含め、削除・非公開化・再改名のいずれかは未確認であり、無いと断定しない。
- elysiajs-cli（2026-03-21公開告知）: 2027-01-01確認時点で404（GitHub APIでも404）。Web検索でも移転・改名先は見つからなかった。理由は未確認。
- my-eve-first-agent（2026-06-18のEve記事内リンク）: 2027-01-01確認時点で404（GitHub APIでも404）。Web検索でも移転・改名先は見つからなかった。理由は未確認。
- 上記3件は現在の公開リポジトリ18件の一覧に含まれない。2026年7月以降の遡行で続報が出たら更新する。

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

## TanStack Source（@sc30gsw）

- 測定: アカウントは検索で特定し、2027-01-01 16:27 JST にログインなし読み取り専用で確認。プロフィール https://source.tanstack.com/@sc30gsw （表示名 Kaito、Japan、X @cu30rry_ へのリンクあり、0 followers/following、公開スキルなし。プロフィール README は TypeScript engineer、React / Next.js / TanStack Start / ElysiaJS / Hono / Convex / Tailwind）。
- 公開リポジトリ17件（全て Public、説明表示なし。URL 形式は https://source.tanstack.com/@sc30gsw/<名前> ）: osechi-ui、next13-airbnb-clone、plan-trip（open issue 7）、next15-slack-clone、fullstack-remix-app、react-native-memo-app、cairn、netflix-clone、organized-kindle-record、fate-hono-turso-sample、tanstack-rpc-comparison、space-x-changelogs、sc30gsw、ai-dashboard-with-generative-ui、resume、claude-code-customes、doggy-path。
- GitHub 同期表示は osechi-ui のみ。他16件は2026-12-24更新表示。GitHub の公開リポジトリ18件との対応は、threadbear（fork）が Source 側一覧に無い点が差分であり、対応関係の精査は深掘り工程。
- osechi-ui 詳細: MIT、main、410 branches、9,918 commits、PR Open 23 / Closed 881 / All 904、open issue 0、CI 一覧公開、ルート README 表示なし。Solid 2.0 向けコンポーネントライブラリで formal/・.agents/・.claude/ 等を含む。GitHub 対応 URL への直接リンクは画面で未確認（推測で補わない）。
- 残る未確認: 非公開リポジトリの有無は公開画面では確認不可（oq-001）。
- 台帳化の要否: 深掘り工程で Source 用の台帳を起こし、17件を台帳化する。osechi-ui は実質的な成果物として精読対象。

## SkillMD（sc30gsw）

- 測定: 検索で発見（2027-01-01）。https://skillmd.com/u/sc30gsw に本人名義スキル複数（agent-browser、tanstack-start、git-pr、sdd-pr 等、2026-09公開）。
- 台帳化の要否: 成果物の置き場として棚卸し対象。深掘り工程で全件列挙し、実質的なスキルは台帳化する。

## Open VSX / VS Code Marketplace（sc30gsw）

- 測定: 2026年1月分の遡行（2027-01-01走査）で、本人の投稿から成果物の置き場として発見した。VS Code 拡張「Terminal First Editor」（publisher: sc30gsw）。
- 投稿時点のリンク先: VS Code Marketplace https://marketplace.visualstudio.com/items?itemName=sc30gsw.terminal-first-editor （2026-01-23告知）、Open VSX https://open-vsx.org/extension/sc30gsw/terminal-first-editor （2026-01-27、verified の告知）。
- 現在の状態（2027-01-01確認）: Marketplace は404、Open VSX は Extension Not Found 表示で公式 API（/api/sc30gsw/terminal-first-editor）も404。
- 現況調査（読めないものは検索と別経路で調査する恒常規則に従う）: Web検索（「Terminal First Editor」sc30gsw）、site検索（open-vsx.org、marketplace.visualstudio.com）、GitHub 公開リポジトリ18件の一覧照合を行ったが、移転・改名先や対応リポジトリは見つからなかった。削除・非公開化・改名のいずれかは未確認であり、無いと断定しない。
- 台帳化の要否: 情報源として登録済み（open-vsx-terminal-first-editor、vscode-marketplace-terminal-first-editor）。2026年2月以降の遡行で続報・新URLが出たら更新する（oq-002）。

## その他の置き場

- Open VSX / VS Code Marketplace は上記のとおり発見・登録済み。GitLab、Hugging Face、npm、Grok Bot テンプレート共有等: プロフィール・直近投稿・リンク先と X 検索の範囲では本人のアカウントへのリンクは見つかっていない。未確認であり、無いとは断定しない（oq-002）。読めないものは検索機能と別経路で調査してから未確認とする（恒常規則の正本は `~/AGENTS.md` の同名項目）。
- 発見時の手順: X 遡行と Zenn 精読で言及・リンクを見つけたら、その場で `data/sources.json` へ登録し、この棚卸しへ反映する（手順の正は `docs/x-sweep-procedure.md` のリンク先の扱い）。
