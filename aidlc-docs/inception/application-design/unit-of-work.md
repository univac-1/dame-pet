# Unit of Work 定義 — ダメペット（DamePet）

## 分解方針
- **基本方針**: Phase別（各Phaseがインフラ+バックエンド+フロントを自己完結で持つ）
- **インフラ**: 各ユニットの最初にそのPhaseで必要なインフラを段階的に構築
- **リポジトリ**: モノレポ
- **チーム分担**: 機能横断（全員フルスタック、各Phaseを順番に担当）
- **依存関係**: OpenAPI spec で疎結合

---

## ユニット一覧

| Unit ID | ユニット名 | Phase | 概要 |
|---|---|---|---|
| UNIT-1 | Core | Phase 1 | 基盤インフラ構築 → 認証 → ペット会話 → ファイルコンテキスト → タスク判定 → Lv.1回答 |
| UNIT-2 | A2A | Phase 2 | A2Aインフラ追加 → スキルタグマッチング → ダイレクト送信 → マッチング → エスカレーション → アニメーション |
| UNIT-3 | Proactive | Phase 3 | Scheduler/KB同期インフラ追加 → プロアクティブ発話 → 学習フライホイール |
| UNIT-4 | Voice | Phase 4 | Transcribeインフラ追加 → 音声入力（将来対応） |

---

## ユニット詳細

### UNIT-1: Core（Phase 1）

**責務**: サービスの基盤となるインフラ構築 + 認証 + ペットとの基本会話フロー

**実装順序**:
1. **インフラ構築**（CDK）
2. **バックエンド実装**（Lambda）
3. **フロントエンド実装**（Electron + React）

#### 1-1. インフラ（このPhaseで構築するCDK Stack）

| Stack | リソース |
|---|---|
| AuthStack | Cognito User Pool, Identity Pool, Google OAuth設定 |
| DataStack-Core | DynamoDB: Users, Pets, Conversations, KnowledgeEntries テーブル |
| ApiStack | API Gateway REST, Cognito Authorizer, Lambda統合 |
| StorageStack | S3: KB用バケット（kb-source/） |

#### 1-2. バックエンド

**含まれるコンポーネント**:
- BE-01: Auth Lambda Group
- BE-02: Pet Conversation Lambda Group
- AI-01: Bedrock Agent（共通、Tool Use: write_file, append_to_file）
- AI-02: Bedrock Knowledge Base

**含まれるサービス**:
- SVC-01: Conversation Service
- SVC-05: Learning Service（KB検索のみ）
- SVC-06: Auth Service

**API エンドポイント**:
- POST /users/profile
- GET /users/profile
- PUT /users/skill-tags
- PUT /users/availability
- POST /conversations
- POST /conversations/{id}/messages
- GET /conversations/{id}
- GET /conversations

#### 1-3. フロントエンド

**含まれるコンポーネント**:
- FE-01: Electron Main Process
- FE-02: Renderer React SPA（Phase 1画面）

**画面**:
- ログイン/サインアップ
- チャット画面（テキスト入力 + ペット応答）
- ファイル選択UI
- プロフィール/スキルタグ設定

---

### UNIT-2: A2A（Phase 2）

**責務**: A2A通信に必要なインフラ追加 + ペット間通信の全フロー実装

**実装順序**:
1. **インフラ追加**（CDK）
2. **バックエンド実装**（Lambda）
3. **フロントエンド追加**（React画面追加）

#### 2-1. インフラ追加（このPhaseで構築するCDK Stack）

| Stack | リソース |
|---|---|
| DataStack-A2A | DynamoDB: PetSkillIndex, Contacts, A2AMessages テーブル |
| MessagingStack | SQS: a2a-request-queue, a2a-response-queue, notification-queue |
| WebSocketStack | API Gateway WebSocket API, 接続管理Lambda |
| DataStack-A2A-Ops | DynamoDB: WebSocketConnections, NotificationInbox テーブル |
| SyncStack | DynamoDB Streams設定（Pets → PetSkillIndex同期Lambda） |

#### 2-2. バックエンド

**含まれるコンポーネント**:
- BE-03: A2A Lambda Group
- BE-01 拡張: コンタクトリストAPI追加
- MSG-02: SQS消費Lambda
- MSG-03: WebSocket Lambda
- Sync Lambda: PetSkillIndex同期
- AI-01 拡張: Tool Use追加（request_candidate_pets, send_direct_message, accept_or_decline, escalate_to_human）

**含まれるサービス**:
- SVC-02: A2A Orchestration Service
- SVC-03: Notification Service

**API エンドポイント追加**:
- POST /a2a/requests
- POST /a2a/direct
- POST /a2a/respond
- GET /a2a/requests
- POST /a2a/escalate
- GET /users/contacts
- POST /users/contacts
- PUT /users/contacts/{id}
- DELETE /users/contacts/{id}
- GET /users/search

#### 2-3. フロントエンド追加

**画面追加**:
- A2Aアニメーション画面（Lottie）
- 通知パネル
- コンタクトリスト管理画面
- A2Aリクエスト受信/応答画面
- WebSocket接続管理（Zustand NotificationStore）

---

### UNIT-3: Proactive（Phase 3）

**責務**: プロアクティブ発話・学習蓄積に必要なインフラ追加 + 実装

**実装順序**:
1. **インフラ追加**（CDK）
2. **バックエンド実装**（Lambda）
3. **フロントエンド追加**（React画面追加）

#### 3-1. インフラ追加（このPhaseで構築するCDK Stack）

