# dif-sh/homebrew-tap

Homebrew tap for [dif](https://github.com/dif-sh/dif): feature flags and A/B
experiments as Markdown files in your repo, compiled by `dif build` into a
typed TypeScript client.

## Install

```sh
brew install dif-sh/tap/dif
dif --version
```

Upgrade with `brew upgrade dif`. The formula installs the prebuilt `dif`
binary from the matching GitHub release (macOS arm64 and x86_64, Linux arm64
and x86_64).

Other ways to install the same binary: `npm install -D @dif.sh/cli`, or
`curl -fsSL https://dif.sh/install.sh | sh`.

## Then

```sh
cd your-app
dif init
```

Docs: https://www.dif.sh/docs/

## Maintainers

`Formula/dif.rb` is generated in
[dif-sh/dif](https://github.com/dif-sh/dif/tree/main/dist/homebrew-tap). On
each release the workflow there patches the `version` and `sha256` lines and
opens a PR; the merged file is copied here. Don't edit those lines by hand.
