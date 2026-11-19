# agent-operation-jayt-core-logic-skill

AIエージェントをどう動かすかについて、作成者が下した中核判断を、理由とともに持つロジックスキル。
回答の形式・調べて答えるときの確かめ方・確認の取り方・判断の任せ方と報告・判断ルールの追記先・コードとドキュメントの書き方と、シェルの使い分け・Pythonスクリプトの起動・日本時間の扱い・ツール呼び出しのまとめ方・無人実行での思考の深さ・スキルとプラグインの止め方・gitとGitHubの扱いを答える。

## 必要なもの

- [Claude Code](https://docs.claude.com/en/docs/claude-code/overview)
- Windowsで使うなら [Git for Windows](https://gitforwindows.org/)（Git Bashを使うため）
- GitHubを操作させるなら [GitHub CLI](https://cli.github.com/)（`gh`）
- [Claude in Chrome](https://code.claude.com/docs/en/chrome)（Xの投稿を直接検索させるときだけ）

## インストール

```bash
git clone https://github.com/junyatakechi/agent-operation-jayt-core-logic-skill.git ~/.claude/skills/agent-operation-jayt-core-logic-skill
```

特定のプロジェクトだけで使うなら、`<プロジェクト>/.claude/skills/` の中でクローンする。

## セットアップ

### 会話の最初に読み込ませる

すべての作業に当てはめるので、会話の最初に読み込ませる。使うフォルダの `AGENTS.md` か `CLAUDE.md`（全プロジェクトなら `~/.claude/CLAUDE.md`）に、次の1文を書く。

```markdown
会話を始めたら、最初に `/agent-operation-jayt-core-logic-skill` を読み込み、以降のすべての作業に当てはめてください。
```

### GitHub CLIにログインする

GitHubを操作させるなら、GitHub CLIにログインしておく。

```bash
gh auth login
```

## 使い方

主に、セットアップの1文で会話の最初に読み込まれ、以降のすべての作業に当てはめられる。
直接聞くときも、`/agent-operation-jayt-core-logic-skill` で名前を指名する。指名しないと、このスキルは読み込まれない。

- 「/agent-operation-jayt-core-logic-skill この判断はどこに追記すればいい？」
- 「/agent-operation-jayt-core-logic-skill bashとPowerShellのどちらを使う？」
- 「/agent-operation-jayt-core-logic-skill 作業の報告は何をどの順で書く？」
