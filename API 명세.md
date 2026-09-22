# API 명세서

## 1. 문서 기준

- **최종 업데이트**: 2026-09-22
- **버전**: 4
- 이번 갱신 범위: 9월 21~22일 반영된 백분위 응답 보강·반올림 조건 수정, 탐색·비교 조건 공유, 화면 도움말·산출 로직 모달 연동을 반영했습니다.
- 백엔드: FastAPI, 모든 도메인 API의 기본 경로는 `/api/v1`
- 프론트엔드: `frontend/src/shared/api/client.ts`의 Axios 클라이언트
- 응답 형식: 별도 envelope 없이 각 라우터의 Pydantic 응답 모델을 JSON으로 반환
- 쓰기 API: 현재 없음. 모든 서비스 API는 조회(`GET`) 전용
- OpenAPI 확인: 백엔드 실행 후 `/docs` 또는 `/redoc`

### 공통 입력 규칙

| 항목              | 규칙                                                                                                                             |
| ----------------- | -------------------------------------------------------------------------------------------------------------------------------- |
| `industry_code`   | 서비스 업종 코드. 기본값 `CS100010`(커피·음료)                                                                                   |
| `quarter`         | `YYYYN` 형식(정규식 `^\d{4}[1-4]$`). 예: `20254`는 2025년 4분기. 화면에는 `YYYY Qn`으로 표시하고 요청에는 `code`를 사용한다.                                                                  |
| `trade_area_code` | 상권 목록 응답의 `trdar_cd`를 그대로 사용하는 상권 코드. 실제 코드는 숫자형 문자열이며 `3001496`은 `강남 마이스 관광특구`입니다. |
| 오류 처리         | 도메인 예외는 FastAPI 공통 예외 처리기로 JSON 오류를 반환. 데이터가 없는 일부 조회는 `404` 대신 `null` 또는 빈 배열을 반환       |

## 2. 엔드포인트 전체 목록

상태는 아래처럼 구분합니다.

- **화면 호출**: 프론트 코드에서 `api` 메서드가 실제 호출
- **백엔드 구현·미연동**: 백엔드 라우터에는 있으나 현재 화면 클라이언트가 호출하지 않음
- **운영 확인**: 브라우저가 아닌 배포 상태 점검용

| Method | 경로                                                     | 주요 용도                       | 상태                                                |
| ------ | -------------------------------------------------------- | ------------------------------- | --------------------------------------------------- |
| GET    | `/health`                                                | 서버 상태 확인                  | 운영 확인                                           |
| GET    | `/api/v1/health`                                         | 서버 상태 확인(버전 경로)       | 운영 확인                                           |
| GET    | `/api/v1/trade-areas`                                    | 전체 상권 목록                  | 화면 호출(탐색·비교; 상세 query는 실행되나 UI 주석) |
| GET    | `/api/v1/trade-areas/search`                             | 업종·자치구·분기 기준 상권 검색 | 화면 호출(탐색)                                     |
| GET    | `/api/v1/trade-areas/{trade_area_code}`                  | 상권 기본 정보 1건              | 백엔드 구현·미연동                                  |
| GET    | `/api/v1/industries`                                     | 업종 선택 목록                  | 화면 호출(탐색)                                     |
| GET    | `/api/v1/industries/{industry_code}`                     | 업종 기본 정보 1건              | 백엔드 구현·미연동                                  |
| GET    | `/api/v1/districts`                                      | 자치구 선택 목록                | 화면 호출(탐색)                                     |
| GET    | `/api/v1/districts/{district_code}`                      | 자치구 기본 정보 1건            | 백엔드 구현·미연동                                  |
| GET    | `/api/v1/sales/quarters`                                 | 실제 적재된 분기 목록           | 백엔드 구현·운영 확인                               |
| GET    | `/api/v1/sales/summary`                                  | 상권·업종·분기 매출 요약        | 백엔드 구현·미연동                                  |
| GET    | `/api/v1/stores/summary`                                 | 상권·업종·분기 점포 요약        | 백엔드 구현·미연동                                  |
| GET    | `/api/v1/analytics/recommendations`                      | 탐색 점수 기준 추천 상권        | 화면 호출(탐색)                                     |
| GET    | `/api/v1/trade-areas/{trade_area_code}/overview`         | 상권 상세 KPI·순위·요약         | 화면 호출(상세)                                     |
| GET    | `/api/v1/trade-areas/{trade_area_code}/overview/insight` | Gemini 또는 fallback 인사이트   | 화면 호출(상세)                                     |
| GET    | `/api/v1/trade-areas/{trade_area_code}/patterns`         | 시간대·연령대·성별·요일 패턴    | 화면 호출(상세)                                     |
| GET    | `/api/v1/trade-areas/{trade_area_code}/competition`      | 경쟁 여건 등급·경고             | 화면 호출(상세)                                     |
| GET    | `/api/v1/compare`                                        | 선택 상권의 비교 표 데이터      | 화면 호출(비교)                                     |

