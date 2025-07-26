# 📦 버전 가이드

## v1.0
- [[v1 개요(추가 예정)|v1_Overview]]
- [[기능 설명(추가 예정)|v1_Features]]
- [[Vertex AI 호출 안정화 회고|[V1] Vertex AI 부하 상황공유]]

## v2.0
- [[v2 개요 (추가 예정)|v2_Overview]]
- [[v2 기능 설명(추가 예정)|v2_Features]]
- [[V2 LangChain 적용여부|[V2] LangChain 적용여부]]
- [[V2 인프라 구성|[V2] AI 인프라 구성 (vLLM 서버 및 FastAPI 서버 분리 운영)]]
- **📌 챗봇 기능** (@chaerheeon)
  - 챗봇 설계 문서
    - [[챗봇 1차 설계 |[V2] 챗봇 1차 자유입력 RAG 챗봇 설계]]
    - [[챗봇 2차 설계|[V2] 챗봇 2차 설계]]
    - [[챗봇 3차 설계 (최종)|[V2] 챗봇 v3 설계 문서]]
  - 챗봇 RAG 설계 문서 
    - [[챗봇 1차 RAG 설계|[V2] 벡터 디비 RAG 구조 설계 문서]]
    - [[챗봇 2차 RAG 설계 (최종)|[V2] RAG 기반 챗봇의 문제와 개선 방향]]
  - 챗봇 스트리밍 문서
    - [[SSE 설계|[V2] SSE(Server‐Sent Events) 도입 보고서]]
    - [[HLS vs HTTP Streaming (SSE) 설계|[V2] LLM 응답 스트리밍 방식 비교 보고서]]
    - [[vLLM to WebSocket (최종)|[V2] vLLM 스트리밍 응답 to WebSocket]]
      - [[챗봇 스트리밍 기술 사양서|[V2] WebSocket 기반 챗봇 스트리밍 기술 사양서 (AI → BE)]]
  - 챗봇 로컬 모델 (Gemma 3 4B 파인튜닝 및 작업)
    - [[텍스트 생성 실패 이슈 분석 보고서|[V2] Gemma 3 4B 텍스트 생성 실패 이슈 분석 보고서]]
    - [[vLLM 기반 Gemma 3 4B 모델 서빙 보고서|[V2] vLLM 기반 Gemma 3 4B 모델 서빙 보고서: GPU 메모리 사용, KV Cache, 양자화 필요성]]
    - [[파인튜닝 LoRA 챗봇 모델 비교 문서|[V2] 챗봇 LoRA 모델 비교 문서 (v1 ~ v4)]]
    - [[파인튜닝 QLoRA 챗봇 모델 비교 문서|[V2] 챗봇 QLoRA 모델 비교 문서 (v1 ~ v3)]]

- **🛠️ 마이그레이션** (@r0mmy)
  - [[LLM 모델 추론 성능 최적화|LLM 모델 추론 성능 최적화]]
  - [[로컬 LLM 모델 전환 과정|로컬 LLM 모델 전환 과정]]

## v3.0
- [[v3 개요(추가 예정)|v3_Overview]]
- [[v2 기능 설명(추가 예정)|v3_Features]]
- **💡 신규 기능**
  - [[개선된 챗봇 구조(추가 예정)|v3_Chatbot_New]]
  - [[추천 시스템 통합(추가 예정)|v3_Recommendation]]
- **🧭 마이그레이션**
  - [[v2 → v3 코드 변경|v3_Migration_Code]]
  - [[환경설정 변화|v3_Migration_Env]]

---

## 📚 공통 문서
- [[자주 묻는 질문|FAQ]]
- [[파인튜닝|[V1.5] [파인튜닝] 기능별 vs 일반적 파인튜닝]]
  - 배포 방식 보고서
    - [[Colab vLLM|[V1.5] [모델 배포 방식] Colab vLLM]]
    - [[GCP|[V1.5] [모델 배포 방식] GCP에 올리기]]
    - [[GCP에 올리기|[V1.5] [모델 배포 방식] GCP에 올리기]]
    - [[Docker 기반 AI 로컬 모델 서버 구축 결과 보고서 (추가 예정)| 없]]
  - 임베딩 모델 교체
    - [[모델 비교 및 변경 사유|[V1.5] [임베딩 모델] 모델 비교 및 변경 사유]]


