# 別のPCでの作業

## 扱うこと

出先の端末などから、別のPCで Claude Code を動かすとき、Remote Control と SSH のどちらを使い、Remote Control でつながらないときに何を見るか

## 答え方

### 0. 判断全体

実装の判断。Claude Desktop の Code タブから、別のPCで Claude Code を動かすときに当てはめる。SSH でつなげるかの確かめ方と、SSH の接続の足し方は、この判断では答えない（→ `openssh-generic-logic-skill`）。

### 1. 操作する端末で選ぶ

| 操作する端末 | 使うもの |
|---|---|
| スマホ・claude.ai | Remote Control |
| 別のPCの Claude Desktop | SSH |

Remote Control は、相手のPCから外へつなぎに行くので、相手のPCに外から届く道は要らない。SSH は、操作する側から相手のPCへつなぎに行き、Claude Code は相手のPCで動く。

### 2. Remote Control でセッションによってつながらないときは、自動でつなぐ設定を見る

Remote Control で、つながるセッションとつながらないセッションがあると言われたら、まず、相手のPCの Claude Desktop で「新しいセッションを Remote Control につなぐ」（Connect new sessions to Remote Control）がオフかを確かめる。オフなら、手動でオンにしたセッションだけがつながる。次に、そのセッションの Claude Code が止まっていないか（アプリを閉じた・PCがスリープした）を確かめる。設定をオンにするのは指示者に頼む。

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