| Stack | リソース |
|---|---|
| SchedulerStack | EventBridge Scheduler（時間トリガー用） |
| DataStack-Proactive | DynamoDB: ProactiveSchedules テーブル |
| SyncStack-KB | DynamoDB Streams設定（KnowledgeEntries → KB同期Lambda） |
| MessagingStack拡張 | SQS: event-trigger-queue 追加 |

#### 3-2. バックエンド

**含まれるコンポーネント**:
- BE-04: Scheduler Lambda Group
- MSG-01: EventBridge Scheduler連携
- KB同期Lambda: KnowledgeEntries → S3 → Bedrock KB StartIngestionJob
- AI-01: プロアクティブ発話文面生成

**含まれるサービス**:
- SVC-04: Proactive Service
- SVC-05: Learning Service（蓄積フロー追加）

**API エンドポイント追加**:
- POST /schedules
- GET /schedules
- DELETE /schedules/{id}
- GET /notifications/pending
- POST /knowledge/entries
- GET /knowledge/entries
- DELETE /knowledge/entries/{id}

#### 3-3. フロントエンド追加

**画面追加**:
- スケジュール設定画面
- 学習確認/管理画面
- プロアクティブ発話通知表示

---

### UNIT-4: Voice（Phase 4 — 将来対応）

**責務**: 音声入力に必要なインフラ追加 + 実装

**実装順序**:
1. **インフラ追加**（CDK）
2. **バックエンド実装**（Lambda）
3. **フロントエンド追加**

#### 4-1. インフラ追加

| Stack | リソース |
|---|---|
| TranscribeStack | Amazon Transcribe設定、音声データ用S3バケット |

#### 4-2. バックエンド

- Transcribe連携Lambda

#### 4-3. フロントエンド追加

- マイクボタンUI
- 音声認識結果表示/編集

**Note**: Phase 4は将来対応。設計のみ記録し、実装は後回し。

---

## コード構成（モノレポ ディレクトリ構造）

```
dame-pet/
+-- frontend/                    # Electron + React (TypeScript)
|   +-- src/
|   |   +-- main/               # Electron Main Process
|   |   +-- renderer/           # React SPA
|   |   |   +-- components/     # UIコンポーネント
|   |   |   +-- stores/         # Zustand stores
|   |   |   +-- pages/          # ページコンポーネント
|   |   |   +-- hooks/          # カスタムフック
|   |   |   +-- api/            # API呼び出し（OpenAPI生成クライアント）
|   |   |   +-- assets/         # Lottieアニメーション等
|   |   +-- electron.config.ts
|   +-- package.json
|
+-- backend/                     # Python Lambda
|   +-- src/
|   |   +-- auth/               # BE-01: Auth Lambda Group
|   |   +-- conversation/       # BE-02: Pet Conversation Lambda Group
|   |   +-- a2a/                # BE-03: A2A Lambda Group
|   |   +-- scheduler/          # BE-04: Scheduler Lambda Group
|   |   +-- sync/               # DynamoDB Streams同期Lambda
|   |   +-- websocket/          # WebSocket接続管理Lambda
|   |   +-- shared/             # 共通ユーティリティ
|   +-- tests/
|   +-- requirements.txt
|
+-- infra/                       # AWS CDK (TypeScript)
|   +-- lib/
|   |   +-- stacks/
|   |   |   +-- auth-stack.ts
|   |   |   +-- data-stack-core.ts       # Phase 1
|   |   |   +-- data-stack-a2a.ts        # Phase 2
|   |   |   +-- data-stack-proactive.ts  # Phase 3
|   |   |   +-- api-stack.ts
|   |   |   +-- websocket-stack.ts       # Phase 2
|   |   |   +-- messaging-stack.ts       # Phase 2
|   |   |   +-- sync-stack.ts            # Phase 2
|   |   |   +-- sync-stack-kb.ts         # Phase 3
|   |   |   +-- scheduler-stack.ts       # Phase 3
|   |   |   +-- storage-stack.ts
|   |   +-- constructs/         # 再利用可能なConstruct
|   +-- bin/
|   |   +-- app.ts              # CDK App エントリポイント
|   +-- cdk.json
|   +-- package.json
|
+-- shared/                      # 共有定義
|   +-- openapi/                # OpenAPI spec (YAML)
|   |   +-- api.yaml            # REST API定義
|   |   +-- websocket.yaml      # WebSocket API定義
|   +-- schemas/                # JSON Schema（Python側バリデーション用）
|
+-- docs/                        # プロジェクトドキュメント
+-- aidlc-docs/                  # AI-DLC ドキュメント
+-- package.json                 # ルートpackage.json（ワークスペース定義）
+-- turbo.json                   # Turborepo設定
```

---

## 各Phaseの実装フロー

```
UNIT-1 (Phase 1):
  CDK deploy (AuthStack + DataStack-Core + ApiStack + StorageStack)
    → Backend実装 (auth/ + conversation/)
      → Frontend実装 (ログイン + チャット + ファイル + プロフィール)
        → Phase 1 完了

UNIT-2 (Phase 2):
  CDK deploy (DataStack-A2A + MessagingStack + WebSocketStack + SyncStack)
    → Backend実装 (a2a/ + websocket/ + sync/)
      → Frontend追加 (A2Aアニメーション + 通知 + コンタクト)
        → Phase 2 完了

UNIT-3 (Phase 3):
  CDK deploy (SchedulerStack + DataStack-Proactive + SyncStack-KB)
    → Backend実装 (scheduler/ + KB同期)
      → Frontend追加 (スケジュール + 学習管理)
        → Phase 3 完了

UNIT-4 (Phase 4 — 将来):
  CDK deploy (TranscribeStack)
    → Backend実装 (transcribe/)
      → Frontend追加 (マイクUI)
        → Phase 4 完了
```
