# 学習ノートの構成・教材・技術の詳細

[学習ノートの概要](../README.md) / [学習ノート](https://ns7jp.github.io/learning-notes/) / [ポートフォリオ本体](https://ns7jp.github.io/)

このリポジトリ（`learning-notes`）のページ・フォルダの役割、実習の実施状況、サイトで使っている技術をまとめた資料です。コードの読み方は[CODE_WALKTHROUGH.md](../CODE_WALKTHROUGH.md)にあります。

- [このリポジトリの位置づけ](#このリポジトリの位置づけ)
- [学習の始め方](#学習の始め方)
- [実施状況](#実施状況)
- [ページ構成](#ページ構成)
- [フォルダ・ファイルの役割](#フォルダファイルの役割)
- [掲載成果物](#掲載成果物)
- [サイトで使っている技術](#サイトで使っている技術)
- [検査とCI](#検査とci)

## このリポジトリの位置づけ

2026年12月に、1つだったポートフォリオサイトを次の3つに分けました。

| リポジトリ | 公開URL | 内容 |
| --- | --- | --- |
| [ns7jp.github.io](https://github.com/ns7jp/ns7jp.github.io) | <https://ns7jp.github.io/> | 応募用のポートフォリオ本体。トップ、ヘルプデスク一次対応の事例、受付・引き継ぎツール、履歴書、自己紹介、仕事の進め方、連絡先 |
| **learning-notes（このリポジトリ）** | <https://ns7jp.github.io/learning-notes/> | Linuxサーバーの実習記録、用語集・コマンド集・演習教材、実習用のコードと手順書 |
| [server](https://github.com/ns7jp/server) | — | 主作品「Server Monitor」のコードと、検証の証跡台帳 |

旧サイトのURL（例：`https://ns7jp.github.io/infra-lab.html`）は、ポートフォリオ本体の `404.html` から、このサイトの同じページへ自動で転送されます。

このリポジトリのコードと手順は学習用です。本番環境での運用実績はありません。文書・コードの作成にはClaude Code / Codexを利用しています。

## 学習の始め方

**初めて学ぶ方は、[学習ルートの「最初の一歩」](https://ns7jp.github.io/learning-notes/learning-path.html#first-step)から始めます。** 主作品「Server Monitor」は、Linuxの負荷や状態を確認する学習用Webアプリです。最初は通信の入口 `nginx` と、返答を作る `app` の2つを題材にします。

| 順番 | やること | 次へ進める目安 |
| --- | --- | --- |
| 1. 理解 | [通信の流れと部品の役割](https://ns7jp.github.io/learning-notes/learning-path.html#first-step)を読む | 要求がどこを通り、どこから返るか言える |
| 2. 実習 | [主作品の初回手順](https://github.com/ns7jp/server/blob/main/archive/beginner-learning-guide.md)で準備・起動・停止・再開する | 専用Ubuntuで2サービスの状態を記録できる |
| 3. 確認 | 学習ルートの期待値と、自分のHTTP応答を比べる | 認証なしの401も想定した結果だと説明できる |
| 4. 説明 | [4行の記録と1分説明](https://ns7jp.github.io/learning-notes/learning-path.html#explain)を自分の結果で埋める | 目的・操作・根拠・未実施を言える |

文字での操作が初めてなら、[環境準備](../learning-docs/environment-setup.md)と[最初の30分](../learning-docs/first-30-minutes.md)を先に行います。2サービスの実習ができたら、[8段階の構築演習](https://ns7jp.github.io/learning-notes/learning-path.html#route)でOS設定、自動化、監視、復旧へ進みます。読むこと・教材の検査成功・本人の習得は、それぞれ別に確認します。

## 実施状況

> **かんたんに言うと** 「どの環境で、どこまで確かめたか」の一覧です。日付付きの過去記録は、その版で行った試験を示します。公開中の最新コード全体を再試験した意味ではありません。最新の本人操作・AI実行・CIの区分は[検証証跡台帳](https://github.com/ns7jp/server/blob/main/docs/evidence/README.md)を参照してください。

- **2026年9月1日〜10月1日・本人PC上のVMで確認:** Windows Server 2022 の AD 構築・試験（必須31項目PASS）と WSUS 構築（判定FAIL）、Ubuntu Serverの手作業での初期構築、監視・ログ復元・アプリの自動再起動の部分演習、新しいVMでのSSH鍵認証（接続の成功は本人の報告）とDocker最小構成を、AIの手順案内を受けて本人が操作して確かめました（[証跡台帳](https://github.com/ns7jp/server/blob/main/docs/evidence/README.md)）。
- **2026年9月4日・本人PC上のVMで確認:** [Ubuntuの基盤構築](https://github.com/ns7jp/server/blob/main/docs/evidence/2026-09-04-ansible-foundation-build.md)では、Hyper-V上のVMへAnsibleの`foundation.yml`を適用し、基本設定・Docker・再実行時の変更なしを確認しました。[AlmaLinux 9.7への適用](https://github.com/ns7jp/server/blob/main/docs/evidence/2026-09-04-ansible-foundation-el9-build.md)では、以前使ったVMを再利用して同じ基盤の適用と再実行を確認しました。AlmaLinuxの新規構築やSSHだけを公開する状態は未証明です。いずれも監視システム全体の構築完了や実務経験を示す記録ではありません。
- **WSL2での保存記録:** 監視、ログ確認、サービスの復旧、ネットワーク障害の原因調査の記録があります。D-1と二セグメント障害ラボは実行者が記載されていないため、本人の操作経験としては扱いません（[実施者の区分](https://github.com/ns7jp/server/blob/main/archive/project-reference.md#ai-の利用について)）。
- **2026年8月のGitHub上の自動テストで確認:** テストのたびに作り直す一時的なUbuntu環境で、構築から復旧までの23項目すべてに合格しました。前の版へ戻すテストも行いました。対象版と実行日は下の技術記録に記載しています。
- **AI支援の練習環境で確認:** 仮想環境や、コンテナ（アプリを動かすのに必要なものを一式まとめた軽い箱）を使った追加演習です。独立した実機での構築実績ではありません。
- **未実施の範囲:** 独立サーバーでの72時間稼働と再起動後の確認（手元の仮想マシンでOSだけを再起動した確認は2026年9月7〜8日に実施）、Slack（業務用チャットツール）への実通知、AWS（Amazonが提供するクラウドサービス）環境の作成・削除、別サーバーへの復元、本番通信などです。

**再起動後の確認の補足（2026-10-31）**：AIの案内を受けた本人操作で、再接続後の app / nginx 稼働と HTTP 200 を確認しています。[2サービスの記録](https://github.com/ns7jp/server/blob/44d672ac2c160dbcd5907c21d935cc74e449d8e6/docs/evidence/2026-10-31-ubuntu-practice01-reboot-check.md)。監視全体の再起動後確認や24・72時間稼働の完了を示すものではありません。

自動テストに使ったUbuntuには、Docker（アプリを箱に詰めて動かす仕組み）があらかじめ入っていました。そのため、自動テストの結果を、何も入っていないOSへDockerを導入した実績とは表現しません（Dockerが入っていないUbuntuへの導入は、2026年9月8日・10月1日に手元の仮想マシンで、AIの手順案内を受けて本人が行っています）。

<details>
<summary>コミットIDを含む詳しい技術記録</summary>

- [構築から復旧までの一連テスト（E2E）23項目](https://github.com/ns7jp/server/blob/4a292026b569dd1a522c0f2913b4ad40aeccebe7/docs/evidence/2026-08-22-full-stack-e2e.md): テストは、使い捨ての一時的なUbuntu環境で実施しました。実行したコードは `7622a9d` です。記録を含む変更は、公開用の本流であるmainブランチ（変更をまとめていく中心の枝）の `4a292026` へ取り込み済みです。
- [前の版へ戻すテスト](https://github.com/ns7jp/server/actions/runs/32611251044): PR（プルリクエスト。変更をまとめて取り込んでもらうための申請）#77の途中のコード `84e1492` から、前の版 `59aa88e` へ戻せることを確認しました。PR #77自体は、後にmainへ取り込みました。ただしこの結果は、取り込んだ後のmainで同じテストをもう一度実行したものではありません。
- 2026年8月24日の追加演習はAI支援の仮想・コンテナ環境で行いました。B-2 / B-3は本人のWSL2 + Dockerで動かせる構成ですが、本人の環境ではまだ通して実行していないため、面談で再現できるとは約束していません。
- 2026年8月25日はAlmaLinux / Rocky Linux 9系向けのAnsible設定をコンテナ上で確認しました。実機AlmaLinuxサーバーでの結果ではありません。
- 公開中の2分15秒映像は、2026年8月18日・19日の画面と復旧ログを再構成したものです。実操作を最初から最後まで連続録画した映像ではありません。収録方法は[収録ガイド](https://github.com/ns7jp/server/blob/main/archive/demo-capture-guide.md)に分けています。

</details>

出発点は、公共職業訓練（2025年10月〜2026年1月）で学んだ開発の基礎です。そこから主作品のServer Monitorでは、計画、設定、動作確認、監視、問題の原因調査、復旧までを、一つの流れとして学んでいます。

---

## ページ構成

トップページ（`index.html`）では、ページを次の4つに分けて案内しています。

| 分類 | ページ | ファイル | 内容 |
| --- | --- | --- | --- |
| はじめに見るなら | Linuxサーバー構築の学習概要 | `project-brief.html` | 学習の目的、取り組んだ範囲、流れ、作成資料、未実施の項目 |
| | 動作確認動画 | `demo.html` | 2026年8月18日・19日の画面と復旧ログを編集した2分15秒の動画（連続操作の録画ではない） |
| | サーバー構築学習ルート | `learning-path.html` | 安全確認、設計、最小OS、手動構築、自動化、監視、障害対応、別ホスト復元を順番に学ぶ入口 |
| 実習の記録 | Linuxサーバー設計・構築の学習 | `infra-lab.html` | 目的確認、設計、設定、動作確認、監視、復旧、引き継ぎを順に見せる |
| | 動作確認の記録 | `evidence-demo.html` | 一連の動作テスト、失敗と修正、未実施の範囲を、日時・環境・コードの版とともに示す |
| | nginxを止めて戻す切り分け練習 | `nginx-stop-drill.html` | 状態・応答・ログの3点で確かめ、元に戻すまでを実際の記録で解説 |
| | Linuxサーバーの基本確認 | `linux-lab.html` | 「重・空・動・記・通・入・壁」の覚え方と、負荷、空き容量、サービス、ログ、通信、ログイン、ファイアウォールの確認例 |
| | AWSネットワークの学習用設計 | `cloud-lab.html` | AWS上でネットワークを分け、接続できる範囲を制限する設計例。AWSへの作成は未実施 |
| | 作品一覧 | `works.html` | 模擬チケット、運用サポート資料集、Server Monitor、開発学習作品の紹介 |
| | スキルと確認範囲 | `skills.html` | 問い合わせ対応の練習例と、Linuxなどの技術をどこまで確認したか |
| 用語集・コマンド集 | CUIコマンド操作マニュアル | `cui-manual.html` | 端末の開き方、コマンドの読み方、パス、補完、履歴、パイプ、終了コード、安全確認、一次切り分け |
| | Linuxコマンド集 | `linux-commands.html` | 基本コマンドの意味、書式、実行例、確認方法、安全上の注意、練習問題 |
| | Windowsコマンド集 | `windows-commands.html` | CMDとPowerShellの違い、「端・場・通・動・記・権」の覚え方、結果の読み方、3つの練習 |
| | インフラ基礎用語集 | `infra-keywords.html` | 「箱・線・土・番・盾」の合言葉で覚える入門用語集。具体例・確認コマンド・早見表・演習付き |
| | Active Directoryキーワード集 | `ad-keywords.html` | AD DS、DNS、Kerberos、OU/GPO、AGDLP、複製、FSMO、確認コマンド、障害対応 |
| | SQL文・キーワード集 | `sql-keywords.html` | 取得、集計、結合、変更、テーブル定義、権限、トランザクション、性能確認 |
| 演習 | CLI操作演習パック | `cli-exercise-pack.html` | 「受・見・決・動・確・残」の型で解く想定チケット14件。難易度3段階と模範解答付き |
| | Excel基礎演習パック | `excel-exercise-pack.html` | 同じ型で解く想定案件14件。関数、データ整理、ピボットテーブル、印刷設定、マクロ |

すべてのページのヘッダーは「学習ノート／実習の記録／用語集・教材／ポートフォリオ」です。「実習の記録」と「用語集・教材」は、トップページの該当する見出し（`#records`・`#materials`）へ移動します。

---

## フォルダ・ファイルの役割

```text
learning-notes/
├── index.html               ... トップページ（ページ一覧と「はじめに見るなら」）
├── project-brief.html       ... Linuxサーバー構築学習の概要
├── demo.html                ... 2分15秒の証跡リプレイ（連続操作動画ではない）
├── learning-path.html       ... 未経験者向けサーバー構築学習ルート（進捗チェック付き）
├── infra-lab.html           ... Linuxサーバー設計・構築の学習
├── evidence-demo.html       ... 本人PC・自動テスト・未実施を分けた動作確認の記録
├── nginx-stop-drill.html    ... nginxを止めて戻す切り分け練習
├── linux-lab.html           ... Linux 一次運用（systemd / journalctl / SSH / rsync）
├── cloud-lab.html           ... AWS VPC / Terraform の設計例
├── works.html               ... 作品一覧
├── skills.html              ... スキルと確認範囲
├── cui-manual.html          ... CUIコマンド操作マニュアル（Linux / Windows共通）
├── linux-commands.html      ... Linuxコマンド集
├── windows-commands.html    ... Windowsコマンド集（CMD / PowerShell）
├── infra-keywords.html      ... インフラ基礎用語集
├── ad-keywords.html         ... Active Directoryキーワード集
├── sql-keywords.html        ... SQL文・キーワード集
├── cli-exercise-pack.html   ... CLI操作演習パック（想定チケット14件）
├── excel-exercise-pack.html ... Excel基礎演習パック（想定案件14件）
├── production-readiness.md  ... 実習環境を本番化する際に足す運用観点
├── CODE_WALKTHROUGH.md      ... 初学者向けのコード読解ガイド
├── sitemap.xml / favicon.ico / Makefile / LICENSE / README.md
│
├── css/                     ... reset.css、style.css（全ページ共通）と、用語集・学習ルート用のCSS
├── js/                      ... main.js（メニュー開閉など）と lightbox.js（画像拡大）
├── image/                   ... ヒーロー画像・スクリーンショット・OGP画像
├── media/                   ... 証跡リプレイの動画・字幕と、元のスクリーンショット
│
├── learning-docs/           ... 環境準備、最初の30分、用語集、エラーFAQ、ハンズオン、
│                                成果物例、質問テンプレート、障害演習、修了ルーブリック、
│                                CLI練習の記録（45件）
├── support-docs/            ... 社内ITを想定した手順書・障害対応・事例（15ガイド+README）
│   └── m365-policy-examples/    ... Intune / 条件付きアクセス / Defender ASR のJSONと適用スクリプト
├── support-scripts/         ... 読み取り専用の確認スクリプト（PowerShell 9本 + bash 1本）
│   ├── lib/Triage-Lib.ps1       ... 判定ロジックを関数にまとめたライブラリ
│   ├── tests/                   ... Pester ユニットテスト
│   └── samples/                 ... 出力サンプル（CSV / JSON / HTML）
├── monitoring-stack/        ... Prometheus + Grafana + node_exporter + Loki + Promtail（アーカイブ）
├── ansible/                 ... Ubuntuの基本設定を自動化する playbook と CIS 対応表
├── cloud-lab/terraform/     ... AWS VPC / Security Group の Terraform（validate のみ）
├── infra-evidence/          ... 架空・未採録の出力サンプル（*.sample.txt）と実測記録の置き場
├── docs/site-reference.md   ... この資料
│
├── scripts/                 ... サイト検査（リンク・HTML構造・アクセシビリティ・秘密情報）、
│                                証跡の採録・動画生成のスクリプト
└── .github/workflows/       ... static-check.yml / infra-check.yml / pwsh-tests.yml
```

補足：

- `support-docs/` と `support-scripts/` は、いずれも想定環境・架空ケースで作った学習用です。実運用の実績ではありません。スクリプトは削除や設定変更を行わず、情報を読み取るだけにしています。
- `monitoring-stack/` は学習初期の構成を残したアーカイブです。2026年3月に Promtail がサポート終了となり、主作品側は Grafana Alloy へ移行済みです（[monitoring-stack/README.md](../monitoring-stack/README.md)）。現行の構成は [server](https://github.com/ns7jp/server) にあります。
- `infra-evidence/` の `.sample.txt` は出力例です。実際に動かした証跡としては扱いません。

---

## 掲載成果物

作品一覧（`works.html`）で紹介している成果物です。

| # | 作品名 | 主な技術 | 位置づけ | 内容 | 参照先 |
| --- | -------- | ---------- | ---------- | ------ | ------------ |
| ① | Linux Server Build & Operations | Ubuntu / Ansible / Docker / Prometheus / Loki / Alloy | 主成果 | 要件から引き渡しまでの番号付き成果物12件（00〜11）と、2026年8月22日の通し試験（Full-stack E2E）23項目中23項目合格 | [ns7jp/server](https://github.com/ns7jp/server) |
| ② | サーバー監視ダッシュボード | Python / Flask / psutil / Chart.js | 主成果 | PCやサーバーの状態をブラウザで可視化する監視ツール | [ns7jp/server](https://github.com/ns7jp/server) |
| ③ | Support Toolkit | Markdown / PowerShell / bash | ヘルプデスクの学習資料 | 15ガイド+README、10確認スクリプト、M365サンプル、架空ケース | [support-docs](../support-docs/) / [support-scripts](../support-scripts/) |
| ④ | 定型文管理アプリ | Python / Flet | 補助スキル | よく使う文章を保存し、ワンクリックでコピーするデスクトップアプリ | [ns7jp/works](https://github.com/ns7jp/works) |
| ⑤ | 付箋アプリ | Python / Tkinter | 補助スキル | 複数の付箋を作成・保存・復元できるデスクトップアプリ | [ns7jp/works](https://github.com/ns7jp/works) |
| ⑥ | SNSアプリ「Pulse」 | PHP / SQLite / JavaScript | 学習作品 | 感情ムードを選んで投稿するSNS | [公開コード](https://github.com/ns7jp/works/blob/pulse/index.php) ／ [保存済み画面](../image/pulse.png)（ライブ動作は未確認） |
| ⑦ | 掲示板アプリ | PHP / MySQL | 学習作品 | ユーザー登録、投稿、返信ができる掲示板 | [公開コード](https://github.com/ns7jp/works/blob/post/index.php) ／ [保存済み画面](../image/post.png)（ライブ動作は未確認） |
| ⑧ | サンプル企業サイト | HTML / CSS / JavaScript | 学習作品 | 架空企業のレスポンシブ対応コーポレートサイト | [公開コード](https://github.com/ns7jp/works/blob/magic/index.html) ／ [保存済み画面](../image/magic.png)（ライブ動作は未確認） |

詳しい機能や制作上の課題は[機能・制作メモ](../learning-docs/works-reference.md)にまとめ、コード公開とライブ動作の確認を区別しています。ヘルプデスクの対応事例と受付ツールは、[ポートフォリオ本体](https://ns7jp.github.io/helpdesk.html)にあります。

---

## サイトで使っている技術

> **かんたんに言うと** このサイトは、あらかじめ作っておいたページを、そのまま見せるだけの作りです。アクセスのたびにページを組み立てる仕組みや、会員登録の仕組みは使っていません。

このサイトは「静的サイト」です。あらかじめ用意した HTML・CSS・JavaScript・画像ファイルを、ブラウザがそのまま読み込んで表示します。データベースやログイン機能は使っていません。

| 技術 | このサイトでの役割 |
| ------ | ------------------ |
| HTML5 | `header`・`nav`・`main`・`section`・`article`・`footer` など、意味に合ったタグでページの骨組みを作る。スクリーンリーダー（画面の文字を読み上げるソフト）にも構造が伝わりやすくなる |
| CSS3 | 色、余白、文字サイズ、カード表示、スマホ対応を担当。Flexbox と CSS Grid で並べ方を組み立て、色や余白は CSS 変数で1か所にまとめている |
| JavaScript（Vanilla） | スマホ用メニューの開閉、作品フィルター、スクロール時のヘッダー調整（`js/main.js`）、画像の拡大表示（`js/lightbox.js`）、学習ルートの進捗チェック（`learning-path.html` 内） |
| Font Awesome | メニューやボタンのアイコン |
| Google Fonts | 日本語と英字の本文・見出し用フォント |
| GitHub Pages | ファイルをそのまま Web サイトとして公開する。このリポジトリは「プロジェクトサイト」として `https://ns7jp.github.io/learning-notes/` に公開される |

`js/main.js` は、以前は jQuery と背景切替プラグインを CDN（外部の配信サーバー）から読み込んでいました。読み込みに失敗すると動きが壊れるため、外部ライブラリに頼らない素の JavaScript へ書き直しています。

各ページには、検索結果に表示される説明文（meta description）、SNSで共有したときの表示設定（OGP）、正規URL（canonical）を入れています。正規URLはすべて `https://ns7jp.github.io/learning-notes/` から始まります。

---

## 検査とCI

ローカルでは `make check` で、次を確認します。

| 検査 | スクリプト | 内容 |
| --- | --- | --- |
| リンク | `scripts/check-static-links.js` | HTML内のリンク・画像の参照先とページ内の見出し（アンカー）が存在するか |
| HTML構造 | `scripts/check-html-structure.js` | 主要なタグの開始と終了が対応しているか |
| アクセシビリティ・SEO | `scripts/check-site-quality.js` | 見出し、代替テキスト、スキップリンク、正規URL、OGP、サイトマップ掲載など |
| 外部リンク検査の安全装置 | `scripts/test-external-link-check.js` | 外部リンク検査スクリプト自体のテスト |
| 秘密情報 | `scripts/check-secrets.js` | 鍵やトークンらしき文字列をコミットしていないか |

GitHub Actions では、次のワークフローを実行します。

| ワークフロー | 内容 |
| --- | --- |
| [`static-check.yml`](../.github/workflows/static-check.yml) | 上記の検査に加え、学習ルートの進捗処理のテスト、証跡動画のメタデータ確認、`image/` の容量上限（1.5MB）。外部リンクの到達確認は毎週の定期実行のみ |
| [`infra-check.yml`](../.github/workflows/infra-check.yml) | Docker Compose と Prometheus 設定、Ansible の構文と lint、Terraform の validate、bash の構文、M365 ポリシー JSON |
| [`pwsh-tests.yml`](../.github/workflows/pwsh-tests.yml) | PowerShell スクリプトの静的解析（PSScriptAnalyzer）と Pester のユニットテスト |

いずれも「コードや設定が書式どおりで、テストに通る」ことの確認です。実機での構築や運用の実績を示すものではありません。
