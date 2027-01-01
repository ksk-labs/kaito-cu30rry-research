# 時系列記録：kaito（@cu30rry_）

kaito（柿海斗）の AI エージェント開発に関する投稿・発言・出来事を、日付順（古いものから新しいものへ）に記録する台帳。本調査と月次追跡・前方キャッチアップでここへ追記していく。

## 記録形式

各項目は次の形で書く。

```markdown
### YYYY-MM-DD: <出来事／発言の短い見出し>

- 要約: <何が起きたか・何を言ったかを日本語で簡潔に>
- 原文引用: "<本人の言葉の短い引用（原語のまま）>"（引用できない場合は「引用なし」とし、理由を書く）
- 情報源: <data/sources.json の id>（複数可）
- 出所の確かさ: 高／中／低（根拠を一言添える）
- 内容の裏付け: あり（裏付けの情報源 id）／なし／対象外（発言の存在自体が主題の場合など）
- 主張の状態: 新規／再確認された／改訂された／触れられていない（対象の主張が既出の場合に使う）
- メモ: <文脈、未確認点、関連する未解決の問い（docs/open-questions.md の id）など>
```

規則:

- 日付は Asia/Tokyo の日付。時刻まで書く場合は ISO 8601 形式でタイムゾーンのオフセットを必ず付ける（日付・時刻規則の正は muse-workspace README「ファイル名と配置」であり、ここには複写しない）。
- 情報源は `data/sources.json` に登録済みのものだけを使う。新しい情報源が要るときは先に登録する。
- 格付け3の情報源だけを根拠に項目を作らない。手がかりとして使った場合は、一次情報で確認できるまで「内容の裏付け: なし」とし、その旨をメモに残す。
- 記録単位は5要素（内容、日時、出所＝情報源 id、参照先リンク、裏付け状態）を必須とする。参照先リンクは情報源エントリの URL と、項目が依拠する個別資料の URL で示す。
- 動画については README の動画の格付けに従う。第三者アップロードで音声確認をした場合は、編集・完全性・イベント特定の留保をメモに必ず書く。
- 数字や固有名詞は情報源の表記のまま写し、食い違いがあれば両方を記録して未解決の問いに送る（勝手に丸めない）。

## 記録

土台構築（2027-01-01）の初期確認と、2026年分の月単位遡行で確定した事実を記録する。2026年1月分（本人投稿3件、純粋リポスト6件は対象外）と2026年2月分（本人投稿3件、うち実質的2件、純粋リポスト4件は対象外）と2026年3月分（本人投稿39件、うち実質的35件、純粋リポスト15件は対象外。03-01〜03-15は本人投稿なし）は統合済み。各チャンネルの精読は深掘り工程で行う。

### 2026-01-23: VSCode拡張「Terminal First Editor」を公開したと告知した

- 要約: Claude Code 等の CLI を Cursor 等で使う際のターミナル配置を解決する VSCode 拡張「Terminal First Editor」を作ったと告知した。セッション管理とターミナルの右配置ができるという。
- 原文引用: 引用なし（投稿の要旨のみ記録）
- 情報源: x-2014658235102593425、vscode-marketplace-terminal-first-editor
- 出所の確かさ: 高（2027-01-01 の2026年1月分遡行で本人の投稿を個別ページ確認）
- 内容の裏付け: なし（リンク先の VS Code Marketplace は2027-01-01確認時点で404であり、拡張の実在を現在の公開ページでは裏付けられない。検索と別経路の調査結果は docs/non-x-inventory.md）
- 主張の状態: 新規
- メモ: 参照先: https://x.com/cu30rry_/status/2014658235102593425 、https://marketplace.visualstudio.com/items?itemName=sc30gsw.terminal-first-editor 。現在到達できない理由（削除・非公開化・改名等）は未確認であり、無いと断定しない（oq-002）。

### 2026-01-27: 「Terminal First Editor」が verified されたと告知した

- 要約: 自作の VS Code / Cursor 拡張「Terminal First Editor」が verified された喜びを述べ、利用をお願いした。
- 原文引用: 引用なし（投稿の要旨のみ記録）
- 情報源: x-2016063008204857767、open-vsx-terminal-first-editor
- 出所の確かさ: 高（2027-01-01 の2026年1月分遡行で本人の投稿を個別ページ確認）
- 内容の裏付け: なし（リンク先の Open VSX は2027-01-01確認時点で Extension Not Found 表示、公式 API も404。verified の事実を現在の公開ページでは裏付けられない）
- 主張の状態: 再確認された（2026-01-23 の公開告知に続く続報）
- メモ: 参照先: https://x.com/cu30rry_/status/2016063008204857767 、https://open-vsx.org/extension/sc30gsw/terminal-first-editor 。現況調査は docs/non-x-inventory.md、主張監査 claim-006。

