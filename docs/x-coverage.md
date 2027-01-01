# X 調査の網羅状態：kaito（@cu30rry_）

X 遡行調査（2026-01-01 以降）の網羅状態を月単位で管理する表。手順の正本は `docs/x-sweep-procedure.md`、進捗の正は `.scratch/x-sweep-state.json` であり、この表はその要約である。

## 前提情報（2027-01-01 実測）

- アカウント: kaito（@cu30rry_）、認証バッジあり、2020年11月参加
- bio: Software engineer & Tech lead in Japan. I build software with coding agents - pstack, Devin, Devin Bots, Cursor, GrokBot, Claude Code.
- フォロワー8,000、フォロー669、投稿総数1,811件（2027-01-01 16:12-16:18 JST、読み取り専用で確認。制限表示なし）
- プロフィールリンク: https://zenn.dev/sc30gsw
- 固定投稿: ID 2106016427430043753（2026-10-02 22:40 JST、Zenn 書籍の告知）
- 確認済み範囲: 直近投稿・返信10件（2026-12-31 10:28 〜 2027-01-01 10:17 JST）と、2026-12-28 の TanStack Source 言及投稿、固定投稿。いずれも `data/x-ledger.jsonl` へ取り込み済み（12件、うち実質的10件）
- 未確認: 直近範囲でのリポストの有無、2026年の月別投稿量（oq-003）

## 月別表（2026年）

| 月 | 状態 | 台帳件数（実質的） | 備考 |
| --- | --- | --- | --- |
| 2026-01 | 完了 | 3（3） | 2027-01-01走査（検索 from:cu30rry_ since:2026-01-01 until:2026-02-01、最新タブ、制限表示なし）。検索結果9件、本人の投稿3件（返信0、実質的3件）、純粋リポスト6件は対象外（元投稿: 2026-01-27 @oikon48、01-23 @trq212、01-19 @Tocyuki、01-12 @nukonuko、01-11 @shin135、01-11 @usualoma）。3件とも個別ページでID・時刻・全文・リンク先確定済み |
| 2026-02 | 完了 | 3（2） | 2027-01-01走査（検索 from:cu30rry_ since:2026-02-01 until:2026-03-01、最新タブ、制限表示なし）。検索結果7件、本人の投稿3件（返信・引用0、実質的2件）、純粋リポスト4件は対象外（2026-02-18 @SaltyAom、02-10 @Shin_Engineer、02-06 @bcherny、02-01 @shimabu_it）。3件とも個別ページで確定済み、読めないリンク先なし |
| 2026-03 | 完了 | 39（35） | 2027-01-01走査（検索 from:cu30rry_ since:2026-03-01 until:2026-04-01、最新タブ、制限表示なし）。本人投稿39件（03-16〜03-30、03-01〜03-15は本人投稿なし。実質的35件は個別ページで全文・リンク確定済み）、純粋リポスト15件は対象外（03-31 @gunta85/@dkundel/@nukonuko、03-28 @shio_shoppaize、03-27 @ElectricCapital、03-26 @Offers_inc_、03-25 @aboodman、03-17 @SUNA_SUNA_SUNA/@Oikon48/@dani_avila7、03-14 @shimabu_it、03-12 @Shin_Engineer、03-05 @Shin_Engineer、03-04 @adamwathan、03-02 @stin_factory）。引用投稿の引用元URLは走査報告に含まれず未取得のものがあり、台帳の link_note に明記 |
| 2026-04 | 完了 | 72（50） | 2027-01-01走査（前半・後半に分けて再取得。最初の報告は実在しないstatus IDが混ざっていたため破棄）。本人投稿72件（実質的50件）、純粋リポスト20件は対象外（前半10件: 04-16 @ikemo__、04-16 @ino0123p、04-14 @tannerlinsley、04-13 @Shin_Engineer、04-12 @gorou_178、04-10 @minorun365、04-09 @Shin_Engineer、04-04 @okikusan_public、04-02 @09pauai、03-31 @kspub_kodansha。後半10件: 04-23 @maaai12121×2、04-23 @yamayama_studio、04-21 @shio_shoppaize、04-20 @Offers_jp、04-19 @shio_shoppaize、04-17 @iriya0624、04-16 @ikemo、04-16 @ino0123p、04-12 @gorou_178）。引用投稿の引用元URLは一部未取得で台帳 link_note に明記。本人のZenn記事4件（VCSDD、TanStack Start RSC、claude-doctor、Instant）はリンク先を開いて実在を確認 |
| 2026-05 | 完了 | 11（10） | 2027-01-01走査。本人投稿11件（実質的10件）、純粋リポスト6件は対象外（05-27 @saltyAom、05-27 @yusukebe、05-19 @zenn_dev、05-19 @cnakazawa、05-04 @someone7140、05-02 @Offers_hogehoge）。fate記事はリンク先を開いて実在を確認し、記事内リポジトリ sc30gsw/fate-hono-turso-sample はAPI 200で公開を確認。引用投稿の引用元URLは一部未取得で台帳 link_note に明記 |
| 2026-06 | 完了 | 14（13） | 2027-01-01走査。本人投稿14件（実質的13件）、純粋リポスト1件は対象外（06-18 @keita_kn_web）。Eve記事とGenerative UI記事はリンク先を開いて実在を確認。記事内リポジトリ ai-dashboard-with-generative-ui はAPI 200、my-eve-first-agent はAPI 404で検索でも移転・改名先は見つからなかった。引用投稿の引用元URLは一部未取得で台帳 link_note に明記 |
| 2026-07 | 完了 | 6（2） | 2027-01-01走査。本人投稿6件（実質的2件）、純粋リポスト2件は対象外（07-15 @Offers_jp。08-01 @Offers_jp は範囲外）。引用投稿の引用元URLは未取得で台帳 link_note に明記 |
| 2026-08 | 完了 | 109（98） | 2027-01-01走査。本人投稿109件（実質的98件）、純粋リポスト8件は対象外（08-31 Elon、08-27 shimabu、08-14 Offers、08-05 shimabu、08-04 iktakahiro、08-04 maaai×2、08-01 Offers）。クラウドエージェント記事（zenn-article-cloud-agents-2026-08）はリンク先を開いて実在と内容を確認。引用投稿の引用元URLは一部未取得で台帳 link_note に明記 |
| 2026-09 | 未着手 | 0 | 本人の振り返りでは pstack 一本化の月 |
| 2026-10 | 未着手 | 1（1） | 固定投稿（2026-10-02）のみ取り込み済み。月の走査は未実施 |
| 2026-11 | 未着手 | 0 | |
| 2026-12 | 未着手 | 9（8） | 2026-12-28 と12-31 の投稿のみ取り込み済み。月の走査は未実施 |

2027年分は前方キャッチアップが追う（台帳には2027-01-01 の2件を取り込み済み、うち実質的1件）。
