## Development Flow

*あとで英語にする

開発初心者が参加することを想定しているので
git flowではなくGitHub Flowを採用する

=> [git flowとgithub flowとは？その違いは？](https://qiita.com/mint__/items/bfc58589b5b1e0a1856a)

手順

- Issueに開発したい内容をあげてDiscordで共有する
- Issue番号を確認する
    - ex) https://github.com/alisista/alis-extension/issues/2 であればURLの最後にある　#2 がIssue番号
- Issue番号でmasterブランチから新しくブランチを作成する
    - ex) `git checkout -b feature/2`
- 新しく作成したブランチで機能開発　commit する際にIssue番号をつけるようにするといい
    - ex) `git commit -m "変更メッセージ (#2)"`
- 開発した内容を新しいブランチにpush
- masterブランチにプルリクエストを提出して他の開発者にレビューしてもらう
- レビュー完了後マージ