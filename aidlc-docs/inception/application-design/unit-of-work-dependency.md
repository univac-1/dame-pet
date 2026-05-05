# Unit of Work 依存関係 — ダメペット（DamePet）

## 依存関係マトリクス

| From \ To | UNIT-1 | UNIT-2 | UNIT-3 | UNIT-4 |
|---|:---:|:---:|:---:|:---:|
| **UNIT-1** | — | | | |
| **UNIT-2** | 依存 | — | | |
| **UNIT-3** | 依存 | 依存 | — | |
| **UNIT-4** | 依存 | | | — |

---

## 依存関係詳細

### UNIT-1 → UNIT-2
- **種別**: インフラ + API依存
- **内容**: UNIT-2はUNIT-1が構築したCognito、API Gateway、Users/Petsテーブルに依存。UNIT-2のCDKスタックはUNIT-1のスタック出力（UserPoolId、ApiEndpoint等）を参照する。
- **契約**: CDK Stack Output + OpenAPI spec（認証、プロフィールAPI）

### UNIT-1 → UNIT-3
- **種別**: インフラ + API依存
- **内容**: UNIT-3はUNIT-1のConversationsテーブル、Bedrock Agent sessionState、S3バケットに依存。
- **契約**: CDK Stack Output + OpenAPI spec（会話API）

### UNIT-2 → UNIT-3
- **種別**: データ依存
- **内容**: UNIT-3のイベントトリガー（未返信検知）はUNIT-2のA2AMessagesテーブルを参照。WebSocket通知インフラもUNIT-2で構築済み。
- **契約**: DynamoDBテーブルスキーマ（A2AMessages）、WebSocket API

### UNIT-1 → UNIT-4
- **種別**: API依存
- **内容**: UNIT-4は音声→テキスト変換後、UNIT-1の会話APIにテキストを送信。
- **契約**: OpenAPI spec（POST /conversations/{id}/messages）

---

## 通信パターン

| パターン | 使用箇所 | 詳細 |
|---|---|---|
| **OpenAPI spec** | フロント↔バックエンド | REST API契約。shared/openapi/api.yaml で定義。 |
| **SQS メッセージ** | A2A Lambda間（UNIT-2） | A2A個別依頼/応答。shared/schemas/ で定義。 |
| **WebSocket** | バックエンド→フロント（UNIT-2以降） | リアルタイム通知。 |
| **DynamoDB Streams** | Pets→PetSkillIndex（UNIT-2）、KnowledgeEntries→KB（UNIT-3） | テーブル間同期。 |
| **CDK Stack Output** | 前Phase→後Phase | リソースARN、URL、テーブル名を後続スタックが参照 |

---

## デプロイ順序

```
UNIT-1 (Phase 1): CDK deploy → Backend → Frontend
  ↓ Phase 1 完了
UNIT-2 (Phase 2): CDK deploy（追加） → Backend → Frontend追加
  ↓ Phase 2 完了
UNIT-3 (Phase 3): CDK deploy（追加） → Backend → Frontend追加
  ↓ Phase 3 完了
UNIT-4 (Phase 4): CDK deploy（追加） → Backend → Frontend追加
  ↓ Phase 4 完了
```

各ユニット内で「インフラ → バックエンド → フロントエンド」の順序を守る。

---

## 並行開発の可能性

| 組み合わせ | 並行可能？ | 条件 |
|---|:---:|---|
| UNIT-1内: インフラ + バックエンド | △ | CDK Output のモック値があればバックエンドのローカル開発は並行可能 |
| UNIT-1内: バックエンド + フロント | ✓ | OpenAPI specが確定していればフロント開発は並行可能 |
| UNIT-1 + UNIT-2 | × | UNIT-1のインフラ・APIが完了していないとUNIT-2は開始不可 |
| UNIT-3 + UNIT-4 | ✓ | 独立（UNIT-4はUNIT-1のみに依存） |

---

## CDK Stack 段階的構築マップ

| Phase | 新規構築するStack | 累積リソース |
|---|---|---|
| Phase 1 | AuthStack, DataStack-Core, ApiStack, StorageStack | Cognito, 4テーブル, API GW REST, S3 |
| Phase 2 | DataStack-A2A, MessagingStack, WebSocketStack, SyncStack | +4テーブル, SQS×3, WS API, Streams同期 |
| Phase 3 | SchedulerStack, DataStack-Proactive, SyncStack-KB, MessagingStack拡張 | +1テーブル, EventBridge Scheduler, KB同期 |
| Phase 4 | TranscribeStack | +Transcribe, 音声S3 |
