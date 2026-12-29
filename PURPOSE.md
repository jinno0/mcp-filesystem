# PURPOSE — mcp-filesystem

MCP Filesystem Server（[README.md](README.md)）の継続的な品質維持・改善。
Model Context Protocol 経由で、明示されたディレクトリ内に限定した安全かつ
トークン効率の高い filesystem 操作を提供する。

## 大目標・成功条件

- `make test` の緑を維持しながら、[LOOP.md](LOOP.md) の実行手順に従って最小の改善を積み上げる。
- 変更は最小差分とし、検証済みの作業単位で commit・PR 経路へ渡す。

## 非目標

- deploy・リリース・対外送信（LOOP.md 禁止事項）。
- 新しい driver・daemon・通知経路・台帳の新設。
- 目的・権限の推測による拡張。

## 正本と読み順

|用途|正本|
|---|---|
|現在の目標・次の一手|[GOAL.md](docs/GOAL.md)|
|作業カード・worker指示書|[MILESTONES.md](docs/MILESTONES.md)、[DOT.md](docs/DOT.md)|
|長期方針・計画ノード|[GOAL_LONG_TERM.md](docs/GOAL_LONG_TERM.md)|
|短期計画|[ORDER.md](ORDER.md)|
|実行ループ|[LOOP.md](LOOP.md)|
|運用規約|[AGENTS.md](AGENTS.md)|
