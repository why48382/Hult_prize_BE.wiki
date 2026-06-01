<img width="572" height="742" alt="스크린샷 2026-05-28 010140" src="https://github.com/user-attachments/assets/092038b1-685c-47df-a559-3938c29ce529" />

## STT 서비스 개선 (Whisper → GCP Speech-to-Text)

기존 로컬 Whisper 모델 기반 STT에서 GCP Speech-to-Text API로 전환하여 응답시간과 정확도를 동시에 개선했습니다.

### 개선 배경

- 20대 화자 기준으로도 인식 실패 케이스 다수 발생
- CPU 기반 로컬 추론으로 평균 6초 이상 응답 지연

### 개선 결과 (19개 샘플 기준)

| 항목 | 개선 전 | 개선 후 |
|------|--------|--------|
| 평균 응답시간 | 6.03초 | 2.91초 |
| 정확도 | 63% | 84% |

### 추가 개선 사항

- 구매 항목 파싱 결과에 카테고리 분류 추가 (식품 / 생활용품 / 의약품/건강 등)
- 기존 items 반환 없던 구조에서 `itemName`, `itemQuantity`, `category` 반환으로 확장