# renovate-presets

aetos382 のリポジトリで共通して使う [Renovate](https://docs.renovatebot.com/) の preset。

## 使い方

リポジトリの `renovate.json` で preset を `extends` する。

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": [
    "github>aetos382/renovate-presets//presets/default",
    "github>aetos382/renovate-presets//presets/devcontainer"
  ]
}
```

preset はこのリポジトリのデフォルト ブランチから読み込まれる。preset を変更すると、参照しているすべてのリポジトリに次回の Renovate の実行から反映される。

## preset

各 preset の設定内容は、JSON ファイルの `description` を参照。

### `github>aetos382/renovate-presets//presets/default`（[presets/default.json](presets/default.json)）

すべてのリポジトリで使う基本の設定。

automerge では、GitHub の自動マージ機能を使わず、CI の成功を確かめてから Renovate がマージする（`platformAutomerge` を `false` にする）。GitHub の自動マージ機能は必須のステータス チェックしか待たないので、必須のチェックがないリポジトリでは、CI の結果を待たずにマージされるためである。

Dockerfile の `ENV` / `ARG` で宣言した `XXX_VERSION` と、GitHub Actions のワークフローや `action.yml` の `XXX_VERSION: ...` というキーは、直前の行に `# renovate:` コメントを書くと Renovate が更新する（Renovate 組み込みの `customManagers:dockerfileVersions` と `customManagers:githubActionsVersions`）。コメントには `datasource` と `depName` に続けて、必要に応じて `packageName`、`versioning`、`extractVersion`、`registryUrl` をこの順で書ける。

```dockerfile
# renovate: datasource=github-releases depName=koalaman/shellcheck
ARG SHELLCHECK_VERSION=v0.11.0
```

```yaml
env:
  # renovate: datasource=npm depName=renovate
  RENOVATE_VERSION: 44.115.3
```

