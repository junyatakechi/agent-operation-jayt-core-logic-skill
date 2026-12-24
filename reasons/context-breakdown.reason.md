---
sources:
  S1:
    name: "Claude Code Docs: Desktop"
    url: "https://code.claude.com/docs/en/desktop"
    checked: "2026-12-24"
  S2:
    name: "Claude Code Docs: Skills"
    url: "https://code.claude.com/docs/en/skills"
    checked: "2026-12-24"
---

# コンテキストの内訳の理由

[判断ファイル](../references/context-breakdown.md)

## 答え方の理由

### 0. 判断全体

- （根拠）作成者が、Claude Desktop のコンテキストの内訳の見方を続けて聞き、調べた結果をスキルに入れるよう指示した。（決定日：2026-12-24）

### 1. 内訳は、入力欄の下のメーターか `/context` で見る

1. （原因）セッションの詳細のパネルに内訳が無いのを見て、作成者が、割合の表示が無くなったのかと迷った。（発生日：2026-12-24）
2. （知見）「Check usage」の節は、入力欄の下のメーターを押すと種類ごとの内訳が出て、パネルに Context のカードがあればそれを開くとしている。`/context` は、どの画面でも使えるとしている。（出典：S1）

### 2. スキルの欄は、本文を読み込んだスキルではなく、AIエージェントに渡している一覧として読む

1. （知見）「Control who invokes a skill」の節は、ふだんは説明文だけがコンテキストに入り、本文は使ったときに入ること、`disable-model-invocation: true` のスキルは説明文も入らないことを書いている。「Skill content lifecycle」の節は、使ったスキルの本文が会話に入って残るとしている。（出典：S2）
2. （知見）説明文が短く、本文が約15KBのスキルは、欄では20トークン未満と出た。同じ本文で `disable-model-invocation: true` を付けたスキルは、欄に出なかった。（実測：2026-12-24〜2026-12-24・2件）

### 3. メモリファイルの欄は、起動時に読み込んだ指示とメモリのファイルとして読む

1. （知見）Claude Code 2.1.353 の `/context` で、ファイルの組み合わせを変えた4つのフォルダを比べると、`AGENTS.md`・`CLAUDE.md`・`CLAUDE.local.md`・`.claude/rules/` のルール・`MEMORY.md` のどれも、読み込まれたときに欄に出た。上の階層の `AGENTS.md` も出た。（実測：2026-12-24〜2026-12-24・4件）

## 判断定数の理由

なし
