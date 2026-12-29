# CLAUDE.md

## 規約

コントリビューションの規約は @.github/CONTRIBUTING.md に従う。

## 留意点

### 再利用可能なワークフロー

再利用可能なワークフローを変更する場合は、参照しているほかのリポジトリーの CI に影響するため、後方互換性に注意する。

### Renovate

`renovate.json` は `default.json` を参照しているだけのため、Renovate の設定を変更する場合は `default.json` を修正する。
