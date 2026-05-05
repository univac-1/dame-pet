# コンポーネントメソッド定義 — ダメペット（DamePet）

> **Note**: 詳細なビジネスルールは Functional Design（CONSTRUCTION Phase）で定義する。
> ここではメソッドシグネチャと高レベルの目的を定義する。

---

## FE-01: Electron Main Process (IPC Handlers)

| メソッド | 入力 | 出力 | 目的 |
|---|---|---|---|
| `readFile(filePath)` | string | string (content) | ローカルファイル読み込み |
| `readDirectory(dirPath)` | string | FileInfo[] | ディレクトリ内ファイル一覧 |
| `showOpenDialog(options)` | DialogOptions | string[] (paths) | ファイル選択ダイアログ |
| `showSaveDialog(options)` | DialogOptions | string (path) | 保存先選択ダイアログ |
| `writeFile(filePath, content)` | string, string | boolean | ファイル書き込み（.bak自動生成） |
| `appendToFile(filePath, text)` | string, string | boolean | ファイル追記 |

---

## FE-02: Renderer — Zustand Stores

### AuthStore
| メソッド | 入力 | 出力 | 目的 |
|---|---|---|---|
| `signUp(email, password)` | string, string | User | サインアップ |
| `signIn(email, password)` | string, string | Session | ログイン |
| `signInWithGoogle()` | — | Session | Googleログイン |
| `signOut()` | — | void | ログアウト |
| `getSession()` | — | Session | 現在のセッション取得 |

### ConversationStore
| メソッド | 入力 | 出力 | 目的 |
|---|---|---|---|
| `sendMessage(conversationId, text, files?)` | string, string, File[] | Message | メッセージ送信 |
| `createConversation()` | — | Conversation | 新規会話作成 |
| `loadConversations()` | — | Conversation[] | 会話一覧取得 |
| `loadMessages(conversationId)` | string | Message[] | 会話履歴取得 |

### A2AStore
| メソッド | 入力 | 出力 | 目的 |
|---|---|---|---|
| `getIncomingRequests()` | — | A2ARequest[] | 受信リクエスト一覧 |
| `respondToRequest(requestId, decision)` | string, Decision | void | accept/decline応答 |
| `getRequestStatus(requestId)` | string | RequestStatus | A2A依頼状態確認 |

### NotificationStore
| メソッド | 入力 | 出力 | 目的 |
|---|---|---|---|
| `connect()` | — | void | WebSocket接続確立 |
| `disconnect()` | — | void | WebSocket切断 |
| `syncPendingNotifications()` | — | Notification[] | 起動時の保留通知同期 |
| `getNotifications()` | — | Notification[] | 通知一覧取得 |
| `markAsRead(notificationId)` | string | void | 既読マーク |

### ProfileStore
| メソッド | 入力 | 出力 | 目的 |
|---|---|---|---|
| `getProfile()` | — | UserProfile | プロフィール取得 |
| `updateSkillTags(tags)` | string[] | void | スキルタグ更新 |
| `updateAvailability(score)` | number | void | 余裕度更新 |

### ContactStore
| メソッド | 入力 | 出力 | 目的 |
|---|---|---|---|
| `loadContacts()` | — | Contact[] | コンタクトリスト取得 |
| `addContact(contact)` | ContactInput | Contact | コンタクト追加 |
| `updateContact(contactId, updates)` | string, ContactUpdate | Contact | コンタクト更新 |
| `deleteContact(contactId)` | string | void | コンタクト削除 |
| `searchUsers(query)` | string | UserSummary[] | ユーザー検索 |
| `resolveContact(nameOrRole)` | string | Contact | null | 名前/役割からコンタクト解決 |

---

## BE-01: Auth Lambda Group

| メソッド | 入力 | 出力 | 目的 |
|---|---|---|---|
| `createProfile(userId, profile)` | string, ProfileInput | Profile | プロフィール作成 |
| `getProfile(userId)` | string | Profile | プロフィール取得 |
| `updateSkillTags(userId, tags)` | string, string[] | Profile | スキルタグ更新 |
| `updateAvailability(userId, score)` | string, number | Profile | 余裕度更新 |
| `listContacts(userId)` | string | Contact[] | コンタクトリスト取得 |
| `addContact(userId, contact)` | string, ContactInput | Contact | コンタクト追加 |
| `updateContact(userId, contactId, updates)` | string, string, ContactUpdate | Contact | コンタクト更新 |
| `deleteContact(userId, contactId)` | string, string | void | コンタクト削除 |
| `searchUsers(query)` | string | UserSummary[] | ユーザー検索 |

