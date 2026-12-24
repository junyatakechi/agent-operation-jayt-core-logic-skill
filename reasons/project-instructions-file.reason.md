---
sources:
  S1:
    name: "Claude Code Docs: Memory"
    url: "https://code.claude.com/docs/en/memory"
    checked: "2026-12-24"
---

# プロジェクトの指示のファイルの理由

[判断ファイル](../references/project-instructions-file.md)

## 答え方の理由

### 0. 判断全体

- （根拠）作成者が、メモリファイルの欄に `AGENTS.md` 以外が出るかを聞き、調べた結果をスキルに入れるよう指示した。（決定日：2026-12-24）

### 1. `CLAUDE.md` を足すなら、`@AGENTS.md` と書いて取り込む

1. （知見）`AGENTS.md` の節は、初期設定では、今のフォルダか上の階層に `CLAUDE.md` か `CLAUDE.local.md` があれば、`CLAUDE.md` の側だけを読むとしている。1つのファイルをほかの道具と共有する方法に、`@AGENTS.md` と書いた `CLAUDE.md` を挙げている。（出典：S1）
2. （知見）Claude Code 2.1.353 で、`AGENTS.md` と `CLAUDE.md`、`AGENTS.md` と `CLAUDE.local.md` を並べたフォルダでは、どちらも `AGENTS.md` が読み込まれなかった。`CLAUDE.md` に `@AGENTS.md` と書いたフォルダでは、両方が読み込まれた。（実測：2026-12-24〜2026-12-24・3件）

### 2. 上の階層の `AGENTS.md` も読まれなくなると見る

1. （知見）上の階層に `AGENTS.md` があるフォルダで比べると、`AGENTS.md` だけを置いたフォルダでは上の階層のものも読み込まれ、`CLAUDE.md` か `CLAUDE.local.md` を足したフォルダでは、`@AGENTS.md` と書いても、上の階層のものは読み込まれなかった。（実測：2026-12-24〜2026-12-24・4件）

### 3. 足したあとは、メモリファイルの欄で、読まれているファイルを確かめる

1. （知見）プロジェクトの `CLAUDE.md` を作る節は、新しいセッションで `/context all` を実行し、Memory files の一覧で読み込みを確かめるよう書いている。（出典：S1）

## 判断定数の理由

なし
