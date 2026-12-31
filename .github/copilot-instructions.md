<!-- AI Context Standard v0.10.3 - Adopted: 2026-12-31 -->
# AI Assistant Initialization Guide — music-scale-study

> **On every session start**: Before responding to the first message, read [`PROJECT_STATUS.md`](../PROJECT_STATUS.md), then put this line at the top of the response:
> `✅ Initialized (music-scale-study) — [現在のタスクを一言で]`

## Repository Context

音階の成り立ちを、振動数の比と音程から説明する教材。対象は中学生で、後で対数を導入する動機の一つにも使う。主な言語は日本語。授業の流れと注意は [README](../README.md) を参照。

## Working Conventions

- このリポジトリは非公開。内容を公開するときは、事前にユーザーに確認する。
- 教材の本体は [`index.html`](../index.html) の1ファイル。インストールもネット接続もなしで開けるようにする。
- 中学生は対数を知らないので、先に「倍の目盛り」を体験させ、「対数」という名前は最後に出す。
- 「よく響く」は協和（倍音が重なること）を指し、物理の共鳴とは分ける。
- 動画を作るときは、`humanomics-youtube`（非公開、`../humanomics-youtube`）の仕組みを参考にする。そこから台本やコードを扱う前に、そのリポジトリの決まりを読む。
- 動画の公開、費用のかかる AI サービスの利用は、事前にユーザーに確認する。
- 動画・音声ファイルと API キーはコミットしない。
- 標準: https://github.com/freesemt/ai-context-standard
