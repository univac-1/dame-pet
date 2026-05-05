# コンポーネント定義 — ダメペット（DamePet）

## コンポーネント一覧

| ID | コンポーネント名 | レイヤー | 責務 |
|---|---|---|---|
| FE-01 | Electron Main Process | フロントエンド | ファイルシステムアクセス、OSダイアログ、IPC橋渡し |
| FE-02 | Renderer (React SPA) | フロントエンド | UI表示、状態管理(Zustand)、API呼び出し、WebSocket接続 |
| BE-01 | Auth Lambda Group | バックエンド | 認証関連API（サインアップ補助、プロフィール管理） |
| BE-02 | Pet Conversation Lambda Group | バックエンド | ペット会話API（メッセージ送受信、Bedrock Agent呼び出し） |
| BE-03 | A2A Lambda Group | バックエンド | A2A通信API（候補検索、個別配送、ダイレクト送信、マッチング、応答処理） |
| BE-04 | Scheduler Lambda Group | バックエンド | プロアクティブ発話（時間/イベントトリガー処理） |
| AI-01 | Bedrock Agent (共通) | AI | ペットAI（タスク判定、スキルタグ抽出、応答生成、Tool Use実行） |
| AI-02 | Bedrock Knowledge Base | AI | 学習済み解決事例の蓄積・検索 |
| MSG-01 | EventBridge Scheduler | メッセージング | 時間トリガー型プロアクティブ発話 |
| MSG-02 | SQS Queues | メッセージング | A2A個別依頼/応答キュー、イベントトリガーキュー |
| MSG-03 | API Gateway WebSocket | メッセージング | リアルタイム通知プッシュ |
| DATA-01 | DynamoDB | データ | ドメインデータ、通知同期用運用データ |
| DATA-02 | S3 | データ | Knowledge Base用ドキュメント、大容量ファイル |
| AUTH-01 | Cognito User Pool | 認証 | ユーザー認証（メール + Google OAuth） |
| AUTH-02 | API Gateway REST | 認証/API | REST APIエンドポイント、Cognito Authorizer |
| INFRA-01 | CDK Stacks | インフラ | IaC定義（TypeScript） |

---

## コンポーネント詳細

### FE-01: Electron Main Process
- **責務**: ローカルファイルシステムへのアクセス、OSネイティブダイアログの提供
- **技術**: Electron Main Process (Node.js)
- **公開API（IPC）**:
  - ファイル読み込み（パス指定）
  - ファイル選択ダイアログ表示
  - フォルダ選択ダイアログ表示
  - ファイル書き込み（確認ダイアログ + .bak バックアップ）
- **制約**: ビジネスロジックを持たない。API通信は行わない。

### FE-02: Renderer (React SPA)
- **責務**: UI表示、ユーザーインタラクション、API通信、WebSocket接続管理
- **技術**: React + TypeScript + Zustand + Lottie
- **主要画面**:
  - ログイン/サインアップ画面
  - チャット画面（ペットとの会話）
  - ファイル選択UI
  - A2Aアニメーション画面
  - プロフィール/スキルタグ設定画面
  - 通知パネル
- **状態管理**: Zustand（会話状態、認証状態、通知状態、A2A状態）

### BE-01: Auth Lambda Group
- **責務**: Cognito補助処理、ユーザープロフィールCRUD、コンタクトリスト管理
- **技術**: Python (Lambda)
- **エンドポイント**:
  - POST /users/profile — プロフィール作成/更新
  - GET /users/profile — プロフィール取得
  - PUT /users/skill-tags — スキルタグ更新
  - PUT /users/availability — 余裕度更新
  - GET /users/contacts — コンタクトリスト取得
  - POST /users/contacts — コンタクト追加
  - PUT /users/contacts/{id} — コンタクト更新（表示名・役割ラベル）
  - DELETE /users/contacts/{id} — コンタクト削除
  - GET /users/search?q={query} — ユーザー検索（コンタクト追加用）

### BE-02: Pet Conversation Lambda Group
- **責務**: ペットとの会話処理、Bedrock Agent呼び出し、ファイルコンテキスト処理
- **技術**: Python (Lambda)
- **エンドポイント**:
  - POST /conversations — 新規会話開始
  - POST /conversations/{id}/messages — メッセージ送信
  - GET /conversations/{id} — 会話履歴取得
  - GET /conversations — 会話一覧取得

