# MILESTONES

[次の一手](GOAL.md) · 実行ループ: [LOOP.md](../LOOP.md) · 運用規約: [AGENTS.md](../AGENTS.md)

計画基準: 2026-12-30 / 28696571ed882717cf2925d7fc6944fd493390ef。
長期方針: [GOAL_LONG_TERM.md](GOAL_LONG_TERM.md)（Plan ID: PLAN-001-loop-health）。短期計画: [ORDER.md](../ORDER.md)。専任ワーカー指示書: [DOT.md](DOT.md)。
状態はこの基準時点の観測であり、実行時にmain/PR/runから再確認する。

## Plan ID と Work ID

|Plan ID|計画ノード|Work IDs|
|---|---|---|
|PLAN-001-loop-health|[GOAL_LONG_TERM.md](GOAL_LONG_TERM.md) 現行実行波（`make test` 緑の維持とLOOP.mdの実行手順に従う最小改善）|READY-001-loop-baseline|

canonical planが適用されるWorkカードの `Plan Ref` はこの表のPlan IDを一つだけ指す。該当する計画がないWorkは `Plan Ref: none (<理由>)` とする。事業ゴールの内容やIDはGOAL_LONG_TERM側に置き、ここでは計画ノードへの参照だけを保持する。

## マイルストーン

|ID|利用者が得る能力・成果|対象WP|完了ゲート|標準作業枠|
|---|---|---|---|---|
|MS-001-verified-baseline|`make test` の緑が検証済みとなり、LOOP.mdの実行手順に従う次改善が安全に進められる|READY-001-loop-baseline|`make test` 全pass(exit 0)の記録。失敗時は最小修正commit + `make lint` pass|1枠|

依存: READY-001-loop-baseline のみ（分岐なし）。
独立して進められる作業: なし（現行波はREADY-001のみ。`docs/` への共有書き込みは逐次行う）。
1枠×約30分は標準枠の単純和。外部待ち・追加修正・実走超過は別で、暦時間保証や大ゴールの残工数ではない。

## 作業カード

### Work READY-001-loop-baseline
Status: ready
Task: Run `make test` at the repository root to establish the verified test baseline; if a test fails, fix the first failing test with a minimal change, or record the all-pass baseline if no test fails.
Acceptance: `make test` output at the work commit shows all tests passed with exit 0; if a fix was required, the fixing commit also passes `make lint` and is committed per the AGENTS.md commit rules.

### READY-001-loop-baseline 補足

- **主旨**: `make test` の検証済みbaselineを固定し、以後のLOOP改善を差分判定可能にする。
- **Plan Ref**: PLAN-001-loop-health
- **ゴール・成果物**: `make test` 全passの記録、または最初の失敗testへの最小修正commit。
- **入力・対象**: リポrootの `Makefile` test target、`tests/` 一式。
- **作業**: `make test` を実行し、失敗があれば最初の失敗testを最小変更で修正する。全passならbaseline記録で完了。
- **完了条件（事前AC）**: 上記 Acceptance 行の通り。
- **必要検証・証拠**: `make test` 出力（exit 0・全pass）。修正時は `make lint` もpass。exit codeだけでなく出力件数を確認する（AGENTS.md §3）。
- **依存・着手条件**: リポrootのMakefileとpython環境。他のready WPなし。
- **担当・変更範囲**: 失敗testの原因箇所のみ。`git add` は変更ファイルのみ（AGENTS.md §1）。deploy・リリース・無権限の対外送信は禁止（LOOP.md）。設定済みTAS routeのPR公開は通常の配達ゲート（明示されたlocal-only/draft-only指定を除く）。
- **待ち・失敗・再開**: 環境不足や外部依存ならwaitingにして理由と解除条件を記録。修正可能な失敗は最小修正で吸収。
- **条件付き不要の判定**: `make test` が既に全passなら修正不要。baseline記録のみでdone。

## 完了と再計画

- 1WPは1振る舞い・1課題・1境界。pending/ready/in_progress/waiting/done/not_neededを区別する。doneにはACと必要な配達ゲートが要る。
- 現在の実行波の終了条件: READY-001-loop-baseline がdone/not_neededで確定した時点。完了時はGOAL_LONG_TERM.mdの段階表に従い、LOOP.mdの実行手順で選んだ次の1件をWork化してreadyにし、GOALのNext ActionをそのWork IDへ移す。
- runtime進捗とraw証拠はrunの結果報告とcommit/PR記録に置く。新しい台帳は作らない。
- 追加修正片は親WPに束縛し、目的・成果・AC・依存を保つ。無関係なbacklogを増やさない。
