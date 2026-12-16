# friction

- 記録日: 2026-12-17
- 資材断面: `7c3a1159ac2a1cb04d4db4144e574932680b66a3`

## 事象一覧

- **[品質不足]**
  - 事象: Elastic Stack 9.6.0 を `xpack.security.enabled=false` で構築し、Kibana の `/api/status` 確認のみで完了報告した結果、ユーザーがブラウザを開いた際に `plugins.streams` と `plugins.esql` による `500 Server Error` が発生し、Minimal Security 構成へ作り直しになった。
  - 原因と対策案: 最新版調査で認証無効時の UI 機能・必須キー要件を確認せず検証も `/api/status` 止まりだったため、Web UI 構築時は `researcher` 調査に UI プラグインの前提条件を含め、`executor`/`checker` 検証で実画面ルートへの疎通と `[ERROR]` なしを確認するルールを追加する。
- **[確認不足]**
  - 事象: Lima VM 上で `127.0.0.1:5601` 待受のまま `http://localhost:5601` で見られると案内し、指摘後も `~/dotfiles/lima/agent_workspace.yaml` の `portForwards: ignore: true` や正確なインスタンス名を確認せず推測の SSH コマンドを案内して往復が生じた。
  - 原因と対策案: VM 環境（`lima-*`）上でホストブラウザから参照する依頼時は、初回調査で `~/dotfiles/lima/` 等の転送設定や実態を確認し、存在しない表記を推測で案内しないよう `chief` の環境確認チェックリストを強化する。
- **[品質不足]**
  - 事象: 初回の `researcher` 報告に Logstash の設定キーが `api.http.host` と記載されていたにもかかわらず、`chief` が `executor` への指示で旧来の `http.host` を指定したため、初期起動時に `FATAL` 再起動が4回発生し後の監査でログ切り分けの追調査が必要になった。
  - 原因と対策案: `chief` が `researcher` の一次仕様報告を `executor` へ委譲指示へ落とし込む際、設定キーや制約を旧知識で上書きせず調査結果と照合して明記する運用を徹底する。