`renovate.json` の `constraints.ghActionsLock` に書いた [gh-actions-lock](https://github.com/github/gh-actions-lock) のバージョンも Renovate が更新する。これは Renovate が `.github/workflows/actions.lock` を作り直すときに使うバージョンである。同じ拡張機能のバージョンを `# renovate:` コメント付きで別の場所（`presets/devcontainer` の `.devcontainer/*.sh` など）にも書いている場合は、同じプル リクエストで一緒に更新される。

```json
{
  "constraints": {
    "ghActionsLock": "v0.1.6"
  }
}
```

Renovate の CLI（npm パッケージの `renovate`）のバージョンを `# renovate:` コメントで追従させている場合、その minor と patch の更新は automerge する。Renovate の設定の検証にしか使わず、更新の頻度が高いためである。`presets/devcontainer` の `.devcontainer/*.sh` に書いたバージョンにも効く。

### `github>aetos382/renovate-presets//presets/devcontainer`（[presets/devcontainer.json](presets/devcontainer.json)）

dev container を持つリポジトリで使う設定。

Renovate は `devcontainer-lock.json` を更新できない（[renovatebot/renovate#43169](https://github.com/renovatebot/renovate/issues/43169)）ので、この preset では devcontainer の features の更新を無効にしている。この preset を使うリポジトリには、features を更新するための `.github/dependabot.yml` を置く。

```yaml
# 依存関係の更新は基本的に Renovate（renovate.json）で行う。
# devcontainer の features だけは、Renovate が devcontainer-lock.json を更新できないため Dependabot で更新する。
version: 2
updates:
  - package-ecosystem: devcontainers
    directory: /
    schedule:
      interval: weekly
      timezone: Asia/Tokyo
    cooldown:
      default-days: 3
```

`.devcontainer/*.sh` に書いたツールのバージョンを Renovate に更新させるには、`XXX_VERSION='...'` の直前の行に `# renovate:` コメントを書く。コメントには `datasource` と `depName` に続けて、必要に応じて `packageName`、`versioning`、`extractVersion` をこの順で書ける。

```bash
# renovate: datasource=github-releases depName=koalaman/shellcheck
SHELLCHECK_VERSION='v0.11.0'
```

### `github>aetos382/renovate-presets//presets/dotnet`（[presets/dotnet.json](presets/dotnet.json)）

.NET のリポジトリで使う設定。

`global.json` の SDK のバージョンと devcontainer の dotnet feature の `version` をそろえて更新する。ただし `version` が `10.0.100` のように 3 つの部分からなるバージョン番号でない場合（`lts` や `10.0` など）は対象外になる。

Roslyn のパッケージ（`Microsoft.CodeAnalysis.*`。テスト用の `Microsoft.CodeAnalysis.*Testing*` を除く）は、ほかの .NET のパッケージとは別のプル リクエストで更新し、automerge しない。アナライザーとソース ジェネレーターは、.NET SDK のコンパイラーより新しい Roslyn を参照していると読み込まれず（CS9057）、Roslyn のパッケージは、それを含む .NET SDK より先に公開されるためである。.NET SDK のコンパイラーが追い付いてからマージする。

### `github>aetos382/renovate-presets//presets/first-party`（[presets/first-party.json](presets/first-party.json)）

aetos382 が公開しているパッケージと GitHub Actions の設定。`presets/default` が読み込むので、リポジトリの `renovate.json` には書かない。

自作のものは、公開から 3 日の待機期間を置かずに更新する。待機期間は、侵害されたバージョンをほかの利用者が見つけるのを待つためのものだが、自作のものにはほかの利用者の目が入らず、待っても効果がないためである。minor と patch の更新は、CI が成功すれば automerge する（NuGet のパッケージの automerge は `presets/dotnet` の設定による）。

- NuGet のパッケージは、ID を 1 つずつ書く。nuget.org で `Aetos.` の接頭辞を予約していないので、同じ接頭辞のパッケージをほかの人も公開できるためである。ほかのリポジトリから参照するパッケージを新しく公開したら、ここに足す。
- GitHub Actions は `aetos382/**` で指定する。

devcontainer の features は Renovate で更新していないので、この preset の対象ではない。

## リポジトリ固有のルールを足すときの注意

Renovate は、preset の `packageRules` の後にリポジトリ側の `packageRules` を並べる。後のルールが優先されるため、`presets/default.json` の「major は automerge しない」ルールは、リポジトリ側のルールで上書きされることがある。

リポジトリ側で automerge を有効にするルールには、必ず `matchUpdateTypes` を指定する。preset 同士でも、`extends` で後に書いた preset のルールが後に並ぶので、このリポジトリの preset に automerge のルールを足すときも同じようにする。

## Renovate の設定を CI で検証する

[.github/workflows/renovate-config.yml](.github/workflows/renovate-config.yml) は、呼び出し元のリポジトリの Renovate の設定を `renovate-config-validator --strict --no-global` で検証する再利用可能ワークフローである。設定の誤りは、マージした後に Renovate が設定を読めずに止まるまで気付きにくいので、プル リクエストの CI から呼ぶ。

```yaml
jobs:
  renovate-config:
    uses: aetos382/renovate-presets/.github/workflows/renovate-config.yml@main
```

- `files`: 検証するファイル。空白で区切り、glob も書ける。既定は `renovate.json`。一致するファイルが無いパターンは失敗になる。

検証に使う Renovate のバージョンは、ワークフローに書いてあるもの（このリポジトリの Renovate が更新する）である。

`renovate.json` 以外の名前の設定ファイル（`.github/renovate.json`、`.renovaterc` など）がリポジトリにあると失敗する。設定ファイルを `renovate.json` に揃えて、検証の経路を 1 つにするためである。

preset と同じく、`@main` で参照する。gh-actions-lock は job の `uses`（再利用可能ワークフローの呼び出し）を固定しない（v0.2.0 で確認）ので、タグを打っても呼び出し元の `actions.lock` では固定できない。ワークフローが使う action は、このリポジトリの `actions.lock` で固定している。

## 導入時に必要な作業

- Renovate の GitHub App をリポジトリにインストールする。
- Dependabot alerts を有効にする。
- CI から、上の再利用可能ワークフローを呼ぶ。

## このリポジトリの開発

コミット時に動く pre-commit フック（main への直接コミットの防止）は、Git 2.54 で導入された Config-based hooks として `.gitconfig` に定義している。devcontainer では `.devcontainer/on-create.sh` が `.git/config` に `include.path=../.gitconfig` を追加し、フックが有効になったことを確かめる。devcontainer の外では `git config set --append --local include.path ../.gitconfig` を手で実行する。

次の場合にはフックが動かない。コミット時に警告は出ない（devcontainer では、1 つめは `on-create.sh` が作成時に検出する）。

- Git 2.54 未満の Git では、フックの定義が無視される。
- `include.path` の参照先がない場合、Git はそれを無視する。そのため `.gitconfig` を含まないコミットをチェックアウトしている間は、フックが動かない。

フックが有効かどうかは `git hook list pre-commit` で確かめられる。

### linked worktree での注意

`.git/config` は worktree 間で共有されるので、フックの定義は linked worktree でもメインの worktree の `.gitconfig` から読まれる。一方、フックが実行するスクリプト（`.githooks/*.sh`）は、コミットする worktree のものが使われる。そのため、`.githooks` を含まないコミットを linked worktree でチェックアウトしていると、フックはスクリプトが見つからずに失敗し、コミットできない。
