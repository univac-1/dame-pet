# ダメペット（DamePet）要件定義書

## Intent Analysis

| 項目 | 内容 |
|---|---|
| **ユーザーリクエスト** | [idea.md](/docs/idea.md) に記載の「ダメペット」サービスを作成する |
| **リクエストタイプ** | New Project（新規プロジェクト） |
| **スコープ** | System-wide（複数コンポーネント、フルスタック） |
| **複雑度** | Complex（AI Agent、A2A通信、リアルタイムUI、認証、複数AWSサービス連携） |
| **実装アプローチ** | 段階的実装（コア機能 → 拡張機能） |

---

## プロジェクト概要

仕事のコミュニケーションをすべてAIペットに代行させるサービス。ユーザーはペットに話しかけるだけで、依頼・報告・相談・確認をペットが代行する。ペット同士はA2A（Agent-to-Agent）プロトコルで通信し、Slack・メールなどの既存チャネルを置き換える。

---

## 技術スタック決定事項

| レイヤー | 技術 |
|---|---|
| **フロントエンド** | Electron + React + TypeScript |
| **バックエンド** | Python (AWS Lambda) |
| **API** | AWS API Gateway |
| **AI/Agent** | Amazon Bedrock Agents |
| **A2A通信** | Amazon SQS |
| **認証** | Amazon Cognito (メール + Google OAuth) |
| **データベース** | Amazon DynamoDB |
| **ストレージ** | Amazon S3（Bedrock Knowledge Basesのデータソース用） |
| **ナレッジベース** | Amazon Bedrock Knowledge Bases |
| **スケジューラー** | Amazon EventBridge Scheduler |
| **配布** | Electronインストーラ配布（Windows/Mac） |
| **IaC** | AWS CDK |
| **UIアニメーション** | Lottie |

---

## 段階的実装計画

### Phase 1: コア機能（最優先）
- ペットへのテキスト入力UI
- ファイル入力（パス指定 / OSダイアログ、Return Control経由）
- タスクタイプ判定（技術相談 / 要件すり合わせ / 業務依頼 / 報告 / 連絡）
- スキルタグ抽出
- Bedrock Agentsによるペット応答生成
- Bedrock Knowledge Basesによる基本参照（Lv.1自力対応）
- Cognito認証（メール + Google）
- DynamoDBによるユーザー・ペット状態管理

### Phase 2: A2A通信
- DynamoDB候補検索 + SQSによるペット間メッセージング
- スキルタグマッチング（候補検索 → 個別配送 → 応答）
- accept_or_decline フロー
- 人間エスカレーション（escalate_to_human）
- ペット会話アニメーションUI（Lottie）

### Phase 3: プロアクティブ発話・学習
- EventBridge Schedulerによる時間トリガー
- イベントトリガー（A2A受信通知・未返信滞留検知）
- 学習フライホイール（解決事例をKnowledge Baseに蓄積・自動登録）
- 蓄積済み事例の検索精度向上（エスカレーション頻度の漸減）

### Phase 4: 音声入力（将来）
- Amazon Transcribe連携
- マイク入力UI

---

## 機能要件

### FR-001: ユーザー認証
- **説明**: Cognitoによるサインアップ・ログイン
- **詳細**:
  - メールアドレス + パスワードによる認証
  - Google OAuthによるソーシャルログイン
  - JWTトークンによるAPI保護（API Gateway + Cognito Authorizer）
  - セッション管理

### FR-002: ペットへのテキスト入力
- **説明**: ユーザーがペットにテキストで話しかける
- **詳細**:
  - テキスト入力フィールド
  - 送信後、Bedrock Agentsにリクエスト
  - 会話履歴の表示
  - セッション管理（Bedrock Agents sessionState）

### FR-003: ファイルコンテキスト入力（Return Controlアーキテクチャ）
- **説明**: Bedrock AgentsのReturn Control機能を介してローカルファイルをコンテキストとして渡す
- **詳細**:
  - パス直接入力 / OSネイティブファイル選択ダイアログ（Electron dialog API）/ フォルダ丸ごと指定
  - Bedrock AgentsがReturn Controlでファイル操作要求（read_file / search_files / analyze_file）をElectron側に返却
  - Electron側は許可済みワークスペース内に限定してファイルの読み取り・検索・解析を実行
  - 処理結果を `returnControlInvocationResults` としてAgentに返却
  - Agentは返却されたファイル内容・要約・関連チャンクを根拠に判断・生成を行う
  - ファイルはS3にアップロードしない（ローカル完結）

