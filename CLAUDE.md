# AI 코드 리뷰어 챗봇 — 프로젝트 규칙

## 프로젝트 개요
코드를 붙여넣거나 이미지를 업로드하면 Gemini AI가 분석하고,
챗봇으로 대화하며 코드를 개선할 수 있는 웹앱

## 기술 스택
- React (Vite) + Tailwind CSS v4
- Gemini API (gemini-2.0-flash)
- highlight.js
- localStorage (대화 기록 저장)

## 코드 규칙
- 컴포넌트는 src/components/ 폴더에 분리
- API 키는 반드시 .env에서만 불러올 것 (VITE_GEMINI_API_KEY)
- 하드코딩 금지

## 디자인 규칙
- 다크/라이트 테마 항상 유지
- 좌측: 입력 영역 / 우측: 채팅 영역 2분할 레이아웃
- 모바일 대응 (반응형)

## 주의사항
- API 키를 코드에 직접 넣지 말 것
- console.log는 개발용으로만 사용