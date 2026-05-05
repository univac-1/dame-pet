# Execution Plan — ダメペット（DamePet）

## Detailed Analysis Summary

### Change Impact Assessment
- **User-facing changes**: Yes — 新規デスクトップアプリ（Electron + React）、チャットUI、Lottieアニメーション
- **Structural changes**: Yes — フルスタック新規構築（フロント + バックエンド + AI Agent + SQS非同期通信 + WebSocket）
- **Data model changes**: Yes — DynamoDB 10テーブル新規設計（ドメイン8: Users, Pets, PetSkillIndex, Contacts, Conversations, A2AMessages, KnowledgeEntries, ProactiveSchedules / 運用2: WebSocketConnections, NotificationInbox）
- **API changes**: Yes — API Gateway REST + WebSocket API、Lambda 4ドメイングループ + 同期Lambda
- **NFR impact**: Yes — リアルタイム応答（5秒以内）、A2Aマッチング（30秒以内）、スケーラビリティ（100→1000ユーザー）

### Architecture Summary（現行設計）
- **フロントエンド**: Electron（Main=fs/dialog橋渡し）+ React SPA（Zustand, Lottie）
- **バックエンド**: Python Lambda × 4ドメイングループ（Auth, Conversation, A2A, Scheduler）+ スキルタグ同期Lambda
- **AI**: Bedrock Agent（共通1つ、sessionState切り替え）+ Knowledge Base
- **A2A通信**: PetSkillIndex Query → SQS個別配送（EventBridge Schedulerは時間トリガー専用）
- **リアルタイム通知**: API Gateway WebSocket API
- **IaC**: AWS CDK（TypeScript）

### Risk Assessment
- **Risk Level**: Medium-High
- **Rollback Complexity**: Easy（新規プロジェクトのため、段階的デプロイで対応）
- **Testing Complexity**: Complex（AI Agent応答、A2A非同期通信、Electron IPC、DynamoDB Streams同期）

---

## Workflow Visualization

```mermaid
flowchart TD
    Start(["User Request"])
    
    subgraph INCEPTION["INCEPTION PHASE"]
        WD["Workspace Detection<br/>COMPLETED"]
        RA["Requirements Analysis<br/>COMPLETED"]
        US["User Stories<br/>COMPLETED"]
        WP["Workflow Planning<br/>COMPLETED"]
        AD["Application Design<br/>COMPLETED"]
        UG["Units Generation<br/>EXECUTE"]
    end
    
    subgraph CONSTRUCTION["CONSTRUCTION PHASE"]
        FD["Functional Design<br/>EXECUTE"]
        NFRA["NFR Requirements<br/>EXECUTE"]
        NFRD["NFR Design<br/>EXECUTE"]
        ID["Infrastructure Design<br/>EXECUTE"]
        CG["Code Generation<br/>EXECUTE"]
        BT["Build and Test<br/>EXECUTE"]
    end
    
    Start --> WD
    WD --> RA
    RA --> US
    US --> WP
    WP --> AD
    AD --> UG
    UG --> FD
    FD --> NFRA
    NFRA --> NFRD
    NFRD --> ID
    ID --> CG
    CG --> BT
    BT --> End(["Complete"])

    style WD fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style RA fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style US fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style WP fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style AD fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style UG fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style FD fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style NFRA fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style NFRD fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style ID fill:#FFA726,stroke:#E65100,stroke-width:3px,stroke-dasharray: 5 5,color:#000
    style CG fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style BT fill:#4CAF50,stroke:#1B5E20,stroke-width:3px,color:#fff
    style INCEPTION fill:#BBDEFB,stroke:#1565C0,stroke-width:3px,color:#000
    style CONSTRUCTION fill:#C8E6C9,stroke:#2E7D32,stroke-width:3px,color:#000
    style Start fill:#CE93D8,stroke:#6A1B9A,stroke-width:3px,color:#000
    style End fill:#CE93D8,stroke:#6A1B9A,stroke-width:3px,color:#000
    linkStyle default stroke:#333,stroke-width:2px
```

