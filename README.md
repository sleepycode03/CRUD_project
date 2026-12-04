<div align="center">

# 📝 CRUD Project (게시판 웹)
**Node.js · Express · EJS · SQLite3 기반 서버 사이드 렌더링 게시판**

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-4.x-111827?style=flat-square&logo=express&logoColor=white)
![SQLite3](https://img.shields.io/badge/SQLite3-003B57?style=flat-square&logo=sqlite&logoColor=white)
![EJS](https://img.shields.io/badge/View-EJS-B4CA65?style=flat-square)

<p><strong>📅 <code>2023.06.01</code></strong></p>

</div>

---

## 📸 실행 화면

| 게시글 목록 | 게시글 작성 |
| :---: | :---: |
| ![게시글 목록](screenshots/list.png) | ![게시글 작성](screenshots/create.png) |

---

## 📌 프로젝트 소개

웹 백엔드의 기본 요청-응답 흐름과 관계형 DB 연동을 익히기 위해, **Express 서버 + SQLite3 파일 DB + EJS 템플릿 엔진**을 직접 연결해 구축한 서버 사이드 렌더링(SSR) 게시판입니다.

---

## 🛠 기술 스택

| 구분 | 기술 | 사용 목적 |
| :--- | :--- | :--- |
| **Runtime / Server** | Node.js, Express 4 | HTTP 라우팅 및 SSR 응답 처리 |
| **Database** | SQLite3 (`database.db`) | `post` 테이블 기반 게시글 영속 저장 |
| **View Engine** | EJS | 서버 데이터를 HTML 페이지로 동적 렌더링 |
| **Middleware** | `body-parser`, `morgan`, `nodemon` | 폼/JSON 요청 파싱, HTTP 요청 로깅, 개발 재시작 |

---

## ⚙️ 작동 흐름 및 API 라우팅

1. **요청 수신 및 DB 연결 (`app.js`)**
   - 서버 시작 시 `sqlite3.Database('database.db')`를 연결하고, `morgan` 로거 · `express.static('public')` · `body-parser` 미들웨어를 등록합니다.
2. **엔드포인트별 처리 흐름**

| 기능 | 메서드 · 경로 | 처리 흐름 | 렌더링 뷰 / 이동 |
| :--- | :--- | :--- | :--- |
| **목록 조회** | `GET /` | `SELECT * FROM post` 로 전체 글 조회 | `views/index.ejs` |
| **작성 화면** | `GET /create` | 글 작성 폼 페이지 응답 | `views/post_create.ejs` |
| **게시글 저장** | `POST /create` | 제목 미입력 시 `'빈 제목'` 대체 후 `INSERT` | `/` 리다이렉트 |
| **상세 조회** | `GET /read/:id` | `id` 기준 단건 게시글 조회 | `views/post_detail.ejs` |
| **수정 화면** | `GET /modify/:id` | 기존 게시글 데이터 조회 후 수정 폼 채움 | `views/post_modify.ejs` |
| **수정 저장** | `POST /modify/:id` | 제목 빈 값 예외 처리 후 `UPDATE` 실행 | `/` 리다이렉트 |
| **삭제** | `GET /delete/:id` | `DELETE FROM post WHERE id=...` 실행 | `/` 리다이렉트 |
| **검색** | `POST /search` | 제목 또는 본문 `LIKE` 검색 쿼리 실행 | `views/search_result.ejs` |

---

## 📂 프로젝트 구조

```text
├── app.js             # Express 앱 설정, SQLite3 연결 및 전체 CRUD 라우트
├── database.db        # SQLite3 데이터베이스 파일 (post 테이블)
├── package.json       # 의존성 정의
├── public/            # 정적 CSS · 스타일 리소스
└── views/
    ├── index.ejs          # 메인 목록 및 검색창
    ├── post_create.ejs    # 게시글 작성 화면
    ├── post_detail.ejs    # 게시글 상세 보기 화면
    ├── post_modify.ejs    # 게시글 수정 화면
    └── search_result.ejs  # 검색 결과 목록 화면
```

---

## 🚀 실행 및 사용 방법

```bash
# 1. 의존성 설치
npm install

# 2. 서버 실행 (포트 3000)
node app.js
```

1. 실행 후 브라우저에서 `http://localhost:3000` 에 접속합니다.
2. 상단 **`새로운 글 생성`** 버튼으로 글을 등록하고, 목록에서 게시글을 클릭해 상세 조회·수정·삭제를 테스트합니다.
3. 상단 검색 입력창을 통해 제목/내용 키워드 검색을 실행할 수 있습니다.
