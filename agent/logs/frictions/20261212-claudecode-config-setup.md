# friction

- 記録日: 2026-12-12
- 資材断面: `e4494bb3565118142adb333a63448eb297993cd6`

## 事象一覧

- **[品質不足]**
  - 事象: `agent/claudecode.json` に SchemaStore 許可パターン外の `AskUserQuestion` と `chief.frontmatter.yaml` と重複する `model` を定義したまま PR を作成し、ユーザー指摘による修正・再 push の手戻りが発生した。
  - 原因と対策案: `$schema` 指定付き設定ファイルの設計・検証時に公開 JSON Schema の制約と `agent` 指定時のモデル継承仕様の照合が抜けていたため、`researcher` の調査項目と `checker` の検証項目に JSON Schema 照合を必須化する。
- **[確認不足]**
  - 事象: `chief` が `checker` へ初回検証を委譲した際、`researcher` で確認済みの `Agent(agent_type)` 公式構文の根拠を共有せず、`checker` の推測による誤 Blocker 指摘と再検証の往復が生じた。
  - 原因と対策案: `chief` は新仕様を含む成果物を `checker` へ委譲する際、参照した一次情報の根拠仕様を初回指示に明記し、`checker` も一次情報の確認なしに推測で Blocker 判定しないルールを徹底する。
- **[制約・環境]**
  - 事象: 公式仕様調査が「基本仕様 → ツール一覧/`Skill`制限 → JSON Schema/モデル優先順位」の3回に分割往復し、かつ環境に `claude` CLI と標準 YAML パーサーが不在で簡易検証・実機確認未実施となった。
  - 原因と対策案: 新規ツール導入時は初回調査でスキーマ・全ツール名・権限制御・設定優先順位を網羅的に `researcher` へ指示し、検証ツールの不在による検証限界を早期に把握・共有する。
