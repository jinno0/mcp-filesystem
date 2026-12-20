# mcp-filesystem ORDER（短期計画）

<!-- BEGIN: GENERATED -->

計画確認日: 2026-12-20。基準: jinno0/mcp-filesystem @ c9b439b496ef10dded1e04c1c3abd5ca3d459569。
文書の役割: このリポジトリの短期計画。全体計画（長期方針）の正本は [docs/GOAL_LONG_TERM.md](docs/GOAL_LONG_TERM.md)。実行内容と受入条件は [docs/MILESTONES.md](docs/MILESTONES.md)、次の一手は [docs/GOAL.md](docs/GOAL.md)、専任ワーカー指示は [docs/DOT.md](docs/DOT.md) が持つ。

## 対象計画ノードと Plan ID

- Plan ID: **PLAN-001-loop-health** — `make test` の緑を維持しながら LOOP.md 候補順に最小の改善を積み上げる現行実行波。計画キー・事業参照・再評価条件の正本は [docs/GOAL_LONG_TERM.md](docs/GOAL_LONG_TERM.md) の計画ID対応表であり、ここでは複製しない。
- 進む到達点: MS-001-verified-baseline「`make test` の緑が検証済みとなり、LOOP候補順の次改善が安全に進められる」状態。

## 直近の成果と現状

- 2026-12-10: TAS リポジトリ運用標準の入口3ファイル（GOAL/MILESTONES/DOT）適用（PR #3・#4 着地）。
- 2026-12-11: dot-milestone-loop 適用で計画ノード正本を新設（OI-20261211-169、PR #5）・入口同期（PR #6）。
- 2026-12-13〜15: ready-gate 形式適合（PR #7）と commit guard 同期（PR #8・#9）を着地。`make test` の検証済み baseline は未記録で、READY-001 が ready のまま。
- 2026-12-20 照合: 計画キー不変（事業参照なし・Plan ID 同一）。計画スコープ内の差分は docs と tools/commit_guard.py のみで製品コード不変。正本名を docs/GOAL_LONG_TERM.md・ORDER.md へ移行し、ready Work を GOAL の Next Action へ接続する。

## 順序

1. READY-001-loop-baseline — `make test` baseline の検証と記録（ready）。受入条件: [docs/MILESTONES.md](docs/MILESTONES.md#work-ready-001-loop-baseline)
2. MS-001 完了後 — LOOP.md 候補順の次の1件を MILESTONES の ready Work として登録する。Plan ID の再評価条件は docs/GOAL_LONG_TERM.md に従う。

## 制約

- 変更不可の目的・境界: [docs/GOAL_LONG_TERM.md](docs/GOAL_LONG_TERM.md)「目的と変更してはいけない条件」が正本（ここへ複製しない）。
- 実行規約: [LOOP.md](LOOP.md)（1 run = 1 改善、deploy・リリース・対外送信禁止）、[AGENTS.md](AGENTS.md) の検証・commit 規約。
- 本計画は実装・Dot 起動・push/PR/merge を行わない（TAS/harness と着地担当の責務）。

<!-- END: GENERATED -->
<!-- BEGIN: HUMAN -->
<!-- END: HUMAN -->
