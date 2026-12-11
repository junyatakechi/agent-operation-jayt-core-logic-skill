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

# 別のPCでの作業

## 扱うこと

出先の端末などから、別のPCで Claude Code を動かすとき、Remote Control と SSH のどちらを使い、Remote Control でつながらないときに何を見るか

## 答え方と理由

### 0. 判断全体

実装の判断。Claude Desktop の Code タブから、別のPCで Claude Code を動かすときに当てはめる。SSH でつなげるかの確かめ方と、SSH の接続の足し方は、この判断では答えない（→ `openssh-generic-logic-skill`）。

- （根拠）作成者が、出先のノートPCから自宅のPCを SSH で使えるようにした手順と、Remote Control との違いを、スキルに入れるよう指示した。（決定日：2026-12-11）

### 1. 操作する端末で選ぶ

| 操作する端末 | 使うもの |
|---|---|
| スマホ・claude.ai | Remote Control |
| 別のPCの Claude Desktop | SSH |

Remote Control は、相手のPCから外へつなぎに行くので、相手のPCに外から届く道は要らない。SSH は、操作する側から相手のPCへつなぎに行き、Claude Code は相手のPCで動く。

1. （知見）「Connection and security」の節は、Remote Control のセッションは外向きの HTTPS だけを使い、受信のポートを開けないとしている。（出典：S1）
2. （知見）「SSH sessions」の節は、Claude Code はリモートのPCで動き、初めてつないだときに入るとしている。（出典：S2）

### 2. Remote Control でセッションによってつながらないときは、自動でつなぐ設定を見る

Remote Control で、つながるセッションとつながらないセッションがあると言われたら、まず、相手のPCの Claude Desktop で「新しいセッションを Remote Control につなぐ」（Connect new sessions to Remote Control）がオフかを確かめる。オフなら、手動でオンにしたセッションだけがつながる。次に、そのセッションの Claude Code が止まっていないか（アプリを閉じた・PCがスリープした）を確かめる。設定をオンにするのは指示者に頼む。

1. （知見）「Enable Remote Control for all sessions」の節は、自動でつなぐ設定が無ければ、Remote Control をオンにしたセッションだけがつながるとしている。「Limitations」の節は、Claude Code の処理を止めるとセッションがつながらなくなるとしている。（出典：S1）
2. （原因）出先からの接続が、セッションによってつながったりつながらなかったりした。自動でつなぐ設定はオフだった。（発生日：2026-12-11）

## 判断定数

なし

## 未決

なし

## 求める材料

| 材料 | 種類 | 必須 | 形 | 無いとき |
|---|---|---|---|---|
| 操作する端末 | 対象の値 | ○ | `"スマホ"`/`"claude.ai"`/`"Claude Desktop"` | 判断できない |

## 計算

なし

## 道具

なし
