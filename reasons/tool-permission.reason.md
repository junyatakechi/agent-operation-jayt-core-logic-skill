---
sources:
  S1:
    name: "Claude Code Docs: Permission modes"
    url: "https://code.claude.com/docs/en/permission-modes"
    checked: "2026-12-16"
  S2:
    name: "Claude Code Docs: Permissions"
    url: "https://code.claude.com/docs/en/permissions"
    checked: "2026-12-16"
---

# ツールの許可の理由

[判断ファイル](../references/tool-permission.md)

## 答え方の理由

### 0. 判断全体

- （根拠）作成者が、SSH のセッションで確認を減らす方法を調べて分かったことを、このスキルに足すよう指示した。（決定日：2026-12-16）

### 1. フォルダでずっと減らすなら許可ルール、そのセッションだけならバイパスにする

1. （原因）指示者が、バイパスへの切り替えの承認が今回だけの許可になったとして、フォルダごとに常に許可したいと言った。（発生日：2026-12-16）
2. （知見）「Which mode a session starts in」の節は、フォルダの2つの設定ファイルに書いた `bypassPermissions` は効かないとしている。（出典：S1）

### 2. 許可ルールは、フォルダの `.claude/settings.local.json` に、ツールとMCPサーバーを1つずつ書く

1. （知見）「Tool name wildcards」の節は、`*` や `mcp__*` の許可は読み飛ばされ、何も自動で許可しないとしている。（出典：S2）
2. （知見）ルールなしの手動モードでは Bash・PowerShell・Write が止まり、ルールありでは Bash・PowerShell・Write・Edit の4つとも通った。（実測：2026-12-16〜2026-12-16・4件）
3. （知見）同じ名前の偽のMCPサーバーを使った試験で、ルールに書いた21のサーバーは確認なしで通り、書いていない1つは止まった。本物のコネクタでは試していない。（実測：2026-12-16〜2026-12-16・22件）
4. （知見）同じPCの同じフォルダで、Notion のコネクタの名前が、Claude Desktop のセッションではID、端末の Claude Code では `claude.ai Notion` だった。（実測：2026-12-16〜2026-12-16・1件）

### 3. 許可ルールは、「手動」の権限モードで使う

1. （知見）「How the classifier evaluates actions」の節は、Auto に入ると、`Bash(*)` や `PowerShell(*)` のような広い許可ルールを外し、Auto を出ると戻すとしている。（出典：S1）
2. （知見）「Match all uses of a tool」の節は、`Bash` と `Bash(*)` は同じとしている。（出典：S2）

## 判断定数の理由

なし
