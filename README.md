# agent-operation-jayt-core-logic-skill

AIエージェントをどう動かすかについて、作成者が下した中核判断を、理由とともに持つロジックスキル。
回答の形式・前提にする地域・調べて答えるときの確かめ方・断定する前の確かめ方・確認の取り方・判断の任せ方と報告・ログの置き場・判断ルールの追記先・コードとドキュメントの書き方と、シェルの使い分け・Pythonスクリプトの起動・日本時間の扱い・ツール呼び出しのまとめ方・セッション名の付け方・gitとGitHubの扱い・プロジェクトのスキルの更新の仕方・スキルの置き場と、claude.ai のスキルを読ませない設定を答える。

## 必要なもの

- [Claude Code](https://docs.claude.com/en/docs/claude-code/overview) か [Codex](https://developers.openai.com/codex)
- Windowsで使うなら [Git for Windows](https://gitforwindows.org/)（Git Bashを使うため）
- GitHubを操作させるなら [GitHub CLI](https://cli.github.com/)（`gh`）
- [Claude in Chrome](https://code.claude.com/docs/en/chrome)（Xの投稿を直接検索させるときだけ）

## インストール

プロジェクトのフォルダで、Claude Code では `.claude/skills/` に、Codex では `.agents/skills/` にクローンする。

```bash
git clone https://github.com/junyatakechi/agent-operation-jayt-core-logic-skill.git .claude/skills/agent-operation-jayt-core-logic-skill
```

Codex では、`.claude/skills/` を `.agents/skills/` に替えてクローンする。

## セットアップ

### GitHub CLIにログインする

GitHubを操作させるなら、GitHub CLIにログインしておく。

```bash
gh auth login
```

## 使い方

主に、アプリケーションスキルから呼ばれる。
直接聞くときも、`/agent-operation-jayt-core-logic-skill` で名前を指名する。指名しないと、このスキルは読み込まれない。Codex では、例の `/` を `$` に替えて指名する。

- 「/agent-operation-jayt-core-logic-skill 「できない」と言う前に、何を確かめればいい？」
- 「/agent-operation-jayt-core-logic-skill bashとPowerShellのどちらを使う？」
- 「/agent-operation-jayt-core-logic-skill 作業の報告は何をどの順で書く？」
