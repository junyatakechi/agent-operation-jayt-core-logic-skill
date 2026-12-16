---
sources:
  S1:
    name: "Claude Code Docs: Remote Control"
    url: "https://code.claude.com/docs/en/remote-control"
    checked: "2026-12-11"
  S2:
    name: "Claude Code Docs: Desktop"
    url: "https://code.claude.com/docs/en/desktop"
    checked: "2026-12-11"
  S3:
    name: "Claude Code Docs: Permission modes"
    url: "https://code.claude.com/docs/en/permission-modes"
    checked: "2026-12-15"
---

# 別のPCでの作業の理由

[判断ファイル](../references/remote-machine.md)

## 答え方の理由

### 0. 判断全体

- （根拠）作成者が、出先のノートPCから自宅のPCを SSH で使えるようにした手順と、Remote Control との違いを、スキルに入れるよう指示した。（決定日：2026-12-11）

### 1. 操作する端末で選ぶ

1. （知見）「Connection and security」の節は、Remote Control のセッションは外向きの HTTPS だけを使い、受信のポートを開けないとしている。（出典：S1）
2. （知見）「SSH sessions」の節は、Claude Code はリモートのPCで動き、初めてつないだときに入るとしている。（出典：S2）

### 2. Remote Control でセッションによってつながらないときは、自動でつなぐ設定を見る

1. （知見）「Enable Remote Control for all sessions」の節は、自動でつなぐ設定が無ければ、Remote Control をオンにしたセッションだけがつながるとしている。「Limitations」の節は、Claude Code の処理を止めるとセッションがつながらなくなるとしている。（出典：S1）
2. （原因）出先からの接続が、セッションによってつながったりつながらなかったりした。自動でつなぐ設定はオフだった。（発生日：2026-12-11）

### 3. SSH のセッションで確認が多いときは、権限モードを見て、Remote Control には替えない

1. （原因）指示者が、SSH のセッションは権限が厳しくなった気がするとして、Remote Control に替えるべきかを聞いた。手元のセッションは Bypass permissions、SSH のセッションは Auto で動いていた。（発生日：2026-12-15）
2. （知見）Claude Desktop のログで、SSH のセッションは9件とも Auto で始まっていた。そのうち6件は、手元の同じパスのフォルダに Bypass permissions が記憶されていた。（実測：2026-12-11〜2026-12-15・9件）
3. （知見）「Switch permission modes」の節は、Remote Control のセッションでは、アプリから Bypass permissions を選べないとしている。（出典：S3）
4. （原因）指示者が、SSH のセッションのメニューに Bypass permissions が出ないと言った。AIエージェントは手元の設定がオフだと推定したが、オンだった。メニューに出ない原因は分かっていない。（発生日：2026-12-16）
5. （知見）つないだ先のPCで動いていた SSH のセッションは、3件とも `--permission-mode=auto` と `--allow-dangerously-skip-permissions` の付いた引数で起動していた。（実測：2026-12-16〜2026-12-16・3件）
6. （原因）AIエージェントが切り替えを申請すると、指示者に承認カードが出た。許可される前に中断したので、切り替わるところまでは確かめていない。（発生日：2026-12-16）

## 判断定数の理由

なし