### 2026-01-31: Clerk の MCP サーバーを歓迎し、ドキュメントのインデックス提供を求めた

- 要約: Clerk の MCP サーバーを歓迎しつつ、Next.js のようにドキュメントのインデックス提供があれば更に良いと述べた（@timneutkens の2026-01-28投稿への引用）。
- 原文引用: 引用なし（投稿の要旨のみ記録）
- 情報源: x-2017417854371643730、clerk-mcp-changelog-2026-01-20
- 出所の確かさ: 高（2027-01-01 の2026年1月分遡行で本人の投稿を個別ページ確認）
- 内容の裏付け: あり（clerk-mcp-changelog-2026-01-20。Clerk の MCP サーバー自体の存在は公式 changelog で確認できる。ドキュメントのインデックス提供の要否は本人の見解）
- 主張の状態: 新規
- メモ: 参照先: https://x.com/cu30rry_/status/2017417854371643730 、https://clerk.com/changelog/2026-01-20-clerk-mcp-server 。エージェントが読めるドキュメント提供への関心として追う。

### 2026-02-10: Claude Code Agent Teams のチーム設計と自動化の限界を記事にした

- 要約: Claude Code Agent Teams のチーム編成を自動化する team-builder スキル（本人の環境の24エージェント×83スキルから最適な組み合わせを自動選定し1コマンドでデプロイする）を作り、その設計と、効果があったのは自動化そのものではなく設計パターンの体系化とアンチパターンの蓄積だったという結論を Zenn 記事にまとめて告知した。自動選定やスキル注入の効果は限定的だったとする。
- 原文引用: 引用なし（投稿と記事の要旨のみ記録）
- 情報源: x-2021184158123360380、zenn-article-agent-teams-2026-02
- 出所の確かさ: 高（2027-01-01 の2026年2月分遡行で本人の投稿を個別ページ確認し、リンク先記事を開いて確認）
- 内容の裏付け: あり（zenn-article-agent-teams-2026-02。記事の実在と内容は Zenn 側で確認。24エージェント×83スキルという環境規模の独立した裏付けはなし）
- 主張の状態: 新規
- メモ: 参照先: https://x.com/cu30rry_/status/2021184158123360380 、https://zenn.dev/sc30gsw/articles/4eee68a83454a2 。記事内に github.com/sc30gsw/claude-code-customes の team-builder スキル埋め込み。本文の精読は深掘り工程。

### 2026-02-15: RPC 比較記事を書いた

- 要約: State of JavaScript 2025 で RPC 機能を持つフレームワーク（Hono・tRPC・ElysiaJS）が上位だったことを受け、tRPC・oRPC・Hono・ElysiaJS を DX と保守性・OpenAPI 生成の観点で比較する記事を Zenn Publication（enechange_blog）に書いて告知した。総合（DX＋OpenAPI＋拡張性）では ElysiaJS を推し、ほとんどのケースで ElysiaJS を採用しておけばよいとする。
- 原文引用: 引用なし（投稿と記事の要旨のみ記録）
- 情報源: x-2022982218101166177、zenn-article-rpc-comparison-2026-02
- 出所の確かさ: 高（2027-01-01 の2026年2月分遡行で本人の投稿を個別ページ確認し、リンク先記事を開いて著者 kaito を確認）
- 内容の裏付け: あり（zenn-article-rpc-comparison-2026-02。記事の実在と結論は Zenn 側で確認。比較の妥当性そのものは本人の見解）
- 主張の状態: 新規
- メモ: 参照先: https://x.com/cu30rry_/status/2022982218101166177 、https://zenn.dev/enechange_blog/articles/6be1b73d3db81b 。記事内に github.com/sc30gsw/tanstack-rpc-comparison 埋め込み。2026-04-23 登壇資料（speakerdeck-rpc-2026）の前提として追う。

### 2026-03-17〜2026-03-18: Environment > Context > Prompt と、環境を育てる考え方を繰り返し述べた

