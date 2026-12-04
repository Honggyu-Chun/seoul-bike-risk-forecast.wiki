# 평가와 결과

[Wiki 홈](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/wiki)

## 대여소를 고르는 판단이 나아졌나요?

![고정 요청 190,080건에서 두 추천 방식의 결과 구성](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/assets/recommendation-replay.png?raw=true)

<sub>**그림 1.** 2025년 하반기 과거 재생, 반경 500m 고정 요청 190,080건의 결과 구성. 목표 정각의 실제 재고로 추천 결과를 나눴습니다.</sub>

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

![예측 간격별 네 방법의 F1과 61일 일별 F1 차이](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/assets/horizon-f1.png?raw=true)

<sub>**그림 2.** 2025년 5~6월 개발 평가. (a) 같은 유효 관측에서 계산한 간격별 F1. (b) 날짜별 F1 차이(모델 − 현재 재고 유지). *(b)의 1시간은 기준선과 같은 기준일 집계가 있는 P51이며, 1시간 P53의 일별 파일은 목표일 기준으로 묶여 있어 같은 날끼리 짝지을 수 없습니다.</sub>

- **기준 선택** · 2025년 3-4월에 현재 수량 유지·전주 같은 시각·최근 선형 추세를 비교했습니다. 평균 F1이 가장 높은 **현재 수량 유지**를 단순 기준으로 골랐습니다. (a)처럼 5-6월에도 순서는 같았습니다. [방법별 집계 CSV](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/assets/horizon-methods.csv)
- **평가** · 같은 대여소·시각의 실제 0대를 양성으로 뒀습니다. F1은 경보 가운데 맞은 비율(정밀도)과 실제 고갈 가운데 잡은 비율(재현율)을 함께 반영합니다.

| 간격 | 같은 유효 관측 수 | 현재 수량 유지 F1 | 선택 모델 F1 | 차이 | 개선한 날 (61일) |
| --- | ---: | ---: | ---: | ---: | ---: |
| 1시간 · P53 | 4,059,021 | 74.77% | 76.49% | +1.72%p | 55일* |
| 2시간 · P51 | 4,056,236 | 66.16% | 70.29% | +4.13%p | 57일 |
| 3시간 · P48 | 4,053,451 | 60.35% | 66.31% | +5.96%p | 58일 |
| **세 간격 단순 평균** | 간격별 동일 비중 | **67.09%** | **71.03%** | **+3.94%p** | |

- **간격이 길수록 차이가 커지는 이유** · 1시간 뒤 0대 사례의 75%는 지금도 0대여서 현재 재고만으로도 맞힙니다. 3시간에는 이 비중이 60%로 줄고, 새로 비는 곳을 잡는 모델의 장점이 커집니다. [신규 고갈 분석](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/wiki/Development) · [일별 집계 CSV](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/assets/daily-gain.csv)
- **과제 도전 목표** · 공식 최종 평가에서 **평균 F1 +5%p 목표는 미달**했습니다. 표의 +3.94%p는 현재 수량 유지 대비 개발 평가입니다. [공식 최종 평가](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/모델개발/docs/cycleon/RESULTS_20261110.md)

## 화면의 ‘1대 이상 있을 확률’도 검수했나요?

![1·2·3시간 모델의 가용 확률 보정 곡선과 구간별 관측 비중](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/assets/reliability.png?raw=true)

<sub>**그림 3.** 2025년 5~6월 개발 평가의 확률 보정. (a) 예측한 가용 확률을 10%p 구간으로 묶어, 구간 평균 예측(가로)과 실제 1대 이상 비율(세로)을 비교. 회색 선은 완전히 일치하는 위치이고, 오차 막대는 7일 블록 부트스트랩 95% 구간이며 대부분 점보다 작습니다. (b) 구간별 관측 비중, 로그 축.</sub>

- **세 간격 모두 대각선에 가깝습니다.** 구간 평균 예측과 실제 비율의 차이는 최대 1시간 1.5%p, 2시간 0.8%p, 3시간 1.9%p였습니다. 화면에 확률을 그대로 보여 줘도 구간 수준에서 크게 어긋나지 않습니다.
- **대부분의 관측은 90~100% 구간에 있습니다.** 이 구간의 비중은 77.5% → 74.5% → 72.4%로 간격이 길수록 줄고, 확률이 낮은 구간의 관측이 늘어납니다. 드문 저확률 구간은 표본이 적으므로 (b)의 관측 비중과 함께 읽어야 합니다. [구간별 관측 수와 비율 CSV](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/assets/reliability.csv)
- **1시간 한계** · P53의 전체 Brier 오차는 P51보다 낮아졌지만 고갈을 새로 잡을 때 오경보도 늘었습니다. [후보별 탐지·오경보](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/wiki/Development)
