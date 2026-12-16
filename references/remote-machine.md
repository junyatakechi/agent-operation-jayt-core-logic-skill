# 別のPCでの作業

## 扱うこと

出先の端末などから、別のPCで Claude Code を動かすとき、Remote Control と SSH のどちらを使い、Remote Control でつながらないときと、SSH のセッションで確認が多いときに何を見るか

## 答え方

### 0. 判断全体

実装の判断。Claude Desktop の Code タブから、別のPCで Claude Code を動かすときに当てはめる。SSH でつなげるかの確かめ方と、SSH の接続の足し方は、この判断では答えない（→ `openssh-generic-logic-skill`）。SSH のセッションで GitHub の認証に失敗したときの扱いは、この判断では答えない（→ [gitとGitHub](git-github.md)）。

### 1. 操作する端末で選ぶ

| 操作する端末 | 使うもの |
|---|---|
| スマホ・claude.ai | Remote Control |
| 別のPCの Claude Desktop | SSH |

Remote Control は、相手のPCから外へつなぎに行くので、相手のPCに外から届く道は要らない。SSH は、操作する側から相手のPCへつなぎに行き、Claude Code は相手のPCで動く。

### 2. Remote Control でセッションによってつながらないときは、自動でつなぐ設定を見る

Remote Control で、つながるセッションとつながらないセッションがあると言われたら、まず、相手のPCの Claude Desktop で「新しいセッションを Remote Control につなぐ」（Connect new sessions to Remote Control）がオフかを確かめる。オフなら、手動でオンにしたセッションだけがつながる。次に、そのセッションの Claude Code が止まっていないか（アプリを閉じた・PCがスリープした）を確かめる。設定をオンにするのは指示者に頼む。

### 3. SSH のセッションで確認が多いときは、権限モードを見て、Remote Control には替えない

SSH のセッションは、手元のフォルダで選んだ権限モードを引き継がない。手元の同じパスのフォルダで Bypass permissions を選んでいても、Auto で始まる。SSH のセッションで確認が多い・権限が厳しいと言われたら、まず、そのセッションの権限モードを確かめる。緩め方は、[ツールの許可](tool-permission.md) の答えのとおりにする。許可ルールは、SSH でつないだ先のPCのフォルダに書く。新しいセッションは Auto で始まるので、権限モードは、セッションごとにメニューで選び直すよう、指示者に頼む。AIエージェントが自分で緩めない。

メニューに Bypass permissions が出ないと言われたら、手元の Claude Desktop の「バイパス権限モードを許可」がオフだと決めつけない。オンでも出ないことがある。つないだ先のPCで、そのセッションの Claude Code の起動引数に `--allow-dangerously-skip-permissions` があるかを見る。あれば、設定は効いていて、メニューに出ていないだけと分かる。そのときは、指示者が頼んだら、AIエージェントがアプリの機能で切り替えを申請し、指示者に承認カードで許可してもらう。

確認を減らすために、Remote Control に替えるよう勧めない。スマホや claude.ai からは Bypass permissions を選べず、選べるのは Auto までになる。

## 判断定数

なし

## 未決

なし

## 求める材料

| 材料 | 種類 | 必須 | 形 | 無いとき |
|---|---|---|---|---|
| 操作する端末 | 対象の値 | ○ | `"スマホ"`/`"claude.ai"`/`"Claude Desktop"` | 判断できない |
| SSH のセッションの権限モード | 対象の値 | — | `"Auto"`/`"Bypass permissions"` など、アプリに出ている名前 | 答え方3を当てはめる前に、指示者に確かめる |

## 計算

なし

## 道具

なし
