# Project Status — music-scale-study

**Last Updated**: 2026-12-31

## 🎯 Current Task

対話型の教材 [`index.html`](index.html) と同じ内容の、教材動画を作る（まだ未着手）。

## 📊 Status Summary

- `index.html`: 5章の教材（聞きくらべ、比と音程の地図、音程の足し算、音階と12平均律、対数）。
- 2026-12-31 にブラウザで主な操作と図を確認した。**音は耳で確認していない**。
- 自動テストはない。

## 🎯 Recent Work

- 2026-12-31: `web-security-workspace` の会話の中で教材を作り、独立したリポジトリにして `humanomics-workspace` に追加した。

## 🎬 動画を作るときの手がかり

`humanomics-youtube/scripts/engine.py` は、Matplotlib の場面、CeVIO AI の掛け合い、字幕から動画を書き出す（2026-12-31 時点で確認）。

- 使えそうな点: 目盛りが「普通」から「かけ算」へ動く場面は、場面の関数にできる。さとうささらを生徒役にする形は中学生向けに合う。
- 足りない点: 音声に並べるのは台詞だけなので、比の音（ドとソなど）を入れる仕組みが必要。台本側の `synthesize` で音の WAV を作れば、`engine.py` を変えずに済むかもしれない（未検証。形式を CeVIO の音声とそろえる必要がある）。
- 未決定: `engine.py` をコピーするか、`../humanomics-youtube` を参照するか。
- CeVIO のキャラクターは非商用の範囲で使う。条件は `humanomics-youtube` の README を参照し、授業で使う前に確認し直す。

## ⏳ Next Steps

1. 音を実際に聞いて、音量と聞こえ方を確かめる。
2. 動画の長さと、登場人物（ささらと先生を使うか）を決める。
3. 台本を書き、絵コンテで確認する。
