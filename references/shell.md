# シェルの使い分け

## 扱うこと

シェルでコマンドを実行するとき、bash・Git Bash・PowerShell のどれを使うか

## 答え方と理由

### 0. 判断全体

Claude Code の Bash ツールが、Windowsでは Git Bash で動くときに、次のとおりにする。

### 1. 基本はbashを使う

基本はbashを使う。

1. （根拠）スキルの実装と同じシェルで作業し、Windows・macOS・Ubuntuで同じコマンドが通るようにする。（決定日：記録なし）

### 2. Windowsでは、Git Bash を使う

Windowsにはbashが無いので、Git Bash（Claude Code の Bash ツール）を使う。

1. 答え方1の理由1と同じ。

### 3. Git Bash でできないことだけ、PowerShell を使う

Windowsで、Git Bashではできないこと（PowerShellのコマンドレットでのレジストリ操作・WMI・COMなど）だけ、PowerShell（Claude Code の PowerShell ツール）を使う。

1. 答え方1の理由1と同じ。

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
