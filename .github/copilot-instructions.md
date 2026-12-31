<!-- AI Context Standard v0.10.3 - Adopted: 2026-12-31 -->
# AI Assistant Initialization Guide — music-scale-study

> **On every session start**: Before responding to the first message, read [`PROJECT_STATUS.md`](../PROJECT_STATUS.md), then put this line at the top of the response:
> `✅ Initialized (music-scale-study) — [現在のタスクを一言で]`

## Repository Context

音階の成り立ちを、振動数の比と音程から説明する教材。対象は中学生で、後で対数を導入する動機の一つにも使う。主な言語は日本語。授業の流れと注意は [README](../README.md) を参照。

## Working Conventions

- このリポジトリは公開で、`main` の内容は GitHub Pages（https://freesemt.github.io/music-scale-study/）に出る。push の前にユーザーに確認し、非公開の情報は書かない。
- 教材の本体は [`index.html`](../index.html)、発展の読み物は [`zeta.html`](../zeta.html)。どちらも1ファイルで、インストールもネット接続もなしで開けるようにする。
- 中学生は対数を知らないので、先に「倍の目盛り」を体験させ、「対数」という名前は最後に出す。
- 「よく響く」は協和（倍音が重なること）を指し、物理の共鳴とは分ける。
- 動画の公開、費用のかかる AI サービスの利用は、事前にユーザーに確認する。
- 動画・音声ファイルと API キーはコミットしない。
- 標準: https://github.com/freesemt/ai-context-standard
