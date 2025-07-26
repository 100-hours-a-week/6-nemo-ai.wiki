### 개요

본 문서는 기존 **Gemini API 기반의 모임 정보 생성 기능(v1)** 을, **로컬 LLM 기반 추론 구조(v2)** 로 전환한 기술적 마이그레이션 과정을 정리한 것입니다.<br>
이전에는 외부 API 호출 방식으로 AI 응답을 생성했으나, 현재는 Hugging Face 로컬 모델(`gemma-3-4b-it`)을 `vLLM + FastAPI` 구조로 로컬 추론 서버에 구축하였으며,<br>이 과정에서 모델 실험, 성능 비교, 파인튜닝, 배포까지의 전체 과정을 수행하였습다.

<br>

### 🧩 v1 구조 (Gemini API 기반)
항목 | 내용
-- | --
사용 모델 | gemini-2.0-flash
호출 방식 | HTTP POST → generative_model.generate_content()
응답 구조 | JSON 내 candidates[0].content.parts[0].text
응답 시간 | 약 6~10초
과제 | API 호출 비용, 호출 제한, 인터넷 연결 의존, 커스터마이징 불가

<br>

### 🔧 v2 구조 (로컬 모델 기반, vLLM)
항목 | 내용
-- | --
사용 모델 | google/gemma-3-4b-it (Hugging Face)
서빙 방식 | 로컬 vLLM 서버 + FastAPI 연동
추론 요청 | FastAPI 서버 내부 HTTP 비동기 요청 (POST /v1/completions)
응답 구조 | res.json()["choices"][0]["text"]
응답 시간 | 평균 25~27초 (병렬화 후)
장점 | 커스터마이징 자유, 비용 없음, 로컬 최적화 가능

<br>

### 📈 성능 비교 요약
항목 | v1 (Gemini API) | v2 (Gemma + vLLM)
-- | -- | --
응답 시간 | 6~10초 | 25~27초
비용 | 사용량 과금 | 무료 (GCP GPU만 필요)
확장성 | 낮음 | 추후 LoRA, 파인튜닝 가능
오류 대응 | 네트워크 의존 | 로컬 안정성 확보

<br>

## Migration 전환 과정

#### 1. Gemma 모델 GCP 배포 및 초기 추론 테스트
- 환경: GCP L4 GPU
- 결과: 
  - 초기 응답 시간: 약 80초
  - VRAM: 12~14GB
- 의의: 최적화 전 baseline 성능 파악

#### 2. 프롬프트 엔지니어링
- 문제: 문체 일관성 부족, 마크다운 출력, step 누락
- 개선:
  - 문체 통일, 명사형 종결 유도
  - “Step 1~8” 구조 삽입
  - 예시 삽입 및 마크다운 제거
- 결과:
  - 후처리 필요도 현저히 감소
  - 정형화된 출력 구조 확보
- 의의: 파인튜닝 데이터 구조 정의 기준 확보

#### 3. vLLM 연동 성공
- 도입 이유: 고속 추론 + 병렬 처리 
- 실행: `bfloat16`, KV 캐시 설정
- 결과:
  - 단일 요청 응답: 40초
  - 병렬 요청 응답: 25~27초
  - VRAM: 13~14GB
- 의의: 실시간 추론 구조에서 응답 지연 해결

#### 4. 비동기 병렬 처리 적용
- 구성
```
summary_task = asyncio.create_task(generate_summary(prompt))
plan_task = asyncio.create_task(generate_plan(prompt))
result = await asyncio.gather(summary_task, plan_task)
```
- 결과

기능 | 응답 시간 |
-- | -- |
소개글 | 8~10초|
커리큘럼 | 25초|
**병렬 총합** | **25초** |

#### 최종 모델 배포 구조

항목 | 결정 내용
-- | --
최종 모델 | google/gemma-3-4b-it
추론 서버 | vLLM
API 서버 | FastAPI
배포 환경 | GCP L4 GPU → 추후 AWS 이전 예정
구조 | FastAPI → vLLM → 응답 반환
최적화 방식 | Docker 컨테이너 구성, 비동기 처리

<br>

### Migration 의의 및 기술적 가치
- 전체 구조 이관을 통한 자체 AI 추론 인프라 확보
- 비용 절감 및 성능 통제 가능한 로컬 모델 기반 구조로 전환
- 프롬프트 제어 → 후처리 최소화 → 구조화된 텍스트 자동 생성
- 병렬 처리 및 고속 추론 구조 확보 (vLLM + FastAPI)