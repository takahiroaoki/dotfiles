# friction

- 記録日: 2026-12-04
- 資材断面: `37121f780c4d83a693c6b8c083738a900f80e8e7`

## 事象一覧

- **[制約・環境]**
  - 事象: `agent/opencode.jsonc` の `external_directory` が `~/dotfiles/*` のみ許可だったため、ユーザー指定の参照ディレクトリ（`~/workspace/refs/...`）を読み取れず、権限追加と確認の往復が発生した。
  - 原因と対策案: `opencode.jsonc` の `external_directory` に参照用ワークスペースが含まれていなかったため、`~/workspace/*` 等の参照ディレクトリを事前に許可範囲へ含める運用を整える（本セッションで追加済み）。
- **[ルーティング]**
  - 事象: ユーザーが `opencode.jsonc` へ `~/workspace/*` を追加し「reloadして続行しましょう」と返答した直後に `glob` が再拒否された際、ユーザー側の `/reload` 実行有無を確認する前に `researcher` へ OpenCode V2 仕様調査を委譲し、結果的に `/reload` 実行のみで即解決して調査が回り道となった。
  - 原因と対策案: `opencode.jsonc` の `permissions` 変更反映に `/reload` が必要なケースがあるにもかかわらず、`chief` が反映確認より先に Web 仕様調査へルーティングしたため、`chief.body.md` に「権限・設定変更直後の再拒否時は、まず反映済み（`/reload` 実行有無）を確認してから仕様調査へ進む」方針を補う。
