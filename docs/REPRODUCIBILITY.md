# 재현성 및 공개 범위

## 현재 공개 구현

- Entry point: `src/predict_monthly_returns.R`
- Language: R
- Packages: `tidyverse`, `lubridate`, `randomForest`
- Input: `data/merged_50stocks_fx_multi.csv`
- Required columns: `종목`, `일자`, `ret`, `fore_chg`, `USD_ret`

## 검증 상태

| 항목 | 상태 |
|---|---|
| 입력 컬럼 계약 문서화 | 완료 |
| 실제 원본 데이터 공개 | 미포함 |
| 원본 데이터 출처 및 재배포 권한 | 추가 확인 필요 |
| 공개 R 스크립트 정적 검토 | 수행 기록 있음 |
| CI R 구문 검사 | GitHub Actions에서 실행 |
| 원본 데이터로 공개 R 스크립트 실행 | 확인 (R 4.4.3, tidyverse 2.0.0, randomForest 4.7-1.2, 2026-12-27) |
| 과거 예측 성능의 독립 재현 | 미검증 |

## 해석 시 주의

- 공개 R 스크립트는 고정 `sector_map`을 사용하며 원 프로젝트의 K-Means 군집화를 구현하지 않습니다.
- 공개 스크립트는 원 연구 파이프라인 전체를 재현하지 않습니다.
- 원본 데이터가 없으므로 이 저장소만으로 과거 성능을 재계산할 수 없습니다.
- 변수의 단위와 산출 방식은 원본 데이터 출처에서 다시 확인해야 합니다.
- 중복된 `(종목, 일자)` 키는 월별 평균에 영향을 줄 수 있으므로 입력 전에 확인해야 합니다.

## 실행

```bash
Rscript requirements.R
Rscript src/predict_monthly_returns.R        # 시드 42
Rscript src/predict_monthly_returns.R 7      # 다른 시드로 반복
```

위 명령은 로컬 입력 파일이 준비되어 있고 데이터 사용 권한이 확인된 경우에만 실행합니다.

GitHub Actions는 R 소스 구문을 검사합니다. CI 성공은 모델 성능, 데이터 품질, 전체 실행 또는 논문의 결과를 검증했다는 뜻이 아닙니다.

## 공개하지 않는 자료

- 원본 주가·환율·외국인 보유 데이터
- 팀 내부 통합 CSV와 미공개 파생 데이터
- 재배포 권한이 확인되지 않은 발표자료·보고서·논문 PDF
- 인증정보 및 로컬 환경 파일
