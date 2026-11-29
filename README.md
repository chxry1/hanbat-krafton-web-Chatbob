# ChatBob — 챗봇이 있는 웹 서비스

크래프톤 정글 × 한밭대학교 2주 웹개발 실무 특강(스프린트 2) 팀 과제입니다.

## 팀
- 한상현: 백엔드 (Flask API, OpenAI API·MongoDB 연동, 배포)
- 김태연: 프론트엔드 (UI, 대화 화면)
- 김민채: 프론트엔드 (스타일, 정적 페이지)

## 기능
- 회원가입·로그인, 게시글·리뷰·검색, 마이페이지
- OpenAI API를 이용한 챗봇 (이전 대화 이력을 함께 보내 대화를 이어감)

## 기술
Python, Flask, Jinja2, MongoDB, OpenAI API / HTML·CSS·JavaScript

## 개발 방식
AI 코딩 도구를 활용해 구현했고, 저는 기능 구성, API 연동, 배포를 맡았습니다.

## 실행
1. `.env.example`을 `.env`로 복사하고 `MONGO_URI`, `OPENAI_API_KEY`, `SECRET_KEY` 값을 채웁니다. (`.env`는 커밋하지 않습니다)
2. 의존성 설치: `pip install -r requirements.txt`
3. 서버 실행: `python app.py`