## 3. 메타데이터 API

### 3.1 전체 상권 목록

`GET /api/v1/trade-areas`

요청 파라미터는 없습니다. 상권과 연결된 자치구 정보를 배열로 반환합니다.

```json
[
  {
    "trdar_cd": "3001496",
    "trdar_se_cd": "A",
    "trdar_cd_nm": "강남 마이스 관광특구",
    "signgu_cd": "11680",
    "signgu_cd_nm": "강남구"
  }
]
```

`signgu_cd_nm`은 연결된 자치구가 없으면 `null`입니다. 데이터가 없거나 조회에 실패하면 빈 배열을 반환합니다.

### 3.2 조건별 상권 검색

`GET /api/v1/trade-areas/search`

| 파라미터        | 필수 | 설명                      |
| --------------- | ---: | ------------------------- |
| `industry_code` |   예 | 업종 코드                 |
| `signgu_cd`     |   예 | 자치구 코드               |
| `quarter`       |   예 | `YYYYN` 형식. 예: `20254` |

검색어(`keyword`)는 백엔드로 보내지 않습니다. 백엔드는 세 조건에 맞고 `ExplorationScore`를 계산할 수 있는 상권만 반환합니다. 현재·직전 분기 매출 또는 점포 데이터가 부족한 상권은 제외합니다. 응답을 받은 프론트 `searchTradeAreas`가 `keyword`를 로컬 부분 일치로 거르고, 결과를 이름·코드 오름차순으로 정렬합니다.

응답 필드:

```json
[
  {
    "code": "3001496",
    "name": "강남 마이스 관광특구",
    "district_code": "11680",
    "district_name": "강남구"
  }
]
```

`ExplorePage`는 업종·자치구·분기가 준비된 뒤 자치구 선택 여부에 따라 이 API를 호출합니다. 검색 입력 때마다 API를 다시 요청하지 않고, 받아 둔 목록을 자동완성 후보로 거릅니다. 9월 15~16일 스크럼에서 정한 “필터박스 안 검색·조건별 전체 목록·프론트 자동완성” 흐름을 최신 코드에 반영했습니다.

### 3.3 업종

- `GET /api/v1/industries`: 전체 목록 `[{ "code": "CS100010", "name": "커피·음료" }]`
- `GET /api/v1/industries/{industry_code}`: 단일 업종 `{ "code": "...", "name": "..." }`

등록된 업종이 없으면 목록 API는 빈 배열, 단일 조회에서 코드를 찾지 못하면 `404 INDUSTRY_NOT_FOUND`입니다.

### 3.4 자치구

- `GET /api/v1/districts`: 전체 목록 `[{ "signgu_cd": "11200", "signgu_cd_nm": "성동구" }]`
- `GET /api/v1/districts/{district_code}`: 단일 자치구 `{ "signgu_cd": "...", "signgu_cd_nm": "..." }`

`ExplorePage`가 이 API를 호출해 자치구 selectbox의 코드·표시명을 구성하고, 선택한 코드를 상권 검색 API에 전달합니다. 단일 조회 실패는 `404 DISTRICT_NOT_FOUND`입니다.

### 3.5 기준 분기

`GET /api/v1/sales/quarters`

`sales_data.stdr_yyqu_cd`에 실제 저장된 분기를 최신순으로 반환합니다.

```json
[
  { "code": "20254", "value": "2025 Q4" },
  { "code": "20253", "value": "2025 Q3" }
]
```

