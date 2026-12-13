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

## 判断定数の理由

なし
