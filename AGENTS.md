# AGENTS.md（常駐命令）：kaito（@cu30rry_）調査

このリポジトリで作業するすべてのエージェントへの常駐命令。状態と決定の正本はプロジェクト記録であり、ここには複写しない。

## 適用フローの指定

- 適用フロー: 調査

この指定が固定するのは進め方の手順だけであり、判断の所在（仕様決定・振り分け・統合は調整役、不可逆・公開・費用・利用者本人のアカウント等の境界事項はユーザー）は従来どおり変わらない。

## 最初に読むもの

- `docs/project-record.md`: このプロジェクトの正本記録。作業前に必ず読むこと。
- 規約の正本: リポジトリ `ksk-labs/muse-workspace` の README。

## 常駐命令

- 記録の根拠は一次情報を最優先する。格付け3（第三者の要約・解説）を主張の単独根拠にしない（格付けの定義は README.md が正。動画の特則も README が正）。
- 根拠にする情報源は、まず `data/sources.json`（単一の正）へ登録してから使う。時系列記録からは id で参照する。
- 分からないことは、分からないまま記録に残さない。`docs/open-questions.md` に問いとして追加し、調査の対象に含める。
- 対象者（kaito、@cu30rry_）のアカウントへは読み取りのみ。投稿・返信・いいね・リポスト・ブックマーク・DM はしない。フォローの判断はこのプロジェクトの作業には含めない（プロジェクト記録の決定に従う）。
- X の遡行調査の範囲は 2026-01-01 以降。X 以外のチャンネルは期間を設けず網羅的に扱う（プロジェクト記録の決定履歴が正）。
- 本人のリポジトリ・成果物は GitHub に限らない。TanStack Source 等、投稿・リンク先に出てくる置き場をすべて対象とし、見つけたら情報源台帳へ登録する。
- 読めないものは未確認で止めない。恒常規則の正本は `~/AGENTS.md` の「読めないものは検索と別経路で調査してから未確認とする」項目であり、ここには複写しない。本調査での具体形: アカウント名・置き場が投稿から分からないときは、検索機能と別経路（別ハンドル、リンク先の辿り直し、公式 API、公開ページの直接確認）で特定を試みてから未確認とし、試した経路と再開条件を記録する。
- このリポジトリは公開リポジトリである。ユーザーの個人情報・資格情報を置かない。
- 進捗報告は調査対象の月の完了時と実質投稿の日次ダイジェストのみ（規則の正本は proactivity preferences。途中経過は報告しない）。
- Muse 専用アカウントの境界と、ユーザーに関する情報を外部へ投稿しないことの一般則は `~/AGENTS.md` の当該項目が正であり、ここには複写しない。
- 再開時にこの記録と実態のずれを見つけたら、`docs/project-record.md` の「課題・問題」へ記録する（配線先: repo-doc:kaito-cu30rry-research/docs/project-record.md）。

## コマンド

- 使う: GitHub への読み書きは `~/workspace/custom-connectors/custom.github-ksk-bot/bin/gh_api.py` 経由のみ（使い方は同ディレクトリの CONNECTOR.md）。台帳の検証は `python3 scripts/check_x_ledger.py` と同 `--self-test`。
- 使わない: git の直接操作（この作業コピーは API 経由で同期する）。

## 参照

- プロジェクト記録: `docs/project-record.md`
- ローカル作業コピー: ~/workspace/kaito_cu30rry_research/
- 規約の正本: `ksk-labs/muse-workspace` の README

## Agent skills

### Issue tracker

課題と仕様はローカル Markdown（`.scratch/<feature>/`）で管理する。See `docs/agents/issue-tracker.md`.

### Triage labels

トリアージの役割語彙は既定の5語（needs-triage / needs-info / ready-for-agent / ready-for-human / wontfix）をそのまま使う。See `docs/agents/triage-labels.md`.

### Domain docs

single-context（`GLOSSARY.md` はリポジトリ直下、ADR は `docs/adr/`）。See `docs/agents/domain.md`.
