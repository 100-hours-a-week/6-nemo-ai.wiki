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