---

## BE-02: Pet Conversation Lambda Group

| メソッド | 入力 | 出力 | 目的 |
|---|---|---|---|
| `createConversation(userId)` | string | Conversation | 新規会話作成 |
| `sendMessage(conversationId, message, fileContexts?)` | string, string, FileContent[] | AgentResponse | Bedrock Agent呼び出し |
| `getConversation(conversationId)` | string | Conversation | 会話履歴取得 |
| `listConversations(userId)` | string | Conversation[] | 会話一覧取得 |
| `invokeAgent(sessionId, input, sessionState)` | string, string, dict | AgentResponse | Bedrock Agent実行 |

---

## BE-03: A2A Lambda Group

| メソッド | 入力 | 出力 | 目的 |
|---|---|---|---|
| `dispatchToCandidatePets(skillTags, taskSummary, senderPetId)` | string[], string, string | DispatchResult | PetSkillIndex Query → 積集合 → フィルタ → SQS個別配送 |
| `sendDirectMessage(senderPetId, targetPetId, taskType, message, context)` | string, string, string, string, string | DirectResult | 人指定ダイレクト送信 |
| `handleIncomingRequest(event)` | SQSEvent | void | 個別依頼受信・判定 |
| `respondToRequest(requestId, petId, decision, reason)` | string, string, string, string | void | accept/decline送信 |
| `aggregateResponses(requestId)` | string | MatchResult | 応答集約・マッチング |
| `escalateToHuman(senderPetId, recipientPetId, context, filePaths)` | string, string, string, string[] | EscalationResult | 人間エスカレーション |
| `getIncomingRequests(petId)` | string | A2ARequest[] | 受信リクエスト一覧 |

---

## BE-04: Scheduler Lambda Group

| メソッド | 入力 | 出力 | 目的 |
|---|---|---|---|
| `createSchedule(userId, scheduleConfig)` | string, ScheduleConfig | Schedule | スケジュール作成 |
| `deleteSchedule(scheduleId)` | string | void | スケジュール削除 |
| `listSchedules(userId)` | string | Schedule[] | スケジュール一覧 |
| `handleTimeTrigger(event)` | SchedulerEvent | void | 時間トリガー発話実行 |
| `handleEventTrigger(event)` | SQSEvent | void | イベントトリガー発話実行 |
| `getPendingNotifications(userId)` | string | Notification[] | 起動時の保留通知取得 |
| `checkUnreplied(petId)` | string | UnrepliedItem[] | 未返信検知 |

---

## AI-01: Bedrock Agent — Tool Use

| ツール | 入力 | 出力 | 目的 |
|---|---|---|---|
| `request_candidate_pets` | {skill_tags: string[], task_summary: string} | {request_id: string, status: string} | 候補検索 + 個別配送（スキルタグマッチング） |
| `send_direct_message` | {target_pet_id: string, task_type: string, message: string, context: string} | {message_id: string, status: string} | ダイレクト送信（人指定） |
| `accept_or_decline` | {request_id: string, decision: string, reason: string} | {status: string} | A2A応答 |
| `escalate_to_human` | {recipient_pet_id: string, context: string, shared_file_paths: string[]} | {escalation_id: string} | エスカレーション |
| `write_file` | {path: string, content: string} | {success: boolean} | ファイル書き出し |
| `append_to_file` | {path: string, text: string} | {success: boolean} | ファイル追記 |

---

## MSG-03: WebSocket Lambda Handlers

| メソッド | 入力 | 出力 | 目的 |
|---|---|---|---|
| `onConnect(connectionId, userId)` | string, string | void | 接続登録 |
| `onDisconnect(connectionId)` | string | void | 接続解除 |
| `pushNotification(userId, notification)` | string, Notification | void | 通知プッシュ |
