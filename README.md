# インターン用ポートフォリオ（Naoki Onda）

サイバーセキュリティのインターンに向けて取り組んだプロジェクトを、**何をしたか・なぜそうしたか・何を学んだか**がわかるようにまとめたリポジトリです。
コードは各プロジェクトのリポジトリにあり、ここでは全体の流れと判断の理由を説明します。

> **English summary:** Portfolio of projects I built while preparing for cybersecurity internships.
> Each project page explains the problem, what I built, how I measured it, what I fixed, and what I learned.

## プロジェクト一覧

| # | プロジェクト | 一言で | 分野 | 主な技術 | 期間 | 状態 |
|---|---|---|---|---|---|---|
| 01 | [secreview](projects/01-secreview/README.md) | Claudeを使ったセキュリティコードレビューCLIを作り、自分のアプリを診断して修正した | AppSec / セキュアコーディング | TypeScript, Claude Code, Zod, Next.js, GitHub Actions | 2026-12 | ✅ 公開済み・修正PR 4件マージ済み |

<!-- 新しいプロジェクトを追加するときは、上の表に1行足して、projects/ にページを作る（下の「追加のしかた」を参照） -->

## 身についたこと（プロジェクト横断）

| 分野 | やったこと | どのプロジェクトで |
|---|---|---|
| 脆弱性の見つけ方・分類 | OWASP Top 10 / CWE で分類、攻撃シナリオと修正方法を説明 | [01](projects/01-secreview/README.md) |
| Webアプリの防御 | CSP、クリックジャッキング対策、入力値の検証、プロトタイプ経由の検証すり抜けの修正 | [01](projects/01-secreview/README.md) |
| サプライチェーン対策 | 依存パッケージの脆弱性 42件 → 0件、GitHub Actions のSHA固定と最小権限 | [01](projects/01-secreview/README.md) |
| ツールの評価 | 正解つきのテストで検出数と誤検知を測定、AIの結果を手作業で確認 | [01](projects/01-secreview/README.md) |
| AIの活用 | LLMの出力をJSONスキーマで固定、ツール権限を絞った安全な使い方 | [01](projects/01-secreview/README.md) |

## このリポジトリの使い方

- **今後の予定** → [TODO.md](TODO.md)（実行する順番の to-do リスト。進んだら ✅ をつけていきます）

- **全体を知りたい方** → 上の一覧から各プロジェクトのページへ。どのページも最初に「30秒でわかる要約」があります。
- **面接で話す準備** → 各ページの「面接で話すポイント」に、話す順番をまとめています。

## 追加のしかた（自分用メモ）

1. [`templates/project-template.md`](templates/project-template.md) をコピーして `projects/NN-名前/README.md` を作る（NN は通し番号）
2. テンプレートの各見出しを埋める（書けない項目は消してOK）
3. この README の「プロジェクト一覧」に1行、「身についたこと」に該当があれば追記
4. コミットして push

## リンク

- GitHub: [@naokiwork](https://github.com/naokiwork)
