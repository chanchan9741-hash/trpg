<p align="right">
  <a href="./README.md">🇰🇷 한국어</a> | <a href="./README.en.md">🇺🇸 English</a> | <b>🇯🇵 日本語</b>
</p>

# Chronicle AI TRPG — AIゲームマスター Web TRPGエンジン

> **「DBデータ ↔ プロンプトフィードバック循環構造」に基づき、プレイヤーの選択とAIゲームマスターの物語生成・ターン制戦闘・インベントリ・モンスター図鑑・イラスト生成をリアルタイム同期するマルチセッションWeb TRPGエンジン**

[![Live Service](https://img.shields.io/badge/Live_Demo-Render-46E3B7?logo=render&logoColor=111)](https://trpg-3yyp.onrender.com/)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?logo=javascript&logoColor=111)
![Node.js](https://img.shields.io/badge/Node.js-Express_5-339933?logo=nodedotjs&logoColor=white)
![Firebase](https://img.shields.io/badge/DB-Firebase_Firestore-FFCA28?logo=firebase&logoColor=111)
![Google OAuth](https://img.shields.io/badge/Auth-Google_OAuth_2.0-4285F4?logo=google&logoColor=white)
![AI](https://img.shields.io/badge/AI-OpenAI_%2F_Gemini_%2F_AI_Horde-412991?logo=openai&logoColor=white)

**ライブデモ:** https://trpg-3yyp.onrender.com/

---

## 1. アーキテクチャ＆データフロー

```mermaid
sequenceDiagram
    autonumber
    actor Player as プレイヤー (Client)
    participant Server as Express 5 サーバー
    participant DB as Cloud Firestore (db.js)
    participant AI as AIマスター＆画像生成

    Player->>Server: 1. 新規シナリオ作成 (create.html)
    Server->>DB: シナリオ保存＆Scenario ID発行
    DB-->>Server: 保存完了

    Player->>Server: 2. シナリオ入室＆行動入力 (game.html / combat.html)
    Server->>DB: 直近会話ログ・ステータス・所持品・図鑑を取得
    DB-->>Server: コンテキスト返却
    Server->>AI: 直近履歴＋現在状態を圧縮注入
    AI-->>Server: 次シーン描写＋構造化タグ（報酬/戦闘/挿絵）返却
    Server->>DB: パース済み状態変化＆会話ログを永続化

    Player->>Server: 3. シナリオ削除要求
    Server->>DB: シナリオ＆クラウド挿絵を一括削除
```

- **詳細ドキュメント（韓国語）:** [フロントエンド (`Readme/frontend.md`)](Readme/frontend.md) · [バックエンド (`Readme/backend.md`)](Readme/backend.md) · [データフロー (`Readme/flow.md`)](Readme/flow.md)

---

## 2. セットアップ＆起動方法

```bash
git clone https://github.com/chanchan9741-hash/trpg.git
cd trpg
npm install
```

ルートディレクトリに `.env` を作成します:
```env
PORT=3000
SESSION_SECRET=your_custom_session_secret_key

SCH_AIHUB_API_KEY=your_sch_aihub_api_key
OPENAI_API_KEY=your_openai_api_key
AI_HORDE_API_KEY=optional_ai_horde_api_key

GOOGLE_CLIENT_ID=your_google_client_id
GOOGLE_CLIENT_SECRET=your_google_client_secret

# serviceAccountKey.json または以下のFirebase Admin環境変数
FIREBASE_PROJECT_ID=your_firebase_project_id
FIREBASE_CLIENT_EMAIL=your_firebase_client_email
FIREBASE_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----\n"
```

```bash
npm run dev   # 開発モード (--watch)
npm start     # 本番起動
```

---

## 3. 技術スタック＆設計トレードオフ

| レイヤー | 採用技術 | 比較対象 | 選定理由 |
| :--- | :--- | :--- | :--- |
| **Frontend** | Vanilla HTML5 / CSS3 / ES6+ JS | React / Vue | 3ペイン固定のダークファンタジーUIを軽量に制御しFetch APIで即時DOM同期 |
| **Backend** | Node.js / Express 5 | Spring Boot | LLM・画像生成APIの非同期I/O処理およびSDK統合の軽量性 |
| **Database** | Firebase Cloud Firestore (`db.js`) | RDB | 可変的なAI物語文脈・図鑑構造に柔軟に対応し、Renderのステートレス環境でも永続化可能 |
| **Auth** | Passport Google OAuth 2.0 + Session | Stateless JWT | サーバー側セッション統制と `trust proxy` によるRender環境対応 |

---

## 4. 問題解決事例（STAR）

### 事例 1. Base64挿絵データの蓄積による `400 Payload Too Large`＆トークン急増の遮断
- **S (Situation · 状況):** セッション中に生成された大容量 `Base64` 挿絵文字列が会話履歴バッファにそのまま蓄積しLLM APIへ再送信されたため、トークン上限およびペイロード上限超過（`400 Bad Request`）が発生していました。
- **T (Task · 課題):** UI・ギャラリーでの挿絵表示は維持しつつ、LLMプロンプト履歴には画像バイナリ文字列が混入しないよう制御する必要がありました。
- **A (Action · 行動):** [server.js](server.js) でLLMへ履歴を渡す直前に `startsWith('data:image')` および `startsWith('http')` データをスキップするインターセプタフィルタを実装し、画像の保存・削除（`saveCloudImage`, `getCloudImage`, `deleteCloudScenarioImages`）を [db.js](db.js) と `Sharp` 処理へ分離しました。
- **R (Result · 結果):** 多数の挿絵を伴う長期マルチターンセッションでもトークン爆発や `400 Bad Request` エラーを起こさず安定稼働を実現しました。

### 事例 2. 可変状態（`Map`）の欠損防止＆ステートレスCloud環境での永続化
- **S (Situation · 状況):** インベントリやモンスター図鑑（`bestiary`）など動的に変化する `Map` 構造がDB保存時に欠落したり、リロード（F5）時にオープニング描写が重複生成される問題がありました。
- **T (Task · 課題):** 動的ゲーム状態の整合性を保ち、リロード重複を防ぎつつRenderのステートレス環境で安全に認証・保存を行う必要がありました。
- **A (Action · 行動):** 永続化直前に `Object.fromEntries(...)` によるJSON互換パッキングを導入し、既存メッセージ件数チェックで初回のみオープニングをトリガするよう制御しました。また [db.js](db.js) が4種類のFirebase Admin認証方式を柔軟に読み込むよう設計しました。
- **R (Result · 結果):** 画面更新後も状態・ログが正確に復元され、Renderライブサービス（`https://trpg-3yyp.onrender.com/`）として安定運用できる構成を確立しました。

---

## 5. リポジトリ構成

```text
trpg/
├── README.md / README.en.md / README.ja.md
├── server.js / db.js / package.json
├── index.html / create.html / edit.html / game.html / chat.html / combat.html / gallery.html
├── public/ (css/, js/, image/)
├── Readme/ (frontend.md, backend.md, flow.md)
└── kudos_*.ipynb
```
