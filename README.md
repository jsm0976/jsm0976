### 장성민 · Seongmin Jang

연세대학교 미래캠퍼스 소프트웨어학부 재학.  
실제 환경에서 틀리지 않는 AI 시스템을 설계하고 검증합니다.  
법률 RAG, 뇌파(EEG) 신호 제어, 의료 데이터(OMOP-CDM · PHR)처럼 오답의 비용이 큰 영역을 다룹니다.

- **Portfolio / CV:** https://jsm0976.github.io
- **Email:** jsm0976@yonsei.ac.kr

---

#### Highlights

- **2026 AI-라운드업 최우수상 (2등 · 한국산업기술진흥원장상)** — 연세대학교 `Fact Law` 팀 (Upstage 연계) · [연세소식](https://mirae.yonsei.ac.kr/wj/1362/subview.do?enc=Zm5jdDF8QEB8JTJGYmJzJTJGd2olMkYxODAlMkY5NDQ5NjYlMkZhcnRjbFZpZXcuZG8lM0ZwYWdlJTNEMSUyNmZpbmRUeXBlJTNEJTI2ZmluZFdvcmQlM0QlMjZmaW5kQ2xTZXElM0QlMjZmaW5kT3Bud3JkJTNEJTI2cmdzQmduZGVTdHIlM0QlMjZyZ3NFbmRkZVN0ciUzRCUyNnBhc3N3b3JkJTNEJTI2) · [베리타스알파](https://www.veritas-a.com/news/articleView.html?idxno=642326)
- **2026 AI 부트캠프 이수 · 장학금 수령** — `PHR분석실무` · `AI기반건강보험빅데이터분석` · `CDM활용의학논문작성`

---

#### Selected Projects

| Project | Role / Contribution | Stack |
| --- | --- | --- |
| **[rubric](https://github.com/jsm0976/rubric)** ([PyPI: `rubric-rag`](https://pypi.org/project/rubric-rag/)) | **단독 제작 (`v0.4.0`)** · 무의존성 RAG 평가·진단(`diagnose`)·산술 검산·별칭 정규화(`--aliases`)·선택형 `judge_fn` 훅·HTML/PR 코멘트 diff·CI 회귀 게이트 (`Fact Law` 2,500q 검증, 16 tests + CI) | Python (stdlib), CLI, PyPI, GitHub Actions |
| **[Fact Law](https://github.com/hwcho1120/AI-Q-A)** (`hwcho1120/AI-Q-A`) | 2,500문항 평가셋(`TestSet 1/2/3`) 설계·정답 키 감사, RAG 정확도·안정성 엔진 V2.3→V2.4 (`TS3 Recall 98.57%`, `2,591q 0 FP`, `626q` A/B 테스트) · **14커밋** | Python, FastAPI, Solar Pro4 / Embedding 2, Document Parse, BM25 · RRF |
| **[MI-Wheelchair-Control](https://github.com/itsjiyunbro/MI-Wheelchair-Control)** (`itsjiyunbro/MI-Wheelchair-Control`) | **PR #2:** `CausalConv1d` + dilated `TCNBlock` 기반 경량 `EEG-TCNet` (5,794 params) 구현·병합 — 16명 held-out 기준 Test Acc `57.85%` (2위, val macro-F1 `0.6698`) | PyTorch, EEG-TCNet, PhysioNet 160Hz, Unity 6.3 LTS |

---

#### Notes

- [rubric 제작기 — 대회용 `grade.py`를 범용 RAG 평가 툴킷으로 독립시키기까지](https://jsm0976.github.io/posts/rubric.html)
- [Fact Law 기술 회고 — “그럴듯한 답”이 아니라 “틀리지 않는 법령 RAG” 만들기](https://jsm0976.github.io/posts/fact-law.html)
- *(작성 예정)* EEG-TCNet 구현기와 Rest 오명령률 트레이드오프 분석
