### 📌 개요

본 문서는 기존 **Gemini API 기반의 모임 정보 생성 기능(v1)**을, **로컬 LLM 기반 추론 구조(v2)**로 전환한 기술적 마이그레이션 과정을 정리한 것이다.
이전에는 외부 API 호출 방식으로 AI 응답을 생성했으나, 현재는 직접 배포한 로컬 모델(Gemma-3-4b-it)을 기반으로 추론을 수행한다.

### 🧩 v1 구조 (Gemini API 기반)
항목 | 내용
-- | --
사용 모델 | Gemini Pro (Google API)
호출 방식 | HTTP POST → generative_model.generate_content()
응답 구조 | JSON 내 candidates[0].content.parts[0].text
응답 시간 | 약 6~10초
과제 | API 호출 비용, 호출 제한, 인터넷 연결 의존, 커스터마이징 불가

### 🔧 v2 구조 (로컬 모델 기반, vLLM)3
항목 | 내용
-- | --
사용 모델 | google/gemma-3-4b-it (Hugging Face)
서빙 방식 | 로컬 vLLM 서버 + FastAPI 연동
추론 요청 | FastAPI 서버 내부 HTTP 비동기 요청 (POST /v1/completions)
응답 구조 | res.json()["choices"][0]["text"]
응답 시간 | 평균 25~27초 (병렬화 후)
장점 | 커스터마이징 자유, 비용 없음, 로컬 최적화 가능


