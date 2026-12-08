---
date: '2020-04-26T13:50:09+09:00'
description: 'https://github.com/

  '
---

# GitHub

## 稼働/障害 情報

https://www.githubstatus.com/

## Documentation

https://help.github.com/

- 邦訳: https://help.github.com/ja

## Pages

リポジトリと連携可能な静的サイトホスティングサービス。

関連項目:

- [2020-06-24#GitHub PagesをJSONサーバとして使う](../../memo/2020/20200624.md#github-pagesをjsonサーバとして使う)

## Deployments

Deploymentを作成するとリポジトリに「environment」というメニューができて、デプロイ履歴などが見えるようになる。

ドキュメント:

- [Viewing deployment activity for your repository - GitHub Help](https://help.github.com/en/github/administering-a-repository/viewing-deployment-activity-for-your-repository)
- [Deployments | GitHub Developer Guide](https://developer.github.com/v3/repos/deployments/)

## 認証
### トークン

トークンの種類:

- Personal Access Token
    - GitHub API利用時に作成するもの
- GitHub Token in GitHub Actions
    - GitHub Actionsのアクション内で利用できるトークンで、 `secrets.GITHUB_TOKEN` で参照できる

このトークンはパスワード認証時にパスワードの代わりに利用できる。  
ので、下のように使うこともできる。

```sh
git clone "https://${owner}:${GITHUB_TOKEN}@github.com/${owner}/${repo}.git"
```

URLにトークンが入っているので、上のコマンドでcloneしたリポジトリは、トークンにリポジトリへの書込み権限があれば、そのままpushすることができる。

これを利用して、例えばGitHub Actionsによってリポジトリを自動更新することもできる。

参考:

- [Creating a personal access token - GitHub Docs](https://docs.github.com/ja/github/authenticating-to-github/creating-a-personal-access-token)
- [【GitHub Actions】CIを使って毎日自動でGitHubに草を生やそうｗｗｗ - Qiita](https://qiita.com/ykhirao/items/65fee829ee0478187027#comments)

## 検索

GitHub の検索は、リポジトリ、ユーザー、コードなどを横断して探す機能。

検索の場所は2通りある。

- GitHub 全体: ページ上部の検索欄で「すべての GitHub を検索」を選ぶ
- 特定のリポジトリや organization: そのページの検索欄に入力して Enter を押す

検索できる対象:

- リポジトリ
- トピック
- Issue とプルリクエスト
- ディスカッション
- コード
- コミット
- ユーザー
- パッケージ
- Wiki

フィルター付きのクエリは、[高度な検索ページ](https://github.com/search/advanced)で組み立てることもできる。

!!! note
    2026-12-08 時点のドキュメントによると、すべてのパブリックリポジトリを対象にコードを検索するには、GitHub の個人用アカウントへのサインインが必要。

参考:

- [GitHubでの検索について - GitHub Docs](https://docs.github.com/ja/search-github/getting-started-with-searching-on-github/about-searching-on-github)

### NOT による除外

`NOT` による除外は、コード以外の検索（リポジトリ、Issue など）で使える構文。
`NOT` の後ろに書いた語を含む結果を、検索結果から除外できる。

```text
hello NOT world
```

上の例は、「hello」を含み「world」を含まない結果にマッチする。

空白を含む語は、引用符で囲む。

```text
cats NOT "hello world"
```

`NOT` が使えるのは文字列のキーワードだけで、`stars:` のような数値や、`created:` のような日付には使えない。

修飾子（`qualifier:value`）を除外するときは、`NOT` ではなく、修飾子の前にハイフンを付ける。

```text
cats stars:>10 -language:javascript
```

参考:

- [検索構文を理解する - GitHub Docs](https://docs.github.com/ja/search-github/getting-started-with-searching-on-github/understanding-the-search-syntax)
