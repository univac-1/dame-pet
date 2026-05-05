# Unit of Work Plan — ダメペット（DamePet）

## 計画概要
Application Design で定義した16コンポーネント・6サービスを、段階的実装（Phase 1-4）に対応する開発ユニットに分解する。

---

## 質問セクション

以下の質問に回答してください。各質問の `[Answer]:` タグの後に選択肢の文字を記入してください。

### Question 1
ユニット分解の基本方針について確認します。

A) レイヤー別（フロントエンド / バックエンドAPI / AI / インフラ を独立ユニットに）
B) Phase別（Phase 1全体を1ユニット、Phase 2全体を1ユニット…）
C) ドメイン別（認証 / 会話 / A2A / スケジューラー を独立ユニットに）
D) レイヤー × Phase のハイブリッド（例：Phase 1のフロント、Phase 1のバックエンド…）
E) Other (please describe after [Answer]: tag below)

[Answer]: B

### Question 2
フロントエンド（Electron + React）とバックエンド（Lambda）は同一リポジトリで管理しますか？

A) モノレポ（1リポジトリに frontend/ と backend/ と infra/ を配置）
B) マルチレポ（フロント、バックエンド、インフラを別リポジトリ）
C) Other (please describe after [Answer]: tag below)

[Answer]: A

### Question 3
CDKインフラ定義は独立ユニットとして扱いますか？

A) 独立ユニット（infra/ として他ユニットとは別に開発・デプロイ）
B) バックエンドユニットに含める（Lambda定義とインフラを一体管理）
C) 各ユニットが自分のインフラを持つ（フロントはAmplify定義、バックエンドはLambda+API GW定義…）
D) Other (please describe after [Answer]: tag below)

[Answer]: D — 各Phaseの最初にそのPhaseで必要なインフラを段階的に構築する。独立ユニットではなく、各Phase内にインフラ構築ステップを含める。

### Question 4
チーム分担を考慮したユニット境界について確認します。4-8人のチームでどう分担しますか？

A) フロント担当（2-3人）/ バックエンド+AI担当（2-3人）/ インフラ担当（1-2人）
B) Phase 1担当 / Phase 2担当 / Phase 3担当 で分ける
C) 機能横断チーム（全員がフルスタックで各Phaseを担当）
D) Other (please describe after [Answer]: tag below)

[Answer]: C

### Question 5
ユニット間の依存関係管理について確認します。

A) API契約（OpenAPI spec）で疎結合にし、各ユニットが独立してデプロイ可能
B) 共有型定義パッケージ（shared/types）を作り、型レベルで整合性を保証
C) モノレポ内で直接参照（import）し、ビルド時に整合性チェック
D) Other (please describe after [Answer]: tag below)

[Answer]: A

---

## 実行計画

### Step 1: ユニット定義
- [x] ユニット一覧と責務の定義
- [x] 各ユニットに含まれるコンポーネントのマッピング
- [x] コード構成（ディレクトリ構造）の定義

### Step 2: 依存関係定義
- [x] ユニット間の依存関係マトリクス
- [x] 通信パターン（API契約 / 共有型 / イベント）
- [x] デプロイ順序の定義

### Step 3: ストーリーマッピング
- [x] 各ユーザーストーリーをユニットに割り当て
- [x] Phase × ユニットのマトリクス作成
- [x] 未割り当てストーリーがないことを検証

### 成果物
- [x] `aidlc-docs/inception/application-design/unit-of-work.md`
- [x] `aidlc-docs/inception/application-design/unit-of-work-dependency.md`
- [x] `aidlc-docs/inception/application-design/unit-of-work-story-map.md`
