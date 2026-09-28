# ai-answer-style-jp-skill

日本のユーザー向けに、Claudeの答え方をそろえるスキル。
読み込ませておくと、Claudeは日本語で結論だけを短く答え、事実の確認や比較を頼まれたときは調べて裏を取ってから答える。

中身は、回答の形式・コードを書くタイミング・ドキュメントの形式を決めた [SKILL.md](SKILL.md) と、調べて答える手順の [references/research.md](references/research.md)。

## 必要なもの

- [Claude Code](https://docs.claude.com/en/docs/claude-code/overview)
- Claude in Chrome（Xの投稿を直接検索させるときだけ）

## インストール

スキルのフォルダでクローンする。フォルダ名はリポジトリ名のままでよい。

```bash
git clone https://github.com/junyatakechi/ai-answer-style-jp-skill.git ~/.claude/skills/ai-answer-style-jp-skill
```

特定のプロジェクトだけで使うなら、`<プロジェクト>/.claude/skills/` の中でクローンする。

## セットアップ

すべての回答に当てはめるスキルなので、会話の最初に読み込ませておく。使うフォルダの `.claude/CLAUDE.md`（全プロジェクトなら `~/.claude/CLAUDE.md`）に次の1文を書く。

```markdown
会話を始めたら、最初に `/ai-answer-style-jp-skill` を読み込んでください。
```

## 使い方

読み込んだあとは、考えた過程を省いて、日本語で結論だけを280文字程度で答える。地域で変わる情報は東京を前提にし、比較は表にし、引用した箇所へのリンクを文中に埋め込む。

| 頼み方 | Claudeがすること |
|---|---|
| 「〇〇って本当？」「AとBを比べて」「おすすめは？」「なぜ〇〇なの？」 | 答える前に [research.md](references/research.md) の手順で調べる。日本語圏と英語圏の情報源を当たり、条件が質問と合うかを照合してから引用する。裏付けのないことは断定しない |
| 「この不具合の原因を調べて」 | 手探りの前に、GitHub Issue・公式ドキュメント・既知の情報を探す。条件を変えて比べ、思い込みで結論を出さない |
| 「本当にそう？」「例外はない？」 | 言い換えて守らず、一次情報にあたり直す |
| 「〇〇したい」「〇〇を実装して」 | コードは頼まれてから書く。シンプルに書き、頼まれていない機能は足さない |
| 「ドキュメントにまとめて」 | Google Document（DOCX）ではなく、Markdown（`.md`）で書く |
