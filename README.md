# NE능률 수능독해 AI 문제은행 플랫폼

> **PRD v2.0** 기반 프로토타입 — BB 창작 엔진 × 레슨위드 NLP 하이브리드

## 🔗 데모 바로보기

GitHub Pages로 배포 후: `https://{username}.github.io/ne-suneung-ai/`

## 📌 서비스 개요

NE능률의 검증된 전문 출제 기준과 고도화된 하이브리드 AI 엔진을 결합한 **B2B 프리미엄 영어 학원·강사 대상** 수능독해 AI 문제은행 플랫폼.

| 구분 | 내용 |
|------|------|
| T1 (BB 창작 엔진) | 조건만으로 무(無)→유(有) 수능형 모의고사 생성 |
| T2 (레슨위드 NLP) | 지문 업로드→28종 변형 문제 + S/V/O/C 구문 파싱 |
| 보관함 | 프로젝트 단위 관리 + Fork & Versioning |

## 🏗 구현 기능 (PRD v2.0 SCR 기준)

| SCR | 기능 |
|-----|------|
| SCR-001 | 학년 × 난이도 9단계 그리드 UI (고1/고2/수능 × Easier/As-is/Harder) |
| SCR-002 | NE 저자 검수 거버넌스 (저수지 프로세스 / Human-in-the-loop) |
| SCR-003 | 학원 브랜딩 출력 — 로고 업로드 + 간행물 타이틀 커스텀 + B4 PDF |
| SCR-004~005 | T1 학습팩 번들 (시험지 / 해설지 / 구문분석 / 어휘 / AI 로그 / 출제기준) |
| SCR-006~007 | T2 28종 콘텐츠 패키지 + S/V/O/C 구문 정밀 해체 리포트 |
| SCR-008 | 자동 태깅 및 나의 보관함 (다차원 필터 + 큐레이션 재출력) |
| SCR-009 | 문항별 Fork & Versioning (v1 AI생성 → v2 교사수정 → v3 검수완료) |

## ⚡ 주요 인터랙션

- **T1 생성**: 조건 선택 → BB 엔진 단계별 진행 로그 → examSet 배열 구조 렌더
- **T2 생성**: 파일 업로드(실제 OS 탐색기) / 텍스트 입력 → NLP 처리 → 문항 즉시 렌더
- **AI 해설 생성**: Anthropic API streaming 실시간 연결 (미연결 시 타이핑 애니메이션 fallback)
- **선지 채점**: 클릭 → 정답/오답 즉시 판정 + 근거 해설 표시
- **어휘 테스트**: 입력창에 뜻 입력 후 Enter → 정오 확인
- **문항 재정렬**: 드래그 앤 드롭 순서 변경
- **PDF 출력**: 시험지 전용 DOM 분리 렌더 (`@media print`) → 브라우저 인쇄 대화상자

## 🚀 GitHub Pages 배포 방법

```bash
# 1. 레포지토리 생성 후 클론
git clone https://github.com/{username}/ne-suneung-ai.git
cd ne-suneung-ai

# 2. 파일 복사 후 푸시
git add .
git commit -m "feat: NE능률 수능독해 AI 문제은행 v2.0"
git push origin main

# 3. GitHub → Settings → Pages → Source: main branch / (root)
```

## 🛠 로컬 실행

별도 빌드 없이 `index.html`을 브라우저에서 바로 열면 됩니다.

```bash
open index.html
# 또는
python3 -m http.server 8080
# → http://localhost:8080
```

## 📁 파일 구조

```
ne-suneung-ai/
├── index.html        # 전체 프로토타입 (단일 파일)
├── PRD_v2.0.md       # 제품 요구사항 문서
└── README.md         # 이 파일
```

## 🔑 AI 해설 생성 (Anthropic API)

`index.html` 내 `genTrans()` 함수가 Anthropic API에 직접 연결됩니다.  
API 키가 없는 환경에서는 자동으로 타이핑 애니메이션 fallback이 실행됩니다.

실제 API 연결이 필요한 경우, 별도 백엔드 프록시 서버를 통해 API 키를 안전하게 관리하세요.

## 📋 출시 로드맵

| Phase | 기간 | 목표 |
|-------|------|------|
| Phase 1 | 7월 말~8월 초 | 어휘·문법 서비스 선공개 |
| Phase 2 | 8월 말 | 독해 생성 엔진 베타 오픈 |
| Phase 3 | 익년 2월 | 정액 구독제 정식 런칭 |

---

*NE능률 프로덕트 서비스 기획 부문 · PRD v2.0 · 2026-05-22*
