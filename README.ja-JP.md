<div align="center">

# GoWind Ops

**すぐに使えるマルチノード運用プラットフォーム：マシン管理、プロジェクト実行、スクリプト配布、ビルドとデプロイ——4 つのことに集中**

[![License](https://img.shields.io/badge/License-MIT-blue.svg)](./LICENSE)
[![Go Version](https://img.shields.io/badge/Go-1.26+-00ADD8?logo=go&logoColor=white)](https://go.dev/)
[![Kratos](https://img.shields.io/badge/Kratos-2.9-00ADD8?logo=go&logoColor=white)](https://go-kratos.dev/)
[![React](https://img.shields.io/badge/React-19.x-61DAFB?logo=react&logoColor=white)](https://react.dev/)
[![Last Commit](https://img.shields.io/github/last-commit/tx7do/go-wind-ops?style=flat-square)](https://github.com/tx7do/go-wind-ops/commits/main)
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-brightgreen?style=flat-square)](https://makeapullrequest.com)

[English](./README.md) | [中文](./README.zh-CN.md) | **日本語**

</div>

---

GoWind Ops は、Golang フルスタックで実装されたすぐに使えるマルチノード運用プラットフォームです。組織・権限、監査ログ、データ辞書などのシステム機能を標準搭載し、「マシンの管理、プロジェクトの実行、スクリプトの配布、ビルドとデプロイ」に集中できます。

**主な特徴：**

- **4 サービスアーキテクチャ** — core（ドメインリソース層）/ admin / front（BFF）/ agent（エッジプロキシ）の単方向レイヤリング、BFF は DB 非接続
- **MQTT シグナリング長接続** — agent は EMQX への純粋なアウトバウンド接続のみ（インバウンドポートなし）、`$share` 共有サブスクリプションでマルチレプリカ負荷分散、QoS 1 + request_id 冪等性照合
- **大容量ファイルはシグナリングを経由しない** — MinIO プレ署名 URL で直接アップロード/ダウンロード、ストリーミング I/O + SHA-256 検証
- **全コマンドの監査** — すべての命令が台帳に記録（PENDING → 終端ステータス / タイムアウト判定）、実行結果・所要時間・失敗理由を追跡可能
- **ビルド・デプロイ閉ループ** — Git リポジトリ → ビルド（成果物を MinIO へ）→ 対象プロジェクトディレクトリへ配布 / Docker デプロイ → 連動再起動、パイプラインでオーケストレーションし全体をステートマシンで追跡
- **Web ターミナル & ファイルマネージャー** — ブラウザから管理対象マシンのシェルを直接操作（セッション全量監査 + リプレイ）、ファイルの閲覧/編集/一括アップロードはプレ署名 URL で直送
- **オブザーバビリティとガバナンス** — 監視アラート（マルチチャネル通知）、クラウドコスト、証明書台帳、バックアップ、点検、ログスナップショット、操作承認を標準搭載
- **管理フロントエンド** — React 19 + Ant Design 6 + ProComponents、ログイン/権限/監査/辞書を標準搭載

## スクリーンショット

| | |
|:---|:---|
| **運用ダッシュボード** | **ノード管理** |
| ![運用ダッシュボード](docs/images/dashboard.png) | ![ノード管理](docs/images/agent-nodes.png) |
| **プロジェクト管理** | **Web ターミナル** |
| ![プロジェクト管理](docs/images/projects.png) | ![Web ターミナル](docs/images/terminal.png) |
| **ファイルマネージャー** | **バッチコマンド** |
| ![ファイルマネージャー](docs/images/file-manager.png) | ![バッチコマンド](docs/images/batch-commands.png) |
| **命令台帳** | **アラート記録** |
| ![命令台帳](docs/images/command-records.png) | ![アラート記録](docs/images/alerts.png) |
| **ビルド履歴** | |
| ![ビルド履歴](docs/images/build-history.png) | |

## 技術スタック

### バックエンド

| レイヤー | 技術 | 説明 |
|:-------|:-------------------------------------------------------------------------------------|:------------|
| 言語 | [Go 1.26+](https://go.dev/) | 高性能コンパイル言語 |
| フレームワーク | [go-kratos](https://go-kratos.dev/) | Bilibili 製マイクロサービスフレームワーク |
| 依存性注入 | 手書きアセンブリ（wiring.go） | DI フレームワークなし、`make register` で登録支援 |
| ORM | [Ent](https://entgo.io/) | Go エンティティフレームワーク |
| データベース | [PostgreSQL](https://www.postgresql.org/) / [MySQL](https://www.mysql.com/) | リレーショナルデータベース |
| キャッシュ/キュー | [Redis](https://redis.io/) + [Asynq](https://github.com/hibiken/asynq) | キャッシュと非同期タスク |
| オブジェクトストレージ | [MinIO](https://min.io/) | S3 互換ストレージ、プレ署名 URL 発行 |
| シグナリング | [MQTT](https://mqtt.org/)（[EMQX](https://www.emqx.io/)） | agent の認可/ハートビート/命令、QoS 1 + JSON |
| サービスディスカバリ | [Etcd](https://etcd.io/) | サービス検索（agent 例外：アウトバウンド専用・未登録） |
| 分散トレーシング | [Jaeger](https://www.jaegertracing.io/) + [OpenTelemetry](https://opentelemetry.io/) | 分散オブザーバビリティ |
| API 定義 | [Protobuf](https://protobuf.dev/) + [buf.build](https://buf.build/) | インターフェース契約優先 |
| 認証 | kratos-authn（JWT）/ kratos-authz（Casbin / OPA） | ポリシードリブン認可 |

### 管理フロントエンド

| 技術 | 説明 |
|:----------------------------------------------|:-----------|
| [React 19](https://react.dev/) | プログレッシブフロントエンドフレームワーク |
| [TypeScript](https://www.typescriptlang.org/) | 型安全 |
| [Ant Design 6](https://ant.design/) | エンタープライズ UI コンポーネントライブラリ |
| [ProComponents](https://procomponents.ant.design/) | エンタープライズ管理画面コンポーネント |
| [Vite 6](https://vite.dev/) | ビルドツール（dev :18999） |

## コア機能

### ノードとプロジェクト

| 機能 | 説明 |
|:------|:----------------------------------------|
| ノード管理 | agent マシンフィンガープリント認可（TOFU 初回接続登録、未認証時自動リトライ）、30 秒ごとのハートビートでメトリクス報告、オンライン状態、名前変更/タグ/環境タグ、CPU/メモリ/ディスク傾向グラフ、ping 命令の送信 |
| プロジェクト管理 | プロジェクト = ノード + ディレクトリ + 起動/停止コマンド；START/STOP/RESTART/STATUS のライフサイクル操作、agent 側の認可ディレクトリ検証（`AGENT_ALLOWED_DIRS`）+ pid ファイル管理；プロジェクト変更タイムライン（配布記録 + アラートの集約） |
| 命令台帳 | すべての命令を監査記録（結果/終了コード/所要時間/失敗理由）、タイムアウトは自動的に FAILED 判定 |
| 実行ログ | プロセス出力を `<プロジェクトdir>/.ops-project.log` に記録；WebSocket リアルタイム tail（差分取得、GBK 保真——Windows コンソールの日本語/中国語が文字化けしない）、ログ末尾の表示とクリア |

### ターミナルとファイル

| 機能 | 説明 |
|:------|:----------------------------------------|
| Web ターミナル | ブラウザから管理対象マシンのシェルを直接操作（xterm.js、WS↔MQTT ブリッジ）；自動再接続/クリップボード/フォント拡大縮小/画面クリア；セッションの入出力を全量監査記録、バイト単位で忠実な読み取り専用リプレイ |
| ファイルマネージャー | ディレクトリツリー + パンくずリスト閲覧、オンライン編集/新規作成/削除、ドラッグ＆ドロップアップロード；マシン選択時にデフォルト作業ディレクトリへ自動移動；大容量ファイルは MinIO プレ署名 URL で直送 |
| バッチコマンド | 複数マシンで同じアドホックコマンドを同時実行、マシンごとのステータス/終了コード/所要時間/出力をリアルタイム表示、結果はバッチ記録に残存 |
| バッチアップロード | 同じファイル群を複数マシンの同一ディレクトリへ配布——ファイルの PUT は 1 回のみ、各対象マシンがそれぞれ取得して保存、アップロード帯域を N-1 倍削減 |

### スクリプトとビルド・デプロイ

| 機能 | 説明 |
|:------|:--------------------------------------------|
| スクリプト管理 | スクリプト CRUD（内容 ≤256KB）、リモート実行：内容は MQTT で配信、一時ファイル経由でプラットフォームのシェルで実行、出力/終了コード/所要時間を台帳に記録、タイムアウト時はプロセスツリーを kill；マルチノード一括実行（バッチ詳細にマシンごとの結果マトリクス） |
| ソースリポジトリ管理 | HTTPS Git / ローカルパス、パスワードは AES-GCM 暗号化保存、表示はマスキング |
| ビルド | ビルド設定 + 非同期トリガー（ビルド番号自動増分、同時実行重複排除、中断判定）、成果物は MinIO `artifacts` バケットへ；ビルドログのリアルタイム tail；成果物バージョン保持ポリシーとロールバック配布 |
| デプロイ | ビルド成果物を対象プロジェクトディレクトリへ配布（zip 展開は zip slip 対策済み、clearOld オプション、配布後の連動再起動/起動）、マルチターゲットは記録ごとにステートマシン追跡；**段階的ロールアウト対応**（1 バッチ N 台、前バッチ全成功で次バッチを投函、1 つでも失敗すれば後続バッチは SKIPPED）；DOCKER デプロイタイプ（イメージタグは `{buildNo}` プレースホルダ対応、agent 側で pull → コンテナ置換 → run -d） |
| ビルドパイプライン | BUILD / SCRIPT / DISTRIBUTION の 3 種類ステップを順序実行、失敗で即中止、未実行ステップは SKIPPED、実行ログの差分 tail |
| 定時タスク | ビルド/スクリプトの cron 式スケジューリング（CAS アンカー重複排除、初回はアンカー設置のみで遡行実行なし） |
| 設定センター | 環境ごとの設定テンプレート、`{{env}}/{{node.*}}/{{project.*}}/{{date}}` プレースホルダをレンダリングして配信、配信記録は終端ステータスで照合 |

### オブザーバビリティとガバナンス

| 機能 | 説明 |
|:------|:----------------------------------------|
| 監視アラート | 4 種類の監視ターゲット：プロジェクト生存 / ノードメトリクス閾値（CPU/メモリ/ディスク）/ ノード失聯 / プロセスガード（指定プロセスの消失でアラート）；連続 N 期間デバウンス、復旧時に自動 resolve して RECOVERY 記録を作成；異常プロジェクトの自動再起動 |
| 通知チャネル | webhook / DingTalk / Feishu / WeCom / メールのマルチチャネル管理、アラートをチャネルごとに送信し配信記録を台帳化、配信結果は照合可能 |
| 証明書台帳 | TLS ダイレクト接続プローブで発行者/有効期限を取得、期限切れアラート + 更新後の自動復旧 |
| バックアップタスク | ディレクトリを zip パッケージ化して MinIO `backups` バケットへ直送、保持ポリシーで超過分を自動クリーンアップ；cron 定時 + 手動トリガー、バックアップのプレ署名ダウンロード |
| 点検レポート | ワンクリック集約（ノード online/リソース水位/プロジェクト実行状態/未解決アラート/期限間近の証明書）で JSON スナップショット生成、明細テーブル表示 + エクスポート |
| ログスナップショット | プロジェクトログ末尾を台帳化、プロジェクト横断のキーワード検索でヒント要約を返す；定時収集対応（`LOG_SNAPSHOT_INTERVAL_MINUTES`） |
| 運用ダッシュボード | ノード/プロジェクト/ビルド/アラート概要 + ノードリソースゲージグリッド |
| 操作承認 | 配布/スクリプトなどのセンシティブ操作は先に承認チケットを作成、承認後に自動配信 |

### クラウド管理

| 機能 | 説明 |
|:------|:----------------------------------------|
| マルチクラウドアカウント | Alibaba Cloud / Tencent Cloud / Huawei Cloud / AWS の AK/SK 台帳（AES-GCM 暗号化保存、表示はマスキング）、ベンダー API への署名直打ちで有効性をオンライン検証 |
| リソース棚卸し | 全リージョンのクラウドインスタンス同期（Alibaba ECS / Tencent CVM / AWS EC2）、agent ノードの IP と自動照合して対応関係をマーキング |
| コスト台帳 | アカウント×月のコスト入力 / CSV 一括インポート / 月次トレンドグラフ、通貨別に併記表示 |
| 請求取得 | ベンダー請求 API から月次合計を直接取得（Alibaba BSS / Tencent 課金 / Huawei Cloud BSS / AWS CE）、ワンクリックで台帳へ |
| 予算と急増検知 | 月次予算閾値 + 直近 3 ヶ月平均との急増検知、超過でアラート通知、「今すぐチェック」手動実行対応 |

### プラットフォーム化

| 機能 | 説明 |
|:------|:----------------------------------------|
| OpenAPI | API Key 認証（平文は作成時のみ表示、保存は SHA-256）+ ビルド/配布/パイプラインのトリガーエンドポイント + Git webhook（GitHub/GitLab/Gitea 共通 ref 解析、ブランチフィルタ） |
| プラグイン命令 | agent の `plugins/` ディレクトリのスクリプトをカスタム action にマッピング（拡張子でインタープリタ選択、タイムアウト時プロセスツリー kill）、フロントエンドで一覧 + 実行 |
| Agent アップグレード | ブラウザからプレ署名 URL で新バイナリを直送 → agent がダウンロードして自己置換 → 接続スクリプトで元パラメータのまま再起動（実機で 31MB の全経路を検証済み） |
| 環境タグ | ノード/プロジェクトの `env` タグ（default/dev/staging/prod）、リスト着色 + サーバーサイドフィルタ |

### システムと運用（ベース継承）

| 機能 | 説明 |
|:-------------|:--------------------------------------|
| 認証とセッション | アカウント/パスワード ログイン（AES-GCM 暗号化伝送）+ JWT、オプションの MFA 二段階認証、OIDC エンタープライズ SSO、画像認証コード、ログインポリシー制御 |
| 組織と権限 | ユーザー/ロール/メニュー/部門/職位/テナント管理、API 権限同期 + ボタンレベルの権限制御、権限グループ |
| 監査体系 | ログイン / 操作 / API 呼び出し / データアクセス / 権限変更 / ポリシー評価の 6 種類の監査ログを全程記録 |
| 辞書と多言語 | データ辞書（タイプ/エントリ）、言語管理；管理 UI は中国語/英語バイリンガル、ダークテーマ、マルチタブ ワークスペース + `Ctrl+K` コマンドパレット |

## プロジェクト構造

```
go-wind-ops/
├── backend/                        # バックエンドサービス
│   ├── api/                        # Protobuf API 定義 & 生成コード
│   │   ├── protos/                 # .proto ソース（ops 業務ドメイン + ベース継承ドメイン）
│   │   └── gen/                    # 生成コード (Go / TypeScript / OpenAPI)、手動編集禁止
│   ├── app/
│   │   ├── admin/service/          # 管理画面 BFF (REST :18600、gRPC → core、DB 非接続)
│   │   ├── front/service/          # フロント BFF (REST :18700、gRPC → core、DB 非接続)
│   │   ├── core/service/           # ドメインリソース層 (Ent schema/リポジトリ/業務ロジック + MQTT コントロールプレーン + Asynq worker)
│   │   └── agent/service/          # エッジプロキシ (純粋な MQTT アウトバウンド；DB/サービス検索/REST なし)
│   ├── pkg/                        # 共通パッケージ (signal/topic/serviceid/oss/filetransfer/認証ミドルウェア...)
│   └── scripts/                    # デプロイスクリプト (Docker など)
└── frontend/
    └── admin/                      # 管理フロントエンド (React 19 + Ant Design 6 + ProComponents + Vite 6)
```

## クイックスタート

### 前提条件

- Go 1.26+
- Docker & Docker Compose
- Node.js 20+ & pnpm
- buf / protoc ツールチェーン（proto 変更時のみ必要、`cd backend && make init` で一括インストール）

### 1. 依存サービスの起動

```bash
cd backend
docker compose -f docker-compose.libs.yaml up -d   # PG/Redis/MinIO/etcd/EMQX/Jaeger
```

### 2. バックエンドサービスの起動

```bash
cd backend
go build -o bin/core ./app/core/service/cmd/server && ./bin/core -c app/core/service/configs
go build -o bin/agent ./app/agent/service/cmd/server && ./bin/agent -c app/agent/service/configs
```

agent は初回起動時に作業ディレクトリへ `auth.token` を生成し、MQTT 経由で core に登録します（TOFU、認証されるまで 5 秒ごとにリトライ）、その後 30 秒ごとにハートビートでメトリクスを報告します。管理対象マシンで agent を実行する前に、認可ディレクトリ（環境変数 `AGENT_ALLOWED_DIRS`、プラットフォームのパスリスト区切り文字で区切り）を設定してください。プロジェクトディレクトリが認可ディレクトリ内にない場合、agent は実行を拒否します。

### 3. 管理フロントエンドの起動

```bash
cd frontend/admin
pnpm install
pnpm dev        # http://localhost:18999、/admin → 127.0.0.1:18600 へプロキシ
```

デフォルトアカウントは `admin / admin`（開発環境では `ADMIN_CAPTCHA_DISABLED=true` で認証コードをスキップ可能；ログインパスワードはフロントエンドの規約に従い AES-GCM で暗号化する必要があります。`backend/tools/pass-enc` を参照）。

### よく使うコマンド

```bash
cd backend

# Ent ORM コードの生成
make ent

# Protobuf API Go コードの生成
make api

# 管理フロントエンド TypeScript クライアントの生成
cd api && buf generate --template buf.admin.typescript.gen.yaml

# 全コードの一括生成 (ent + api + openapi)
make gen

# 全サービスのビルド
make build

# テストの実行
make test
```

> 管理側 REST インターフェースの一覧（ノード/プロジェクト/スクリプト/リポジトリ/ビルド/デプロイ/台帳の全エンドポイント）は [backend/README.md](./backend/README.md)、バックエンドの開発規約とアーキテクチャの詳細は [backend/AGENTS.md](./backend/AGENTS.md) を参照してください。

## 開発ロードマップ

> 実装の詳細と技術的意思決定は [ROADMAP.md](./ROADMAP.md) を参照（Phase 1-10 すべて完了）。

**完了：**

- [x] ベース整備：4 サービス分割（core/admin/front/agent）、システム業務ドメインの精簡、MQTT シグナリングと MinIO プレ署名転送インフラ、EMQX broker レベル認証 + ops ドメイン RBAC シード
- [x] コア 4 ドメイン：ノード（認可/ハートビートメトリクス/傾向グラフ）、プロジェクト（ライフサイクル + 認可ディレクトリ検証）、スクリプト（リモート + マルチノード一括実行）、命令台帳（監査記録/タイムアウト判定）
- [x] ビルド・デプロイ閉ループ：リポジトリ（認証情報暗号化）→ ビルド（同時実行重複排除/ログリアルタイム tail/成果物保持ポリシー/ロールバック）→ 配布（マルチターゲット/段階的ロールアウト/zip slip 対策/連動再起動/Docker デプロイ）→ パイプライン（3 種類ステップ編成）
- [x] ターミナルとファイル：Web ターミナル（自動再接続/クリップボード/セッション監査リプレイ）、ファイルマネージャー（ディレクトリツリー/オンライン編集/ドラッグ＆ドロップ/大容量ファイルプレ署名）、バッチコマンドとバッチアップロード、プロジェクトログ WebSocket リアルタイム tail（GBK 保真）
- [x] オブザーバビリティとガバナンス：監視アラート（プロジェクト生存/ノード閾値/ノード失聯/プロセスガード + マルチチャネル通知 + 配信記録）、クラウドコスト一式、証明書台帳、バックアップタスク、点検レポート、ログスナップショット検索、運用ダッシュボード、操作承認、変更タイムライン
- [x] プラットフォーム化：OpenAPI（API Key + Git webhook）、プラグイン命令、Agent リモートアップグレード（実機 31MB 自己置換検証済み）、環境タグ分離、設定センター（プレースホルダレンダリング配信）、cron 定時スケジューリング
- [x] 管理フロントエンド：基盤（ログイン/権限/監査/辞書）+ 全業務ページ + i18n 欠落キースキャンゲート（`pnpm check:i18n`）+ typecheck ゼロ化

**進行中 / 計画：**

- [ ] 認可強化：EMQX ACL 完全カバー、STS 短期トークンローテーション
- [ ] 環境タグ v2：配布ターゲットとプロジェクト env のクロスリソース整合検証
- [ ] 命令台帳への project_id 関連付け（タイムライン集約に命令を組み込む）
- [ ] ログスナップショットのコア側を content_b64 に移行（GBK シナリオで無損）

## コントリビューション

以下をはじめ、あらゆる形での貢献を歓迎します：

- [Issue](../../issues) によるバグ報告や機能提案
- [Pull Request](../../pulls) による問題修正や新機能の追加
- ドキュメントの整備
- 利用経験の共有

提出前に [CONTRIBUTING.md](./CONTRIBUTING.md) で開発規約とゲートを確認してください。

## ライセンス

本プロジェクトは [MIT License](./LICENSE) のもとでオープンソース化されています。
