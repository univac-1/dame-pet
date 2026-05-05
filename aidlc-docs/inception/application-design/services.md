# サービスレイヤー設計 — ダメペット（DamePet）

## サービス一覧

| ID | サービス名 | 責務 | オーケストレーション対象 |
|---|---|---|---|
| SVC-01 | Conversation Service | ペットとの会話フロー全体を管理 | BE-02, AI-01, AI-02, DATA-01 |
| SVC-02 | A2A Orchestration Service | A2A候補検索〜個別配送〜マッチング〜完了の全フローを管理 | BE-03, MSG-02, AI-01, DATA-01 |
| SVC-03 | Notification Service | リアルタイム通知と起動時同期通知を管理 | MSG-03, MSG-02, DATA-01 |
| SVC-04 | Proactive Service | プロアクティブ発話のスケジュール・実行を管理 | BE-04, MSG-01, MSG-02, AI-01, DATA-01 |
| SVC-05 | Learning Service | 学習フライホイール（解決事例の蓄積・活用）を管理 | AI-02, DATA-01, DATA-02 |
| SVC-06 | Auth Service | 認証・認可フローを管理 | AUTH-01, BE-01, DATA-01 |

---

## サービス詳細

### SVC-01: Conversation Service

**責務**: ユーザーがペットに話しかけてから応答を返すまでの一連のフローを管理する。

**オーケストレーションフロー**:
```
ユーザー入力（テキスト + ファイル）
  → 会話セッション管理（DynamoDB）
  → Bedrock Agent 呼び出し（sessionState付き）
  → Agent がタスクタイプ判定
  → 判定結果に応じた分岐:
    - Lv.1: Knowledge Base検索 → 回答生成 → 応答返却
    - Lv.2: Tool Use (request_candidate_pets) → A2A Orchestration Service へ委譲
    - 報告/連絡: Tool Use (request_candidate_pets) → 個別配送
  → 応答をDynamoDBに保存
  → フロントエンドに返却
```

**関連コンポーネント**: BE-02, AI-01, AI-02, DATA-01

---

### SVC-02: A2A Orchestration Service

**責務**: ペット間のA2A通信フロー全体（候補検索 → 個別配送 → マッチング → 完了/エスカレーション）およびダイレクト送信（人指定）を管理する。

**オーケストレーションフロー（スキルタグマッチング）**:
```
依頼要求（Conversation Serviceから、skill_tags + task_summary）
  → PetSkillIndex テーブルを各スキルタグで Query
    - PK=skillTag で Query → そのスキルを持つペット一覧取得
    - 複数タグの場合: 各Query結果の積集合をアプリケーション側で算出
  → フィルタ適用:
    - availabilityScore >= 閾値（余裕度フィルタ）
    - ownerId != senderOwnerId（自己除外）
  → 候補が0件の場合:
    - 積集合 → 和集合に緩和して再検索
    - それでも0件 → エスカレーション提案を Conversation Service に返却
  → 候補ペットごとに SQS へ個別依頼を送信
  → 各ペットが余裕度に基づき自律判断
  → accept/decline を SQS に送信
  → 応答集約Lambda が SQS から受信
  → マッチング判定:
    - マッチあり → 通知 → Notification Service
    - マッチなし → エスカレーション提案 → Conversation Service
  → 結果をDynamoDBに保存
```

**オーケストレーションフロー（ダイレクト送信 — 人指定）**:
```
ダイレクト送信要求（Conversation Serviceから、target_pet_id指定）
  → Bedrock Agentが発話から人名/役割を抽出
  → sessionState内のcontactsリストから該当コンタクトを解決
  → 該当ペットに SQS 経由で直接メッセージ送信
  → 相手ペットが受信 → オーナーに通知（Notification Service）
  → 結果をDynamoDBに保存
  → コンタクト未解決の場合:
    - 候補の提示（「○○さんですか？」）
    - またはスキルタグマッチングへフォールバック
```

**タイムアウト**: 個別依頼送信後30秒でマッチング判定を実行

**関連コンポーネント**: BE-03, MSG-02, AI-01, DATA-01

---

### SVC-03: Notification Service

**責務**: サーバーサイドイベントをリアルタイムでフロントエンドに配信する。

**オーケストレーションフロー**:
```
イベント発生（A2A応答、プロアクティブ発話、エスカレーション等）
  → SQS notification-queue に投入
  → Notification Lambda が受信
  → DynamoDB の WebSocketConnections から対象ユーザーの接続状態を取得
  → 接続中なら API Gateway WebSocket 経由でプッシュ
  → 未接続なら NotificationInbox に保存し、次回起動時の同期対象にする
```

**通知タイプ**:
- A2A応答受信
- マッチング完了
- エスカレーション要求
- プロアクティブ発話
- 未返信フォローアップ提案

**関連コンポーネント**: MSG-03, MSG-02, DATA-01

---

### SVC-04: Proactive Service

**責務**: ペットからの自発的な発話（時間トリガー・イベントトリガー）を管理する。

**オーケストレーションフロー（時間トリガー）**:
```
EventBridge Scheduler が定期実行
  → Scheduler Lambda 起動
  → ProactiveSchedules を参照して対象スケジュールを取得
  → 対象ユーザーのペットコンテキストを取得
  → Bedrock Agent で発話内容を生成
  → 接続中なら Notification Service 経由でフロントエンドに配信
  → 未接続なら NotificationInbox に保存して次回起動時に表示
```

**オーケストレーションフロー（イベントトリガー）**:
```
イベント検知（未返信N日、期限接近）
  → SQS event-trigger-queue に投入
  → Event Trigger Lambda が受信
  → Bedrock Agent で発話内容を生成
  → 接続中なら Notification Service 経由でフロントエンドに配信
  → 未接続なら NotificationInbox に保存して次回起動時に表示
```

**関連コンポーネント**: BE-04, MSG-01, MSG-02, AI-01, DATA-01

---

### SVC-05: Learning Service

**責務**: 解決事例の蓄積と Knowledge Base の更新を管理する。

**オーケストレーションフロー**:
```
解決完了（ユーザーが「解決」を確認）
  → 解決内容を構造化（カテゴリ、タグ、コンテキスト）
  → DynamoDB KnowledgeEntries に保存
  → S3 にドキュメントとしてアップロード
  → Bedrock Knowledge Base の同期トリガー
  → 次回の類似質問で Lv.1 回答が可能に
```

**関連コンポーネント**: AI-02, DATA-01, DATA-02

---

### SVC-06: Auth Service

**責務**: ユーザー認証・プロフィール管理を統合的に管理する。

**オーケストレーションフロー**:
```
サインアップ/ログイン
  → Cognito User Pool で認証
  → JWT トークン発行
  → 初回ログイン時: DynamoDB に User/Pet レコード作成
  → プロフィール・スキルタグの CRUD
```

**関連コンポーネント**: AUTH-01, BE-01, DATA-01
