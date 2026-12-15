<div align="center">

# chanyeong

### 근거를 찾고, 답변을 검증하는 AI·LLM 개발

RAG · Document QA · LLM Evaluation · Fine-tuning

[포트폴리오 보기](https://github.com/chanyeongg3-design/portfolio) · [학습 기록](https://github.com/chanyeongg3-design/LLM_study)

</div>

---

## About

문서에서 **근거를 찾는 과정**과 **답변을 생성하는 과정**을 나누어 분석합니다. 실험 결과를 비교하고, 품질과 지연을 함께 고려해 설계를 선택합니다.

## Featured Projects

### 01 · 기업 공시 QA

기업 공시 문서의 표와 각주를 반영해 질문에 답하는 시스템

- **기여** · 데이터 분석, QLoRA 실험, 검색·확인 질문 비교, 문맥 조립 및 평가
- **접근** · 검색에는 짧은 청크를 유지하고, 표와 각주가 보존되도록 답변 문맥을 넓게 조립
- **결과** · Dev 120 기준 완전 충족률 **61.7% → 70.8%**, 요구 항목 누락 **30건 → 11건**

[프로젝트 상세와 평가 근거 →](https://github.com/chanyeongg3-design/portfolio)

### 02 · 해운 문서 RAG Q&A

해운 PDF 문서에서 질문에 필요한 페이지를 검색하는 시스템

- **기여** · 검색 모듈 3종과 페이지·문서 단위 평가기 구현
- **접근** · 의미 검색과 키워드 검색을 결합하고, 검색 후보를 재정렬
- **결과** · 동일 56문항 기준 페이지 Recall@5 **61.9% → 67.6%**

[프로젝트 상세와 평가 근거 →](https://github.com/chanyeongg3-design/portfolio) · [팀 저장소 →](https://github.com/kant-proj3-team3/shipping_rag)

> 수치는 각 프로젝트의 평가 환경에서 측정했습니다. Recall@5는 검색 재현율이며 최종 답변 정확도와는 다릅니다.

## More Work

- **[한국어 뉴스 분류 실험](https://github.com/chanyeongg3-design/korean-news-llm-classification)** · Ollama를 활용한 Qwen3 4B와 Gemma 3 4B 분류 비교
- **[DevDesk](https://github.com/chanyeongg3-design/KANT-PROJECT-2)** · FastAPI, 프롬프트 엔지니어링, LangChain 기반 개발팀 지원 어시스턴트
- **[LLM Study](https://github.com/chanyeongg3-design/LLM_study)** · 머신러닝 기초부터 RAG, 파인튜닝, AI Agent까지의 학습 및 실습 기록

---

<div align="center">

[개인 기여와 실험 과정 자세히 보기 →](https://github.com/chanyeongg3-design/portfolio)

</div>
