# 🧠 NeMo Chatbot QLoRA 모델 비교 문서 (v1 ~ v3)

`nemo-chatbot-qlora-v1 ~ v3` 모델은 모두 `google/gemma-3-4b-it`을 기반으로 4bit QLoRA 방식으로 학습되었습니다.  
이 문서는 각 버전의 학습 설정, 하이퍼파라미터, EarlyStopping 조건 및 개선 사항을 중심으로 비교합니다.

---

## ✅ 공통 기반

- **Base Model:** `google/gemma-3-4b-it`
- **Precision:** `4bit` (`load_in_4bit=True`)
- **torch_dtype:** `float16`
- **Tokenizer:** `pad_token = eos_token`
- **Trainer:** `trl.SFTTrainer`
- **Config:** `trl.SFTConfig`
- **Task Type:** `CAUSAL_LM`
- **Training Framework:** Hugging Face + PEFT + TRL

---

## 🔄 버전 간 차이 요약

| 항목 | v1 | v2 | v3 |
|------|----|----|----|
| **학습 Epochs** | 4 | **10** | 6 |
| **learning_rate** | 5e-5 | **3e-4** | 3e-4 |
| **early stopping** | ❌ 없음 | ✅ (patience: 2) | ✅ (patience: **1**) |
| **LoRA rank (r)** | 8 | 8 | 8 |
| **target_modules** | 기본 + gate/o_proj | 동일 | 동일 |
| **batch size** | 8 | 8 | 8 |
| **gradient_accum steps** | 2 | 2 | 2 |
| **save_strategy** | epoch | epoch | epoch |
| **eval_strategy** | epoch | epoch | epoch |
| **max_seq_length** | 512 | 512 | 512 |
| **wandb logging** | ❌ 미사용 | ✅ | ✅ |
| **run_name** | qlora-gemma3b-v1 | qlora-gemma3b-v2 | qlora-gemma3b-v2 |

> 📝 v2와 v3는 같은 run_name을 사용했지만, 실질적으로는 다른 실험으로 진행됨

---

## 🔍 v1 상세

- **학습 목적:** 최초 QLoRA 실험용 베이스라인
- **학습 epoch:** 4
- **learning rate:** 5e-5
- **wandb 미사용**
- **early stopping:** 미사용
- **비고:** 안정성보다 구조 검증에 초점

---

## 🔍 v2 상세

- **학습 epoch:** 10
- **learning rate:** 3e-4
- **early stopping:** ✅ (patience: 2, 기준: eval_loss)
- **wandb 활성화** (`run_name = "qlora-gemma3b-v2"`)
- **비고:** 장기 학습, 고속 수렴 목적. 평가 기반 저장 전략 포함

---

## 🔍 v3 상세

- **학습 epoch:** 6
- **learning rate:** 3e-4 (v2와 동일)
- **early stopping:** ✅ (patience: 1, 더 빠른 조기 종료)
- **비고:** v2 대비 학습시간 단축 + 실전용 경량 설정

---

## 📌 총평

| 모델 | 특징 | 추천 사용처 |
|------|------|--------------|
| `qlora-v1` | QLoRA 파이프라인 검증용 | 내부 테스트, 구조 검증 |
| `qlora-v2` | 장시간 학습, 고속 수렴 | 성능 실험, 안정적 수렴 평가 |
| `qlora-v3` | 빠른 학습 종료, 실전 적합 | 실제 사용 가능한 경량 모델 |

---

## 📎 참고 사항

- 모든 모델은 LoRA 적용 이후 `model.print_trainable_parameters()`를 통해 파라미터 수를 확인
- 학습/검증 데이터셋은 `text` 필드를 포함해야 함
- 모델 저장 경로는 `./qlora_gemma3_output`
- 평가 조건 미설정 시 early stopping 및 모델 저장이 비활성화됨

