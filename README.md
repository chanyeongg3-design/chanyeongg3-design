<div align="center">

<img width="100%" src="https://capsule-render.vercel.app/api?type=waving&color=0:10223d,50:315c91,100:6a8dc1&height=200&section=header&text=CHANYEONG&fontSize=42&fontColor=ffffff&fontAlignY=40&desc=Building%20AI%20with%20Evidence&descAlignY=65&descSize=17" alt="Chanyeong | Building AI with Evidence" />

### 근거를 찾고, 답변을 검증하는 AI·LLM 개발

문서 검색부터 답변 생성까지, 실험과 평가를 통해 더 나은 방법을 찾습니다.

<a href="https://github.com/chanyeongg3-design/portfolio"><img src="https://img.shields.io/badge/PORTFOLIO-315C91?style=for-the-badge&logo=github&logoColor=white" alt="Portfolio" /></a>
<a href="https://github.com/chanyeongg3-design/LLM_study"><img src="https://img.shields.io/badge/LEARNING_LOG-6A8DC1?style=for-the-badge&logo=bookstack&logoColor=white" alt="Learning log" /></a>

<br />

**RAG** &nbsp; · &nbsp; **Document QA** &nbsp; · &nbsp; **LLM Evaluation** &nbsp; · &nbsp; **Fine-tuning**

</div>

---

## About Me

문서에서 **근거를 찾는 단계**와 **찾은 근거로 답하는 단계**를 나누어 분석합니다. 실험 결과를 비교하고 품질과 지연을 함께 고려해 설계를 선택합니다.

### Tech & Practice

**Language & API**  
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) ![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white) ![Pydantic](https://img.shields.io/badge/Pydantic-E92063?style=flat-square&logo=pydantic&logoColor=white) ![HTTPX](https://img.shields.io/badge/HTTPX-315C91?style=flat-square) ![asyncio](https://img.shields.io/badge/asyncio-315C91?style=flat-square)

**LLM & Fine-tuning**  
![LangChain](https://img.shields.io/badge/LangChain-1C3C3C?style=flat-square&logo=langchain&logoColor=white) ![Ollama](https://img.shields.io/badge/Ollama-2F3A4A?style=flat-square&logo=ollama&logoColor=white) ![QLoRA](https://img.shields.io/badge/QLoRA-7655A3?style=flat-square) ![PEFT](https://img.shields.io/badge/PEFT-7655A3?style=flat-square) ![Qwen](https://img.shields.io/badge/Qwen-615CED?style=flat-square) ![Gemma](https://img.shields.io/badge/Gemma-4285F4?style=flat-square)

**Retrieval & Evaluation**  
![RAG](https://img.shields.io/badge/RAG-166A70?style=flat-square) ![Qdrant](https://img.shields.io/badge/Qdrant-DC244C?style=flat-square) ![Hybrid Search](https://img.shields.io/badge/Hybrid_Search-166A70?style=flat-square) ![Reranking](https://img.shields.io/badge/Reranking-166A70?style=flat-square) ![Evaluation](https://img.shields.io/badge/Retrieval_Evaluation-166A70?style=flat-square)

**Prompt & Tools**  
![Function Calling](https://img.shields.io/badge/Function_Calling-496481?style=flat-square) ![JSON Schema](https://img.shields.io/badge/JSON_Schema-496481?style=flat-square) ![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white) ![GitHub](https://img.shields.io/badge/GitHub-181717?style=flat-square&logo=github&logoColor=white)

<sub>프로젝트 구현과 실험·학습에 사용한 기술입니다. 구체적인 역할과 평가 근거는 아래 프로젝트에서 확인할 수 있습니다.</sub>

<br />

## Selected Projects

### 01 &nbsp; 기업 공시 QA

> 기업 공시 문서의 표와 각주를 반영해 질문에 답하는 시스템

**기여** &nbsp; 데이터 분석 · QLoRA 실험 · 검색과 확인 질문 비교 · 문맥 조립 · 평가

**문제와 접근** &nbsp; 짧은 청크에서 표의 행과 각주가 누락되는 문제를 확인했습니다. 검색 방식은 유지하면서 답변에 전달하는 문맥을 넓게 조립했습니다.

**평가 결과** &nbsp; Dev 120 완전 충족률 **61.7% → 70.8%** · 요구 항목 누락 **30건 → 11건**

[개인 기여와 평가 근거 보기 →](https://github.com/chanyeongg3-design/portfolio)

<br />

### 02 &nbsp; 해운 문서 RAG Q&A

> 해운 PDF 문서에서 질문에 필요한 페이지를 검색하는 시스템

**기여** &nbsp; 검색 모듈 3종 · 페이지 및 문서 단위 평가기 구현

**문제와 접근** &nbsp; 관련 문서를 찾아도 정확한 페이지를 놓치는 문제를 해결하기 위해 의미 검색과 키워드 검색을 결합하고 후보를 재정렬했습니다.

**평가 결과** &nbsp; 동일 56문항 기준 페이지 Recall@5 **61.9% → 67.6%**

[개인 기여와 평가 근거 보기 →](https://github.com/chanyeongg3-design/portfolio) &nbsp; · &nbsp; [팀 저장소 →](https://github.com/kant-proj3-team3/shipping_rag)

<sub>수치는 각 프로젝트의 평가 환경에서 측정한 결과입니다. Recall@5는 검색 재현율이며 최종 답변 정확도와 다릅니다.</sub>

---

## More Work

- **[한국어 뉴스 분류 실험](https://github.com/chanyeongg3-design/korean-news-llm-classification)** &nbsp; Ollama로 Qwen3 4B와 Gemma 3 4B의 분류 성능 비교
- **[DevDesk](https://github.com/chanyeongg3-design/KANT-PROJECT-2)** &nbsp; FastAPI, 프롬프트 엔지니어링, LangChain 기반 개발팀 지원 어시스턴트
- **[LLM Study](https://github.com/chanyeongg3-design/LLM_study)** &nbsp; 머신러닝 기초부터 RAG, 파인튜닝, AI Agent까지의 학습과 실습 기록

<br />

<div align="center">

**더 자세한 실험과 설계 과정이 궁금하다면**

<a href="https://github.com/chanyeongg3-design/portfolio"><img src="https://img.shields.io/badge/EXPLORE_MY_PORTFOLIO-315C91?style=for-the-badge&logo=github&logoColor=white" alt="Explore my portfolio" /></a>

</div>
