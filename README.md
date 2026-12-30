# .github

このリポジトリーは `maerchen-cloud` 組織共通の設定やドキュメントを管理する。

## コミュニティーヘルスファイル

コミュニティーヘルスファイルとは、GitHub が定めているテンプレートや規約などの特定のファイルを指す。
各リポジトリーに同名のファイルが存在しない場合は、このリポジトリーのコミュニティーヘルスファイルが適用される。

| ファイル | 内容 |
| --- | --- |
| `.github/ISSUE_TEMPLATE/` | Issue のテンプレート |
| `.github/PULL_REQUEST_TEMPLATE.md` | プルリクエストのテンプレート |
| `.github/CONTRIBUTING.md` | 組織共通の開発規約 |

## 再利用可能なワークフロー

| ファイル | 内容 |
| --- | --- |
| `reusable-lint.yml` | 静的解析で違反がなく、整形による差分もないことを検証する |
| `reusable-secret-scan.yml` | シークレットの混入を検査する |
| `reusable-pull-request-title.yml` | プルリクエストのタイトルを検証する |
| `reusable-add-to-project.yml` | private のリポジトリーの Issue を組織の Project に追加する |

各リポジトリーは次のように再利用可能なワークフローを呼び出す。

```yaml
jobs:
  lint:
    uses: maerchen-cloud/.github/.github/workflows/reusable-lint.yml@main
```

lefthook の検査に依存関係のインストールなどの準備が必要な場合は、`reusable-lint.yml` の `setup-task` を指定する。
`setup-task` には、呼び出し元のリポジトリーで定義した mise のタスクの名前を書く。
指定したタスクは、lefthook の検査より前に実行される。

```yaml
jobs:
  lint:
    uses: maerchen-cloud/.github/.github/workflows/reusable-lint.yml@main
    with:
      setup-task: <タスクの名前>
```

## Renovate

`default.json` では、組織共通の Renovate のプリセットを定義する。
各リポジトリーは、`renovate.json` の `extends` で、次のようにこのプリセットを参照する。

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["local>maerchen-cloud/.github"]
}
```

このリポジトリー自身の `renovate.json` も、ほかのリポジトリーと同じ書き方で `default.json` を参照している。

## セットアップ

1. 次をインストールする

   - [mise](https://mise.jdx.dev/getting-started.html)
   - [GitHub CLI](https://cli.github.com/)
   - [Claude Code](https://code.claude.com/docs/en/overview)

2. 設定ファイルを信頼する

   ```bash
   mise trust
   ```

3. 開発環境を構築する

   ```bash
   mise run setup
   ```

4. GitHub CLI と Claude Code を認証する

   ```bash
   gh auth login
   claude auth login
   ```

5. dotfiles を配置する

   ```bash
   chezmoi init --apply maerchen-cloud/dotfiles
   ```

### Dev Container

Dev Container を使用して開発することもできる。
VS Code と Dev Containers 拡張機能が必要である。

1. VS Code で、このリポジトリーをコンテナーで開く
   - コンテナーの作成時に、[セットアップ](#セットアップ)の手順 1 から 3 が自動で実行される
2. コンテナー内のターミナルで、[セットアップ](#セットアップ)の手順 4 と 5 を実行する
   - 認証情報と dotfiles は名前付きボリュームで共有されるため、2 つ目以降のコンテナーでは実行しなくてよい

次の名前付きボリュームは、同じマシン内のほかのコンテナーと共有される。

| ボリューム | 内容 | マウント先 |
| --- | --- | --- |
| `claude-code-config` | Claude Code の設定と認証情報 | `~/.claude/` |
| `gh-config` | GitHub CLI の設定と認証情報 | `~/.config/gh/` |
| `chezmoi-source` | chezmoi のソースディレクトリー | `~/.local/share/chezmoi/` |

## 開発

### コミット

コミットメッセージは Conventional Commits に準拠する。
lefthook の `commit-msg` フックが検証するため、準拠しない場合はコミットできない。

### 静的解析

lefthook の `pre-commit` フックが静的解析を実行し、整形した内容をステージする。
手動で静的解析を実行する場合は次のコマンドを使用する。

```bash
lefthook run pre-commit --all-files
```

## ドキュメント

| ドキュメント | 内容 |
| --- | --- |
| [コントリビューションガイド](.github/CONTRIBUTING.md) | 組織共通の開発規約 |
