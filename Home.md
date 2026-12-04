# CycleOn 프로젝트 Wiki

- **시민에게 보여주는 것** · 지금의 자전거 수, 이용할 정각에 1대 이상 있을 확률, 대여소까지의 직선거리입니다. [실제 추천 화면과 빠른 시작](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast#readme)
- **검증한 것** · 과거 데이터를 이용한 성능 비교, 확률과 관측의 일치도, 연구실 웹 서비스의 실제 응답을 각각 기록했습니다.

![브라우저, 앱 서버, 연구실 모델 API와 외부 공공 API의 연결 구조](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/assets/system-architecture.png?raw=true)

<sub>**그림 1.** CycleOn 시스템 구조. 실선은 조회 요청·응답, 점선은 주기 수집, 번호는 추천 한 건의 처리 순서입니다.</sub>

| 궁금한 점 | 찾아볼 곳 |
| --- | --- |
| 왜 이 문제를 골랐고 데이터는 어떤 모습인가? | [제안서 · 0대 발생 지도와 평가 설계](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/wiki/Proposal) |
| 어떤 입력과 알고리즘을 실험했고 왜 P53을 골랐나? | [개발 과정 · 8개 실험, 61일 비교, 특징 중요도](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/wiki/Development) |
| 앱 DB와 연구실 모델은 각각 어떤 값을 주나? | [시스템 구조와 추론 경로](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/wiki/Architecture) |
| 빈 대여소 추천이 얼마나 줄었고 확률은 얼마나 맞나? | [평가 · 추천 재생과 1·2·3시간 확률 검증](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/wiki/Evaluation) |
| 웹에서 서울 여러 지점을 조회하면 실제로 추천이 나왔나? | [웹 연동 · 지역별 QA와 정각 갱신](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/wiki/Web-Integration) |
| 팀원이 직접 화면과 모델을 실행하려면? | [실제 화면 · 산출물과 사용법](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/wiki/Results-and-Usage) |

- 설계·회의·실험의 팀 기록을 한곳에서 확인할 수 있습니다. [CycleOn 팀 Notion](https://app.notion.com/p/3ffa362418128179810bcdbc1636384a)
- **그림의 출처** · 그래프와 도식은 모두 matplotlib 코드로 그렸습니다. 그래프 아래에 집계 CSV를 연결했고, 원본 파일·SHA-256과 그림·CSV 해시를 목록으로 남겼습니다. [그림 출처 목록](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/assets/figure-index.json) · [그림 생성 코드](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/tree/main/assets/src)
