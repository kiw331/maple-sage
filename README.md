# MapleSage

RAG 기반 메이플스토리 강화 정보 특화 AI 챗봇.
스타포스, 잠재능력(큐브), 에디셔널, 어빌리티, 추가옵션 등 강화 시스템을 쉽게 설명하고, 기댓값을 정확히 계산해 주는 서비스를 목표로 합니다.

## 핵심 원칙

- **RAG는 설명과 지식**에 사용합니다. (시스템 설명, 용어, 추천 전략, 패치 변경점)
- **기댓값은 LLM이 계산하지 않고** 결정론적 계산 코드를 Tool로 호출합니다.
- 모든 답변에 **출처와 기준 패치 버전**을 표시합니다.

## 기술 스택

| 영역 | 스택 |
|---|---|
| Backend | Python, FastAPI |
| Frontend | Next.js, TypeScript |
| LLM | Claude (Tool use) |
| Vector DB | PostgreSQL + pgvector (예정) |
| 통신 | REST + SSE(스트리밍) |

## 구조

```
maple-sage/
├─ backend/      FastAPI 서버 (챗 API, RAG, 계산기)
├─ frontend/     Next.js + TypeScript 챗 UI
├─ data/         수집/정제된 문서, 확률표 (원본은 git 제외)
└─ docs/         개요, 설계 문서
```

## 실행 (백엔드)

```powershell
cd backend
python -m venv .venv
.venv\Scripts\Activate.ps1
pip install -r requirements.txt
uvicorn app.main:app --reload
```

## 로드맵

1. 스타포스 기댓값 계산기
2. RAG 파이프라인 (수집 → 청킹 → 임베딩 → 검색)
3. 챗 API + 질문 라우터(개념/계산 분기)
4. Next.js 챗 UI
5. 큐브, 어빌리티 등 계산기 확장, 평가셋 구축

자세한 내용은 [docs/overview.md](docs/overview.md)를 참고하세요.
