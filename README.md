# AI 마스터가 진행하는 웹 기반 TRPG (Chronicle AI TRPG)

> **"DB 데이터 - 프롬프트 피드백 순환 구조" 기반으로 플레이어의 선택과 AI 마스터의 서술·전투·인벤토리·몬스터 도감을 실시간 동기화하는 멀티 세션 웹 TRPG 엔진**

[![Live Service](https://img.shields.io/badge/Live_Demo-Render-46E3B7?logo=render&logoColor=111)](https://trpg-3yyp.onrender.com/)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES6%2B-F7DF1E?logo=javascript&logoColor=111)
![Node.js](https://img.shields.io/badge/Node.js-Express_5-339933?logo=nodedotjs&logoColor=white)
![Firebase](https://img.shields.io/badge/DB-Firebase_Firestore-FFCA28?logo=firebase&logoColor=111)
![Google OAuth](https://img.shields.io/badge/Auth-Google_OAuth_2.0-4285F4?logo=google&logoColor=white)
![AI](https://img.shields.io/badge/AI-OpenAI_%2F_Gemini_%2F_AI_Horde-412991?logo=openai&logoColor=white)

**웹 페이지로 바로 체험하기:** https://trpg-3yyp.onrender.com/

---

## 1. 핵심 아키텍처 & 시나리오 관리 흐름

본 프로젝트는 단발성 AI 채팅을 넘어, 플레이어별 모험 세계관·상태(HP, Gold, 퀘스트, 인벤토리, 몬스터 도감)를 영구 보존하고 대화 문맥에 다시 주입하는 **멀티 세션 시나리오 파이프라인**을 구축했습니다.

```mermaid
sequenceDiagram
    autonumber
    actor Player as 플레이어 (Client)
    participant Server as Express 5 서버
    participant DB as Cloud Firestore (db.js)
    participant AI as AI 마스터 & 이미지 생성

    Player->>Server: 1. 새로운 시나리오 생성 요청 (create.html)
    Server->>DB: Scenario 데이터 영구 저장 및 고유 Scenario ID 발급
    DB-->>Server: 생성 완료 응답

    Player->>Server: 2. 시나리오 진입 및 행동 입력 (game.html / combat.html)
    Server->>DB: 최근 대화 로그 · 캐릭터 상태 · 인벤토리 · 도감 조회
    DB-->>Server: 컨텍스트 데이터 반환
    Server->>AI: 최근 대화 이력 + 현재 상태 압축 주입 (컨텍스트 유지)
    AI-->>Server: 다음 서술 및 구조화 태그(보상/전투/삽화) 반환
    Server->>DB: 파싱된 상태 변화 및 대화 로그 영구 반영

    Player->>Server: 3. 메인 화면에서 시나리오 삭제 요청
    Server->>DB: 시나리오 도큐먼트 및 클라우드 삽화 일괄 정리
```

---

## 2. 상세 구현 문서

- [프론트엔드 구현 (`Readme/frontend.md`)](Readme/frontend.md)
- [백엔드 구현 (`Readme/backend.md`)](Readme/backend.md)
- [데이터 흐름 제어 (`Readme/flow.md`)](Readme/flow.md)

---

## 3. 설치 및 실행 방법 (Getting Started)

`.env` 파일, `node_modules`, Firebase 서비스 계정 키는 보안 및 용량 최적화를 위해 저장소에 포함되어 있지 않습니다.

### 1) 사전 요구사항
- **Node.js**: v18.x 이상 (Express 5 권장)
- **Firebase 프로젝트**: Cloud Firestore 사용 설정 및 서비스 계정 JSON 또는 환경변수
- **AI / OAuth 자격증명**: AI Hub 또는 OpenAI API 키, Google OAuth 2.0 클라이언트 ID/Secret

### 2) 설치 및 실행
1. **저장소 복제 및 패키지 설치**
   ```bash
   git clone https://github.com/chanchan9741-hash/trpg.git
   cd trpg
   npm install
   ```

2. **환경변수 설정 (`.env`)**
   프로젝트 루트에 `.env` 파일을 생성하고 아래 값을 설정합니다.
   ```env
   PORT=3000
   SESSION_SECRET=your_custom_session_secret_key

   # AI LLM / 이미지 API
   SCH_AIHUB_API_KEY=your_sch_aihub_api_key
   OPENAI_API_KEY=your_openai_api_key
   AI_HORDE_API_KEY=optional_ai_horde_api_key

   # Google OAuth 2.0 (승인된 리디렉션 URI: http://localhost:3000/auth/google/callback)
   GOOGLE_CLIENT_ID=your_google_client_id
   GOOGLE_CLIENT_SECRET=your_google_client_secret

   # Firebase Admin (serviceAccountKey.json 파일 또는 아래 환경변수 중 택1)
   FIREBASE_PROJECT_ID=your_firebase_project_id
   FIREBASE_CLIENT_EMAIL=your_firebase_client_email
   FIREBASE_PRIVATE_KEY="-----BEGIN PRIVATE KEY-----\n...\n-----END PRIVATE KEY-----\n"
   ```

3. **서버 실행**
   ```bash
   # 개발 모드 (파일 변경 시 자동 재시작)
   npm run dev

   # 일반 실행
   npm start
   ```

---

## 4. 기술 스택 및 채택 이유

| 분류 | 기술 스택 | 핵심 역할 (Core Role) | 기술 채택 이유 (Why Choose This?) | 최적화 및 문제 해결 |
| :--- | :--- | :--- | :--- | :--- |
| **Frontend** | **HTML5 / CSS3** | • 다크 판타지 인게임 패널 레이아웃<br>• 상태창·인벤토리·도감·갤러리 모달 UI | • 제한된 브라우저 뷰포트 내 고정된 TRPG UI/UX를 위해 프레임워크 오버헤드 없이 Vanilla CSS 제어 | • `Flexbox` 및 고정 패널 배치로 해상도 이탈 방지 |
| **Frontend** | **JavaScript (ES6+)** | • `Fetch API` 기반 비동기 서버 통신<br>• HP·Gold·인벤토리 변화에 따른 실시간 DOM 갱신 | • 페이지 새로고침 없이 연속적인 턴제 게임 몰입감 제공 | • 전역 상태 제어 및 DOM 렌더링 함수 결합으로 즉각적인 UI 동기화 |
| **Backend** | **Node.js / Express 5** | • RESTful 게임 API 라우팅(`server.js`)<br>• 미들웨어 예외 처리 및 프록시 신뢰(`trust proxy`) | • 잦은 LLM/이미지 생성 비동기 I/O 요청을 논블로킹으로 가볍게 처리 | • 대용량 요청/이미지 처리를 위한 페이로드 제한 조절 및 Sharp 이미지 최적화 |
| **Security** | **Passport.js & Express-Session** | • Google OAuth 2.0 소셜 로그인 위임 인증<br>• 서버 측 세션 상태 관리 | • 비밀번호 직접 수집 리스크 제거 및 최초 로그인 자동 가입 처리 | • 세션 무결성 검증 및 시나리오 소유자 인가 체크 |
| **Database** | **Firebase Firestore (`db.js`)** | • 사용자, 시나리오, 대화 로그, 클라우드 삽화 영속화<br>• `serviceAccountKey.json` 및 환경변수 다중 초기화 | • 가변적인 AI 마스터 서술 문맥·인벤토리·몬스터 도감 구조를 스키마 제약 없이 유연하게 저장 | • 동적 맵 데이터를 JSON 호환 객체로 직렬화하여 누락 방지 및 소유자 기반 접근 통제 |
| **AI Engine** | **OpenAI / Gemini / AI Horde + Regex Parser** | • AI 마스터 서술, 턴제 전투, 동적 삽화 생성<br>• 응답 내 시스템 태그(골드/아이템/스탯) 파싱 | • 스토리 분기 일관성과 파싱 안정성을 동시에 확보 | • 최근 5~10턴 대화 컨텍스트 슬라이싱 주입<br>• Base64 이미지 히스토리 필터 프록시로 토큰 초과 방지 |

---

## 5. 핵심 트러블슈팅 (Troubleshooting)

1. **`400 Bad Request (Payload Too Large)` 및 토큰 초과 차단**
   - **원인:** AI가 생성한 대용량 Base64 삽화 문자열이 대화 히스토리(`Buffer`)에 누적되어 LLM API로 재전송되면서 요청 한도를 초과함.
   - **해결:** 히스토리 전달 직전 `data:image` 및 이미지 URL 데이터를 걸러내는 인터셉터 필터를 배치해 토큰 폭증과 API 오류를 원천 차단.
2. **가변 도감(`bestiary`) · 인벤토리 Map 데이터 유실 방지**
   - **원인:** JavaScript `Map` 객체 상태로 DB에 반영 시 변경 감지가 누락되거나 직렬화가 깨지는 동기화 버그 발생.
   - **해결:** 영구 저장 직전 `Object.fromEntries(...)` 기반 JSON 오브젝트 변환 패킹 함수를 적용해 Firestore 동기화 안정성 확보.
3. **새로고침 시 오프닝 서술 무한 증식 방지**
   - **원인:** 브라우저 새로고침마다 초기 공백 상태를 오인해 오프닝 `start()` 프롬프트가 중복 실행됨.
   - **해결:** 기존 대화 로그 건수를 검증해 최초 진입 시에만 오프닝 트리거를 실행하도록 스코프 분리.
4. **변수 중복 선언 및 비동기 타이밍 오류 통합 정리**
   - **해결:** 시나리오 ID 스코프를 전역 상태로 정리하고, `await response.json()` 완료 보장 이후에만 상태/이미지 디코딩을 수행하도록 파이프라인 단일화.

---

## 6. 아키텍처 트레이드오프

| 분류 | 채택한 기술 스택 | 고려했던 대안 | 선택 이유 및 대응 전략 |
| :--- | :--- | :--- | :--- |
| **Frontend** | Vanilla HTML5 / CSS3 / JS | React / Vue.js | 인게임 고정 패널과 빠른 SPA 반응성을 프레임워크 오버헤드 없이 구현; 페이지·컴포넌트별 JS 모듈 분리로 유지보수성 확보 |
| **Backend** | Node.js / Express 5 | Spring Boot | OpenAI / Google GenAI / Firebase Admin SDK 연동 편의성과 비동기 I/O 경량 처리에 최적화 |
| **Database** | Firebase Cloud Firestore | RDB (MySQL / PostgreSQL) | 가변적인 TRPG 세계관·인벤토리·대화 기록 구조에 유연하며 Render 무상태 배포 환경에서도 영구 저장 보장 |
| **Auth** | Passport Google OAuth + Session | Stateless JWT | 서버 측 세션 통제 및 소셜 로그인 위임으로 계정 보안 강화 |

---

## 7. 저장소 구조

```text
trpg/
├── README.md                  # 프로젝트 포트폴리오 및 실행 가이드
├── server.js                  # Express 5 게임 서버 & AI 마스터 오케스트레이션
├── db.js                      # Firebase Admin / Firestore 연동 및 클라우드 이미지 관리
├── package.json
├── index.html                 # 메인 로비 & 시나리오 목록
├── create.html                # 새 시나리오 세계관/캐릭터 생성
├── edit.html                  # 시나리오 설정 수정
├── game.html                  # 메인 TRPG 플레이 화면
├── chat.html                  # 캐릭터/AI 채팅 화면
├── combat.html                # 턴제 전투 화면
├── gallery.html               # 생성된 AI 삽화 갤러리
├── public/                    # 공용 사이드바, 테마 CSS/JS, 배경 리소스
├── Readme/                    # 프론트엔드·백엔드·데이터 흐름 상세 문서
└── kudos_*.ipynb              # AI Horde Kudos 수집 유틸리티 노트북
```
