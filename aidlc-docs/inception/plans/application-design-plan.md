# Application Design Plan — ダメペット（DamePet）

## 計画概要
要件定義とユーザーストーリーに基づき、ダメペットのコンポーネント構成・サービスレイヤー・依存関係を設計する。

---

## 質問セクション

以下の質問に回答してください。各質問の `[Answer]:` タグの後に選択肢の文字を記入してください。

### Question 1
Electronアプリのアーキテクチャパターンについて確認します。

A) Main Process + Renderer Process の標準構成（IPC通信でバックエンドAPI呼び出し）
B) Main Process をAPIプロキシとして使い、Renderer は純粋なReact SPA
C) Main Process にビジネスロジックを持たせ、Renderer はUI表示のみ
D) Other (please describe after [Answer]: tag below)

[Answer]: B

### Question 2
バックエンドAPIの構成について確認します。

A) 機能ごとに個別Lambda（auth-lambda, chat-lambda, a2a-lambda等）
B) モノリシックLambda（1つのLambdaで全APIを処理、内部ルーティング）
C) ドメインごとにグループ化（auth系、pet系、a2a系で3-4個のLambda）
D) Other (please describe after [Answer]: tag below)

[Answer]: C

### Question 3
Bedrock Agentsの構成について確認します。ペットごとに独立したAgentを作成しますか？

A) 全ユーザー共通の1つのBedrock Agent（ユーザーコンテキストをsessionStateで切り替え）
B) ユーザーごとに独立したBedrock Agent（動的に作成）
C) 役割別に複数Agent（会話Agent、A2A判定Agent、学習Agent等）を共有
D) Other (please describe after [Answer]: tag below)

[Answer]: A

### Question 4
フロントエンドの状態管理について確認します。

A) React Context + useReducer（シンプル、外部ライブラリなし）
B) Zustand（軽量、ボイラープレート少ない）
C) Redux Toolkit（大規模向け、DevTools充実）
D) Jotai / Recoil（アトミック状態管理）
E) Other (please describe after [Answer]: tag below)

[Answer]: B

### Question 5
A2Aメッセージのリアルタイム通知をフロントエンドにどう届けますか？

A) WebSocket（API Gateway WebSocket API）でリアルタイムプッシュ
B) ポーリング（定期的にAPIを叩いて新着確認）
C) Server-Sent Events（SSE）
D) AppSync Subscriptions（GraphQL）
E) Other (please describe after [Answer]: tag below)

[Answer]: A

### Question 6
CDK/SAMのどちらを使いますか？

A) AWS CDK（TypeScript）
B) AWS SAM（YAML/JSON）
C) AWS CDK + SAM のハイブリッド
D) Other (please describe after [Answer]: tag below)

[Answer]: A

---

## 実行計画

### Step 1: コンポーネント定義
- [x] フロントエンドコンポーネントの特定（Electron Main/Renderer、React Components）
- [x] バックエンドコンポーネントの特定（Lambda Functions、API Gateway）
- [x] AIコンポーネントの特定（Bedrock Agents、Knowledge Bases）
- [x] メッセージングコンポーネントの特定（SQS個別配送/応答、WebSocket API、EventBridge Scheduler）
- [x] データコンポーネントの特定（DynamoDB、S3）
- [x] 認証コンポーネントの特定（Cognito）

### Step 2: コンポーネントメソッド定義
- [x] 各コンポーネントのメソッドシグネチャ定義
- [x] 入出力型の定義
- [x] インターフェース契約の明確化

### Step 3: サービスレイヤー設計
- [x] サービス定義（オーケストレーションパターン）
- [x] サービス間の責務分担
- [x] サービスインタラクションの定義

### Step 4: 依存関係設計
- [x] コンポーネント間の依存関係マッピング
- [x] 通信パターンの定義（同期/非同期）
- [x] データフローの定義

### Step 5: 設計ドキュメント生成
- [x] components.md 生成
- [x] component-methods.md 生成
- [x] services.md 生成
- [x] component-dependency.md 生成
- [x] application-design.md（統合ドキュメント）生成