### FR-004: タスクタイプ判定
- **説明**: ペットがコミュニケーション種別を自動判定
- **詳細**:
  - 技術相談
  - 要件すり合わせ
  - 業務依頼
  - 報告
  - 連絡
  - Bedrock Agentsのプロンプトで分類ロジックを実装

### FR-005: スキルタグ抽出
- **説明**: ユーザー発話からスキルタグを自動抽出
- **詳細**:
  - 技術系（React, TypeScript, AWS, Terraform等）
  - 業務ドメイン系（金融システム, EC, 物流等）
  - プロセス系（要件定義, UX設計, PMO等）
  - Bedrock Agentsが発話内容から抽出

### FR-006: コミュニケーション代行レイヤー
- **説明**: 3段階のエスカレーション
- **詳細**:
  - Lv.1: 自分のペットが対応（Knowledge Base参照）
  - Lv.2: 他のペットにA2Aで依頼（スキルタグマッチング）
  - Lv.3: 人間にエスカレーション

### FR-007: A2Aターゲット配送
- **説明**: スキルタグマッチングで候補ペットを絞り込み、個別に依頼を送信
- **詳細**:
  - **検索方式**: PetSkillIndex テーブル（PK=skillTag, SK=petId）を Query して候補ペットを取得
  - **複数タグ検索**: Bedrock Agentが抽出した各スキルタグで PetSkillIndex を Query し、結果の積集合をアプリケーション側で算出
  - **フィルタ条件**:
    - availabilityScore が閾値以上（余裕度フィルタ）
    - ownerId ≠ 自分自身（自己除外）
  - **候補が0件の場合**: タグを緩和（積集合→和集合）して再検索、それでも0件ならエスカレーション提案
  - マッチした候補ペットに対してSQS経由で個別メッセージ送信
  - 各候補ペットが余裕度に基づき自律判断（accept/decline）
  - **索引の同期**: Pets テーブルの skillTags/availabilityScore 更新時に DynamoDB Streams → Lambda で PetSkillIndex を自動同期

### FR-007b: ダイレクト送信（人指定）
- **説明**: 特定の人（上司・同僚等）を指名してペット経由で直接A2A通信する
- **詳細**:
  - ユーザーが「○○さんに相談したい」「上司に報告して」等と発話した場合、スキルタグマッチングではなく指名先のペットに直接A2Aメッセージを送信する
  - 送信先の指定方法:
    - 名前指定（「田中さんに聞いて」）— Bedrock Agentが発話から人名を抽出
    - 役割指定（「上司に報告」「チームリーダーに確認」）— コンタクトリストの役割ラベルで解決
    - UI上のコンタクトリストから選択
  - コンタクトリスト管理:
    - よく連絡する相手を登録（petId紐付け）
    - 役割ラベル（上司、同僚、部下、クライアント等）の付与
    - 表示名の設定
  - ダイレクト送信でもタスクタイプ判定（相談/連絡/報告/依頼/確認）は行う
  - 相手のペットが受信し、オーナーに通知する
  - スキルタグマッチング（FR-007）との使い分け:
    - 「誰に聞けばいいかわからない」→ FR-007（スキルタグマッチング）
    - 「○○さんに聞きたい/伝えたい」→ FR-007b（ダイレクト送信）
    - Bedrock Agentが発話内容から自動判定

### FR-008: A2A応答・マッチング
- **説明**: A2A応答とマッチング
- **詳細**:
  - 各A2A依頼に `requestId` を付与し、関連するaccept/decline応答を相関管理
  - SQSキューで返信を集約
  - 最初にacceptした候補、または優先順位上位のaccept候補を採用
  - マッチしたペット経由でオーナー同士をつなぐ
  - 承諾フロー（オーナーへの確認は任意設定）

