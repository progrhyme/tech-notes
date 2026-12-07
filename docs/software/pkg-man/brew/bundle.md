# Homebrew Bundle

公式ドキュメント: [Homebrew Bundle, brew bundle and Brewfile](https://docs.brew.sh/Brew-Bundle-and-Brewfile)

Rubyのbundlerのように、brewでインストールするパッケージをBrewfileという構成ファイルにまとめる。

`brew bundle` をオプションなしで実行すると、カレントディレクトリの `Brewfile` を参照する。

2025-04-22 にアーカイブされた [Homebrew/homebrew-bundle](https://github.com/Homebrew/homebrew-bundle) で開発されていた。機能は Homebrew 本体（Homebrew/brew）に統合されている。

SYNOPSIS:

```sh
# Brewfileに基づいてパッケージインストール
brew bundle [install] [OPTIONS]
# Brewfileに入ってないパッケージを削除する（--force がなければ確認する）
# 信頼の登録もリセットされる（下の trusted の注意を参照）
brew bundle cleanup [--force] [OPTIONS]
# インストールされているパッケージリストをBrewfileに書き出す
brew bundle dump [OPTIONS]
```

オプション:

 オプション | 意味
------------|------
 `--global` | グローバルの Brewfile を参照する（下記）
 `--file <File>` | Brewfileを指定する

`--global` が参照するのは、`$HOMEBREW_BUNDLE_FILE_GLOBAL`（設定されていれば）、`${XDG_CONFIG_HOME}/homebrew/Brewfile`（`$XDG_CONFIG_HOME` があれば）、それ以外は `~/.homebrew/Brewfile` または `~/.Brewfile`（Homebrew 7.0.20 の `brew help bundle` で確認）。

参考:

- [Macでのアプリケーションインストールの自動化 - 理系学生日記](https://kiririmode.hatenablog.jp/entry/20200103/1578033722)

## Brewfile

Example:

```Ruby
# macOSでcaskを使う
cask_args appdir: "/Applications"
cask "google-chrome"

brew "bash"
brew "zsh"
brew "git"
brew "vim"
brew "tmux"
brew "direnv"
brew "jq"
brew "the_silver_searcher"
brew "coreutils"
```

!!! note

    - `tap "homebrew/bundle"` は不要。機能が本体に統合されたため
    - `tap "homebrew/core"` と `tap "homebrew/cask"` も、通常は書かなくてよい。Homebrew はデフォルトで、tap のローカルコピーではなく API を使ってインストールする（[Installation](https://docs.brew.sh/Installation) の `HOMEBREW_NO_INSTALL_FROM_API` を参照）
    - RubyのDSLなので、普通に `# ...` でコメントが書ける
        - [Allow comments in Brewfile · Issue #146 · Homebrew/homebrew-bundle](https://github.com/Homebrew/homebrew-bundle/issues/146)

### trusted

非公式の tap の Formula、Cask は、信頼しないとインストールできない（[Tap Trust](tap.md#tap-trust)）。Brewfile では、`tap`、`brew`、`cask` に `trusted:` オプションを指定して信頼できる。

```ruby
# 個別の Formula、Cask を信頼する
brew "user/repository/formula", trusted: true
cask "user/repository/cask", trusted: true

# tap 全体を信頼する
tap "user/repository", trusted: true
```

`tap` では、ハッシュで対象を絞ることもできる。値は tap 内の項目名で、キーは単数形と複数形のどちらも使える。

```ruby
tap "user/repository", trusted: {
  formula:  "formula",
  formulae: ["another-formula"],
  cask:     "cask",
  command:  "command",
}
```

- `brew bundle dump` は、信頼済みの項目を `trusted:` 付きで書き出す。

!!! warning

    `brew bundle cleanup` を実行すると（`--force` を付けるか、確認に同意した場合）、信頼の登録が、対象の Brewfile の内容に合わせてリセットされる。手動の `brew trust` や、別の Brewfile で登録した分は消える。

出典:

- [Brewfile の trusted](https://docs.brew.sh/Brew-Bundle-and-Brewfile#trusted)
- [Tap Trust](https://docs.brew.sh/Tap-Trust)