- 要約: Claude Opus の優位と Environment > Context > Prompt という優先順位、生成AI活用には基礎力・設計力が要ること、AIは環境とコンテキストであり仕様書を一元管理すべきこと、AI環境はプロジェクトとともに育てるものだという考えを、引用と投稿で繰り返し述べた。ハーネスは environment engineering の一部だという2026-03-27の投稿も同じ線にある。
- 原文引用: 引用なし（投稿の要旨のみ記録）
- 情報源: x-2033694170607718898、x-2033802090116747707、x-2034243433007898678、x-2034247790050914525、x-2037479408492331044
- 出所の確かさ: 高（2027-01-01 の2026年3月分遡行で本人の投稿を個別ページ確認）
- 内容の裏付け: 対象外（本人の見解・方法論の表明が主題）
- 主張の状態: 新規
- メモ: 参照先: https://x.com/cu30rry_/status/2033694170607718898 、https://github.com/affaan-m/ECC 。主張監査 claim-008。2026年9月の pstack 一本化（claim-001）の前提として追う。

### 2026-03-21: ElysiaJS用CLIツールを公開したと告知した

- 要約: ElysiaJS 用 CLI ツールを GitHub（sc30gsw/elysiajs-cli）で公開したと告知した。
- 原文引用: 引用なし（投稿の要旨のみ記録）
- 情報源: x-2035164448533684539、github-elysiajs-cli
- 出所の確かさ: 高（本人の投稿を個別ページ確認）
- 内容の裏付け: なし（リンク先は2027-01-01確認時点で404。Web検索でも移転・改名先は見つからず、現在の公開ページでは裏付けられない）
- 主張の状態: 新規
- メモ: 参照先: https://x.com/cu30rry_/status/2035164448533684539 、https://github.com/sc30gsw/elysiajs-cli 。現況調査は docs/non-x-inventory.md。

### 2026-03-24: Claude Code フロントエンド特化設定のまとめ記事を公開した

- 要約: Claude Code のフロントエンド特化設定をまとめた Zenn 記事（enechange_blog）を告知した。同日、Sakana Chat の公開と解説についても投稿した。
- 原文引用: 引用なし（投稿の要旨のみ記録）
- 情報源: x-2036338371879178616、zenn-article-claude-code-frontend-2026-03、x-2036277621588369585
- 出所の確かさ: 高（本人の投稿を個別ページ確認）
- 内容の裏付け: あり（zenn-article-claude-code-frontend-2026-03。記事の実在はリンク先で確認。本文の精読は深掘り工程）
- 主張の状態: 新規
- メモ: 参照先: https://zenn.dev/enechange_blog/articles/9288d67beed7b4 。

### 2026-03-28〜2026-03-30: VSDD の Claude Code プラグイン（vsdd-claude-code）を公開し、Zenn で解説した

- 要約: 原典 VSDD（dollspace-gay の Gist）を改変した vsdd-claude-code を GitHub で公開し、ワークフロー・原典からの改変点・導入方法を返信で説明した。2026-03-30には VSDD の Claude Code プラグインを作ったことを Zenn（enechange_blog）で解説し、shio の OcDD と自分の VSDD が Zenn トレンド入りしたと述べた。
- 原文引用: 引用なし（投稿の要旨のみ記録）
- 情報源: x-2037803507718439365、x-2037803606481698965、x-2037803652916957549、x-2037803782474723398、x-2038363468676604036、x-2038573541411696700、github-vsdd-claude-code、zenn-article-vsdd-plugin-2026-03、gist-vsdd-original
- 出所の確かさ: 高（本人の投稿を個別ページ確認）
- 内容の裏付け: なし（GitHub リポジトリは2027-01-01確認時点で404。検索で sc30gsw/vcsdd-claude-code が見つかったがそちらも API 404 であり、現在の公開ページでは裏付けられない。Zenn 記事の実在はリンク先で確認できる）
- 主張の状態: 新規
- メモ: 参照先: https://github.com/sc30gsw/vsdd-claude-code 、https://zenn.dev/enechange_blog/articles/1373752d9713b3 、https://gist.github.com/dollspace-gay/42a468f5c8da0f9d43c9c1e6ee77a6f3 。現況調査は docs/non-x-inventory.md、主張監査 claim-009。2026年9月の SDD・VSDD・VCSDD の経緯（claim-001）の起点として追う。

### 2026-10-02: Zenn で pstack の書籍を公開した

- 要約: Zenn で初の本として、Cursor の pstack を解説する書籍「Cursor pstack AIエージェントに開発を任せる環境をつくる ―月2,500件のPRを支えた開発基盤とは？」を公開し、X の固定投稿で告知した。pstack がなぜエージェントとの開発を圧倒的に進められるのかに加え、全 Skill・Principles・Playbook を詳細に解説するとのこと。
- 原文引用: 引用なし（固定投稿の要旨のみ記録し、全文は台帳の gist と情報源でたどれる）
- 情報源: x-2106016427430043753、zenn-book-pstack
- 出所の確かさ: 高（本人の固定投稿とリンク先の書籍ページを開いて著者を確認）
- 内容の裏付け: あり（zenn-book-pstack。書籍の実在と公開日は Zenn 側で確認。月2,500件のPRという数値自体の裏付けはなし）
- 主張の状態: 新規
- メモ: 参照先: https://zenn.dev/sc30gsw/books/080faba713547b 。書籍本文の精読は深掘り工程（プロジェクト記録の次のアクション）。

