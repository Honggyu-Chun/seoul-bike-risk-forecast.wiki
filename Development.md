# 개발 과정과 모델 선택

[Wiki 홈](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/wiki)

## 10월 · 한 시간 시제품에서 출발

- 처음에는 현재 재고·다음 1시간의 부족 위험·거리를 비교했습니다. 10월 27일 사전발표에서 **사용자가 이용 예정 정각을 고르는 1·2·3시간 서비스**로 범위를 넓혔습니다. [과제계획](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/wiki/Proposal)
- 과거 재고 파일의 첫 관측행을 보존하고, **관측 누락과 실제 0대**를 구별했습니다. 대여소 식별자·좌표의 적용 기간을 대조하고 기상 자료는 기준 정각에 알 수 있었던 발표본을 사용했습니다. [데이터 출처와 검수](https://app.notion.com/p/40ca36241812817fa670ede35cc184d6)

## 10~11월 · 입력과 학습 방식을 바꿔 비교

![1시간 예측 8개 실험의 F1, 평균 정밀도, Brier 점수](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/assets/experiment-families.png?raw=true)

<sub>**그림 1.** 1시간 예측 대표 8개 실험을 같은 개발 평가 4,059,021행에서 비교. 가로축 화살표는 좋은 방향입니다. 구분선 위는 LightGBM에서 입력을 바꾼 실험, 아래는 학습기를 바꾼 실험입니다.</sub>

- **질문** · 현재 재고 외에 주변 대여소, 기상, 과거 같은 시각의 수량 패턴을 쓰면 1시간 뒤 고갈을 더 잘 구별할 수 있을까요?
- **비교** · F1은 판정 결과, AP는 위험 순위의 품질, Brier는 확률 오차를 보여줍니다. P48·P51·P53은 S 입력에 예보와 목표 시각 이력을 더한 묶음이고, 숫자는 특징 수입니다. 입력과 알고리즘을 함께 바꾼 행도 있어 개별 특징 하나의 효과로 단정하기는 어렵습니다. [8개 실험 집계 CSV](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/assets/experiment-families.csv)
- **결과** · LightGBM에서는 입력을 넓힌 순서대로 세 지표가 함께 좋아졌고, 3주 전 같은 요일을 더한 P53이 F1 76.49%·AP 85.21%·Brier 0.0401로 가장 좋았습니다. P51 입력의 XGBoost(76.39%)는 같은 입력의 LightGBM(76.44%)보다 낮았습니다. S 입력의 TabM 가중 단일 출력(76.28%)은 LightGBM S(75.92%)보다 높았지만, 제한된 반복수로 학습해 P51·P53에는 미치지 못했습니다.

![배포한 세 모델의 특징 묶음별 LightGBM gain 비중](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/assets/feature-gain.png?raw=true)

<sub>**그림 2.** 배포 모델(1시간 P53, 2시간 P51, 3시간 P48)의 특징 묶음별 gain 비중, 로그 축. 묶음 안 특징의 gain을 더했습니다.</sub>

- **현재 재고가 가장 큰 정보입니다.** 1시간 모델에서 gain의 88.2%가 현재 재고에서 나왔습니다. 그래서 현재 재고를 그대로 쓰는 단순 기준도 1시간에는 강합니다.
- **예측 간격이 길수록 이력의 비중이 커집니다.** 현재 재고의 비중은 88.2% → 82.0% → 76.7%로 줄고, 최근 재고 이력은 7.6% → 11.7% → 15.9%, 목표 시각 패턴은 1.2% → 3.0% → 3.4%로 늘었습니다. 기상 예보의 비중은 1% 미만입니다. [묶음별 gain CSV](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/assets/feature-gain.csv)

## 11월 · 날짜별로 결과가 흔들리는지 확인

![1시간 후보 네 모델의 61일 일별 F1과 같은 날 P51 대비 차이](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/assets/daily-f1-boxplot.png?raw=true)

<sub>**그림 3.** 2025년 5~6월 61일. (a) 모델별 일별 F1. (b) 같은 날 P51과의 F1 차이. 점 하나가 하루, 상자는 가운데 50%, 굵은 선은 중앙값입니다.</sub>

- **날짜 효과가 모델 차이보다 큽니다.** (a)에서 일별 F1은 날짜에 따라 70~91% 사이를 움직이고, 네 모델의 분포는 거의 겹칩니다. 날짜마다 관측 수와 실제 고갈 건수를 대조하고 일별 혼동행렬에서 F1을 다시 계산했습니다. [날짜별 TP·FP·FN·TN과 F1](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/assets/daily-f1.csv)
- **같은 날끼리 비교하면 차이가 보입니다.** (b)에서 P53은 61일 중 41일 P51보다 높았고, XGBoost는 25일, 저재고 가중 P51은 하루도 높지 않았습니다. P53의 차이는 대부분 ±0.3%p 안이므로 큰 개선이라기보다 일관된 작은 개선입니다.

## 신규 고갈을 더 잡기 위해 치른 비용

![목표 정각 0대 사례의 구성과 새로 고갈된 사례의 재현율](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/assets/depletion-strata.png?raw=true)

<sub>**그림 4.** 2025년 5~6월 개발 평가. (a) 목표 정각에 0대였던 사례 가운데 기준 시각에도 이미 0대였던 비율과 새로 고갈된 비율, 오른쪽 숫자는 전체 사례 수. (b) 새로 고갈된 사례의 재현율.</sub>

- **F1의 대부분은 ‘이미 빈 곳’에서 나옵니다.** 1시간 뒤 0대인 사례의 75%는 지금도 0대입니다. 현재 재고 유지 방식은 이 사례를 모두 맞히지만, 새로 비는 사례는 정의상 하나도 잡지 못합니다.
- **모델이 더한 가치는 새로 비는 곳입니다.** 선택 모델은 새로 고갈된 사례를 1시간 19.6%, 2시간 28.7%, 3시간 33.6% 잡았습니다. 대신 이미 빈 곳 일부를 0대가 아니라고 판단해 1시간에는 12,809건을 놓쳤습니다. 간격이 길수록 새로 비는 사례의 비중(25% → 40%)이 커져, 현재 재고 유지 대비 개선 폭도 커집니다. [상태별 집계 CSV](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/assets/depletion-strata.csv)

![1시간 후보 네 모델의 현재 양수 오경보와 신규 고갈 재현율](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/assets/model-tradeoffs.png?raw=true)

<sub>**그림 5.** 1시간 후보의 운영점. 각 후보의 고정된 판정 기준에서 현재 1대 이상인 곳의 오경보와 신규 고갈 122,972건의 재현율을 비교했습니다.</sub>

- **가중 P51**은 P51보다 신규 고갈을 14,403건 더 잡았지만, 현재 양수 재고에서 오경보가 28,104건 더 발생해 전체 F1이 75.60%로 낮아졌습니다. [모델별 기준·탐지·오경보 집계](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/assets/model-operating-points.csv)
- **P53**은 P51보다 776건 더 잡으면서 오경보가 1,010건 늘었습니다. Brier는 0.04021에서 0.04008로 낮아졌습니다. 전체 F1과 이 비용을 함께 보고 **1시간 P53**을 선택했습니다. 2시간은 P51, 3시간은 P48을 사용합니다. [모델 실험·선택 기록](https://app.notion.com/p/40ca36241812819dbadceb7cdbb8a49a)
- 확률이 화면에 표시해도 될 만큼 맞는지는 1·2·3시간 보정 곡선으로 따로 확인했습니다. [확률 검증](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/wiki/Evaluation)

## 11~12월 · 모델에서 실제 화면까지

- **모의 API**로 프론트와 백엔드가 먼저 연동한 뒤, 11월 26일 새 체크아웃에서 저장 모델의 세 간격 예측과 추천을 확인했습니다. [실모델 연결 PR](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/pull/5) · [팀 연동 기록](https://app.notion.com/p/40ca36241812815d9221d9cb9a4b7d78)
- **통합 QA**에서는 검색 → 추천 → 상세 조회를 확인했습니다. 정각에 갱신 작업과 조회가 겹치는 문제는 계산과 결과 교체를 분리해 검증했습니다. [지역별 QA와 지연 비교](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/wiki/Web-Integration) · [수정 PR](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/pull/10)
- **팀 회의**에서 역할과 계정·즐겨찾기 범위를 정했습니다. 기업 멘토링은 진행하지 않아도 된다는 안내를 받아 별도로 진행하지 않았습니다. [회의·결정 기록](https://app.notion.com/p/3ffa3624181281dab6e1e344d6ec4928)
