# 要件確認質問

以下の質問に回答してください。各質問の `[Answer]:` タグの後に選択肢の文字を記入してください。
選択肢に合うものがない場合は、最後の選択肢（Other）を選び、説明を追記してください。

---

## Question 1
今回のスコープはどこまでですか？（idea.md にはMVP機能リストがありますが、ハッカソンデモ向けの最小限か、フルMVPか確認します）

A) ハッカソンデモ向け最小限（A2Aのモック + ペット会話UI + 音声入力の基本フロー）
B) MVP全機能（idea.md のMVP機能リストをすべて実装）
C) 段階的に実装（まずコア機能、次に拡張機能の順で進める）
D) Other (please describe after [Answer]: tag below)

[Answer]: C

---

## Question 2
デプロイ環境について確認します。

A) AWS上に実際にデプロイする（Amplify + Lambda + API Gateway等）
B) ローカル開発環境のみ（デモ用にローカルで動作すればOK）
C) AWS CDK/SAM等でIaCを定義し、デプロイ可能な状態にする（実際のデプロイは後で）
D) Other (please describe after [Answer]: tag below)

[Answer]: D
デスクトップアプリなので、インストーラ配布する。AWS Amplifyは利用しない。

---

## Question 3
Electronデスクトップアプリについて確認します。フロントエンドの形態はどうしますか？

A) Electron + React（idea.md記載通り、デスクトップアプリ）
B) Webアプリ（ブラウザベース、React）で代替する
C) まずWebアプリで作り、後でElectronに移行する
D) Other (please describe after [Answer]: tag below)

[Answer]: A

---

## Question 4
Amazon Bedrock Agentsの利用について確認します。

A) 実際にBedrock Agentsを使用する（AWSアカウントあり、Bedrockアクセス可能）
B) Bedrock Agentsのモック/スタブで代替する（AWSアカウントなし or コスト懸念）
C) まずモックで開発し、後で実際のBedrock Agentsに接続する
D) Other (please describe after [Answer]: tag below)

[Answer]: A

---

## Question 5
A2A（ペット間通信）の実装レベルについて確認します。

A) EventBridge + SQSを使った本格的なA2A実装
B) WebSocket等を使ったシンプルなリアルタイム通信で代替
C) モック/シミュレーションのみ（UIアニメーションで表現、バックエンドはハードコード）
D) Other (please describe after [Answer]: tag below)

[Answer]: D
全体ブロードキャストではなく、DynamoDBのスキルタグGSIで候補ペットを検索・絞り込んだ後に個別配送する方式。

---

## Question 6
認証・認可について確認します。

A) Amazon Cognito（idea.md記載通り、メール + Googleログイン）
B) シンプルな認証（メール/パスワードのみ）
C) 認証なし（デモ用にスキップ）
D) Other (please describe after [Answer]: tag below)

[Answer]: A

---

## Question 7
音声入力（Amazon Transcribe）について確認します。

A) Amazon Transcribeを実際に使用する
B) Web Speech API（ブラウザ標準）で代替する
C) テキスト入力のみ（音声入力は後回し）
D) Other (please describe after [Answer]: tag below)

[Answer]: C

---

## Question 8
ペットのUI表現について確認します。

A) Lottieアニメーション（idea.md記載通り、ペット同士の会話を可視化）
B) シンプルなチャットUI（テキストベースのやりとり表示）
C) 基本的なアバター + チャットUI（アニメーションは最小限）
D) Other (please describe after [Answer]: tag below)

[Answer]: A

---

## Question 9
開発言語・フレームワークの確認です。

A) TypeScript + React（フロント）、TypeScript + Node.js（Lambda）
B) TypeScript + React（フロント）、Python（Lambda）
C) JavaScript + React（フロント）、Python（Lambda）
D) Other (please describe after [Answer]: tag below)

[Answer]: B

---

## Question 10
チーム構成について確認します。（ワークフローの深さに影響します）

A) 個人開発（1人で開発）
B) 小規模チーム（2-3人）
C) 中規模チーム（4-8人）
D) Other (please describe after [Answer]: tag below)

[Answer]: C

---

## Question 11: Security Extensions
このプロジェクトにセキュリティ拡張ルールを適用しますか？

A) はい — すべてのセキュリティルールをブロッキング制約として適用する（本番グレードのアプリケーション向け推奨）
B) いいえ — セキュリティルールをスキップする（PoC、プロトタイプ、実験的プロジェクト向け）
C) Other (please describe after [Answer]: tag below)

[Answer]: B

---

## Question 12: Property-Based Testing Extension
このプロジェクトにプロパティベーステスト（PBT）ルールを適用しますか？

A) はい — すべてのPBTルールをブロッキング制約として適用する（ビジネスロジック、データ変換、シリアライゼーション、ステートフルコンポーネントを持つプロジェクト向け推奨）
B) 部分的 — 純粋関数とシリアライゼーションのラウンドトリップにのみPBTルールを適用する
C) いいえ — PBTルールをスキップする（シンプルなCRUDアプリ、UIのみのプロジェクト、薄い統合レイヤー向け）
D) Other (please describe after [Answer]: tag below)

[Answer]: C

---
