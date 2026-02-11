# 🚀 Auto-Planner: One-Line Service Planning Tool (V0.9)

**"아이디어 한 줄로 시작하는 전문적인 서비스 기획"**

Auto-Planner는 사용자의 아이디어 주제 하나만으로 구조화된 서비스 기획서(Problem, Target, Goal, Features, Constraints, Metrics)의 기본적인 것을 생성해서 복잡한 기획 프로세스를 시작하기 전에 쉽게 출발할 수 있도록 도움을 주는 도구입니다. 

## ✨ 핵심 기능
- **AI 한 줄 기획 (Auto-Ideation)**: 주제 하나만 입력하면 AI가 전문적인 기획 초안을 즉시 작성합니다.
- **무료/고급 모드 지원**:
  - **무료 모드**: Pollinations.ai를 활용하여 API 키 없이도 즉시 기획이 가능합니다.
  - **고급 모드**: OpenAI GPT-4o를 연동하여 더 정교하고 깊이 있는 기획을 수행합니다.
- **마크다운(MD) 리포트**: 즉시 수정 가능하고 가독성이 뛰어난 마크다운 형식으로 기획서를 저장합니다.
- **Lean & Fast**: 불필요한 이미지나 복잡한 라이브러리 없이 핵심 기획 논리에 집중합니다.

## 🛠️ 설치 및 사용 방법

### 1. 가상환경 설정 및 필수 패키지 설치
```bash
# 가상환경 활성화 (Windows)
.\venv\Scripts\activate

# 필수 패키지 설치
pip install requests openai
```

### 2. 실행 방법
```bash
python auto_planner.py
```

## 📄 프로젝트 구조
- `auto_planner.py`: 핵심 실행 스크립트.
- `AutoPlanner_PRD.md`: 이 프로젝트의 제품 요구 사양서(PRD).
- `기획_가이드.md`: 효과적인 기획을 위한 단계별 가이드.
- `README.md`: 프로젝트 소개 및 사용 설명서.

## 💡 개발 배경
이 도구는 기획의 본질인 **"Why(문제 정의) -> How(핵심 기능) -> Value(성공 지표)"**의 흐름을 기술적으로 자동화하여, 누구나 쉽고 빠르게 서비스의 뼈대를 세울 수 있도록 돕기 위해 개발되었습니다.

---
**Created by sunny (Developer-to-PM Assistant)**
