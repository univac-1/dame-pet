# ダメペット（DamePet）

![DamePet Concept](docs/idea.png)

仕事のコミュニケーションをすべてAIペットに代行させるデスクトップアプリ。ペットに話しかけるだけで、依頼・報告・相談・確認をペットが代行する。ペット同士はA2Aで通信し、人間はペットとだけ話す。

## 技術スタック

| レイヤー | 技術 |
|---|---|
| フロントエンド | Electron + React + TypeScript + Zustand + Lottie |
| バックエンド | Python (AWS Lambda × 4ドメイングループ) |
| AI | Amazon Bedrock Agents + Knowledge Bases |
| 通信 | SQS (A2A) + API Gateway WebSocket (通知) |
| 認証 | Amazon Cognito (メール + Google OAuth) |
| データ | DynamoDB (10テーブル) + S3 |
| IaC | AWS CDK (TypeScript) |

## プロジェクト構成

```
dame-pet/
├── frontend/          # Electron + React
├── backend/           # Python Lambda
├── infra/             # AWS CDK
├── shared/            # OpenAPI spec, JSON Schema
├── docs/              # アイデアドキュメント
└── aidlc-docs/        # 設計ドキュメント (AI-DLC)
```

## 段階的実装

| Phase | 内容 | 状態 |
|---|---|---|
| Phase 1 | コア機能（認証、会話、タスク判定、Lv.1回答） | 設計完了 |
| Phase 2 | A2A通信（スキルタグマッチング、ダイレクト送信、エスカレーション） | 設計完了 |
| Phase 3 | プロアクティブ発話、学習フライホイール | 設計完了 |
| Phase 4 | 音声入力 | 将来対応 |

## ドキュメント

設計ドキュメントは `aidlc-docs/` 配下を参照:
- 要件定義: `aidlc-docs/inception/requirements/requirements.md`
- ユーザーストーリー: `aidlc-docs/inception/user-stories/stories.md`
- アプリケーション設計: `aidlc-docs/inception/application-design/`
- ユニット分解: `aidlc-docs/inception/application-design/unit-of-work.md`
