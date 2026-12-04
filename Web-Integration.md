# 프론트·백엔드 통합 검증

[Wiki 홈](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/wiki) · [전체 시스템 구조](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/wiki/Architecture)

## 웹 화면에서 모델까지

- **검색** · 브라우저에서 장소를 입력하고 후보를 고릅니다. 앱 백엔드가 카카오 장소 검색을 중계합니다. [검색 화면](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/frontend/index.html) · [장소 라우터](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/backend/app/api/public/places.py)
- **추천** · 프론트가 추천과 주변 목록을 함께 요청합니다. 서버는 요청의 목표 시각을 검증하고 추천 순위와 보류 사유를 유지해 반환합니다. [프론트 처리](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/frontend/main.js) · [서버 중계](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/backend/app/services/ai_relay.py)
- **상세** · 대여소를 선택하면 미래 정각의 확률과 과거 시간대별 평균 수량을 각각 표시합니다. [상세 화면](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/frontend/station-detail.html) · [평균 집계](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/backend/app/services/hourly_average.py) · [실제 화면 캡처](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/wiki/Results-and-Usage)

## 서울 곳곳에서 추천이 반환되나요?

![서울 10개 위치와 3개 반경 조합별 대여소 수. 미시험 셀은 가로줄로 구분](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/assets/web-qa-matrix.png?raw=true)

- **12월 2일 연구실 API** · 서울 10곳의 500m 반경을 확인했고, 암사역·서울시청·홍대입구역에서는 1,000m와 1,500m도 조회했습니다. 그림의 빈 조합은 당시 시험 범위 밖입니다.
- **16개 조합 × 세 간격** · 48건 모두 HTTP 200으로 추천 1곳과 대안 2곳을 반환했습니다. 숫자는 반경 안에 있던 전체 대여소 수입니다. 예를 들어 시청 1,500m에는 94곳이 있었고 추천 카드는 3개였습니다. [요청별 응답·카드 수·시간 CSV](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/assets/web-qa.csv)
- **발견한 문제** · 같은 날 개별 추천 요청은 통과했지만 대여소 100곳씩 묶은 예측 조회에서는 28개 배치 중 20개에 시간 초과가 기록됐습니다. 추천 성공률과 대량 예측의 안정성은 별개로 확인했습니다.
- **평균 수량 공백** · 당시 표본 6곳의 연구실 웹 DB에는 주말 관측이 없어 주말 평균 24칸이 비었습니다. 모델 수집 원본에는 관측이 있었습니다. 과거 평균의 누락을 미래 정각 예측의 누락과 구별했습니다.

## 갱신 중 대기가 길어지는 경로는 어떻게 바꿨나요?

![갱신과 조회가 겹칠 때 상태·예측·추천 API 응답 시간의 수정 전후 비교](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/assets/api-overlap.png?raw=true)

- **변경** · 정각 예측 계산은 읽기 잠금 밖에서 수행하고, 완성된 결과를 교체하는 구간만 잠급니다. 기준 정각이 넘어가면 이전 정각 확률의 재사용을 막습니다. [모델 API 변경 PR](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/pull/10)
- **비교** · 연구실에서 같은 정각의 갱신 중 350ms 대기를 주입했습니다. 예측 조회는 **707.4 → 6.7ms**, 추천 조회는 **707.8 → 6.1ms**였습니다. 각 경로 한 번의 지연 재현 결과로, 운영 평균이나 앞선 대량 조회 오류 전체의 해결률을 뜻하지 않습니다. [경로별 측정 CSV](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/assets/api-overlap.csv)
- **실제 웹 검수** · 12월 4일 암사역에서 추천 3곳의 이름·현재 수량·정수로 표시한 확률·거리를 모델을 중계한 응답과 대조했습니다. 첫 대여소의 추천 확률도 같은 목표 정각의 상세 예측과 일치했습니다. [추천 실화면](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast#readme)
