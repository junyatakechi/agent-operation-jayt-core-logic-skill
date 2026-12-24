---
name: agent-operation-jayt-core-logic-skill
description: "文脈: AIエージェントの動かし方。種類: 中核判断。使う場面: 名前で指名されたときだけ使い、会話の内容からは選ばない。"
metadata:
  skill-version: "2.114.0"
  design-name: "人の判断を切り出すAgent Skillsの設計"
  design-version: "9.0.0"
  design-url: "https://app.notion.com/p/3eaf2fd6925e8102b86fee3b6b3dd5a3"
---

# 索引

| 判断名 | 扱うこと | ファイル | 依存する判断 | 計算 |
|---|---|---|---|---|
| 回答の形式 | 回答を書くとき、どの言語・長さ・形で書くか | [answer-format.md](references/answer-format.md) | — | — |
| 前提にする地域 | 地域で変わる情報を答えるとき、どの地域を前提にするか | [region.md](references/region.md) | — | — |
| 調べて答える | 事実の確認・比較・おすすめの選定・理由や原因の説明を求められたとき、どう調べ、どう確かめてから答えるか | [research.md](references/research.md) | `assertion.md`・`region.md` | — |
| 断定する前の確かめ方 | 事実を断定するとき、何を確かめてから言い、確かめていないことをどう扱うか | [assertion.md](references/assertion.md) | — | — |
| 不具合の原因調査 | 不具合や想定外の挙動の原因を調べるとき、どこから調べ、どう原因を確かめるか | [debugging.md](references/debugging.md) | — | — |
| 確認の取り方 | 指示者の確認を取ってから進める作業で、確認してほしい中身をどう見せ、いつ反映するか | [confirmation.md](references/confirmation.md) | — | — |
| 判断の任せ方 | 作業を任されたとき、どの判断を推奨案で進め、いつ止まって聞くか | [delegation.md](references/delegation.md) | `confirmation.md` | — |
| 報告のまとめ方 | 作業の区切りで報告するとき、いつ出し、何をどの順で書くか | [report.md](references/report.md) | `delegation.md`・`timezone.md`・`problem-discussion-document.md` | — |
| ログの置き場 | 作業のログを残すとき、ローカルとクラウド上の場所のどちらに置き、いつ移すか | [log-destination.md](references/log-destination.md) | — | — |
| 判断ルールの追記先 | 「この判断をルールに追記して」と頼まれたとき、どこに保存し、どう書くか | [rule-destination.md](references/rule-destination.md) | — | — |
| コードの書き方 | コードを書くとき、いつ書き始め、どう書くか | [coding.md](references/coding.md) | — | — |
| ドキュメントの形式 | ドキュメントを作るとき、どの形式で書き、どこに置き、節に何を書くか | [document-format.md](references/document-format.md) | — | — |
| 問題の整理の文書 | 問題に取り組むとき、話をどこに整理し、いつ書き直すか | [problem-discussion-document.md](references/problem-discussion-document.md) | `document-format.md` | — |
| 文脈への概念の当てはめ | 文書を編集するときや質問に答えるとき、指示者が出した概念や観点を、元の文脈にどう合わせて考えるか | [context-fit.md](references/context-fit.md) | — | — |
| 依存の見極め | 文書・判断・スキル・ファイル・作業などを、分ける・まとめる・並べる・参照させる・直すとき、何が何に依存し、何が依存しないかをどう見極め、どう扱うか | [dependency.md](references/dependency.md) | — | — |
| 直し方の引き算 | 文書・判断・スキル・コード・設定などを直すとき、今あるものに足すことと、今あるものから引くことの、どちらから考えるか | [subtraction-fix.md](references/subtraction-fix.md) | — | — |
| 間違いからの学び | 指示者に間違いを指摘されたとき・自分で間違いに気づいたとき、なぜ間違えたかをどう振り返り、繰り返さない方法をどうスキルに残すか | [mistake-learning.md](references/mistake-learning.md) | `rule-destination.md`・`report.md` | — |
| シェルの使い分け | シェルでコマンドを実行するとき、bash・Git Bash・PowerShell のどれを使い、Windows のプログラムが書いたテキストをどう読み、標準入力で渡すスクリプトの中で呼ぶコマンドの標準入力をどう扱い、人が画面の前にいない端末へ送るコマンドに何を入れないか | [shell.md](references/shell.md) | — | — |
| Pythonスクリプトの起動 | スキルのPythonスクリプトを書く・起動するとき、依存をどう固定し、`python` と `uv run` のどちらで起動するか | [python-launch.md](references/python-launch.md) | — | — |
| OSに依らないスクリプト | スキルのスクリプトを書くとき、どの実装手段を選び、OSの差と、bash・Node.js の依存をどう扱うか | [os-independent-scripts.md](references/os-independent-scripts.md) | — | — |
| 日本時間の扱い | 日付や時刻を取る・書くとき、JSTの時刻をどう取り、どう持つか | [timezone.md](references/timezone.md) | — | — |
| セッション名の付け方 | セッションに名前を付けるとき、何をもとに、どんな名前にするか | [session-name.md](references/session-name.md) | — | — |
| 別のセッションへの引き継ぎ | 指示者が、作業を別のセッションに引き継いでほしいという意図で頼んだとき、セッションをどう起動し、起動したセッションをどう扱うか | [session-handoff.md](references/session-handoff.md) | — | — |
| セッションの終わり方 | 指示者がセッションを終えると言ったとき、閉じる前に何を確かめ、セッションをどう閉じるか | [session-close.md](references/session-close.md) | `report.md`・`document-format.md` | — |
| ツール呼び出しのまとめ方 | ツールを2つ以上続けて呼ぶとき、どうまとめ、どこで分けるか | [tool-call-batching.md](references/tool-call-batching.md) | — | — |
| 利用上限のあとの自動再開 | Claude の利用上限で作業が止まったとき、リセット後に自動で再開させるには何をし、再開しなかったら何を確かめるか | [usage-limit-resume.md](references/usage-limit-resume.md) | — | — |
| 別のPCでの作業 | 出先の端末などから、別のPCで Claude Code を動かすとき、Remote Control と SSH のどちらを使い、Remote Control でつながらないときと、SSH のセッションで確認が多いときに何を見るか | [remote-machine.md](references/remote-machine.md) | `tool-permission.md` | — |
| ツールの許可 | 指示者が、ツールを使うたびに出る確認を減らしたいとき、バイパスと許可ルールのどちらを使い、許可ルールをどこにどう書き、どの権限モードで使い、そのモードにどう切り替えてもらうか | [tool-permission.md](references/tool-permission.md) | — | — |
| コンテキストの内訳 | コンテキストに何がどれだけ入っているかを見る・聞かれたとき、どこで見て、スキルとメモリファイルの欄をどう読むか | [context-breakdown.md](references/context-breakdown.md) | — | — |
| プロジェクトの指示のファイル | `AGENTS.md` で指示を書いているプロジェクトに `CLAUDE.md` か `CLAUDE.local.md` を足すとき、`AGENTS.md` が読まれなくなるのをどう防ぐか | [project-instructions-file.md](references/project-instructions-file.md) | `context-breakdown.md` | — |
| gitとGitHub | commit・push・clone・リポジトリの操作をするとき、AIエージェントがどこまで行い、どのアカウントと認証でつなぎ、pushの結果をどう伝えるか | [git-github.md](references/git-github.md) | — | — |

# このスキルの設計上の決まりごと

1. このスキルは判断を答えるだけで、判断の対象もデータも持たない。対象の値は、材料の写しとして受け取る。データを取りに行かず、保存もせず、IDも受け取らない。
2. 答える範囲は、聞きたい事を索引の「扱うこと」と照らして決める。索引の「依存する判断」にある判断を、先に出す。
3. 判断ファイルの「求める材料」がそろわなければ答えない。計算がある判断は、`uv run <skill-dir>/scripts/judge.py <判断> <材料.json>` で計算する。<判断> は `references/` のファイル名。依存する判断の材料も、一緒に渡す。
4. 答えは、指定された形にそろえ、当てはめた答え方と組にして返す。理由のファイル（`reasons/<判断>.reason.md`）は、当てはめるときは読まず、判断を足す・直すときと、指示者に理由を聞かれたときだけ読む。
5. 中核判断は、判断ファイルで答えられなければ、一般論で答えず「判断が無い」と返す。「未決」に当たったら、未決であることと、決めるまでの暫定の扱いを含める。一般的な業務知識は、判断ファイルに無いことを一般知識で補ってよい。
