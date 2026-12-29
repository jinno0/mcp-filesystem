# mcp-filesystem — 長期方針の見直し

<!-- BEGIN: GENERATED -->

計画確認日: 2026-12-30。基準: jinno0/mcp-filesystem @ 28696571ed882717cf2925d7fc6944fd493390ef。
文書の役割: このリポジトリの長期計画正本（canonical long-term plan）。短期計画は [ORDER.md](../ORDER.md)、実行内容と受入条件は [MILESTONES.md](MILESTONES.md)、次の一手は [GOAL.md](GOAL.md)、専任ワーカー指示は [DOT.md](DOT.md) が持つ。目的は [README.md](../README.md) と [PURPOSE.md](../PURPOSE.md)、実行ループは [LOOP.md](../LOOP.md)、運用規約は [AGENTS.md](../AGENTS.md)。

## 目的と変更してはいけない条件

- 目的: MCP Filesystem Server の継続的な品質維持・改善（README.md および GOAL.md の Active Goal）。
- 最終的な成果と判定範囲: LOOP.md の自律改善ループを健全に回し、`make test` の緑を維持しながら LOOP.md の実行手順に従う最小改善を積み上げる。
- 保護制約・資源・権限: LOOP.md の実行手順・最小変更・禁止事項（無権限のdeploy・リリース・対外送信を含む）、AGENTS.md の検証・commit 規約。権限の追加は行わない。
- 他担当/外部システムとの責務境界: TAS harness が dispatch・worktree 管理・着地を担い、worker は LOOP.md の設定済みTAS routeに従って公開・handoffする。事業ゴール/活動の選択は上流の正本（BGE/Task Packet）が所有し、本書は再選択・変更しない。

## 事業ゴールと計画IDの対応

|Plan ID|Business ID|Goal ID@Revision|Business Activity ID|許可済みTask/Receipt Ref|対象範囲|計画ノード|
|---|---|---|---|---|---|---|
|PLAN-001-loop-health|none（Task Packetに許可済み事業参照なし。リポ目的へ接続）|none（同上）|none（同上）|OI-20261211-169・OI-20261220-446（dot-milestone-loop適用指示）|`mcp_filesystem/` `tests/` `Makefile` `LOOP.md` `docs/` `ORDER.md`|現行実行波: [MILESTONES.md](MILESTONES.md) MS-001-verified-baseline|

IDはTask Packetまたは許可された事業正本の値だけを記す。共有できないIDはtracked fileへ出さず、private task/run metadataだけに保持する。事業参照がない計画は `none` と理由を記し、リポの既存目的に接続する。
Plan IDはリポ内で一意に発行し、文言・commit・再試行で変更しない。同じ目的・事業参照の既存IDがあれば再利用する。
この表のID列が計画キー（`repository ID + Business ID + Goal ID@Revision + Business Activity ID + Plan ID`）。未提供の事業IDはキーに入れない。別台帳や内容hashは作らない。HEAD、日付、説明文、Work状態はキーに含めない。
当該計画を再評価する条件: 上流ID/revision/承認状態の変化、所有者による目的・制約変更、Work受入の完了または失敗、計画スコープ内の新証拠が前提を崩した場合、共通契約変更、リンク欠落・重複の検出。計画キーと受入証拠が有効でスコープ内に差分がなければ全体を再分析しない。

## 全体構造と現在地

|実際の経路/責務|コード・契約|実装/受入/運転の状態|証拠と観測日|残る原因|
|---|---|---|---|---|
|MCP filesystem server 実装|`mcp_filesystem/` `run_server.py`|実装済み（README記載の機能群、pytest suite `tests/` 存在）|`tests/` 9ファイル @2026-12-20|—|
|品質ゲート|`Makefile` (`make test`/`make lint`)、`.pre-commit-config.yaml`|実装済み・最新の全pass証拠なし|Makefile @2026-12-20|test baseline未確立 → READY-001で検証|
|自律改善ループ|`LOOP.md`（spec v5）|運用中|LOOP.md @2026-12-30|—|
|配達経路|設定済みTAS route（dispatch→実行→commit→topic branch push/PR→CI→merge）|運用中（PR #5〜#9 が2026-12-11〜15に着地）|git log @2026-12-30|—|

## 以前の計画から変える判断

|以前の前提・順序|最新の事実|維持/変更/後回し/終了|理由・影響先|
|---|---|---|---|
|計画正本なし（GOAL→MILESTONES のみ、OI-20261210-228で導入）|dot-milestone-loop 適用により Plan ID→Work ID→GOAL→DOT の全経路接続が要求された|変更|本書を計画ノード正本として新設。GOAL/MILESTONESの既存ID・文言は再利用|
|計画正本は `docs/PLAN.md`（OI-20261211-169で新設）|dot-milestone-loop は全リポの正本を `docs/GOAL_LONG_TERM.md`（長期）と `ORDER.md`（短期）に固定|変更|本書へ内容を移行し `docs/PLAN.md` は互換参照のstub化、短期計画 `ORDER.md` を新設。Plan ID・Work IDは不変。影響先: ORDER.md, docs/MILESTONES.md, docs/DOT.md, PURPOSE.md, AGENTS.md|

古い成功・失敗はその候補/条件の記録として保持する。現在の仕様・実績へ付け替えない。

## 到達状態から逆算した段階

|段階|利用者が得る成果|必要な証拠|未達原因・依存|次の実行波に進む条件|
|---|---|---|---|---|
|MS-001 検証済みbaseline|`make test` の全passが記録され、改善の起点が固定される|`make test` exit 0・全pass出力（失敗時は最小修正commit + `make lint` pass）|なし（ready）|READY-001 done後、LOOP.mdの実行手順で選んだ次の1件をWork化|
|MS-002 継続改善|LOOP.mdの実行手順で選んだ改善を最小変更で消化|各改善commit + `make test` 緑|MS-001完了|READY-001 done|
|MS-003 安定運転|自律loopが中断なしに循環する|複数runのdone記録|MS-002の継続|詳細は入力確定時に分割|

現在の実行波は [MILESTONES.md](MILESTONES.md) に約30分単位で定義し、順序・制約の短期計画は [ORDER.md](../ORDER.md) が持つ。
遠い段階の実装詳細は、入力・必要性が確定した時に分割する。
目的・保護条件以外の計画を変えるときは理由、影響する依存、再検証範囲を残す。

<!-- END: GENERATED -->
<!-- BEGIN: HUMAN -->
<!-- END: HUMAN -->