백엔드는 이 API로 실제 적재 분기를 제공합니다. 다만 `frontend/src/shared/api/client.ts`의 `getQuarters()`는 DB의 분기 DISTINCT 조회를 반복하지 않도록 결정적 `MOCK_QUARTERS`를 사용합니다. 화면은 `code`를 추천·검색 API에 보내고 `value`를 selectbox에 표시합니다. 상세·비교 화면은 탐색 화면에서 전달된 업종·분기 query를 우선 사용하며, query가 없을 때만 백엔드 기본값 `CS100010`·`20254`가 적용됩니다.

## 4. 매출·점포 요약 API

### 4.1 매출 요약

`GET /api/v1/sales/summary`

| 파라미터          |   필수 | 기본값     | 설명         |
| ----------------- | -----: | ---------- | ------------ |
| `trade_area_code` |     예 | -          | 상권 코드    |
| `industry_code`   | 아니오 | `CS100010` | 업종 코드    |
| `quarter`         | 아니오 | `20254`    | `YYYYN` 형식 |

주요 응답 필드:

```json
{
  "quarter": "20254",
  "trade_area_code": "3001496",
  "industry_code": "CS100010",
  "estimated_sales": 1280000000,
  "estimated_sales_formatted": "12.8억",
  "transaction_count": 450000,
  "transaction_count_formatted": "45만",
  "qoq_growth_rate": 8.2,
  "seoul_rank": 7,
  "sales_percentile": 18,
  "volume_percentile": 12
}
```

데이터가 없으면 HTTP 200과 `null`을 반환합니다. 전분기 매출이 없거나 0 이하이면 `qoq_growth_rate`가 `null`이고, 서울 종합 순위의 구성 지표를 모두 계산할 수 없으면 `seoul_rank`가 `null`입니다.

### 4.2 점포 요약

`GET /api/v1/stores/summary`

요청 파라미터는 매출 요약 API와 같으며, 점포 지표는 아래와 같습니다.

```json
{
  "quarter": "20254",
  "trade_area_code": "3001496",
  "industry_code": "CS100010",
  "store_count": 134,
  "general_store_count": 110,
  "franchise_store_count": 24,
  "opening_rate": 4.2,
  "opening_store_count": 6,
  "closing_rate": 2.1,
  "closing_store_count": 3
}
```

조건에 맞는 점포 데이터가 없으면 HTTP 200과 `null`을 반환합니다. 이 endpoint는 화면에서 직접 호출하지 않습니다. 추천·상세·비교·경쟁 분석은 같은 `store_data` 원천을 repository/service에서 조회해 `CompetitionScore`와 점포 증감 필드를 계산합니다.

## 5. 분석 API

### 5.1 추천 상권

`GET /api/v1/analytics/recommendations`

| 파라미터        |   필수 | 기본값      | 설명                                                    |
| --------------- | -----: | ----------- | ------------------------------------------------------- |
| `industry_code` | 아니오 | `CS100010`  | 분석 업종                                               |
| `quarter`       | 아니오 | `20254`     | 기준 분기. 전분기와 비교해 성장률 계산                  |
| `region`        | 아니오 | `서울 전체` | 자치구명 완전 일치. `서울 전체` 또는 빈 문자열이면 전체 |
| `keyword`       | 아니오 | 없음        | 상권명(`trdar_cd_nm`) 부분 일치. 대소문자 무시          |

검색어가 없거나 공백이면 지역 후보 중 상위 7개를 반환합니다. 유효한 `keyword`가 있으면 검색어와 일치하는 후보를 모두 반환합니다. 응답에는 `rank`, `trade_area_code`, `trade_area_name`, `district`, `score`, `signals`, `components`, `insight`, `warning`이 들어갑니다. 동일 점수는 상권 코드 오름차순으로 정렬합니다.

핵심 산출식:

```text
ExplorationScore = GrowthScore × 0.40
                 + TransactionScore × 0.35
                 + CompetitionScore × 0.25
CompetitionScore = StoreCountScore × 0.50
                 + DemandPerStoreScore × 0.30
                 + ClosingRateScore × 0.20
```

