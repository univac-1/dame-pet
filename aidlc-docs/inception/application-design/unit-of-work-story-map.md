# Unit of Work ストーリーマップ — ダメペット（DamePet）

## ストーリー → ユニット割り当て

### UNIT-1: Core（Phase 1）
| ストーリーID | ストーリー名 | 機能領域 |
|---|---|---|
| US-101 | ユーザー登録・ログイン | 認証 |
| US-102 | ペットへのテキスト入力 | 入力 |
| US-103 | ファイルコンテキストの付与 | 入力 |
| US-104 | タスクタイプの自動判定 | AI判定 |
| US-105 | スキルタグの自動抽出 | AI判定 |
| US-106 | Lv.1 自分のペットによる回答 | AI判定 |
| US-107 | ユーザープロフィール・スキルタグ管理 | プロフィール |

**合計**: 7ストーリー

---

### UNIT-2: A2A（Phase 2）
| ストーリーID | ストーリー名 | 機能領域 |
|---|---|---|
| US-201 | A2Aターゲット配送 | A2A通信 |
| US-201b | ダイレクト送信（人指定） | A2A通信 |
| US-201c | コンタクトリスト管理 | A2A通信 |
| US-202 | A2A応答・マッチング | A2A通信 |
| US-203 | A2A依頼の受信・判断 | A2A通信 |
| US-204 | 人間エスカレーション | エスカレーション |
| US-205 | 報告・連絡の自動送信 | 報告・連絡 |
| US-206 | ペット会話アニメーション | UI/UX |

**合計**: 8ストーリー

---

### UNIT-3: Proactive（Phase 3）
| ストーリーID | ストーリー名 | 機能領域 |
|---|---|---|
| US-301 | 時間トリガーによるプロアクティブ発話 | プロアクティブ |
| US-302 | イベントトリガーによるプロアクティブ発話 | プロアクティブ |
| US-303 | 学習フライホイール（解決事例の蓄積） | 学習 |
| US-304 | 未返信フォローアップ | プロアクティブ |

**合計**: 4ストーリー

---

### UNIT-4: Voice（Phase 4 — 将来）
| ストーリーID | ストーリー名 | 機能領域 |
|---|---|---|
| US-401 | 音声入力によるペットへの話しかけ | 入力 |
| US-402 | 音声入力の修正・再入力 | 入力 |

**合計**: 2ストーリー

---

## Phase × ユニット マトリクス

| Phase | UNIT-1 | UNIT-2 | UNIT-3 | UNIT-4 |
|---|:---:|:---:|:---:|:---:|
| **Phase 1** | ◎ 7ストーリー | — | — | — |
| **Phase 2** | — | ◎ 8ストーリー | — | — |
| **Phase 3** | — | — | ◎ 4ストーリー | — |
| **Phase 4** | — | — | — | ◎ 2ストーリー |

---

## 各ユニット内の実装順序（インフラ → バックエンド → フロントエンド）

### UNIT-1 内の実装順序
1. CDK: AuthStack → DataStack-Core → StorageStack → ApiStack
2. Backend: auth/ → conversation/ → Bedrock Agent設定
3. Frontend: ログイン → チャット → ファイル選択 → プロフィール

### UNIT-2 内の実装順序
1. CDK: DataStack-A2A → MessagingStack → WebSocketStack → SyncStack
2. Backend: sync/ → a2a/ → websocket/ → BE-01拡張（コンタクト）
3. Frontend: コンタクト管理 → A2A画面 → 通知パネル → アニメーション

### UNIT-3 内の実装順序
1. CDK: DataStack-Proactive → SchedulerStack → SyncStack-KB → MessagingStack拡張
2. Backend: scheduler/ → KB同期Lambda
3. Frontend: スケジュール設定 → 学習管理 → プロアクティブ通知

### UNIT-4 内の実装順序
1. CDK: TranscribeStack
2. Backend: transcribe/
3. Frontend: マイクUI → 認識結果表示

---

## 検証: 未割り当てストーリーチェック

| 全ストーリー数 | 割り当て済み | 未割り当て |
|---|---|---|
| 21 | 21 | 0 |

**結果**: 全ストーリーがいずれかのユニットに割り当て済み。漏れなし。

---

## ユニット別 工数感（相対）

| ユニット | ストーリー数 | 複雑度 | 相対工数 |
|---|---|---|---|
| UNIT-1 | 7 | High（Bedrock Agent統合、CDK基盤構築） | ★★★ |
| UNIT-2 | 8 | High（A2A非同期通信、PetSkillIndex、WebSocket） | ★★★★ |
| UNIT-3 | 4 | Medium（Scheduler、KB同期） | ★★☆ |
| UNIT-4 | 2 | Low（Transcribe統合のみ） | ★☆☆ |
