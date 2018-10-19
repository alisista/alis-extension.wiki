## Development Flow

○ メモ

- 開発初心者が参加することを想定しているので、git flowではなくGitHub Flowを採用する

=> [git flowとgithub flowとは？その違いは？](https://qiita.com/mint__/items/bfc58589b5b1e0a1856a)

- 現時点の開発環境で何かトラブルがあったら、ALISハッカー部のDiscordで議論する
- 今後、何か問題が起きるようであれば、開発のルールが変わるかもしれない
<br>

○ ヘルプ
- Githubの共同開発の方法がわからない場合 → 「[【Github】共同開発の環境を整える方法](https://alis.to/yuuki/articles/KeOVbYv5gxbX)」

<br>
○ 開発の手順

- Issueに開発したい内容を投稿する
- ALISハッカー部のDiscord(https://discord.gg/3NfFQy )を確認。その後、「alis_extention」のルームに移動
- 「ALIS Extension」の開発者の１人以上から、賛成票をもらう（誰もいないときは、メンション「@機能」で誰かを呼び寄せる）
<br>

・以下の全ての内容は、賛成票をもらった場合のみ、実行可能

- 自分が開発するのであれば、issueの右サイドにある「assignees」という欄で、自分を「assigne」にする
- 「projects」→「alis_extention」→ 対象Issueを「To do」リストに加える
- 対象Issueを「To do」から「In progress」に移動する（ドラッグ＆ドロップで移動可能）

- Issue番号を確認する
    - ex) https://github.com/alisista/alis-extension/issues/2 であればURLの最後にある　2（#2） がIssue番号
- Issue番号でmasterブランチから新しくブランチを作成する。この際のブランチ名は「feature/（Issue番号）」
    - ex) `git checkout -b feature/2`
- 新しく作成したブランチで機能開発　commit する際にIssue番号をつけるようにするといい
    - ex) `git commit -m "変更メッセージ (#2)"`

- 開発した内容を新しいブランチにpush
- masterブランチにプルリクエストを提出して他の開発者にレビューしてもらう
- レビュー完了後マージ