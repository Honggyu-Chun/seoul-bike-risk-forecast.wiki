# 실제 화면과 사용법

[Wiki 홈](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/wiki)

## 1. 위치·시각·반경 선택

![암사역을 입력한 검색 화면. 현재 위치 지도, 1·2·3시간 선택과 500·1000·1500m 반경 버튼](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/assets/service-search.png?raw=true)

- **위치** · 현재 위치를 사용하거나 장소명을 검색해 서울 안의 후보를 선택합니다.
- **시간** · 13시대의 ‘1시간 뒤’는 14시 정각입니다. 현재 시각에서 정확히 60분 뒤를 의미하지 않습니다.
- **반경** · 지도 중심에서 500·1,000·1,500m 중 하나를 선택합니다. 캡처는 연구실 Chrome에서 암사역 좌표를 시험 위치로 지정한 장면입니다.

## 2. 추천 카드 비교

![암사역 주변 추천 3곳과 순위별 재고·가용 확률·거리](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/assets/cycleon-recommendation.png?raw=true)

- **예시** · 12월 4일 13:18의 1순위는 암사역 3번 출구였습니다. 지도와 카드의 번호로 같은 대여소를 확인합니다.
- **확률** · 현재 수량은 25대, 직선거리는 98m, 14시 가용 확률은 99.9902%였습니다. 카드에서는 정수로 반올림해 100%로 보입니다.
- **순위** · 모델은 예상 고갈 위험과 직선거리를 함께 고려합니다. 화면에서 반올림해 같은 확률로 보이는 후보도 거리와 원래 확률은 다를 수 있습니다.

## 3. 대여소 상세 확인

![암사역 3번 출구 상세. 왼쪽은 14·15·16시 예측, 오른쪽은 과거 관측의 시간대별 평균](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/assets/service-detail.png?raw=true)

- **왼쪽 예측** · 선택한 대여소에 목표 정각에 자전거가 1대 이상 있을 확률을 1·2·3시간별로 확인합니다.
- **오른쪽 평균** · 웹 DB에 저장된 과거 관측을 시간대별로 집계합니다. 비어 있는 시간은 관측 수를 함께 확인해야 합니다.
- **캡처 시점** · 검색·상세 화면은 12월 4일 13:29, 추천 대표 화면은 같은 날 13:18에 촬영했습니다. 현재 수량은 새 재고가 들어올 때 바뀝니다.

## 팀원이 실행할 때

| 산출물 | 확인할 자료 |
| --- | --- |
| Python 3.12 저장 모델 데모 | [설치부터 첫 예측까지](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/모델개발/docs/cycleon/FINAL_MODEL_QUICKSTART.md) |
| 웹 앱·DB·재고 수집기 | [백엔드 설정과 실행](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/backend/README.md) |
| 예측·추천 요청과 응답 | [모델 OpenAPI](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/모델개발/docs/cycleon/team_model_openapi.json) · [프론트 표시 명세](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/모델개발/docs/cycleon/FRONTEND_MODEL_INTEGRATION.md) |
| 결과와 검수 | [추천·예측 평가](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/wiki/Evaluation) · [지역별 QA](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/wiki/Web-Integration) · [팀 산출물 기록](https://app.notion.com/p/40ca362418128187acbec1f4873ce7fe) |

## 최종 제출

- **기한** · 12월 13일(일) 23:59까지 팀장이 취합해 제출합니다.
- **제출물** · 발표 PPT·PDF, 최종 보고서(Word), 15분 이내 발표 영상의 YouTube 링크(TXT), 과제계획서(Word)입니다.