성장률은 P5~P95 제한 후 정규화하고, 거래건수는 `log1p` 후 정규화합니다. 점포 수·폐업률은 역방향, 점포당 거래건수는 정방향 Min-Max로 계산합니다. 경쟁 여건이 나쁨(40점 미만)일 때만 `warning`을 제공합니다. 경쟁 등급은 70 이상 `좋음`, 40 이상 70 미만 `보통`, 40 미만 `나쁨`입니다. 후보가 없으면 `404`가 아니라 빈 배열입니다.

현재 `ExplorePage`가 업종·자치구·분기·검색어 조건으로 호출해 “먼저 살펴볼 상권” 카드에 사용합니다. 자치구는 `/districts` 응답의 코드·이름을 사용합니다. 검색어를 입력하면 상위 7개 제한 없이 일치 후보를 모두 표시합니다.

### 5.2 상권 상세 개요

`GET /api/v1/trade-areas/{trade_area_code}/overview`

| 파라미터               |   필수 | 기본값     |
| ---------------------- | -----: | ---------- |
| Path `trade_area_code` |     예 | -          |
| `industry_code`        | 아니오 | `CS100010` |
| `quarter`              | 아니오 | `20254`    |

응답은 다음 필드로 구성됩니다.

```text
trade_area_code, trade_area_name, district,
industry_code, industry_name, quarter,
kpis, why_explore, rankings, takeaway
```

`kpis`에는 `estimated_sales`, `estimated_sales_formatted`, `transaction_count`, `transaction_count_formatted`, `seoul_rank`, `qoq_growth_rate`, `sales_percentile`, `growth_percentile`, `volume_percentile`, `exploration_percentile`, `store_count`, `store_count_change`, `competition_level`, `sales_level`, `volume_level`이 들어갑니다. 전분기·점포 자료가 부족한 지표는 `null`일 수 있습니다. `rankings`에는 `by_sales`, `by_volume`, `by_growth`, `by_score`별로 최대 5개 항목을 담습니다. 각 항목은 기본 식별·표시 필드 외에 `score`, `growth_rate`, `transaction_count`와 매출·성장률·거래건수·탐색점수의 네 가지 percentile을 포함합니다. 양수 percentile이 반올림 결과 `0`이 되는 경우에는 정보 손실을 막기 위해 소수점 첫째 자리까지 반환합니다. 매출 데이터가 없으면 `404 SALES_DATA_NOT_FOUND`입니다.

별도 인사이트 API 응답 전에는 `takeaway.summary`에 `AI 인사이트 생성 중입니다.`라는 호환용 문구가 들어갑니다. 현재 화면은 overview와 별도로 인사이트 API를 호출해 응답이 도착하면 요약 문장을 교체합니다.

현재 `DistrictDetailPage`에서 KPI, 순위 탭, 탐색 근거, 요약 카드에 사용합니다.

### 5.3 Gemini 인사이트

`GET /api/v1/trade-areas/{trade_area_code}/overview/insight`

요청 파라미터는 상세 개요 API와 같습니다. 응답 필드는 네 개입니다.

```json
{
  "summary": "강남 마이스 관광특구는 성장성과 거래 활성도가 높은 상권입니다.",
  "source": "gemini",
  "status": "generated",
  "extreme": false
}
```

`GEMINI_ENABLED=false`, API Key 누락, 초기화 실패, timeout·재시도 초과, 응답 검증 실패가 발생하면 결정론적 문장을 반환하고 `source: "fallback"`, `status: "fallback"`으로 표시합니다. `summary`는 태그를 포함해 최대 120자이며, 한 문장 또는 두 문장으로 반환됩니다. `extreme`은 생성 성공 여부와 독립적으로 주요 지표의 이례적인 변동 여부를 나타냅니다. 현재 구현은 `Semaphore`로 동시 요청을 제한하고, 요청 간 최소 간격 lock·재시도·`asyncio.wait_for` timeout을 사용합니다. 메모리 작업 큐, 동일 key 중복 요청 차단, 인사이트 결과 TTL 캐시와 DB/영속 저장은 아직 없습니다. 9월 15일 스크럼의 큐·중복 차단·TTL 내용은 운영 개선안입니다.

