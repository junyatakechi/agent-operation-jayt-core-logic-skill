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

出先の端末などから、別のPCで Claude Code を動かすとき、Remote Control と SSH のどちらを使い、SSH の接続をどう足すか

## 答え方と理由

### 0. 判断全体

実装の判断。Claude Desktop の Code タブから、別のPCで Claude Code を動かすときに当てはめる。

- （根拠）作成者が、出先のノートPCから自宅のPCを SSH で使えるようにした手順と、Remote Control との違いを、スキルに入れるよう指示した。（決定日：2026-12-11）

### 1. 操作する端末で選ぶ

| 操作する端末 | 使うもの |
|---|---|
| スマホ・claude.ai | Remote Control |
| 別のPCの Claude Desktop で、相手のPCに SSH で届く | SSH |
| 別のPCの Claude Desktop で、相手のPCに SSH で届かない | Remote Control |

Remote Control は、相手のPCから外へつなぎに行くので、相手のPCに外から届く道は要らない。SSH は、操作する側から相手のPCへつなぎに行き、Claude Code は相手のPCで動く。

1. （知見）「Connection and security」の節は、Remote Control のセッションは外向きの HTTPS だけを使い、受信のポートを開けないとしている。（出典：S1）
2. （知見）「SSH sessions」の節は、Claude Code はリモートのPCで動き、初めてつないだときに入るとしている。（出典：S2）

### 2. Remote Control でセッションによってつながらないときは、自動でつなぐ設定を見る

Remote Control で、つながるセッションとつながらないセッションがあると言われたら、まず、相手のPCの Claude Desktop で「新しいセッションを Remote Control につなぐ」（Connect new sessions to Remote Control）がオフかを確かめる。オフなら、手動でオンにしたセッションだけがつながる。次に、そのセッションの Claude Code が止まっていないか（アプリを閉じた・PCがスリープした）を確かめる。設定をオンにするのは指示者に頼む。

1. （知見）「Enable Remote Control for all sessions」の節は、自動でつなぐ設定が無ければ、Remote Control をオンにしたセッションだけがつながるとしている。「Limitations」の節は、Claude Code の処理を止めるとセッションがつながらなくなるとしている。（出典：S1）
2. （原因）出先からの接続が、セッションによってつながったりつながらなかったりした。自動でつなぐ設定はオフだった。（発生日：2026-12-11）

### 3. SSH で届くかは、パスワードを聞かせないつなぎ方で、実際につないで確かめる

SSH で相手のPCに届くかを、構成を書いた文書から言わない。操作する側のPCで `ssh -o BatchMode=yes -o ConnectTimeout=8 <ホスト> hostname` を実行して確かめる（→ [断定する前の確かめ方](assertion.md)）。`BatchMode=yes` にすると、パスワードなどを聞かれる所で失敗するので、Claude Desktop がつなげるかを同じ条件で見られる。通らなければ、`~/.ssh/config` の登録・鍵の登録・相手のPCのファイアウォールの順に見る。出先から届かせる道（Tailscale などの VPN）は、指示者の環境にあるものを使う。

1. （知見）「SSH sessions」の節は、ログインでパスワードなどを聞かれると、`!` で始まるコマンドが失敗するとしている。（出典：S2）
2. （原因）自宅の Windows のファイアウォールが 22番の受信を常駐サーバーからだけ許可していると Notion の文書にあり、出先から SSH でつなげないと答えた。実際につなぐと、Tailscale が入れた `Tailscale-In` の規則が Tailscale のアドレス宛ての受信をすべて許可していて、つなげた。（発生日：2026-12-11）

### 4. SSH の接続は、指示者に Claude Desktop の画面で足してもらい、入れる値を示す

SSH の接続は、AIエージェントが足さない。指示者に、環境の選択の「SSH 接続を追加...」から足してもらい、次の値を示す。

| 欄 | 入れる値 |
|---|---|
| 名前 | 相手のPCが分かる名前 |
| SSH ホスト | `~/.ssh/config` にあれば、その Host の名前。無ければ `user@hostname` |
| SSH ポート | 22番か、`~/.ssh/config` にあれば空欄 |
| SSH 鍵 | 答え方3でつながった秘密鍵のパス |
| ワークツリーフォルダ | 空欄。各プロジェクトの `.claude/worktrees/` に作られる |

入れたら「接続をテスト」を押し、通ってから「SSH 接続を追加」を押すよう添える。

1. （原因）computer use で Claude Desktop に SSH の接続を足そうとしたら、Claude 自身のアプリは操作を許されないとして、アクセスの要求が拒まれた。公式ドキュメントにも手元の設定ファイルにも、画面を通さずに足す方法は無かった。（発生日：2026-12-11）
2. （知見）「SSH sessions」の節は、SSH ホストの欄に `~/.ssh/config` の Host の名前を入れられるとしている。「Windows remote machines」の節は、Windows のリモートでは、ワークツリーを `<プロジェクトのルート>/.claude/worktrees/` に作るとしている。（出典：S2）

### 5. 相手のPCが Windows なら、SSH の条件を確かめてから勧める

相手のPCが Windows なら、次をそろえてから SSH を勧める。足りなければ、Remote Control を勧める。

| 確かめること | 条件 |
|---|---|
| 相手のPCの SSH サーバー | Microsoft の OpenSSH Server |
| 相手のPCの CPU | x64 か ARM64 |
| SSH で開くシェル | `cmd.exe`・Windows PowerShell 5.1・Git Bash のどれか |
| 操作する側の Claude Desktop | v2.31226.0 以降（未決 U1） |
| 操作する側の OpenSSH（`~/.ssh/config` を使うとき） | 9.4 以降 |

Windows のリモートは Linux より試験が少ないと添える。

1. （知見）表は「Windows remote machines」と「Use your SSH configuration」の節による。（出典：S2）

## 判断定数

なし

## 未決

- U1：Claude Desktop の版が `19.9903.1` のように出て、公式の `v2.31226.0` と番号の形が違い、条件を満たすかを比べられていない。暫定の扱い：比べられないと添え、接続をテストして通れば使えるとする。19.9903.1 では、Windows のリモートにつなげた。

## 求める材料

| 材料 | 種類 | 必須 | 形 | 無いとき |
|---|---|---|---|---|
| 操作する端末 | 対象の値 | ○ | `"スマホ"`/`"claude.ai"`/`"Claude Desktop"` | 判断できない |
| 相手のPCの OS | 対象の値 | — | `"Windows"`/`"macOS"`/`"Linux"` | 答え方5を当てはめずに答え、OSで条件が変わると添える |
| 操作する側から、相手のPCに SSH で届くか | 対象の値 | — | 答え方3のコマンドの結果 | 答え方3のとおりに確かめてから、答え方1を当てはめる |

## 計算

なし

## 道具

なし
