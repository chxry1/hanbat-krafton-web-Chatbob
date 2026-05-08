# ChatBob — 웹 기반 챗봇 서비스

> 크래프톤 정글 스프린트 2 | 한밭대학교 연계 2주 웹개발 실무 특강 과제

브라우저에서 동작하는 챗봇 웹 서비스입니다.  
사용자의 입력을 받아 서버에서 응답을 생성하고, 대화 형태로 출력합니다.

---

## 팀 구성

| 이름 | 역할 | 담당 |
|------|------|------|
| 한상현 | Backend | Flask 서버 설계, API 라우팅, 챗봇 응답 로직, DB 연동, 배포 |
| 김태연 | Frontend | UI 구현, 대화 인터페이스 |
| 김민채 | Frontend | 스타일링, 정적 페이지 |

---

## 내가 한 일 (Backend)

- **Flask 라우팅 / API 설계** — 클라이언트 요청을 받아 처리하는 엔드포인트 구성 (`routes/`)
- **OpenAI API 연동** — ChatGPT API를 직접 연결하여 사용자 메시지에 대한 AI 응답을 생성하는 파이프라인 구축
- **DB 연동** — 대화 이력을 DB에 저장하고, 이전 대화 맥락을 API 요청에 포함시켜 연속적인 대화가 가능하도록 구현
- **배포** — 서버 환경 구성 및 배포

---

## 기술 스택

| 구분 | 기술 |
|------|------|
| Frontend | HTML, CSS, JavaScript |
| Backend | Python, Flask, Jinja2 |
| AI API | OpenAI ChatGPT API |
| Database | MongoDB |

---

## 프로젝트 구조

```
├── app.py              # Flask 앱 진입점
├── routes/             # API 라우트 모듈
├── templates/          # Jinja2 HTML 템플릿
├── static/             # CSS, JS, 이미지
├── requirements.txt    # Python 의존성
└── README.md
```

---

## 실행 방법

```bash
# 1. 의존성 설치
pip install -r requirements.txt

# 2. 서버 실행
python app.py
```

---

## 배운 점

- **외부 API 연동 경험** — OpenAI API를 Flask 서버에 통합하면서 API 키 관리, 요청/응답 포맷 처리, 에러 핸들링 등 외부 서비스 연동의 실무적 흐름을 익혔다.
- **DB 기반 대화 관리** — 대화 이력을 DB에 저장하고 API 요청 시 컨텍스트로 활용하는 구조를 설계하면서, 단순 CRUD를 넘어 데이터가 서비스 로직에 어떻게 엮이는지를 경험했다.
- **서버 아키텍처 설계** — Flask 라우팅 분리와 모듈 구조를 직접 잡으면서 서버 코드를 기능 단위로 분리하는 방법을 익혔다.