### 2026-12-28: TanStack Source を No.1 の Git Forge と評価した

- 要約: TanStack Source を自分の中では No.1 の Git Forge になったとし、使って5日くらい経つが良すぎて、予算が許せば GitHub を本当に捨てたいと思えるレベルだと述べた。意図や会話履歴を Diff（PR）に紐付けられる、リポジトリのアーキテクチャを自動生成する、Artifact 投稿等の Agent Native な機能が豊富で便利だとする。
- 原文引用: 引用なし（投稿の要旨のみ記録）
- 情報源: x-2137527232914669978
- 出所の確かさ: 高（本人の投稿を直接確認）
- 内容の裏付け: あり（tanstack-source-sc30gsw、tanstack-source-osechi-ui。検索でアカウントを特定し、公開リポジトリ17件と osechi-ui の PR 904件・CI 公開表示をログインなしで確認。評価そのものは本人の見解）
- 主張の状態: 新規
- メモ: 参照先: https://x.com/cu30rry_/status/2137527232914669978 、https://source.tanstack.com/@sc30gsw 。非公開リポジトリの有無のみ未確認（oq-001）。GitHub 以外の置き場の全容は oq-002。

### 2026-12-31: 2026年の振り返りで pstack 一本化の経緯を述べた

- 要約: 2026年は激動の1年で pstack がここまで連れてきてくれたとし、8月の Cloud Agents 記事のバズと X 運用再開、9月の SDD・VSDD・VCSDD・敵対的レビュー・Markdown を捨て pstack に1本化、10月の pstack 本執筆などを挙げた。
- 原文引用: 引用なし（投稿の要旨のみ記録）
- 情報源: x-2138625218096566643
- 出所の確かさ: 高（本人の投稿を直接確認）
- 内容の裏付け: なし（8月の記事と9月の経緯は2026年分の遡行で裏付ける対象）
- 主張の状態: 新規
- メモ: 参照先: https://x.com/cu30rry_/status/2138625218096566643 。外部リンクなし。

### 2026-12-31: pstack は開発タスクでは将来不要になるが、入口・出口の Skill は使い続けると述べた

- 要約: 将来的に pstack は開発タスクでは不要になると思うが、設計やプロトタイプでは今後もかなり使うとし、2027年は Multi Project に合わせたワークフローにするつもりだと述べた。同日の別投稿では、pstack の大部分は縮小され決定論的・実証的にできる開発タスクでは全部外してよい一方、人間が担保・設計すべき入口と出口の質を高める Skill は使い続けるとした。
- 原文引用: 引用なし（投稿の要旨のみ記録）
- 情報源: x-2138581177472618647、x-2138594515606716855
- 出所の確かさ: 高（本人の投稿を直接確認）
- 内容の裏付け: 対象外（本人の見解・方針の表明が主題）
- 主張の状態: 新規
- メモ: 参照先: https://x.com/cu30rry_/status/2138581177472618647 、https://x.com/cu30rry_/status/2138594515606716855 。2026年9月の pstack 一本化（前項）からの変化として追う。主張監査にも登録済み。

### 2027-01-01: X プロフィールを確認した（調査開始時点の前提情報）

- 要約: 調査開始にあたり X プロフィールを読み取り専用で確認した。表示名 kaito、bio は「Software engineer & Tech lead in Japan. I build software with coding agents - pstack, Devin, Devin Bots, Cursor, GrokBot, Claude Code.」、2020年11月参加、フォロワー8,000、フォロー669、投稿総数1,811件、プロフィールリンクは Zenn（sc30gsw）。
- 原文引用: "Software engineer & Tech lead in 🇯🇵. I build software with coding agents - pstack, Devin, Devin Bots, Cursor, GrokBot, Claude Code."
- 情報源: x-cu30rry-profile
- 出所の確かさ: 高（2027-01-01 16:12-16:18 JST に本人のプロフィールを直接確認。制限表示なし）
- 内容の裏付け: 対象外（プロフィールの表示自体が主題）
- 主張の状態: 新規
- メモ: 参照先: https://x.com/cu30rry_ 、https://zenn.dev/sc30gsw 。月次確認でプロフィールと固定投稿の変化を追う。
