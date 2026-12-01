# AGENTS.md（ChatGPT・Codex などのAI向け）

このリポジトリの作業ルールは **[CLAUDE.md](CLAUDE.md)** に書いてあります（Claude 向けの名前ですが、全AI共通です）。作業の前に必ず読んでください。

**新しいチャットを始めたら、まずこのファイルと CLAUDE.md を読む。終わるときは、変えたことを CLAUDE.md かその案件の README に書き残す（次のAIに伝わるように）。**

## AI同士の引き継ぎ（Claude と ChatGPT/Codex・2026-12-01 大村さん）

- **Claude は CLAUDE.md、ChatGPT/Codex は AGENTS.md を読む。** 決まりを足したり変えたりしたら、**両方のファイルに同じことを書く**（片方だけだと、もう一方のAIに伝わらない）
- 新しいチャットを始めたら、まずそのリポジトリの CLAUDE.md・AGENTS.md と、作業する案件の README（引き継ぎ）を読む。終わるときは、変えたこと・次の作業をその案件の README か引き継ぎに書く
- ほかのAIが作業中の案件（README・引き継ぎに「ChatGPTで作業中」などとある）は、勝手にまとめ直したり作り直したりしない。必要なら大村さんに確認する
- 確認用ページの置き方（lp-preview）：1案件＝1フォルダ。決定版はフォルダ直下、ボツ・過去の案は `zz-boto/`。くわしくは lp-preview の CLAUDE.md

とくに大事なこと（2026-12-01）
- 1つの案件は1つのフォルダ。決定版はフォルダ直下、ボツ・過去の案は `zz-boto/` の中
- ほかのAIが作業中の案件のフォルダは、さわらない・まとめ直さない（URLが変わるとお客様に送ったリンクが切れる）
- 確認用ページには `taf-design-official-hp/scripts/mark-preview.py` で帯・目印・検索よけを入れる
- main に push すると GitHub Pages に公開される
