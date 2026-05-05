# Application Design — ダメペット（DamePet）統合ドキュメント

## 設計方針

| 項目 | 決定 |
|---|---|
| Electronアーキテクチャ | Main Process = fs/dialog橋渡しのみ、Renderer = 純粋React SPA |
| Lambda構成 | ドメイン別グループ化（Auth, Conversation, A2A, Scheduler） |
| Bedrock Agent | 全ユーザー共通1つ（sessionStateでコンテキスト切り替え） |
| 状態管理 | Zustand |
| リアルタイム通知 | API Gateway WebSocket API + 起動時同期フォールバック |
| IaC | AWS CDK（TypeScript） |

---

## アーキテクチャ概要

```
+----------------------------------------------------------+
|                    CLIENT LAYER                            |
|  Electron Main (fs/dialog) <-IPC-> React SPA (Zustand)   |
+----------------------------------------------------------+
                         | REST / WebSocket
+----------------------------------------------------------+
|                    API LAYER                               |
|  API Gateway REST + Cognito Authorizer                    |
+----------------------------------------------------------+
                         |
+----------------------------------------------------------+
|                    SERVICE LAYER                           |
|  Auth Lambda | Conversation Lambda | A2A Lambda | Sched. |
+----------------------------------------------------------+
                         |
+----------------------------------------------------------+
|                    AI LAYER                                |
|  Bedrock Agent (共通) + Knowledge Base                    |
+----------------------------------------------------------+
                         |
+----------------------------------------------------------+
|                    MESSAGING LAYER                         |
|  EventBridge Scheduler + SQS + WebSocket API              |
+----------------------------------------------------------+
                         |
+----------------------------------------------------------+
|                    DATA LAYER                              |
|  DynamoDB + S3 + Cognito User Pool                        |
+----------------------------------------------------------+
```

---

## コンポーネント構成（16コンポーネント）

### フロントエンド（2）
- **FE-01**: Electron Main Process — fs/dialog IPC
- **FE-02**: Renderer React SPA — UI, Zustand, Lottie, WebSocket

### バックエンド Lambda（4グループ）
- **BE-01**: Auth Lambda Group — プロフィールCRUD
- **BE-02**: Pet Conversation Lambda Group — 会話処理、Agent呼び出し
- **BE-03**: A2A Lambda Group — 候補検索、個別配送、マッチング、エスカレーション
- **BE-04**: Scheduler Lambda Group — プロアクティブ発話トリガー

### AI（2）
- **AI-01**: Bedrock Agent（共通） — タスク判定、応答生成、Tool Use
- **AI-02**: Bedrock Knowledge Base — 学習済み事例検索

### メッセージング（3）
- **MSG-01**: EventBridge Scheduler — 時間トリガー発話
- **MSG-02**: SQS Queues — 非同期メッセージ配信保証
- **MSG-03**: API Gateway WebSocket — リアルタイム通知

### データ（2）
- **DATA-01**: DynamoDB — 6ドメインテーブル + 2運用テーブル
- **DATA-02**: S3 — KB用ドキュメント、大容量ファイル

### 認証/API（2）
- **AUTH-01**: Cognito User Pool — 認証プロバイダー
- **AUTH-02**: API Gateway REST — エンドポイント + Authorizer

### インフラ（1）
- **INFRA-01**: CDK Stacks（TypeScript） — 全リソースのIaC定義

---

## サービスレイヤー（6サービス）

| サービス | 責務 |
|---|---|
| Conversation Service | ペット会話フロー管理（入力→Agent→応答） |
| A2A Orchestration Service | 候補検索→個別配送→マッチング→完了フロー |
| Notification Service | WebSocketリアルタイム通知配信 + 起動時同期 |
| Proactive Service | 時間/イベントトリガーによる自発的発話 |
| Learning Service | 解決事例蓄積・KB更新 |
| Auth Service | 認証・プロフィール管理 |

---

## 主要データフロー

### 会話フロー（Lv.1）
ユーザー入力 → API Gateway → Conversation Lambda → Bedrock Agent → Knowledge Base → 応答返却

### A2Aフロー（Lv.2）
Agent Tool Use → A2A Lambda → DynamoDB候補検索 → SQS個別配送 → 受信Lambda → Agent判定 → SQS応答集約 → WebSocket通知

### プロアクティブ発話
EventBridge Scheduler / イベント検知 → Scheduler Lambda → Bedrock Agent → WebSocket通知（接続中）/ NotificationInbox保存（未接続時）

### 学習フライホイール
解決確認 → Conversation Lambda → DynamoDB + S3 → Knowledge Base同期

---

## 詳細ドキュメント参照

- コンポーネント詳細: [components.md](./components.md)
- メソッドシグネチャ: [component-methods.md](./component-methods.md)
- サービス設計: [services.md](./services.md)
- 依存関係: [component-dependency.md](./component-dependency.md)