### Text Alternative
```
Phase 1: INCEPTION
- Workspace Detection (COMPLETED)
- Requirements Analysis (COMPLETED)
- User Stories (COMPLETED)
- Workflow Planning (COMPLETED)
- Application Design (COMPLETED)
- Units Generation (EXECUTE)

Phase 2: CONSTRUCTION
- Functional Design (EXECUTE, per-unit)
- NFR Requirements (EXECUTE, per-unit)
- NFR Design (EXECUTE, per-unit)
- Infrastructure Design (EXECUTE, per-unit)
- Code Generation (EXECUTE, per-unit)
- Build and Test (EXECUTE)
```

---

## Phases to Execute

### INCEPTION PHASE
- [x] Workspace Detection (COMPLETED)
- [x] Requirements Analysis (COMPLETED)
- [x] User Stories (COMPLETED)
- [x] Workflow Planning (COMPLETED)
- [x] Application Design (COMPLETED)
- [ ] Units Generation - **EXECUTE**
  - **Rationale**: 段階的実装（Phase 1-4）に対応するため、複数のユニットに分解が必要。フロントエンド、バックエンドAPI、AI Agent、A2A通信、インフラの各ユニットを定義する。

### CONSTRUCTION PHASE
- [ ] Functional Design - **EXECUTE** (per-unit)
  - **Rationale**: 各ユニットに新規データモデル（10テーブル）、ビジネスロジック（タスクタイプ判定、PetSkillIndex検索・積集合算出、ダイレクト送信コンタクト解決、エスカレーションロジック）が含まれる。
- [ ] NFR Requirements - **EXECUTE** (per-unit)
  - **Rationale**: パフォーマンス要件（応答5秒以内、マッチング30秒以内）、スケーラビリティ（100→1000ユーザー）、可用性（99.5%）の具体的な技術選定が必要。
- [ ] NFR Design - **EXECUTE** (per-unit)
  - **Rationale**: NFR要件をAWSサービスの具体的な設定（Lambda同時実行数、DynamoDBキャパシティモード、SQS可視性タイムアウト、WebSocket接続管理等）に落とし込む必要がある。
- [ ] Infrastructure Design - **EXECUTE** (per-unit)
  - **Rationale**: AWS上に実デプロイするため、CDK（TypeScript）によるIaC定義、IAMロール設計、DynamoDB Streams設定が必要。
- [ ] Code Generation - **EXECUTE** (per-unit, ALWAYS)
  - **Rationale**: 実装コードの生成。
- [ ] Build and Test - **EXECUTE** (ALWAYS)
  - **Rationale**: ビルド手順とテスト戦略の定義。

### OPERATIONS PHASE
- [ ] Operations - PLACEHOLDER
  - **Rationale**: 将来の拡張用。

---

## Estimated Timeline
- **Total Stages to Execute**: 12（完了済み5 + 残り7: Units Generation + CONSTRUCTION全6ステージ）
- **Estimated Interactions**: 各ステージ1-2回の承認サイクル

## Success Criteria
- **Primary Goal**: ダメペットのPhase 1（コア機能）が動作するElectronアプリとAWSバックエンドの完成
- **Key Deliverables**:
  - Electron + React デスクトップアプリ（Zustand状態管理、Lottieアニメーション）
  - AWS Lambda（Python）× 4ドメイングループ + スキルタグ同期Lambda
  - API Gateway REST + WebSocket API
  - Amazon Bedrock Agent（共通1つ、Tool Use 6種: request_candidate_pets, send_direct_message, accept_or_decline, escalate_to_human, write_file, append_to_file）
  - Amazon Cognito 認証（メール + Google OAuth）
  - DynamoDB 10テーブル（PetSkillIndex含む）+ DynamoDB Streams同期
  - SQS（A2A個別配送/応答、イベントトリガー、通知）
  - AWS CDK（TypeScript）インフラ定義
- **Quality Gates**:
  - ローカルビルド成功
  - ユニットテスト通過
  - AWS デプロイ成功（CDK deploy）
  - E2E基本フロー動作確認（会話→A2Aマッチング→通知）
