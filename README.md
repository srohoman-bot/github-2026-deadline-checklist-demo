# github-2026-deadline-checklist-demo

Qiita 記事「年末年始までに確認したい GitHub の期限つき変更チェックリスト」の検証用リポジトリです。
内容は、`pull_request_target` の既定ブロック（2026/12/2〜）を再現するための最小構成だけです。

| ワークフロー | トリガー | 期待する動き |
| ------------ | -------- | ------------ |
| `.github/workflows/label-demo.yml` | `pull_request_target` | 既定ポリシーが適用されていればブロックされる（Startup failure） |
| `.github/workflows/pr-control.yml` | `pull_request` | 比較用。常に実行される |

どちらのワークフローも、PR のコードを checkout せず、シークレットも使いません。

PR を作ってワークフローを起動するための変更です。
