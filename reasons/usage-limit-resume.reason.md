---
sources:
  S1:
    name: "Claude Code Docs: Interactive mode"
    url: "https://code.claude.com/docs/en/interactive-mode"
    checked: "2026-12-08"
  S2:
    name: "Claude Code Docs: What's new 2026 Week 33"
    url: "https://code.claude.com/docs/en/whats-new/2026-w33"
    checked: "2026-12-08"
---

# 利用上限のあとの自動再開の理由

[判断ファイル](../references/usage-limit-resume.md)

## 答え方の理由

### 0. 判断全体

- （根拠）作成者が、自動再開のチェックを入れても再開しない理由を調べた結果を、スキルに入れるよう指示した。（決定日：2026-12-08）

### 1. Claude Desktop では、再開させたいセッションを画面に開いたまま待つ

1. （知見）「Auto-continue after a usage limit on Desktop」の節は、チェックを入れてセッションを開いたままにするよう書いている。（出典：S2）
2. （知見）Claude Desktop 18.35363 までのログで、自動で再開した4件は、どれもそのセッションを画面に開いていた。うち1件は、リセット後に開いてから6秒で再開した。（実測：2026-11-25〜2026-12-07・4件）
3. （原因）2つのセッションが上限で止まり、どちらもリセット後に再開しなかった。1つは、リセットのときに別のセッションを開いていた。もう1つは、画面を離れた1秒後に上限に達していて、リセットのときに開いていても再開しなかった。アプリのコードからは、画面に無いときに上限に達すると予定が入らず、チェックは入って見えると推定した。（発生日：2026-12-08）

### 2. ターミナルの claude では、Remote Control につないでいたら、自分で待機を選ぶ

1. （知見）「Wait for a usage limit to reset」の節は、v2.1.234 以降は自動再開が標準で有効で、Remote Control のセッションでは自動で待機を始めず、終了すると待機が消えるとしている。（出典：S1）

### 3. 再開しなかったら、自動再開の対象外の場合に当たるかを確かめる

1. （知見）Claude Desktop の行は「Auto-continue after a usage limit on Desktop」の節による。（出典：S2）
2. （知見）ターミナルの claude の行は「Wait for a usage limit to reset」の節による。（出典：S1）
3. （原因）Claude Desktop でセッションを画面に開いたままでも、5時間の上限のリセット後に再開しなかったことが1件あり、原因は分からなかった。（発生日：2026-11-26）

## 判断定数の理由

なし