현재 `frontend/src/shared/api/client.ts`의 `getDistrictOverviewInsight()`와 `DistrictDetailPage`가 이 endpoint를 호출합니다. 생성 중에는 overview의 고정 문구를 유지하고, 응답 도착 후 실제 `summary`를 표시합니다.

### 5.4 소비 패턴

`GET /api/v1/trade-areas/{trade_area_code}/patterns`

응답은 `when`, `who`, `day` 세 영역입니다.

- `when`: `peak_slot`, `insight`, `slots[]` (`slot`, `percentage`, `sales_amount`, `is_peak`)
- `who`: `primary_age_group`, `primary_age_percentage`, `demographics[]`, `gender`, `insight`
- `day`: `peak_day`, `peak_diff_badge`, `insight`, `days[]` (`day`, `percentage`, `diff_from_average`, `is_peak`)

비중은 각 분류의 매출 합계 대비 비율이며 고객 수 비중이 아닙니다. 동률이면 해당 항목을 모두 peak/primary로 표시하고 요약 대표값은 정해진 순서의 첫 항목입니다. 원천 매출 행이 없으면 목록은 빈 배열과 `null` 요약값으로 반환합니다.

현재 `DistrictDetailPage`가 시간대·연령대·요일 차트에 사용합니다. 연령대와 성별은 교차 집단이 아니라 별도 집계이며, 화면은 현재 연령대 분포를 표시하고 성별 비율은 사용하지 않습니다. 시간대·요일 차트에는 피크와 평균선이 함께 표시됩니다.

### 5.5 경쟁 여건

`GET /api/v1/trade-areas/{trade_area_code}/competition`

응답 필드:

```json
{
  "trade_area_code": "3001496",
  "store_count": 134,
  "qoq_store_change": 12,
  "competition_level": "좋음",
  "sales_level": "높음",
  "volume_level": "보통",
  "warning_text": null
}
```

숫자형 `CompetitionScore`는 응답하지 않고 등급만 반환합니다. 매출·점포 데이터가 없으면 등급과 경고가 `null`일 수 있습니다. 매출 데이터가 없어도 이 API는 404 대신 코드가 들어간 객체를 반환합니다.

현재 `DistrictDetailPage`의 경쟁 여건 카드와 경고 문구에 사용합니다.

### 5.6 상권 비교

`GET /api/v1/compare`

| 파라미터           |   필수 | 기본값     | 설명                                                        |
| ------------------ | -----: | ---------- | ----------------------------------------------------------- |
| `trade_area_codes` |     예 | -          | 쉼표 구분 상권 코드. 공백·빈 항목 제거, 입력 순서·중복 유지 |
| `industry_code`    | 아니오 | `CS100010` | 모든 상권에 공통 적용                                       |
| `quarter`          | 아니오 | `20254`    | 모든 상권에 공통 적용. 화면은 탐색 화면의 선택 분기를 전달한다. |

각 결과에는 `trade_area_code`, `trade_area_name`, `district`, `exploration_score`, 매출·거래건수, `growth_rate`, 점포 수·증감, 주요 연령대·시간대·요일, `competition_level`, `key_insight`가 들어갑니다. 점수와 percentile은 선택 목록이 아니라 동일 분기·업종의 서울 전체 상권을 비교 집단으로 삼아 계산합니다. 현재 서버에는 비교 상권 수 제한이 없으며, 데이터가 없는 코드는 제외합니다.

`ComparePage`가 비교표를 그릴 때 이 API를 호출합니다. 비교함 선택은 API가 아니라 Zustand 상태로 최대 7개까지 관리하고, 비교표에는 선택 순서대로 최대 3개를 표시합니다. 선택 상태는 서버에 저장하지 않습니다. 탐색 화면에서 선택한 업종·분기는 `useExploreStore`를 통해 비교 화면과 공유하며, 업종 또는 분기를 바꾸면 기존 비교함을 초기화하도록 확인 모달을 표시합니다. 주소창으로 비교 화면에 직접 진입하면 선택 조건이 없으므로 탐색 화면으로 돌려보냅니다.

## 6. 화면별 API 사용 위치

