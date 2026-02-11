# 📄 [PRD] 기획 자동화 도구: Auto-Planner

**제품 상태:** Version 0.9 (Pure Text-to-MD & Fast Ideation)  
**작성자:** sunny
---

## 1. 제품 개요 (Product Overview)
기획 입문자가 직면하는 '백지 복구'의 공포를 해결하기 위해, 대화형 인터페이스를 통해 기획의 핵심 요소를 추출하고 표준화된 기획서(Markdown)를 자동으로 생성해 주는 도구입니다.

## 2. 문제 정의 (Problem Statement)
- **Pain Point 1:** 기획을 처음 할 때 무엇을 먼저 적어야 할지 몰라 시작이 늦어짐.
- **Pain Point 2:** 기획서의 형식을 맞추는 데 불필요한 시간이 소요됨.
- **Pain Point 3:** 필수적인 요소(Why, Target 등)를 누락하는 경우가 많음.

## 3. 핵심 목표 (Goals)
1. 사용자가 5분 내에 기획서의 핵심 초안(MVP)을 완성하게 함.
21. 사용자가 서비스 주제 또는 핵심 기능을 한 줄로 입력함.
2. AI가 이를 분석하여 표준화된 기획서 구조(Problem, Target, Goal, Features, Constraints, Metrics)로 확장.
3. 텍스트 중심의 Markdown 파일로 즉시 저장하여 문서화 속도를 극대화함.

## 4. 핵심 기능 (Key Features - MVP)
- **AI 한 줄 기획 (Hybrid Ideation):** 
  - 기본형: Pollinations.ai를 활용한 무료 기획 초안 생성.
  - 고급형: OpenAI GPT-4o 연동.
- **오토 리포트 생성 (MD):** 전문적인 구조의 마크다운 형식으로 기획서 즉시 저장.
- **이미지 생성 기능 (Deleted):** 텍스트 본연의 논리에 집중하기 위해 이미지 생성 기능 제거.
- **PPTX 내보내기 (Deleted):** 불필요한 라이브러리 의존성을 줄이고 빠른 문서화를 위해 제거.

## 5. 사용자 흐름 (User Flow)
1. 프로그램 실행 (`python auto_planner.py`)
2. 서비스 이름 및 핵심 아이디어 입력
3. 단계별 질문 응답 (목표, 타겟, 핵심 기능, 제약 사항 등)
4. 최종 요약 확인 및 생성 승인
5. `planning_tool` 폴더 내에 `.md` 파일 생성 완료

## 6. 성공 지표 (Success Metrics)
- 기획서 초안 작성 완료율 100%
- 기획서 작성에 투입되는 '형식 맞추기' 시간 0분
