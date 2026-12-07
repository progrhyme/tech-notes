# Homebrew の Formula

Formula は、パッケージのインストール方法を Ruby で定義したファイル。このページでは、作成、homebrew-core への投稿、Ruby API を扱う。

公式ドキュメント: [Formula Cookbook](https://docs.brew.sh/Formula-Cookbook)

## 雛形の作成（brew create）

`brew create` は、Formulaの雛形を作成する。

```sh
brew create [Options] URL

# 例
brew create https://github.com/progrhyme/shelp/archive/v0.5.0.tar.gz
## カスタムのTapを指定し、Golang向けの雛形を作る
brew create --go --tap progrhyme/taps -v https://github.com/progrhyme/shelp/archive/v0.5.0.tar.gz
```

 Option | 機能
--------|------
 --go | Go 向けの雛形を作る
 --tap | 指定した tap（`user/repo`）に Formula を作る
 -v, --verbose | 冗長ログを表示

## Formula の書き方

Tips:

- `sha256` の値はLinuxだと `sha256sum` コマンドで求められる
    - または、空欄にしておいて `brew fetch --force` すると正しい値を表示してくれるそうだ
- `bottle do ... end` ブロックは、botが自動で足してくれるらしい。

参考:

- https://github.com/syhw/homebrew/blob/master/Library/Contributions/example-formula.rb ... 最初に作るときに参考にしたのだが、実は非公式で、しかもだいぶ古い。2020-06-15現在は、公式にはこういう便利な雛形はなさそう（または、まだ私が見つけてない）

## homebrew-core への投稿

ガイド:

- [How To Open a Homebrew Pull Request — Homebrew Documentation](https://docs.brew.sh/How-To-Open-a-Homebrew-Pull-Request)
- https://docs.brew.sh/Acceptable-Formulae
- [Homebrew/homebrew-core/CONTRIBUTING.md](https://github.com/Homebrew/homebrew-core/blob/master/CONTRIBUTING.md)

メモ:

- 基本的には、ふつうにGitHubでforkして、featureブランチを作成してPull Requestを送る
- ローカルでHomebrewを展開したディレクトリが作業ツリーになる。そこで自分のforkしたリポジトリもremoteに追加する
- ローカルでtestを行ってからPRを送るべし

!!! note

    公式の tap に取り込まれるには、ツールの知名度が必要になる。2026-12-08 時点の [Package Acceptance Policy](https://docs.brew.sh/Package-Acceptance-Policy) では、GitHub リポジトリは、通常、次のいずれかを満たす必要がある。

    申請者 | forks | watchers | stars
    -------|-------|----------|------
    第三者 | 30 以上 | 30 以上 | 75 以上
    リポジトリの所有者など（自己申請） | 90 以上 | 90 以上 | 225 以上

    基準を満たさない場合は、自分の tap で配布する方法がある。

参考:

- [自作ツールをHomebrewに登録したい人生だった - 生涯未熟](https://syossan.hateblo.jp/entry/2018/01/24/192104)

<blockquote class="twitter-tweet"><p lang="ja" dir="ltr">ユーザーがつくまではしばらく brew tap にしておくのがよさそうですね。</p>&mdash; Kazuhiro Sera (瀬良) (@seratch_ja) <a href="https://twitter.com/seratch_ja/status/1272188680526942208?ref_src=twsrc%5Etfw">June 14, 2020</a></blockquote> <script async src="https://platform.twitter.com/widgets.js" charset="utf-8"></script>

Linux 向けの Formula は、2021年10月に `Homebrew/linuxbrew-core` から `Homebrew/homebrew-core` へ移行した（[Homebrew 3.3.0](https://brew.sh/2021/10/25/homebrew-3.3.0/)）。

## Ruby API

https://rubydoc.brew.sh/

### Formula

https://rubydoc.brew.sh/Formula.html

#### bin.install

https://docs.brew.sh/Formula-Cookbook#bininstall-foo

任意のファイルを `bin/` に移して、実行ビットを立てる（`chmod 0555`）。

Examples:

```Ruby
def install
  # fooをインストール
  bin.install 'foo'
  # bar.pyをbarにリネームしてインストール
  bin.install 'bar.py' => 'bar'
end
```

#### .on_linux

https://rubydoc.brew.sh/Formula.html#on_linux-class_method

Linuxでのみ実行されるブロックを作る。

```Ruby
on_linux do
  depends_on "linux_only_dep"
end
```

#### .on_macos

macOSでのみ実行されるブロックを作る。

```Ruby
on_macos do
  depends_on "mac_only_dep"
end
```

#### .version

https://rubydoc.brew.sh/Formula#version-class_method

```Ruby
version "1.2.3"
```

基本はURLからautodetectしてくれるので、それが上手く行かないときに指定するそうだ。

### OS

https://rubydoc.brew.sh/OS.html

Examples:

```Ruby
if OS.mac?
  # for macOS installation
elsif OS.linux?
  # for Linuxbrew installation
end
```
