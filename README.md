# 島田則幸の学習ノート

個人の仮想マシン（VM）でLinuxサーバーを構築し、監視・障害・復旧を練習した記録と、学ぶ過程で作った初心者向けの教材をまとめたリポジトリです。

**[学習ノートを開く](https://ns7jp.github.io/learning-notes/)** ／ [ポートフォリオ本体](https://ns7jp.github.io/) ／ [サーバー構築・監視ラボ `server`](https://github.com/ns7jp/server)

[![Static site check](https://github.com/ns7jp/learning-notes/actions/workflows/static-check.yml/badge.svg)](https://github.com/ns7jp/learning-notes/actions/workflows/static-check.yml)
[![Infrastructure checks](https://github.com/ns7jp/learning-notes/actions/workflows/infra-check.yml/badge.svg)](https://github.com/ns7jp/learning-notes/actions/workflows/infra-check.yml)

## はじめに見るなら

| ページ | 内容 |
| --- | --- |
| [Linuxサーバー構築の学習概要](https://ns7jp.github.io/learning-notes/project-brief.html) | 設計・構築・試験・監視・復旧・引き渡しを1ページに整理。実施済みと未実施を分けています |
| [動作確認動画（2分15秒）](https://ns7jp.github.io/learning-notes/demo.html) | 監視画面・起動結果・復旧記録を、保存した画面とログから再構成した動画 |
| [サーバー構築学習ルート](https://ns7jp.github.io/learning-notes/learning-path.html) | 環境準備から小さなWebサーバーの構築・確認・記録までの学習順 |

## サイトのページ

| 分類 | ページ |
| --- | --- |
| 実習の記録 | [構築内容](https://ns7jp.github.io/learning-notes/infra-lab.html)・[動作確認の記録](https://ns7jp.github.io/learning-notes/evidence-demo.html)・[nginxを止めて戻す練習](https://ns7jp.github.io/learning-notes/nginx-stop-drill.html)・[Linuxの基本確認](https://ns7jp.github.io/learning-notes/linux-lab.html)・[AWSネットワーク設計例](https://ns7jp.github.io/learning-notes/cloud-lab.html)・[作品一覧](https://ns7jp.github.io/learning-notes/works.html)・[スキルと確認範囲](https://ns7jp.github.io/learning-notes/skills.html) |
| 用語集・コマンド集 | [CUI入門](https://ns7jp.github.io/learning-notes/cui-manual.html)・[Linuxコマンド](https://ns7jp.github.io/learning-notes/linux-commands.html)・[Windowsコマンド](https://ns7jp.github.io/learning-notes/windows-commands.html)・[インフラ用語](https://ns7jp.github.io/learning-notes/infra-keywords.html)・[Active Directory](https://ns7jp.github.io/learning-notes/ad-keywords.html)・[SQL](https://ns7jp.github.io/learning-notes/sql-keywords.html) |
| 演習 | [CLI操作演習パック](https://ns7jp.github.io/learning-notes/cli-exercise-pack.html)・[Excel基礎演習パック](https://ns7jp.github.io/learning-notes/excel-exercise-pack.html) |

## フォルダ構成

| フォルダ | 内容 |
| --- | --- |
| [`monitoring-stack/`](monitoring-stack/) | Prometheus・Grafana・Loki の監視構成（Docker Compose） |
| [`ansible/`](ansible/) | サーバー設定の自動化（プレイブック） |
| [`cloud-lab/terraform/`](cloud-lab/terraform/) | AWSネットワークの設計例（検証のみ。実環境への適用は未実施） |
| [`support-scripts/`](support-scripts/) | PC情報収集・ネットワーク切り分けなどの PowerShell / Bash スクリプトとテスト |
| [`learning-docs/`](learning-docs/) | 環境準備・実習手順・CLI練習の記録 |
| [`support-docs/`](support-docs/) | 障害対応・運用の手順書と事例 |
| [`infra-evidence/`](infra-evidence/) | 検査結果のサンプルと、実測記録の置き場 |

ページ・フォルダの役割、実施状況、技術とCIの説明は[構成の詳細資料](docs/site-reference.md)、コードの読み方は[CODE_WALKTHROUGH.md](CODE_WALKTHROUGH.md)にあります。

コードと手順は学習用です。本番環境での運用実績はありません。文書・コードの作成にはClaude Code / Codexを利用しています。

## ローカルで確認する方法

```bash
git clone https://github.com/ns7jp/learning-notes.git
cd learning-notes
python -m http.server 8000 --bind 127.0.0.1
```

起動後に [localhost:8000](http://localhost:8000/) を開きます。終了は `Ctrl+C` です。

## 検査

Node.js と Make がある環境で、リンク・HTML構造・アクセシビリティなどを確認します。

```bash
make check
```

監視構成・Ansible・Terraform・PowerShell の検査は GitHub Actions（[`infra-check.yml`](.github/workflows/infra-check.yml)・[`pwsh-tests.yml`](.github/workflows/pwsh-tests.yml)）で実行しています。

## ライセンス

[LICENSE](LICENSE)を参照してください。
