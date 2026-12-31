# Zenn の記事原稿

Zenn と連携して[記事の原稿](articles/)と[画像](images/)を管理しています。個人ブログの更新には使っていません。

## 記事を書く

Node.js と Yarn を用意し、リポジトリのルートで `yarn install` を実行します。

| 作業 | コマンド |
| --- | --- |
| 記事のひな形を作る | `yarn zenn new:article` |
| 記事の一覧を見る | `yarn zenn list:articles` |
| ブラウザでプレビューする | `yarn zenn preview` |
| 記事を校正する | `yarn textlint "articles/*.md"` |

校正には [textlint の設定](.textlintrc.json) を使います。原稿の形式や公開方法は [Zenn CLI の使い方](https://zenn.dev/zenn/articles/zenn-cli-guide) を参照してください。