| 화면/라우트                                     | 호출 시점                      | API                                                             | 화면에서 쓰는 결과                                                                                 |
| ----------------------------------------------- | ------------------------------ | --------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- |
| `/explore` `ExplorePage`                        | 최초 로드                      | `GET /api/v1/industries`                                        | 업종 selectbox의 옵션·표시명                                                                       |
| `/explore` `ExplorePage`                        | 최초 로드                      | `GET /api/v1/districts`                                         | 자치구 selectbox의 코드·표시명                                                                     |
| `/explore` `ExplorePage`                        | 최초 로드                      | client의 `MOCK_QUARTERS`                                       | 분기 selectbox의 `code`·표시 `value`                                                               |
| `/explore` `ExplorePage`                        | 업종·자치구·분기 변경          | `GET /api/v1/trade-areas/search` 또는 `GET /api/v1/trade-areas` | 검색 자동완성 후보. 자치구 선택 시 조건 검색, 미선택 시 전체 목록                                  |
| `/explore` `ExplorePage`                        | 업종·자치구·분기·검색어 제출   | `GET /api/v1/analytics/recommendations`                         | “먼저 살펴볼 상권” 추천 카드, 점수·신호·인사이트·비교 담기 후보                                    |
| `/district/:tradeAreaCode` `DistrictDetailPage` | 최초 진입 시 query 실행        | `GET /api/v1/trade-areas`                                       | 코드상 목록 query가 실행되지만 상권 전환 selectbox JSX는 현재 주석 처리되어 화면에는 표시되지 않음 |
| `/district/:tradeAreaCode` `DistrictDetailPage` | 최초 진입·업종/분기 query 변경 | `GET /api/v1/trade-areas/{code}/overview`                       | 상단 KPI, 서울 순위, 탐색 근거, takeaway                                                           |
| `/district/:tradeAreaCode` `DistrictDetailPage` | 동일 조건                      | `GET /api/v1/trade-areas/{code}/overview/insight`               | overview 대기 문구를 Gemini 또는 fallback 요약으로 교체                                              |
| `/district/:tradeAreaCode` `DistrictDetailPage` | 동일 조건                      | `GET /api/v1/trade-areas/{code}/patterns`                       | WHEN/WHO/DAY 차트와 피크 배지                                                                      |
| `/district/:tradeAreaCode` `DistrictDetailPage` | 동일 조건                      | `GET /api/v1/trade-areas/{code}/competition`                    | 경쟁 등급, 매출·거래량 수준, 경고                                                                  |
| `/compare` `ComparePage`                        | 최초 진입·상권 추가 후보 표시  | `GET /api/v1/trade-areas`                                       | 비교 가능한 상권 추가 버튼 목록. 선택은 7개, 비교표 표시는 3개까지                               |
| `/compare` `ComparePage`                        | 선택 상권·비교 조건 변경       | `GET /api/v1/compare`                                           | 상권별 비교 매트릭스와 상세 화면 이동 링크                                                         |

### 화면에서 호출하지 않는 API

현재 `client.ts`에 메서드가 없어 아래 API는 백엔드에 구현되어 있어도 브라우저 화면에서 호출하지 않습니다.

`/trade-areas/{code}`, `/industries/{code}`, `/districts/{code}`, `/sales/summary`, `/stores/summary`

또한 `/health`는 프론트 API 클라이언트가 호출하지 않고 운영자가 `curl` 등으로 확인합니다.

## 7. 오류 응답 및 검증

| 상황                                | HTTP 상태 | 오류 코드/형태                         |
| ----------------------------------- | --------: | -------------------------------------- |
| 상권 단일 조회 실패                 |       404 | `TRADE_AREA_NOT_FOUND`                 |
| 업종 단일 조회 실패                 |       404 | `INDUSTRY_NOT_FOUND`                   |
| 자치구 단일 조회 실패               |       404 | `DISTRICT_NOT_FOUND`                   |
| 상세 개요에 매출 자료 없음          |       404 | `SALES_DATA_NOT_FOUND`                 |
| 일반 `HTTPException`                | 해당 상태 | `HTTP_ERROR` 공통 처리                 |
| 필수 query 누락·`quarter` 형식 오류 |       422 | FastAPI 기본 validation 응답(`detail`) |

분석·목록 API 중에는 데이터가 없을 때 빈 배열이나 `null`을 반환하는 경로가 있습니다. 운영자는 404/422/500을 정상 데이터로 보지 말고, 호출 화면의 조건과 백엔드 로그를 함께 확인해야 합니다.