### FR-009: 人間エスカレーション
- **説明**: ペットが対応できない場合に人間に引き継ぐ
- **詳細**:
  - escalate_to_human ツール
  - 相手ペット経由でオーナーに届ける
  - **ファイル共有フロー（S3経由）**:
    1. 送信側ElectronがReturn Control経由でローカルファイルを読み取り
    2. LambdaがS3の共有バケット（`shared-files/`配下）にアップロード
    3. 署名付きURL（有効期限付き）を生成してA2Aメッセージに添付
    4. 受信側ペットのオーナーが署名付きURLからダウンロード
  - 承諾フロー

### FR-010: 報告・連絡の自動送信
- **説明**: 報告・連絡はペットが自律的にA2Aで送信
- **詳細**:
  - 相手・文面・タイミングをペットが判断
  - A2Aで相手のペットに直接送信
  - オーナーへの確認は任意設定

### FR-011: プロアクティブ発話（時間トリガー）
- **説明**: EventBridge Schedulerによる定期発話
- **詳細**:
  - 週次報告リマインド
  - 定期チェックイン
  - カスタムスケジュール設定
  - WebSocket接続中はリアルタイムに通知
  - アプリ未接続時はNotificationInboxに保留し、次回起動時に表示
  - **制約**: Electronアプリ起動中のみ発話（常駐プロセス・バックグラウンドサービスなし）

### FR-012: プロアクティブ発話（イベントトリガー）
- **説明**: イベントに基づくペットからの自発的発話
- **詳細**:
  - A2A受信通知
  - 未返信滞留検知（N日経過）
  - 期限接近通知
  - WebSocket接続中はリアルタイムに通知
  - アプリ未接続時はNotificationInboxに保留し、次回起動時に表示
  - **制約**: Electronアプリ起動中のみ発話（アプリ終了中のイベントは次回起動時に処理）

### FR-013: 学習フライホイール
- **説明**: 解決内容をKnowledge Baseに蓄積し、Lv.1自力対応率を向上させる
- **詳細**:
  - 人間が解決した内容・A2A経由で得られた回答をKnowledgeEntriesテーブルに記録
  - **同期フロー（DynamoDB → S3 → Bedrock KB）**:
    1. KnowledgeEntries書き込み時にDynamoDB Streamsでイベント発火
    2. Lambda（kb-sync）がエントリをMarkdown形式に整形し、S3バケット（`kb-source/`配下）に保存
    3. LambdaがBedrock Knowledge Basesの `StartIngestionJob` APIを呼び出してKBを再インデックス
    4. インデックス完了後、次回のLv.1応答から学習済み知識が参照可能になる
  - 類似の困りごとに対してペットが学習済み知識で対応
  - エスカレーション頻度の漸減

### FR-014: ペット会話アニメーション
- **説明**: ペット同士のA2A通信を可視化
- **詳細**:
  - Lottieアニメーション
  - ペットが相談している様子の表現
  - 通信状態のリアルタイム表示

### FR-015: ファイル出力ツール（Return Controlアーキテクチャ）
- **説明**: Bedrock AgentsのReturn Control機能を介してペットがローカルファイルを書き出す
- **詳細**:
  - Bedrock AgentsがReturn Controlでwrite_file / append_to_fileをElectron側に要求
  - Electron側で許可済みワークスペース内へのパスであることを検証
  - 実行前に確認ダイアログをユーザーに表示（必須）
  - 自動バックアップ（.bak）生成後に書き込み
  - 結果を `returnControlInvocationResults` としてAgentに返却

---

## 非機能要件

### NFR-001: パフォーマンス
- ペットの応答時間: 5秒以内（Bedrock Agents呼び出し含む）
- A2Aターゲット配送〜マッチング: 30秒以内
- UI操作のレスポンス: 200ms以内

### NFR-002: スケーラビリティ
- 同時接続ユーザー: 初期100人、将来1000人対応
- ペット間メッセージ: 1000msg/分対応
- Lambda同時実行数: 適切な設定

### NFR-003: 可用性
- サービス稼働率: 99.5%（初期目標）
- DynamoDB: オンデマンドキャパシティ

