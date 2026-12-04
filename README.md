# Express & SQLite3 게시판 (CRUD Project)

Node.js, Express, EJS, SQLite3를 사용해 게시글 작성·조회·수정·삭제·검색 기능을 구현한 서버 사이드 렌더링 게시판 웹 애플리케이션입니다.

## 주요 기능

- **목록 조회 (`GET /`)**: `post` 테이블 전체 게시글 조회
- **게시글 작성 (`GET / POST /create`)**: 새 글 등록 (빈 제목 입력 시 기본값 처리)
- **상세 조회 (`GET /read/:id`)**: 개별 게시글 본문 확인
- **게시글 수정 (`GET / POST /modify/:id`)**: 기존 게시글 제목 및 내용 수정
- **게시글 삭제 (`GET /delete/:id`)**: 특정 게시글 삭제 후 목록 이동
- **검색 (`POST /search`)**: 제목 또는 내용 기준 키워드 검색

## 기술 스택

- **Backend**: Node.js, Express 4
- **Database**: SQLite3 (`database.db`)
- **View Engine**: EJS
- **Middleware**: `body-parser`, `morgan`

## 주요 구조

```text
├── app.js             # Express 서버 설정 및 CRUD 라우팅
├── database.db        # SQLite3 데이터베이스 파일
├── public/            # 정적 리소스
└── views/
    ├── index.ejs
    ├── post_create.ejs
    ├── post_detail.ejs
    ├── post_modify.ejs
    └── search_result.ejs
```

## 실행 방법

```bash
npm install
node app.js
```

실행 후 브라우저에서 `http://localhost:3000`으로 접속합니다.

## 실행 화면

| 게시글 목록 | 게시글 작성 |
| :---: | :---: |
| ![게시글 목록](screenshots/list.png) | ![게시글 작성](screenshots/create.png) |