## 8. 프론트·백엔드 계약 차이

1. **검색 응답 필드**: `/trade-areas`는 백엔드 원 필드(`trdar_cd` 등)를 반환하지만 프론트 `getTradeAreas`가 `code`, `name`, `district_code`, `district_name`으로 변환합니다. `/trade-areas/search`는 처음부터 `code`, `name`, `district_code`, `district_name`을 반환합니다.
2. **패턴 필드**: 백엔드는 연령과 성별을 분리하고 `primary_age_group`을 사용하며, 프론트도 현재 연령대 배열과 `primary_age_group`을 사용합니다. 성별 비율은 API에 존재할 수 있지만 현재 화면에서는 표시하지 않습니다.
3. **Gemini 인사이트**: `DistrictDetailPage`가 `/overview/insight`를 별도로 호출하지만, 프론트 `DistrictOverviewInsight` 타입에는 백엔드가 반환하는 `extreme` 필드가 아직 없고 화면에도 별도 표시하지 않습니다.
4. **경쟁 등급·Mock**: 백엔드는 `좋음/보통/나쁨`을 반환합니다. 프론트 본 화면은 `좋음/보통/나쁨`을 처리하지만 일부 결정적 Mock에는 이전 표현(`높음`, `매우 높음`)이 남아 있어 실제 API와 Mock을 완전히 동일하게 만드는 작업이 남아 있습니다.
5. **비교 조건**: 최신 화면은 탐색 화면의 업종·분기를 비교 화면과 공유하며, 조건 변경 시 같은 업종·분기 원칙을 지키기 위해 비교함 초기화 확인을 거칩니다. API의 기본값은 직접 호출을 위한 fallback으로만 남아 있습니다.
6. **백분위 표시**: 상세 KPI와 순위 항목에는 네 가지 percentile이 반환되며, 0으로 반올림될 정도로 작은 양수는 소수점 첫째 자리로 보존합니다. 현재 상세 화면 하단에는 매출·거래량·성장률 percentile만 직접 표시하고 탐색점수 percentile은 UI에서 주석 처리되어 있습니다.
7. **Mock 정책**: 일반 Mock 데이터는 `DEV` 환경이면서 `VITE_USE_MOCK_API=true`일 때만 명시적으로 사용합니다. 그 외 404·422·500·네트워크·timeout은 성공 데이터로 바꾸지 않고 호출부에 전달합니다. 단, `getQuarters()`는 분기 목록의 반복 DB 스캔을 피하기 위해 환경과 관계없이 결정적 `MOCK_QUARTERS`를 반환하고, `getIndustries()`·`getTradeAreas()`는 실제 API를 호출합니다.

## 9. 테스트 기준과 알려진 제한

- 일부 `test_api.py`는 `/trade-areas/search`에 필수인 `industry_code`, `signgu_cd`, `quarter`를 전달하지 않고 `keyword`를 백엔드 query로 보내는 이전 계약을 사용합니다. 현재 keyword 필터는 프론트가 응답 목록에 로컬 적용합니다.
- `test_analytics.py` 일부 케이스는 백엔드 정규식이 허용하지 않는 표시값 `2026 Q2`를 사용합니다.
- 테스트가 통과해도 화면이 보내는 분기·지역 값이 실제 API 계약과 맞는지는 따로 확인해야 합니다.

## 10. 관련 구현 위치

- 백엔드 라우터: `backend/app/main.py`, `backend/app/domain/{trade_area,industry,district,sales,store,analytics}/router.py`
- 백엔드 응답 스키마: 각 도메인의 `schemas.py`
- 프론트 API 클라이언트: `frontend/src/shared/api/client.ts`
- 화면 호출부: `frontend/src/pages/explore/ExplorePage.tsx`, `frontend/src/pages/district/DistrictDetailPage.tsx`, `frontend/src/pages/compare/ComparePage.tsx`
- 점수 산출: `backend/app/domain/sales/scoring.py`, `backend/app/domain/analytics/service.py`
- Gemini 연동: `backend/app/external/gemini/`, `backend/app/domain/analytics/router.py`
