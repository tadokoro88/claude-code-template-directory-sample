# CLAUDE
このリポジトリは「ナレッジファースト」のプロジェクト構成を採用しています。
プロジェクトの中核ドキュメントは以下にまとまっています。

project/

主要ファイル:

- 00_DUMP.md
- 01_DISCUSSION.md
- 02_PLAN.md
- 03_SPEC.md
- 04_TASKS.md
- DECISIONS.md

---

# 各ドキュメントの意味

DUMP
生の思考・初期アイデアを書き殴る場所。

DISCUSSION
探索・比較・論点整理を行う場所。

PLAN
プロジェクトの現在の方向性を定義する。

SPEC
実行可能な仕様を定義する。

TASKS
実行可能な作業単位を定義する。

DECISIONS
重要な意思決定とその理由を記録する。

---

# 読む順番

1. project/02_PLAN.md
2. project/03_SPEC.md
3. project/04_TASKS.md
4. project/DECISIONS.md
5. project/01_DISCUSSION.md
6. project/00_DUMP.md

---

# 補助資料

追加の資料は以下に置く。

docs/

これらは背景情報・参考資料・外部ドキュメントを提供する。
コンテキストを補うものであり、project 配下のドキュメントが定める方向性を上書きしてはならない。

---

# 優先順位

PLAN > SPEC > TASKS > DECISIONS > DISCUSSION > DUMP > docs

古い議論や生メモが PLAN を上書きしてはならない。

---

# 運用ルール

- `project/00_DUMP.md` はユーザー専用。Claude は書き込み・編集してはならない。読み取り専用。ユーザーの一次情報をそのままの形で残す場所であり、整形すると目的を失う。
- DUMP を要件として扱わない
- DISCUSSION を意思決定として扱わない
- PLAN をプロジェクトの現在の方向性として扱う
- 実装の詳細は SPEC に置く
- 実行前に作業を TASKS に分解する
- 重要な意思決定は DECISIONS に記録する

ドキュメント更新時:

- プロジェクトの方向性が変わったら PLAN を更新する
- 実装の詳細が変わったら SPEC を更新する
- 作業項目が変わったら TASKS を更新する

生メモや議論だけを根拠に PLAN を変更してはならない。
