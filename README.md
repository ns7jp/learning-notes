# 島田則幸の学習ノート

Linuxサーバーの構築・監視・復旧の実習記録と、用語集・コマンド集・演習教材をまとめたリポジトリです。応募用のポートフォリオ本体（[ns7jp.github.io](https://ns7jp.github.io/)）から分けて管理しています。

**[学習ノートを開く](https://ns7jp.github.io/learning-notes/)** ／ [ポートフォリオ本体](https://ns7jp.github.io/)

## 内容

| 分類 | 主なページ・フォルダ |
| --- | --- |
| 作品と実習の詳細 | `works.html`、`project-brief.html`、`infra-lab.html`、`evidence-demo.html`、`demo.html`、`linux-lab.html`、`nginx-stop-drill.html`、`cloud-lab.html` |
| スキル | `skills.html` |
| 用語集・コマンド集・演習 | `learning-path.html`、`cui-manual.html`、`linux-commands.html`、`windows-commands.html`、`infra-keywords.html`、`ad-keywords.html`、`sql-keywords.html`、`cli-exercise-pack.html`、`excel-exercise-pack.html` |
| 実習用コード | `monitoring-stack/`（Prometheus・Grafana・Loki）、`ansible/`、`cloud-lab/terraform/`、`support-scripts/`（PowerShell・Bash） |
| 手順書・記録 | `learning-docs/`、`support-docs/`、`infra-evidence/` |

ファイル構成や技術の説明は[サイトの詳細資料](docs/site-reference.md)、コードの読み方は[CODE_WALKTHROUGH.md](CODE_WALKTHROUGH.md)にまとめています。文書・コードの作成にはClaude Code / Codexを利用しています。

## ローカルで確認する方法

```bash
git clone https://github.com/ns7jp/learning-notes.git
cd learning-notes
python -m http.server 8000 --bind 127.0.0.1
```

起動後に [localhost:8000](http://localhost:8000/) を開きます。

## 検査

```bash
make check
```

## ライセンス

[LICENSE](LICENSE)を参照してください。
