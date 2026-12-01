# Gros19 · AI Automation & Full-Cycle Developer

RAG evaluation, LLM agent tooling, and production backends — measured, not claimed.
With a paper's structure re-implemented on Korean data, and the numbers published with their conditions.

**한국어** · RAG 검색 품질 실측 · LLM 에이전트 · 백엔드/인프라. 논문 구조를 직접 다시 구현해 한국어 데이터로 재고, 조건과 함께 수치를 공개합니다.

---

## 🔗 Hub

| | Link |
|---|---|
| 📄 **Portfolio / CV** (career, case studies with measured numbers) | **https://gros19.github.io/my-profile/** |
| 🛒 **Kmong** — AI agent RAG automation build (from ₩490,000) | https://kmong.com/gig/882081 |
| 🛒 **Kmong** — Vibe-coding production readiness: deploy · payment · security (from ₩590,000) | https://kmong.com/gig/882641 |
| 📚 **Gumroad** — free RAG/BRAG starter sample (PDF + Python demo) | https://aiget.gumroad.com |
| ✍️ **Dev.to** — English write-ups, "Building AI automation in public" | https://dev.to/aiget |
| 🇰🇷 **Tistory** — 한국어 실측 기록 · 개발 노트 | https://gos19.tistory.com |

## 🧪 Case studies (measured in public)

**Stale revisions outrank current ones** — Apple BRAG chunk-utility reranking re-implemented on 60 Korean revisioned chunks (e5-small, 2 vCPU, no GPU):

| R@1 | stale chunk ranked #1 | R@5 |
|---|---|---|
| 50.0% → **83.3%** | 47.2% → **0%** | 97.2% → **100%** |

Deleting old revisions made it worse (11.1%) — the fix is weighting, not deletion.
[Korean write-up](https://gos19.tistory.com/entry/rag-brag-apple-60chunks) · [English write-up](https://dev.to/aiget/why-your-internal-rag-chatbot-answers-with-last-years-price-table-2f4e)

**One "accuracy" number hides the bottleneck** — MGMem long-term memory retrieval on 240 synthetic Korean sessions / 1,200 utterances: session R@1 55.4% → 65.4%, R@5 66.2% → 83.3%, while paraphrase-type questions stayed at **18.3%** against 92.5% for name-type questions. Zero generation calls.
[Korean write-up](https://gos19.tistory.com/entry/같은-RAG가-925와-183를-오갑니다-—-한국어-대화-240세션-실측)

## 🛠 Stack

`Python` `FastAPI` `LangGraph` `LangChain` `React Native` `Next.js` `Spring Boot` `Supabase` `PostgreSQL` `Redis` `Kubernetes` `Docker` `Jenkins` `ArgoCD`

## 📦 Selected repositories

| Repo | What it is |
|---|---|
| [outsourcing-demos](https://github.com/Gros19/outsourcing-demos) | Two running demos: multi-tenant RAG support chatbot + 10-second AI automation audit app |
| [aiget-webops-mcp](https://github.com/Gros19/aiget-webops-mcp) | Browser-automation runner on top of chrome-devtools-mcp: one JSON scenario does admin-page lookup → table extract → publish → link check, with a 7-class failure report and evidence hashes. Standard library only, 58 tests |
| [gemini-web2api-go](https://github.com/Gros19/gemini-web2api-go) | Gemini web → OpenAI-compatible + native Gemini API, self-hosted, single Go binary |
| [my-profile](https://github.com/Gros19/my-profile) | Source of the portfolio site above |

## 📬 Contact

- Email: aiget0924@gmail.com
- Kmong: [@GCODER](https://kmong.com/@GCODER)

---

### 한국어

RAG 검색 품질을 직접 재서 고치는 일, LLM 에이전트 업무 자동화, 백엔드·인프라를 합니다.
논문의 구조를 그대로 다시 구현해 한국어 데이터로 측정하고, 측정 조건을 함께 공개합니다.

- **포트폴리오(이력·케이스 스터디)**: https://gros19.github.io/my-profile/
- **크몽 외주**: [AI 에이전트 RAG 사내 업무 자동화 구축](https://kmong.com/gig/882081) · [바이브코딩 결과물 상용화 — 배포·결제·보안 점검](https://kmong.com/gig/882641)
- **무료 실측 샘플(Gumroad)**: https://aiget.gumroad.com
- **영문 글(Dev.to)**: https://dev.to/aiget · **한국어 기록(Tistory)**: https://gos19.tistory.com
- **웹 자동화 러너(GitHub)**: [aiget-webops-mcp](https://github.com/Gros19/aiget-webops-mcp) — 관리자 페이지 조회·표 추출·발행·링크 검증을 시나리오 JSON 하나로 반복 실행하고 실패 7분류·증빙 해시를 남깁니다. 역할+이름 지목 **2/2 vs 위치 지목 0/2**(같은 코드·두 레이아웃) · 로그인 세션 주입 **5/5** · 프로세스 재사용으로 시나리오 1건당 **약 1.0초** 절감 · 단위 테스트 **58 passed**

모든 수치는 합성 한국어 데이터 · 2 vCPU 환경에서 직접 측정한 값이며, 측정 조건 안에서만 유효합니다. 재현 스크립트와 측정표는 요청 시 함께 전달합니다.
