## 1. LLM 로컬 모델 비교 분석
Gemini API 기반 모델에서 로컬 추론으로 전환하기 위해 다음과 같은 Hugging Face 기반 모델들을 테스트하였다:
- google/gemma-3-1b-it
- google/gemma-3-4b-it
- Qwen/Qwen2.5-3B-Instruct
- kakaocorp/kanana-nano-2.1b-instruct
- naver-hyperclovax/HyperCLOVAX-SEED-Text-Instruct-1.5B

각 모델은 동일한 텍스트 생성 과제를 기준으로 CPU/GPU 환경에서 추론 시간, VRAM 사용량, 결과 품질을 비교하였다.

<br>

## 2. 모델 선정 기준

평가 항목 | 설명
-- | --
추론 속도 | 짧은 응답 시간 확보 (1건 기준 30초 이내)
메모리 효율성 | 24GB 이하 GPU에서 무리 없이 실행 가능
응답 품질 | 문맥 자연스러움, 주제 적합성, 명사형 종결 등
API 연동성 | vLLM 연동 및 FastAPI 연계 용이성
양자화 가능 여부 | 4bit/8bit 등 양자화 가능 여부와 효과

<br>

## 3. 모델별 성능 비교 (GPU: GCP L4, A100 환경 기준)

Model | 추론 시간 (1건) | GPU 메모리 사용 | 응답 품질 | 비고
-- | -- | -- | -- | --


<br>

## 4. 병목 요소 분석

<br> 

## 5. 적용 최적화 기법

기법 | 기대 효과
-- | --
4-bit 양자화 | VRAM 25~40% 절감
vLLM 엔진 사용 | 병렬 추론 최적화, KV 캐시 활용
FastAPI 분리 서빙 | 요청 처리 안정성 증가
후처리 로직 적용 | 명사형 마무리, 문법 정제

## 6. 모델 선정 및 결론
✅ 최종 선정 모델: **google/gemma-3-4b-it**

- 선정 사유:

   - GPU 환경에서의 추론 속도 및 VRAM 소비 적정

   - 한국어 문장 생성 품질 우수 (요약, 설명, 커리큘럼 모두 적용)

   - vLLM 및 FastAPI 연동 테스트 완료

## 7. 향후 개선 방향
- Gemma 모델 양자화 버전 적용으로 응답 시간 추가 단축 실험
- 후처리 로직 통합 자동화로 품질 일관성 확보
- 추론 캐싱/멀티 GPU 구성 고려