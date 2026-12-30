# CLAUDE.md

aetos382 のリポジトリで共通して使う Renovate の preset を提供するリポジトリ。preset 本体は `presets/*.json`。Renovate 固有の注意点は `.claude/rules/renovate.md` にある。

## ソース管理

`main` ブランチにはコミットしない。トピック ブランチを作ってからコミットする。

## 自作のパッケージと GitHub Actions の指定

`presets/first-party.json` で自作のものを指定するときは、その名前を使えるのが自分だけだと言い切れる場合に限って、ワイルドカードを使う。

- GitHub のものは `aetos382/**` とワイルドカードで指定する。`aetos382/` の下にリポジトリを作れるのは自分だけである。
- NuGet のパッケージは、ID を 1 つずつ書く。`Aetos.*` とは書かない。nuget.org で `Aetos.` の接頭辞を予約していないので、ほかの人も同じ接頭辞のパッケージを公開できる。予約できたら見直す（#99）。

## 検証

- シェル スクリプトを変更したら `shellcheck .devcontainer/*.sh .githooks/*.sh` を実行する。
- `.github/workflows/renovate-config.yml` は他のリポジトリの CI が `@main` で呼ぶ再利用可能ワークフローである。入力や挙動を変えると、マージした時点で全リポジトリの CI に効く。入力を消す・名前を変えるときは、呼び出し元を先に直す。