### NFR-004: データ整合性
- 会話ログの永続化
- A2Aメッセージの配信保証（SQS）
- ファイルバックアップの自動生成

### NFR-005: ユーザビリティ
- 直感的なチャットUI
- ペットの状態が視覚的にわかる
- エスカレーション状況の可視化

### NFR-006: 保守性
- IaCによるインフラ管理
- モジュラーなLambda関数設計
- Electron/React のコンポーネント分離

---

## データモデル概要

### Users テーブル
- userId (PK)
- email
- displayName
- authProvider (email/google)
- petId (1ユーザー1ペット固定のため直接参照)
- createdAt

### Pets テーブル
- petId (PK)
- ownerId (GSI, unique制約: 1ユーザー1ペット)
- name
- skillTags[]
- availabilityScore
- knowledgeBaseId
- createdAt

### PetSkillIndex テーブル（スキルタグ逆引き）
- skillTag (PK) — 正規化済みスキルタグ（例: "aws", "react", "金融システム"）
- petId (SK) — そのスキルを持つペットのID
- availabilityScore — 検索時のフィルタ用（Petsテーブルから非正規化コピー）
- ownerId — 自分自身を除外するためのフィルタ用

**設計意図**:
- DynamoDBの `skillTags[]` リスト属性は直接クエリできないため、スキルタグごとにペットを逆引きするテーブルを用意する
- PK=skillTag で Query すると、そのスキルを持つ全ペットが取得できる
- 複数スキルタグでの検索は、各タグで Query → 結果の積集合（アプリケーション側で実行）
- availabilityScore を非正規化コピーすることで、余裕度フィルタを1回のQueryで実行可能
- Pets テーブルの skillTags 更新時に、DynamoDB Streams → Lambda で PetSkillIndex を同期更新する

### Conversations テーブル
- conversationId (PK)
- petId (GSI)
- sessionState
- messages[] (会話履歴)
- taskType
- status
- createdAt

### A2AMessages テーブル
- messageId (PK)
- requestId (GSI, 同一依頼に対する送受信・応答を相関)
- parentConversationId
- senderPetId (GSI)
- receiverPetId (GSI)
- taskSummary
- skillTags[]
- status (pending/accepted/declined)
- expiresAt
- createdAt

### KnowledgeEntries テーブル
- entryId (PK)
- petId (GSI)
- category
- content
- source (human_resolution/a2a_result)
- createdAt

### ProactiveSchedules テーブル
- scheduleId (PK)
- petId (GSI)
- scheduleType (weekly_report/check_in/custom)
- cronExpression
- timezone
- enabled
- lastTriggeredAt
- createdAt

### WebSocketConnections テーブル
- connectionId (PK)
- userId (GSI)
- connectedAt
- lastSeenAt

### NotificationInbox テーブル
- notificationId (PK)
- userId (GSI)
- type
- payload
- status (pending/read)
- createdAt

### Contacts テーブル
- contactId (PK)
- ownerUserId (GSI)
- targetUserId
- targetPetId
- displayName (表示名、例：「田中さん」)
- roleLabel (役割ラベル、例：「上司」「同僚」「クライアント」)
- createdAt

---

## 制約事項

- 音声入力（Amazon Transcribe）は Phase 4 で対応（初期はテキスト入力のみ）
- 1ユーザー = 1ペット固定（複数ペット所持不可）
- プロアクティブ発話はElectronアプリ起動中のみ（常駐プロセス・バックグラウンドサービスなし）
- セキュリティ拡張ルールは適用しない（プロトタイプ段階）
- プロパティベーステストは適用しない
- チーム構成: 中規模（4-8人）

---

## 成功基準

1. ユーザーがペットにテキストで話しかけ、適切な応答を得られる
2. ファイルをコンテキストとして渡し、内容を踏まえた応答が得られる
3. A2Aでペット間通信が動作し、スキルタグマッチングが機能する
4. 特定の人を指名してダイレクト送信（相談・報告・連絡）ができる
5. 人間エスカレーションフローが正常に動作する
6. プロアクティブ発話が設定通りに発火する
7. 学習フライホイールにより、同じ質問への対応がLv.1で完結するようになる
