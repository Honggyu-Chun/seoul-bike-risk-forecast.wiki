# CycleOn 프로젝트 Wiki

- **시민에게 보여주는 것** · 지금의 자전거 수, 이용할 정각에 1대 이상 있을 확률, 대여소까지의 직선거리입니다. [실제 추천 화면과 빠른 시작](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast#readme)
- **검증한 것** · 과거 데이터를 이용한 성능 비교, 확률과 관측의 일치도, 연구실 웹 서비스의 실제 응답을 각각 기록했습니다.

![CycleOn의 서울시 재고·기상 입력, 모델 API, 앱 백엔드와 웹 화면 연결 구조](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/assets/system-architecture.png?raw=true)

| 궁금한 점 | 찾아볼 곳 |
| --- | --- |
| 왜 이 문제를 골랐고 어떤 목표를 세웠나? | [제안서와 평가 설계](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/wiki/Proposal) |
| 어떤 입력과 알고리즘을 실험했고 왜 P53을 골랐나? | [개발 과정 · 8개 실험과 61일 박스플롯](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/wiki/Development) |
| 앱 DB와 연구실 모델은 각각 어떤 값을 주나? | [전체 시스템 아키텍처](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/wiki/Architecture) |
| 빈 대여소 추천이 얼마나 줄었고 확률은 얼마나 맞나? | [평가 · 추천 재생과 확률 검증](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/wiki/Evaluation) |
| 웹에서 서울 여러 지점을 조회하면 실제로 추천이 나왔나? | [웹 연동 · 지역별 QA와 정각 갱신](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/wiki/Web-Integration) |
| 팀원이 직접 화면과 모델을 실행하려면? | [실제 화면 · 산출물과 사용법](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/wiki/Results-and-Usage) |

- 설계·회의·실험의 팀 기록을 한곳에서 확인할 수 있습니다. [CycleOn 팀 Notion](https://app.notion.com/p/3ffa362418128179810bcdbc1636384a)
- 각 그래프 아래에 집계 CSV를 연결했습니다. 원본 파일명, 그림과 CSV의 SHA-256, 시스템 도식에 사용한 소스 버전도 확인할 수 있습니다. [그림 14개의 출처 목록](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/assets/figure-index.json)
