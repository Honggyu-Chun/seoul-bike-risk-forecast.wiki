# 전체 시스템 아키텍처

[Wiki 홈](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/wiki)

![웹 프론트엔드, FastAPI, PostgreSQL, 카카오 API, 서울시 수집기, 연구실 정각별 모델의 전체 구조도](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/assets/system-architecture.png?raw=true)

## 화면에 표시되는 숫자는 어디서 오나요?

| 화면 또는 기능 | 데이터를 주는 곳 | 백엔드가 하는 일 |
| --- | --- | --- |
| 주소·장소 검색 | 카카오 로컬 API | 검색어나 좌표를 중계하고 후보를 반환 |
| 주변 대여소 목록·시간대별 평균 | 앱 PostgreSQL에 저장한 대여소·재고 | 반경과 기간에 맞는 관측을 조회 |
| 추천 카드의 순위·재고·확률 | 연구실 모델의 추천 응답 | 기준 정각을 확인하고 순서와 추천 당시 수량을 유지 |
| 대여소 상세의 미래 확률 | 연구실 모델의 예측 응답 | 선택한 대여소와 목표 시각의 확률·보류 사유를 전달 |
| 계정·즐겨찾기·마이 리포트 | 앱 세션과 DB | 회원별 저장·조회 및 인증 처리 |

- **두 재고 경로** · 목록·평균은 앱에 저장한 관측을 씁니다. 추천 카드는 모델이 순위를 정할 때 사용한 재고를 중계합니다. 두 수집 시각이 다를 수 있습니다. [목록 처리](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/backend/app/services/stations.py) · [추천 중계 코드](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/backend/app/services/ai_relay.py)
- **입력과 출력** · 모델이 재고 이력·좌표·기준 시각 이전에 발표된 예보를 준비합니다. 앱은 위치·반경·목표 시각을 전달합니다. 화면의 가용 확률은 **1 − 목표 정각 0대 확률**입니다. [모델 API 명세](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/모델개발/docs/cycleon/team_model_openapi.json)
- **추천 조건** · 반경 안에서 현재 재고가 양수이고 수신 후 5분 미만인 후보를 대상으로 고갈 위험과 거리를 함께 고려합니다. 추천 1곳·대안 최대 2곳을 반환하며, 입력 조건에 따라 C 대체 예측 또는 예측 보류를 사용합니다. [프론트 표시 규칙](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/모델개발/docs/cycleon/FRONTEND_MODEL_INTEGRATION.md)

## 암사역에서 ‘추천받기’를 누르면

~~~mermaid
sequenceDiagram
    participant F as 웹 화면
    participant B as 앱 백엔드
    participant K as 카카오 로컬 API
    participant D as 앱 DB
    participant M as 연구실 모델
    F->>B: 장소 검색
    B->>K: 장소 후보 조회
    K-->>B: 이름·좌표
    B-->>F: 후보 목록
    par 추천 요청
        F->>B: 좌표·목표 정각·반경
        B->>M: 추천 요청
        M-->>B: 추천·대안·확률·재고
        B-->>F: 기준 정각 확인 후 응답
    and 지도 주변 목록
        F->>B: 반경 내 대여소 조회
        B->>D: 최신 재고·좌표
        D-->>B: 대여소 목록
        B-->>F: 주변 대여소
    end
    F->>B: 대여소 선택 후 상세 예측 조회
    B->>M: 대여소별 1·2·3시간 예측
    M-->>B: 세 정각의 확률·사유
    B-->>F: 대여소 상세 화면
~~~

- 도식은 주요 요청을 추린 것입니다. 지도 SDK는 브라우저가 로드하고, 모델 호출은 서버가 중계합니다. [프론트 요청 코드](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/frontend/main.js) · [백엔드 구성과 실행](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/backend/README.md)

## 연결을 어디까지 확인했나요?

- **연구실 PC** · 12월 4일 13:18 암사역의 세 추천 카드와 실제 응답이 일치했습니다. 1순위 상세는 14·15·16시 확률을 반환했습니다. [실제 화면](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/wiki/Results-and-Usage)
- **공개 배포 서버** · 같은 날 13:18 상태 API가 HTTP 200과 `ai_available: false`를 반환했습니다. 공개 환경의 모델 연결은 터널을 구성한 뒤 배포 백엔드에서 실제 추천을 호출해 확인해야 합니다. [배포 상태 API](https://cycleon.eunseop.com/api/status)
