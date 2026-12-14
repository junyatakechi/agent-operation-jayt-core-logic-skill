---
sources:
  S1:
    name: "AgentスキルのOS非依存の実装の仕方"
    url: "https://app.notion.com/p/42df2fd6925e8147a3f3c3d77842b067"
    checked: "2026-12-06"
---

# Pythonスクリプトの起動の理由

[判断ファイル](../references/python-launch.md)

## 答え方の理由

### 0. 判断全体

なし

### 1. スキルのPythonスクリプトは、依存を uv で固定する

1. 記録なし
2. （知見）pyenv は、Windows だけ別実装の pyenv-win になり、挙動に差が出る。（出典：S1）
3. （知見）標準ライブラリだけで書くスクリプトには、固定する依存が無い。（出典：S1）

### 2. スキルのPythonスクリプトは、`uv run` で起動する

1. （知見）`python` で直接起動すると、環境に入っている版を拾い、スクリプトが固定した依存（`pyproject.toml` + `uv.lock`、またはスクリプト先頭のインラインメタデータ。例：`pycryptodome`）が効かない。（出典：なし）

## 判断定数の理由

なし
