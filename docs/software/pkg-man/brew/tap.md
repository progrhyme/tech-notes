# Homebrew Tap

公式ドキュメント:

- [Taps (Third-Party Repositories)](https://docs.brew.sh/Taps)
- 非公式和訳: [brew tapとは - Qiita](https://qiita.com/saa/items/85ed5e914d424fbf9fd6)

Tap は、Formula、Cask、外部コマンドを配布するリポジトリ。非公式の tap を追加すると、非公式のツールも brew で管理できる。

## コマンド

```bash
brew tap                          # 追加した tap の一覧
brew tap <user>/<repo>            # https://github.com/<user>/homebrew-<repo> を追加
brew tap <user>/<repo> <URL>      # 任意の Git URL から追加
brew untap <user>/<repo>          # 削除
```

GitHub で公開するリポジトリ名は `homebrew-<repo>` にする。コマンドでは `homebrew-` を省略できる。

## Tap Trust

Tap Trust は、非公式の tap のコードを読み込むときに、明示的な信頼（trust）を必要とする仕組み。[Homebrew 6.0.0](https://brew.sh/2026/06/11/homebrew-6.0.0/)（2026-06-11 リリース）からデフォルトで有効になっている。

- tap のコードは、実行したユーザーの権限で動き得る。そのため、非公式の tap は信頼の登録が要る（公式の tap は常に信頼される）。
- `brew tap` で追加しただけでは、信頼されない。
- `brew install <user>/<repo>/<formula>` のように完全な名前でインストールすると、その項目だけが信頼される。
- tap 全体を信頼すると、今後追加されるものも含めて信頼することになる。公式ドキュメントは、必要な Formula、Cask、コマンドだけを信頼することを勧めている。

```bash
brew trust                                    # 信頼済みの一覧
brew trust <user>/<repo>                      # tap 全体を信頼
brew trust --formula <user>/<repo>/<formula>  # Formula を信頼
brew trust --cask <user>/<repo>/<cask>        # Cask を信頼
brew trust --command <user>/<repo>/<command>  # 外部コマンドを信頼
brew untrust <user>/<repo>                    # 信頼を取り消す
```

信頼の登録先は、`$XDG_CONFIG_HOME` があれば `${XDG_CONFIG_HOME}/homebrew/trust.json`、なければ `~/.homebrew/trust.json`（Homebrew 7.0.20 の `brew help trust` で確認）。

環境変数 `HOMEBREW_NO_REQUIRE_TAP_TRUST=1` は、信頼の要求を無効にする。2026-12-08 時点の公式ドキュメントでは非推奨で、後のリリースで削除される予定。

Brewfile で信頼を指定する方法は、[Homebrew Bundle](bundle.md#trusted) を参照。

出典:

- [Tap Trust](https://docs.brew.sh/Tap-Trust)

参考:

- [Homebrewで自作ツールを簡単にインストール可能にする | おそらくはそれさえも平凡な日々](https://songmu.jp/riji/entry/2019-02-22-maltmill.html)
- [2020-06-15#maltmillを使いたかったが動かなかった](../../../memo/2020/20200615.md#maltmillを使いたかったが動かなかった)
