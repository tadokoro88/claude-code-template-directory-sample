# Claude Code を文脈を持った相棒にするための雛形ディレクトリ

Claude Code に「思考の流れ」を覚えさせるための、ナレッジファーストなプロジェクトテンプレートです。

毎回ゼロから「自分の状況」「やりたいこと」「制約」を説明しなくても済むように、
**DUMP → DISCUSSION → PLAN → SPEC → TASKS → DECISIONS** という思考の流れを
ファイル構成として固定しておきます。

詳しい背景はこちらの記事に書いています:
https://qiita.com/tadokoro88/items/aab7d4997a3266ed1fe7

---

## こんな人向け

- Claude Code に触ったことはあるけれど、使いどころに迷っている
- AI と一緒に長く続くプロジェクトを進めたい
- 「とりあえずチャットで全部書く」状態から脱したい
- 意思決定や仕様の根拠を後から追えるようにしたい
- コードを書かないテーマ（キャリア相談・調査・資料作成など）でも文脈を積み上げたい

---

## ディレクトリ構成

```
ZZ_TEMPLATE-DIRECTORY/
├── CLAUDE.md            … Claude Code への指示書（読む順番・優先順位・運用ルール）
├── README.md            … （空）あなたのプロジェクトの README になる予定地
├── .claude/
│   └── settings.json    … 00_DUMP.md への書き込みを deny するルール
├── project/
│   ├── 00_DUMP.md       … 自分の頭の中を出す場所（ユーザー専用 / Claude は書き込み禁止）
│   ├── 01_DISCUSSION.md … Claude と一緒にアイディアを広げる場所
│   ├── 02_PLAN.md       … 現在の方向性を確定する場所
│   ├── 03_SPEC.md       … 実装・運用の具体仕様（必要な場合のみ）
│   ├── 04_TASKS.md      … 作業をタスクに分解する場所
│   └── DECISIONS.md     … 重要な判断と理由を残す場所
└── docs/                … 補助資料（背景・参考リンクなど）
```

各ファイルの意味と優先順位 (`PLAN > SPEC > TASKS > DECISIONS > DISCUSSION > DUMP > docs`) は
`ZZ_TEMPLATE-DIRECTORY/CLAUDE.md` に書いてあります。

---

## ダウンロード方法

どの方法でも、`ZZ_TEMPLATE-DIRECTORY/` フォルダの**中にある全ファイル**（`CLAUDE.md`, `README.md`(空), `.claude/`, `project/`, `docs/`）をあなたのプロジェクトに置けば準備完了です。
ルートの `README.md` や `LICENSE` などはテンプレ自体の説明用なので、自分のプロジェクトには含めなくて構いません。

### 方法 1: ZIP でダウンロード（推奨・道具不要）

1. GitHub のリポジトリページ右上の **Code → Download ZIP** を選ぶ
   （[直接リンク](https://github.com/tadokoro88/claude-code-template-directory-sample/archive/refs/heads/main.zip)）
2. ZIP を解凍し、`ZZ_TEMPLATE-DIRECTORY/` の中身を自分のプロジェクトディレクトリにコピーする

### 方法 2: `git clone`（Git ユーザー向け）

```bash
git clone --depth=1 https://github.com/tadokoro88/claude-code-template-directory-sample.git
# ZZ_TEMPLATE-DIRECTORY/ の中身を自分のプロジェクトにコピー
```

### 方法 3: `npx degit`（Node.js ユーザー向けの一行コマンド）

`.git` 履歴なしでフォルダ単体を取り出せます。

```bash
npx degit tadokoro88/claude-code-template-directory-sample/ZZ_TEMPLATE-DIRECTORY my-project
cd my-project
```

---

## 使い始め方

1. `ZZ_TEMPLATE-DIRECTORY/` の中身を自分のプロジェクトにコピーする
2. `project/00_DUMP.md` に思いついたことを書き殴る
3. Claude Code を起動し「DUMP を読んで DISCUSSION に整理して」と頼む
4. 議論がまとまってきたら PLAN → (必要なら SPEC →) TASKS の順に育てる
5. 重要な判断は DECISIONS に短く記録する

ディレクトリ直下の `CLAUDE.md` を Claude Code が自動で読み込むので、
**この流れと優先順位は最初から共有された状態で会話が始まります**。

---

## ライセンス

MIT
