# ai-answer-style-jayt-core-logic-skill

日本人のユーザーにAIがどう答えるかについて、作成者が下した中核判断を、理由とともに持つロジックスキル。
回答の形式・調べて答えるときの確かめ方・確認の取り方・判断の任せ方と報告・判断ルールの追記先・コードとドキュメントの書き方を答える。

## 必要なもの

- [Claude Code](https://docs.claude.com/en/docs/claude-code/overview)
- [Claude in Chrome](https://code.claude.com/docs/en/chrome)（Xの投稿を直接検索させるときだけ）

## インストール

```bash
git clone https://github.com/junyatakechi/ai-answer-style-jayt-core-logic-skill.git ~/.claude/skills/ai-answer-style-jayt-core-logic-skill
```

特定のプロジェクトだけで使うなら、`<プロジェクト>/.claude/skills/` の中でクローンする。

## セットアップ

すべての回答に当てはめるので、会話の最初に読み込ませる。使うフォルダの `AGENTS.md` か `CLAUDE.md`（全プロジェクトなら `~/.claude/CLAUDE.md`）に、次の1文を書く。

```markdown
会話を始めたら、最初に `/ai-answer-style-jayt-core-logic-skill` を読み込み、以降のすべての回答に当てはめてください。
```

## 使い方

主に、セットアップの1文で会話の最初に読み込まれ、以降のすべての回答に当てはめられる。
直接聞くときも、`/ai-answer-style-jayt-core-logic-skill` で名前を指名する。指名しないと、このスキルは読み込まれない。

- 「/ai-answer-style-jayt-core-logic-skill この判断はどこに追記すればいい？」
- 「/ai-answer-style-jayt-core-logic-skill 作業の報告は何をどの順で書く？」
