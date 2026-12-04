# 평가와 결과

[Wiki 홈](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/wiki)

## 대여소를 고르는 판단이 나아졌나요?

![현재 양수 중 최근접과 CycleOn의 목표 정각 0대 대여소 추천 횟수](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/assets/recommendation-replay.png?raw=true)

- **비교 기준** · 지금 자전거가 있는 대여소 중 직선거리가 가장 짧은 곳을 추천합니다. CycleOn은 거리와 목표 정각의 고갈 위험을 함께 봅니다.
- **대상** · 2025년 7~12월, 120개 위치, 평일 07·08·18·19시, 1·2·3시간, 반경 500m의 고정 요청 **190,080건**입니다. 이 과거 재생에서는 C 대체 모델과 예측 보류 경로를 사용했습니다.

| 집계 | 현재 양수 중 최근접 | CycleOn |
| --- | ---: | ---: |
| 추천 / 보류 | 188,049 / 2,031 | 188,049 / 2,031 |
| 목표 정각 0대 추천 | 12,800건 | 5,280건 |
| 전체 요청 중 0대 추천 | 6.7340% | 2.7778% |
| 전체 요청 중 1대 이상인 곳 추천 | 91.8108% | 95.7702% |
| 추천했으나 목표 정각 재고 미확인 | 735건 | 729건 |
| 최근접 대비 평균 추가 직선거리 | 기준 | 78.08m |

- **상대 감소** · 줄어든 7,520건을 기준 방식의 12,800건으로 나누면 58.75%입니다. **절대 감소 3.9562%p**는 전체 190,080건을 분모로 한 비율의 차이입니다. [추천 재생 집계 CSV](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/assets/recommendation-replay.csv)
- **적용 범위** · 사용자가 도착할 정각에 빈 곳을 추천하는 문제와 추가 이동 부담을 함께 설명합니다. 이 지표는 결과 확인 뒤 설명용으로 선택했습니다. 과거 수신 시각의 5분 신선도, 실제 대여 성공 여부, 추천 감소율의 신뢰구간은 이 수치로 판단할 수 없습니다. [평가 원문](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/모델개발/docs/cycleon/RESULTS_20261110.md)

## 현재 재고를 그대로 보는 것보다 예측이 나아졌나요?

![예측 간격별 현재 재고 유지와 선택 모델의 F1을 점으로 연결한 그림](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/assets/horizon-f1.png?raw=true)

- **기준 선택** · 2025년 3~4월에 현재 수량 유지·전주 같은 시각·선형 추세를 비교했습니다. 평균 F1이 가장 높은 **현재 수량 유지**를 단순 기준으로 골랐습니다.
- **평가** · 5~6월 개발 구간에서 같은 대여소·시각의 실제 0대를 양성으로 뒀습니다. F1은 경보 가운데 맞은 비율(정밀도)과 실제 고갈 가운데 잡은 비율(재현율)을 함께 반영합니다.

| 간격 | 같은 유효 관측 수 | 현재 수량 유지 F1 | 선택 모델 F1 | 차이 |
| --- | ---: | ---: | ---: | ---: |
| 1시간 · P53 | 4,059,021 | 74.77% | 76.49% | +1.72%p |
| 2시간 · P51 | 4,056,236 | 66.16% | 70.29% | +4.13%p |
| 3시간 · P48 | 4,053,451 | 60.35% | 66.31% | +5.96%p |
| **세 간격 단순 평균** | 간격별 동일 비중 | **67.09%** | **71.03%** | **+3.94%p** |

- **과제 도전 목표** · 공식 최종 평가에서 **평균 F1 +5%p 목표는 미달**했습니다. 표의 +3.94%p는 현재 수량 유지 대비 개발 평가입니다. [간격별 집계 CSV](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/assets/horizon-f1.csv) · [공식 최종 평가](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/모델개발/docs/cycleon/RESULTS_20261110.md)

## 화면의 ‘1대 이상 있을 확률’도 검수했나요?

![P53의 가용 확률 10개 구간에서 예측과 관측을 비교한 곡선과 구간별 표본 비중](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/assets/p53-reliability.png?raw=true)

- **왼쪽 곡선** · 1시간 P53의 가용 확률을 10%p 폭으로 묶었습니다. 가로축은 각 구간의 평균 예측, 세로축은 해당 관측 중 실제로 1대 이상이었던 비율입니다.
- **오른쪽 막대** · 4,059,021개 관측 중 90~100% 예측 구간에 속한 비중은 77.5%였습니다. 전체 평균과 함께 구간별 표본 수를 보아야 드문 저확률 상황의 성능을 해석할 수 있습니다. [구간별 관측 수와 비율 CSV](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/assets/p53-reliability.csv)
- **1시간 한계** · P53의 전체 Brier 오차는 P51보다 낮아졌지만 고갈을 새로 잡을 때 오경보도 늘었습니다. [후보별 탐지·오경보](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/wiki/Development)
