# Homebrew Bundle

https://github.com/Homebrew/homebrew-bundle

Rubyのbundlerのように、brewでインストールするパッケージをBrewfileという構成ファイルにまとめる。

オプションなしで実行した場合、カレントディレクトリの `Brewfile` を参照する。

SYNOPSIS:

```sh
# Brewfileに基づいてパッケージインストール
brew bundle [install] [OPTIONS]
# Brewfileに入ってないパッケージを削除する
brew bundle cleanup [--force] [OPTIONS]
# インストールされているパッケージリストをBrewfileに書き出す
brew bundle dump [OPTIONS]
```

オプション:

 オプション | 意味
------------|------
 `--global` | `~/.Brewfile` を見に行く
 `--file <File>` | Brewfileを指定する

参考:

- [Macでのアプリケーションインストールの自動化 - 理系学生日記](https://kiririmode.hatenablog.jp/entry/20200103/1578033722)

## Brewfile

Example:

```Ruby
tap "homebrew/bundle"
tap "homebrew/core"

# macOSでcaskを使う
tap "homebrew/cask"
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

NOTE:

- RubyのDSLなので普通に `# ...` でコメントが書けるらしい
    - [Allow comments in Brewfile · Issue #146 · Homebrew/homebrew-bundle](https://github.com/Homebrew/homebrew-bundle/issues/146)
