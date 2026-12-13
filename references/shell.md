# シェルの使い分け

## 扱うこと

シェルでコマンドを実行するとき、bash・Git Bash・PowerShell のどれを使い、Windows のプログラムが書いたテキストをどう読むか

## 答え方

### 0. 判断全体

Claude Code の Bash ツールが、Windowsでは Git Bash で動くときに、次のとおりにする。

### 1. 基本はbashを使う

基本はbashを使う。

### 2. Windowsでは、Git Bash を使う

Windowsにはbashが無いので、Git Bash（Claude Code の Bash ツール）を使う。

### 3. Git Bash でできないことだけ、PowerShell を使う

Windowsで、Git Bashではできないこと（PowerShellのコマンドレットでのレジストリ操作・WMI・COMなど）だけ、PowerShell（Claude Code の PowerShell ツール）を使う。

### 4. Windows のプログラムが書いたテキストを Git Bash で読むときは、行末の `\r` を取ってから使う

Windows で動く Python などが書いたテキストを、Git Bash の `read` やコマンドの引数で使うときは、`tr -d '\r'` などで行末の `\r` を取ってから使う。書く側で改行を `\n` に決められるなら、そちらで決めてもよい。

## 判断定数

なし

## 未決

なし

## 求める材料

| 材料 | 種類 | 必須 | 形 | 無いとき |
|---|---|---|---|---|
| OS | 取り決め | ○ | `"Windows"`/`"macOS"`/`"Ubuntu"` など | 判断できない。OSを確かめる |

## 計算

なし

## 道具

なし
