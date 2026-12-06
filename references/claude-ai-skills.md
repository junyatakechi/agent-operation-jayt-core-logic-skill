---
sources:
  S1:
    name: "Claude CodeとCodexのプロジェクトフォルダ共通化"
    url: "https://app.notion.com/p/42df2fd6925e81a4bd6eeab5fa13186a"
    checked: "2026-12-05"
---

# claude.ai のスキルを読ませない

## 扱うこと

Claude Code に、claude.ai のスキルとプラグインを読ませないとき、どの設定をどこに書くか

## 答え方と理由

### 0. 判断全体

元の文書を写す判断。

- （知見）元の文書の「2-4. claude.ai のスキルとプラグインを読ませない」を写した。（出典：S1）

### 1. claude.ai のスキルとプラグインは、Claude Code に読ませない

claude.ai で使うために作ったスキルとプラグインは、Claude Code では読ませない。claude.ai の側は止めない。

1. （知見）読ませると、使わないスキルの description まで毎ターン文脈に載る。止めても claude.ai の側は変わらず、claude.ai では今までどおり使える。（出典：S1）
2. （原因）claude.ai だけで使うつもりで作ったスキルが、Claude Code のスキルの一覧にも出ていた。（発生日：2026-11-24）

### 2. 読ませないための設定は、ユーザー全体の `~/.claude/settings.json` に書き、プロジェクトの設定に書かない

claude.ai のスキルとプラグインを Claude Code に読ませないための設定（答え方3の `enabledPlugins` と、`syncClaudeAiSkills`・`syncClaudeAiPlugins`）は、ユーザー全体の `~/.claude/settings.json` に書く。プロジェクトの `.claude/settings.json` には書かない。

1. （知見）`syncClaudeAiSkills` と `syncClaudeAiPlugins` は、プロジェクトの `.claude/settings.json` に書いても読まれない。設定ファイルはプロジェクトの親フォルダを辿らないので、すべてのプロジェクトに効かせるには `~/.claude/settings.json` に置く。（出典：S1）

### 3. 読ませないための設定は、Claude Desktop 用とターミナル用の2種類を両方書く

claude.ai のスキルとプラグインを Claude Code に読ませないための設定は、次の2種類を両方書く。片方だけで済ませない。

| 使い方 | 書く設定 |
|---|---|
| Claude Desktop（Code タブ） | `enabledPlugins` に、プラグインごとに `"<プラグイン名>@inline": false` |
| ターミナルの claude | `syncClaudeAiSkills` と `syncClaudeAiPlugins` を `false` |

`enabledPlugins` には、スキルの名前ではなく、プラグインの名前を書く。`"*@inline": false` のようなワイルドカード・`skillOverrides`・`permissions.deny` で止めない。claude.ai にプラグインを足したら、`enabledPlugins` に1行足す。

1. （知見）`enabledPlugins` は Claude Desktop が渡すプラグインを止め、ターミナルで同期されるスキルは止めない。`syncClaudeAiSkills` と `syncClaudeAiPlugins` は、その逆。ワイルドカード・`skillOverrides`・`permissions.deny` では、Claude Desktop が渡すプラグインは止まらなかった。（出典：S1）
2. （原因）`syncClaudeAiSkills` を `false` にしても、Claude Desktop ではスキルが消えなかった。（発生日：2026-11-24）

### 4. Claude Code の版が上がったら、止まるかを確かめ直す

Claude Code と Claude Desktop の版が上がったら、2種類の設定で止まるかを確かめ直す。

1. （知見）止まるかどうかは、内部の作りによる。（出典：S1）

## 判断定数

なし

## 未決

なし

## 求める材料

| 材料 | 種類 | 必須 | 形 | 無いとき |
|---|---|---|---|---|
| claude.ai で有効にしているプラグインの名前 | 対象の値 | — | `["<プラグイン名>"]`。スキルの一覧に `<プラグイン名>:<スキル名>` と出る、`:` の前の部分 | `enabledPlugins` の行を答えず、名前が要ると返す |
| 使っている Claude Code の使い方 | 対象の値 | — | `["Claude Desktop", "ターミナル"]` | 両方を使うとして答える |

## 計算

なし

## 道具

なし