### BE-03: A2A Lambda Group
- **責務**: A2A候補検索、個別配送、ダイレクト送信（人指定）、マッチング処理、応答管理
- **技術**: Python (Lambda)
- **エンドポイント**:
  - POST /a2a/requests — 候補検索 + 個別配送開始（スキルタグマッチング）
  - POST /a2a/direct — ダイレクト送信（人指定、コンタクトリスト参照）
  - POST /a2a/respond — accept/decline応答
  - GET /a2a/requests — 受信リクエスト一覧
  - POST /a2a/escalate — 人間エスカレーション
- **イベントハンドラ**:
  - SQS受信 → 個別依頼の受信・自律判断
  - SQS受信 → 応答集約・マッチング

### BE-04: Scheduler Lambda Group
- **責務**: プロアクティブ発話のトリガー処理
- **技術**: Python (Lambda)
- **トリガー**:
  - EventBridge Scheduler → 時間トリガー発話
  - SQS → イベントトリガー（未返信検知、期限接近）
- **エンドポイント**:
  - POST /schedules — スケジュール作成
  - GET /schedules — スケジュール一覧
  - DELETE /schedules/{id} — スケジュール削除
  - GET /notifications/pending — 起動時の保留通知取得

### AI-01: Bedrock Agent (共通)
- **責務**: ペットAIの中核。タスク判定、スキルタグ抽出、送信先判定（スキルタグ or 人指定）、応答生成、Tool Use実行
- **技術**: Amazon Bedrock Agents
- **Tool Use定義**:
  - `request_candidate_pets(skill_tags, task_summary)` — 候補検索 + 個別配送（スキルタグマッチング）
  - `send_direct_message(target_pet_id, task_type, message, context)` — ダイレクト送信（人指定）
  - `accept_or_decline(request_id, decision, reason)` — A2A応答
  - `escalate_to_human(recipient_pet_id, context, shared_file_paths)` — エスカレーション
  - `write_file(path, content)` — ファイル書き出し
  - `append_to_file(path, text)` — ファイル追記
- **送信先判定ロジック**:
  - 発話に人名・役割が含まれる → コンタクトリスト参照 → `send_direct_message`
  - 「誰に聞けばいいかわからない」→ スキルタグ抽出 → `request_candidate_pets`
- **sessionState**: userId, petId, skillTags, conversationHistory, knowledgeBaseId, contacts

### AI-02: Bedrock Knowledge Base
- **責務**: 学習済み解決事例の蓄積と検索
- **技術**: Amazon Bedrock Knowledge Bases + S3
- **データソース**: S3上の匿名化済み解決事例ドキュメント

### MSG-01: EventBridge Scheduler
- **責務**: 時間トリガー型プロアクティブ発話の起動
- **スケジュール**: ユーザー定義の cron / rate 式
- **制約**: アプリ未接続時は即時配信せず、NotificationInbox に保留する

### MSG-02: SQS Queues
- **責務**: 非同期メッセージの配信保証
- **キュー**:
  - damepet-a2a-request-queue — 候補ペット向け個別依頼
  - damepet-a2a-response-queue — A2A応答集約
  - damepet-event-trigger-queue — イベントトリガー管理
  - damepet-notification-queue — WebSocket通知配信

### MSG-03: API Gateway WebSocket
- **責務**: フロントエンドへのリアルタイム通知プッシュ
- **ルート**:
  - $connect — 接続確立（JWT認証）
  - $disconnect — 切断処理
  - $default — メッセージ受信

### DATA-01: DynamoDB
- **テーブル**:
  - ドメイン: Users, Pets, PetSkillIndex, Contacts, Conversations, A2AMessages, KnowledgeEntries, ProactiveSchedules
  - 運用: WebSocketConnections, NotificationInbox
- **PetSkillIndex**: スキルタグ逆引き専用テーブル（PK=skillTag, SK=petId）。A2A候補検索の実体。Pets テーブルの skillTags/availabilityScore 更新時に DynamoDB Streams → Lambda で自動同期。
- **アクセスパターン**: 要件定義書のデータモデル参照

### AUTH-01: Cognito User Pool
- **責務**: ユーザー認証・トークン発行
- **プロバイダー**: メール/パスワード、Google OAuth
- **トークン**: JWT（ID Token, Access Token, Refresh Token）

### AUTH-02: API Gateway REST
- **責務**: RESTエンドポイント提供、認証ゲート
- **認証**: Cognito Authorizer（JWT検証）
