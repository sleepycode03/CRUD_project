<div align="center">

# 📝 CRUD Project (게시판 웹)
**Node.js · Express · EJS · SQLite3 기반 서버 사이드 렌더링 게시판**

![Node.js](https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white)
![Express](https://img.shields.io/badge/Express-4.x-111827?style=flat-square&logo=express&logoColor=white)
![SQLite3](https://img.shields.io/badge/SQLite3-003B57?style=flat-square&logo=sqlite&logoColor=white)
![EJS](https://img.shields.io/badge/View-EJS-B4CA65?style=flat-square)


<p><strong>📅 최초 개발: <code>2023.06.01</code></strong></p>

</div>

---

## 📸 실행 화면

| 게시글 목록 | 게시글 작성 |
| :---: | :---: |
| ![게시글 목록](screenshots/list.png) | ![게시글 작성](screenshots/create.png) |

---

## ✨ 주요 기능

| 기능 | 엔드포인트 | 설명 |
| :--- | :--- | :--- |
| **목록 조회** | `GET /` | `post` 테이블 전체 게시글 목록 렌더링 |
| **글 작성** | `GET / POST /create` | 새 게시글 등록 (빈 제목 입력 시 기본값 처리) |
| **상세 보기** | `GET /read/:id` | 선택한 게시글 본문 및 상세 정보 조회 |
| **글 수정** | `GET / POST /modify/:id` | 기존 게시글 제목 및 내용 수정 |
| **글 삭제** | `GET /delete/:id` | 게시글 삭제 후 목록 페이지 리다이렉트 |
| **키워드 검색** | `POST /search` | 제목 또는 본문 포함 문자열 검색 |

---

## 🛠 기술 스택

- **Backend**: Node.js, Express 4 (`body-parser`, `morgan`)
- **Database**: SQLite3 (`database.db`)
- **Template**: EJS (`views/*.ejs`)

---

## 📂 프로젝트 구조

```text
├── app.js             # Express 서버 설정 및 CRUD 라우팅
├── database.db        # SQLite3 데이터베이스 파일
├── public/            # 정적 CSS/이미지 리소스
└── views/
    ├── index.ejs
    ├── post_create.ejs
    ├── post_detail.ejs
    ├── post_modify.ejs
    └── search_result.ejs
```

---

## 🚀 실행 방법

```bash
npm install
node app.js
```

실행 후 브라우저에서 `http://localhost:3000` 으로 접속합니다.