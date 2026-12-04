# 전체 시스템 아키텍처

[Wiki 홈](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/wiki)

![브라우저, 앱 서버, 연구실 모델 API와 외부 공공 API의 연결 구조](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/assets/system-architecture.png?raw=true)

<sub>**그림 1.** 시스템 구조. 실선은 조회할 때의 요청·응답, 점선은 주기 수집입니다. ① 브라우저 → 앱 백엔드, ② 앱 백엔드 → 연구실 모델 API(SSH 터널), ③ 미리 계산한 확률로 추천 정렬.</sub>

## 화면에 표시되는 숫자는 어디서 오나요?

| 화면 또는 기능 | 데이터를 주는 곳 | 백엔드가 하는 일 |
| --- | --- | --- |
| 주소·장소 검색 | 카카오 로컬 API | 검색어나 좌표를 중계하고 후보를 반환 |
| 주변 대여소 목록·시간대별 평균 | 앱 PostgreSQL에 저장한 대여소·재고 | 반경과 기간에 맞는 관측을 조회 |
| 추천 카드의 순위·재고·확률 | 연구실 모델의 추천 응답 | 기준 정각을 확인하고 순서와 추천 당시 수량을 유지 |
| 대여소 상세의 미래 확률 | 연구실 모델의 예측 응답 | 선택한 대여소와 목표 시각의 확률·보류 사유를 전달 |
| 계정·즐겨찾기·마이 리포트 | 앱 세션과 DB | 회원별 저장·조회 및 인증 처리 |

- **두 재고 경로** · 목록·평균은 앱 수집기가 DB에 저장한 관측을 씁니다. 추천 카드는 모델이 순위를 정할 때 사용한 재고를 중계합니다. 연구실 모델 API는 재고·이력·예보를 직접 모으며, 백엔드는 모델에 입력을 보내지 않고 조회만 합니다. 두 수집 시각은 다를 수 있습니다. [목록 처리](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/backend/app/services/stations.py) · [추천 중계 코드](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/backend/app/services/ai_relay.py)
- **연결** · 연구실 PC의 모델 API(127.0.0.1:18101)는 공용 주소가 아닙니다. 앱 서버는 SSH 터널로 연 로컬 18102 포트와 서비스 토큰으로 호출합니다. [백엔드 설정](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/backend/README.md)

## 모델은 확률을 어떻게 만드나요?

![정각 입력에서 주 모델, C 대체 모델, 예측 보류로 나뉘는 추론 경로와 추천 점수](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/assets/model-pipeline.png?raw=true)

<sub>**그림 2.** 정각 t마다 대여소·간격별로 한 번 실행하는 추론 경로. 조회 요청은 이 결과를 읽기만 합니다.</sub>

- **입력과 출력** · 모델이 재고 이력·좌표·기준 시각 이전에 발표된 예보를 준비합니다. 앱은 위치·반경·목표 시각을 전달합니다. 화면의 가용 확률은 **1 − 목표 정각 0대 확률**입니다. [모델 API 명세](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/모델개발/docs/cycleon/team_model_openapi.json)
- **경로 선택** · 대여소 신원이 확인되고 기준 정각 재고가 5분 이내에 들어왔으면 C 대체 모델(8개 특징)로 먼저 계산하고, 이력·예보 입력이 갖춰진 대여소는 주 모델(P53/P51/P48) 결과로 바꿉니다. 조건을 못 채우면 확률 대신 보류 사유를 돌려줍니다. 응답의 `model_id`와 `input_group`으로 어떤 경로였는지 확인할 수 있습니다. [모델 서비스 코드](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/모델개발/team_model/service.py)
- **추천 조건** · 반경 안에서 현재 재고가 양수이고 수신 후 5분 미만인 후보만 대상으로, **0대 확률 + 0.05 × 거리/반경**이 작은 순서로 추천 1곳·대안 최대 2곳을 반환합니다. 반경은 자동으로 넓히지 않습니다. [프론트 표시 규칙](https://github.com/Honggyu-Chun/seoul-bike-risk-forecast/blob/main/모델개발/docs/cycleon/FRONTEND_MODEL_INTEGRATION.md)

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
