## 1. 목적
- 텍스트 생성 모델 및 임베딩 모델을 각각 독립된 로컬 추론 서버로 배포
- FastAPI + Docker 기반으로 REST API 형태의 서비스화 구현
- 최종적으로는 GCP GPU VM에 배포하여 실제 서비스에서 활용 가능하도록 준비

## 2. 전체 시스템 구조
```
사용자  → FastAPI 서버 1 (embedder) → 임베딩 추출 (CPU)
        → FastAPI 서버 2 (text-generator) → 텍스트 생성 (GPU)
        → 통합 메인 서버(main-server)에서 결과 병합 및 반환 예정
```

## 3. 구성 및 배포 방식

### 3.1 폴더 구조
```
6-nemo-ai/
├── embedder/             # 임베딩 서버 (CPU)
│   ├── app/
│   │   ├── main.py       # FastAPI 서버 실행
│   │   └── model.py      # SentenceTransformer 기반 추론 로직
│   ├── Dockerfile
│   └── requirements.txt
│
├── text-generator/       # 텍스트 생성 서버 (GPU)
│   ├── app/
│   │   ├── main.py       # FastAPI 서버 실행
│   │   └── model.py      # Transformers 기반 LLM 추론
│   ├── Dockerfile
│   └── requirements.txt
```
### 3.2 Dockerfile 구조 (두 모델 공통)
```
FROM python:3.10-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --upgrade pip && pip install -r requirements.txt
COPY ./app /app
EXPOSE 800x
CMD ["uvicorn", "main:app", "--host", "0.0.0.0", "--port", "800x"]
```

### 3.3 실행 방식
```
# 빌드
docker build -t embedder .         # 또는 text-generator

# 실행
docker run -p 8002:8002 embedder   # 또는 8003:8003 text-generator
```

### 3.4 GCP GPU VM 배포 준비
- `text-generator`는 CPU 환경에서는 실행 불가 → GCP L4 GPU 인스턴스 필요
- NVIDIA Container Toolkit 설치 필요:

## 4. 장점 및 한계 분석

| 항목 | FastAPI + Docker 방식 |
|------|------------------------|
| **장점** | - 서버 간 완전 분리 (독립 배포 및 관리 가능)<br>- 개발자가 코드 레벨로 직접 제어 가능<br>- Swagger UI 자동 제공 (테스트 편리)<br>- GCP 배포에 용이 |
| **단점** | - 대규모 요청 시 병렬 처리 한계 (스레딩/큐 필요)<br>- text-generator 모델 로딩 시 초기 지연 있음 |

## 5. 결론 및 채택 여부

- **이번 프로젝트에서는 FastAPI + Docker 방식 채택 유지**
- 이유:
    - 팀원 전원이 구조를 이해하고, 기능을 쉽게 확장·통합 가능
    - GCP 배포 시 GPU VM 환경에 적합
- 향후 성능 이슈 발생 시 TGI, vLLM, TorchServe로의 전환도 열어둘 것