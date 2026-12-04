# 개발 과정과 모델 선택

[Wiki 홈](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/wiki)

## 10월 · 한 시간 시제품에서 출발

- 처음에는 현재 재고·다음 1시간의 부족 위험·거리를 비교했습니다. 10월 27일 사전발표에서 **사용자가 이용 예정 정각을 고르는 1·2·3시간 서비스**로 범위를 넓혔습니다. [과제계획](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/wiki/Proposal)
- 과거 재고 파일의 첫 관측행을 보존하고, **관측 누락과 실제 0대**를 구별했습니다. 대여소 식별자·좌표의 적용 기간을 대조하고 기상 자료는 기준 정각에 알 수 있었던 발표본을 사용했습니다. [데이터 출처와 검수](https://app.notion.com/p/40ca36241812817fa670ede35cc184d6)

## 10~11월 · 입력과 학습 방식을 바꿔 비교

![1시간 예측 8개 실험의 전체 F1, 평균 정밀도, Brier 점수](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/assets/experiment-families.png?raw=true)

- **질문** · 현재 재고 외에 주변 대여소, 기상, 과거 같은 시각의 수량 패턴을 쓰면 1시간 뒤 고갈을 더 잘 구별할 수 있을까요?
- **비교** · 대표 8개 실험에 동일한 개발 평가 4,059,021행을 적용했습니다. F1은 판정 결과, AP는 위험 순위의 품질, Brier는 확률 오차를 보여줍니다. 입력과 알고리즘을 함께 바꾼 행도 있어 개별 특징 하나의 효과로 단정하기는 어렵습니다. [8개 실험 집계 CSV](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/assets/experiment-families.csv)
- **결과** · P51 입력을 쓴 XGBoost의 전체 F1은 76.39%, P51 LightGBM은 76.44%, 과거 3주 프로필을 쓴 P53은 76.49%였습니다. 신경망 TabM의 가중 단일 출력 실험은 제한된 반복수에서 76.28%였습니다.

## 11월 · 날짜별로 결과가 흔들리는지 확인

![P51, 저재고 가중 P51, XGBoost, P53의 61일 일별 F1 박스플롯](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/assets/daily-f1-boxplot.png?raw=true)

- **점 하나는 하루**입니다. 네 후보 모두 같은 61일을 사용했습니다. 날짜마다 관측 수와 실제 고갈 건수를 대조하고, 일별 혼동행렬에서 F1을 다시 계산했습니다. 상자는 가운데 50%, 굵은 선은 중앙값입니다. [날짜별 TP·FP·FN·TN과 F1](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/assets/daily-f1.csv)
- **해석** · P51의 일별 중앙값은 75.23%, P53은 75.35%로 두 분포가 크게 겹칩니다. 전체 기간의 작은 차이를 모든 날의 일관된 승리로 해석할 수는 없습니다.

## 신규 고갈을 더 잡기 위해 치른 비용

![가중치와 학습기를 바꿨을 때의 현재 양수 재고 오경보와 신규 고갈 탐지 건수](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/assets/model-tradeoffs.png?raw=true)

- **신규 고갈**은 현재 1대 이상이지만 목표 정각에 0대가 된 경우입니다. 각 후보의 고정된 주 판정 기준으로 122,972건의 실제 신규 고갈을 비교했습니다. [모델별 기준·탐지·오경보 집계](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/assets/model-operating-points.csv)
- **가중 P51**은 P51보다 신규 고갈을 14,403건 더 잡았고, 현재 양수 재고에서 오경보가 28,104건 더 발생했습니다.
- **P53**은 P51보다 776건 더 잡으면서 오경보가 1,010건 늘었습니다. Brier는 0.04021에서 0.04008로 낮아졌습니다. 전체 F1과 이 비용을 함께 보고 **1시간 P53**을 선택했습니다. 2시간은 P51, 3시간은 P48을 사용합니다. [모델 실험·선택 기록](https://app.notion.com/p/40ca36241812819dbadceb7cdbb8a49a)

## 확률을 화면에 내기 전 남긴 실험 원본

![11월 개발 당시 세 예측 간격의 가용 확률 분포를 기록한 원본 그래프](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/assets/archived-probability-distribution.png?raw=true)

- **11월 9일 분석 원본**입니다. 당시 기준 조합은 1시간 P51·2시간 P51·3시간 P48이었습니다. 가용 확률이 높은 구간에 관측이 몰려 있어, 다음 단계에서 구간별 예측과 실제 가용 비율을 대조했습니다. [최종 1시간 P53 보정 곡선](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/wiki/Evaluation)

## 11~12월 · 모델에서 실제 화면까지

- **모의 API**로 프론트와 백엔드가 먼저 연동한 뒤, 11월 26일 새 체크아웃에서 저장 모델의 세 간격 예측과 추천을 확인했습니다. [실모델 연결 PR](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/pull/5) · [팀 연동 기록](https://app.notion.com/p/40ca36241812815d9221d9cb9a4b7d78)
- **통합 QA**에서는 검색 → 추천 → 상세 조회를 확인했습니다. 정각에 갱신 작업과 조회가 겹치는 문제는 계산과 결과 교체를 분리해 검증했습니다. [지역별 QA와 지연 비교](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/wiki/Web-Integration) · [수정 PR](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/pull/10)
- **팀 회의**에서 역할과 계정·즐겨찾기 범위를 정했습니다. 기업 멘토링은 진행하지 않아도 된다는 안내를 받아 별도로 진행하지 않았습니다. [회의·결정 기록](https://app.notion.com/p/3ffa3624181281dab6e1e344d6ec4928)
