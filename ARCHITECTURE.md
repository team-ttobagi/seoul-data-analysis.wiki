# Architecture

서울 상권 데이터를 탐색·상세 분석·비교하는 풀스택 애플리케이션의 구조와 주요 파일 책임을 정리합니다.

- **최종 업데이트**: 2026-09-22
- **버전**: 4
- **최근 반영**: 탐색·비교 조건 공유, 화면별 도움말 모달, 산출 로직 모달 분리, 상세 percentile 필드 보강과 소수점 보존 규칙
- **범위**: 최신 화면·API 연동과 현재 백엔드 구조

## 1. 전체 구조

```text
analysis-team/
├── frontend/                 # React 화면, 상태, API 호출
│   └── src/
│       ├── app/              # 앱 조립과 라우팅
│       ├── pages/            # URL 단위 화면
│       └── shared/           # 여러 화면이 함께 쓰는 API·타입·UI·상태
├── backend/                  # FastAPI API 서버
│   └── app/
│       ├── core/             # 설정, DB, 공통 예외
│       └── domain/           # 업무 도메인별 API·서비스·저장소·스키마
├── docs/                     # 지표 정의와 프로젝트 계획
├── agency-agents/            # 제품 런타임과 분리된 에이전트 문서/라이브러리
├── README.md                 # 프로젝트 소개 및 실행 안내
└── ARCHITECTURE.md           # 이 문서
```

## 2. 데이터 요청 흐름

```text
사용자
  ↓
frontend/src/pages/*Page.tsx
  ↓ React Query + frontend/src/shared/api/client.ts
  └─ backend API 호출
        ↓
backend/app/main.py
  ↓ domain router.py
  ↓ domain service.py
  ├─ repository.py → DB 조회
  └─ 계산/조합 → schemas.py 응답 검증
```

Mock 데이터는 `VITE_USE_MOCK_API=true`인 개발 환경에서만 명시적으로 선택됩니다. 실제 API 오류를 Mock 성공 응답으로 바꾸지 않으므로 오류 상태가 호출부까지 전달됩니다. `client.ts`, `mockData.ts`, 백엔드 `schemas.py`의 필드 이름과 중첩 구조는 항상 함께 변경해야 합니다.

## 3. Frontend 파일별 책임

### 앱 조립

| 경로                                | 책임                                                                               |
| ----------------------------------- | ---------------------------------------------------------------------------------- |
| `frontend/src/main.tsx`             | React 애플리케이션의 브라우저 진입점. `App`을 DOM에 마운트합니다.                  |
| `frontend/src/App.tsx`              | 앱의 최상위 컴포넌트. 현재 라우터를 렌더링합니다.                                  |
| `frontend/src/app/router/index.tsx` | React Router 경로, 공통 `Header`/`Footer`, React Query `QueryClient`를 조립합니다. |
| `frontend/index.html`               | Vite의 HTML 진입 문서입니다.                                                        |
| `frontend/vite.config.ts`           | Vite 개발 서버와 빌드 설정입니다.                                                  |
| `frontend/src/index.css`            | 전역 CSS와 디자인 시스템의 기본 스타일을 정의합니다.                               |

### 화면

| 경로                                                 | 책임                                                                               |
| ---------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `frontend/src/pages/explore/ExplorePage.tsx`         | 업종·지역·분기 필터, 추천 상권 목록, 비교 선택, 상세 화면 이동을 맡습니다.           |
| `frontend/src/pages/district/DistrictDetailPage.tsx` | 상권 상세 KPI, 순위, 소비 패턴, 경쟁 정보를 조회하고 시각화 컴포넌트에 전달합니다. |
| `frontend/src/pages/compare/ComparePage.tsx`         | 최대 7개를 비교함에 보관하고, 비교 매트릭스에는 선택한 상권 중 최대 3개를 표시합니다. |

페이지는 화면 상태와 데이터 조회를 조정하는 곳입니다. 점수 계산, API URL 조립, 재사용 가능한 시각화 구현은 페이지에 넣지 않습니다.

### 공통 계층

| 경로                                  | 책임                                                                                                            |
| ------------------------------------- | --------------------------------------------------------------------------------------------------------------- |
| `frontend/src/shared/api/client.ts`   | 백엔드 API 호출, 상권 검색 응답의 키워드 필터링·필드 변환, 개발용 Mock 선택을 한곳에 모읍니다. |
| `frontend/src/shared/api/mockData.ts` | 개발·데모용 결정적 mock 데이터와 조회 함수를 둡니다.                                                   |
| `frontend/src/shared/types/index.ts`  | 프론트엔드가 사용하는 도메인·응답 TypeScript 타입의 기준입니다.                                                 |
| `frontend/src/shared/lib/store.ts`    | Zustand로 비교함의 선택 상권 목록과 추가·삭제·토글 규칙을 관리합니다.                                           |
| `frontend/src/shared/ui/Header.tsx`   | 전역 헤더, 네비게이션, 비교함 개수, 산출 로직 모달과 화면 도움말 진입점을 표시합니다.                         |
| `frontend/src/shared/ui/MethodologyModal.tsx` | 탐색 점수·경쟁 점수의 가중치와 산출 근거·한계를 별도 모달로 표시합니다.                                      |
| `frontend/src/shared/ui/PageGuideModal.tsx` | 현재 탐색·상세·비교 화면의 사용법과 실제 화면 캡처를 드래그 가능한 모달로 표시합니다.                         |
| `frontend/src/shared/lib/useDraggablePosition.ts` | 모달의 드래그 위치와 열림 시 초기 위치를 관리합니다.                                                           |
| `frontend/src/shared/ui/Charts.tsx`   | 순위·시간대·연령/성별·요일 데이터의 공통 시각화 컴포넌트입니다.                                                 |
| `frontend/src/shared/ui/Signals.tsx`  | 성장·거래·경쟁 시그널과 점수 배지를 표시합니다.                                           |
| `frontend/src/shared/lib/format.ts`   | 0과 null/undefined를 구분해 퍼센트·개수·분기 표시값을 포맷합니다.                           |

## 4. Backend 파일별 책임

### 애플리케이션 공통 계층

| 경로                             | 책임                                                                               |
| -------------------------------- | ---------------------------------------------------------------------------------- |
| `backend/app/main.py`            | FastAPI 앱 생성, CORS, 예외 핸들러, 도메인 라우터 등록, health check를 맡습니다.     |
| `backend/app/core/config.py`     | 환경변수와 기본 설정을 Pydantic Settings로 읽습니다.                               |
| `backend/app/core/database.py`   | SQLAlchemy 비동기 엔진·세션·선언형 Base·DB 의존성을 제공합니다.                    |
| `backend/app/core/exceptions.py` | 공통 애플리케이션 예외와 일관된 오류 응답 형식을 정의합니다.                       |
| `backend/app/scripts/sync_quarterly.py` | 서울 열린데이터의 한 분기 매출·점포 데이터를 수집하고 순서대로 적재합니다.             |

### 도메인 계층

각 도메인은 대체로 다음 규칙을 따릅니다.

```text
router.py    HTTP 입력/출력과 의존성 주입
service.py   업무 규칙, 계산, 여러 저장소 결과 조합
repository.py DB 조회 추상화
models.py    SQLAlchemy 영속 모델
schemas.py   API 요청/응답 계약
```

| 도메인       | 주요 파일       | 책임                                              |
| ------------ | --------------- | ------------------------------------------------- |
| `trade_area` | `router.py`     | 상권 목록·기본 정보 API 엔드포인트                |
|              | `service.py`    | 상권 조회 업무 흐름                               |
|              | `repository.py` | 상권 데이터 DB 조회                               |
|              | `models.py`     | 상권 테이블 모델                                  |
|              | `schemas.py`    | 상권 API 응답 모델                                |
| `district`   | `router.py`     | 자치구 목록·코드 단건 조회 API                    |
|              | `service.py`    | 자치구 조회 업무 흐름                              |
|              | `repository.py` | `district` 테이블 조회                             |
|              | `models.py`     | 자치구 테이블 모델                                 |
|              | `schemas.py`    | 자치구 API 응답 모델                               |
| `industry`   | `router.py`     | 업종 목록 API 엔드포인트                          |
|              | `service.py`    | 업종 조회 업무 흐름                               |
|              | `repository.py` | 업종 데이터 DB 조회                               |
|              | `models.py`     | 업종 테이블 모델                                  |
|              | `schemas.py`    | 업종 API 응답 모델                                |
| `sales`      | `router.py`     | 매출·거래·패턴 관련 API 엔드포인트                |
|              | `service.py`    | 매출 데이터 조회와 표현용 조합                    |
|              | `repository.py` | 매출 데이터 DB 조회                               |
|              | `models.py`     | 매출 관련 테이블 모델                             |
|              | `schemas.py`    | 매출 API 응답 모델                                |
| `store`      | `router.py`     | 상권·업종·분기별 점포 요약 API                     |
|              | `service.py`    | 점포 요약과 전분기 추이 조합                       |
|              | `repository.py` | `store_data` 조회                                  |
|              | `models.py`     | 점포 데이터 모델                                  |
|              | `schemas.py`    | 점포 API 응답 모델                                |
| `analytics`  | `router.py`     | 추천·상세 개요·패턴·경쟁·비교 API 엔드포인트      |
|              | `service.py`    | 탐색 점수 계산, 추천, 상세 분석, 비교 데이터 조합 |
|              | `schemas.py`    | 분석 API 응답 계약                                |

`analytics`는 `district`, `trade_area`, `sales`, `store` 저장소를 조합하는 상위 업무 도메인입니다. 데이터 부족으로 점수를 계산할 수 없는 상권은 추천·조건 검색에서 제외할 수 있으며, 전체 상권 목록 API는 메타데이터 용도로 별도 유지합니다. 반대로 repository가 점수를 계산하거나 router가 DB를 직접 조회하지 않도록 유지합니다.

## 5. 주요 API와 화면 매핑

| 화면 | 프론트 API 함수                | 백엔드 엔드포인트                            |
| ---- | ------------------------------ | -------------------------------------------- |
| 탐색 | `api.getIndustries()`          | `GET /api/v1/industries`                     |
| 탐색 | `api.getDistricts()`           | `GET /api/v1/districts`                      |
| 탐색 | `api.getQuarters()`            | client의 결정적 `MOCK_QUARTERS`              |
| 탐색 | `api.searchTradeAreas()`       | `GET /api/v1/trade-areas/search`             |
| 탐색 | `api.getTradeAreas()`          | `GET /api/v1/trade-areas`                    |
| 탐색 | `api.getRecommendations()`     | `GET /api/v1/analytics/recommendations`      |
| 상세 | `api.getDistrictOverview()`    | `GET /api/v1/trade-areas/{code}/overview`    |
| 상세 | `api.getDistrictOverviewInsight()` | `GET /api/v1/trade-areas/{code}/overview/insight` |
| 상세 | `api.getDistrictPatterns()`    | `GET /api/v1/trade-areas/{code}/patterns`    |
| 상세 | `api.getDistrictCompetition()` | `GET /api/v1/trade-areas/{code}/competition` |
| 비교 | `api.getCompareData()`         | `GET /api/v1/compare`                        |

탐색 화면은 메타데이터 API에서 업종·자치구를 받고, 분기는 client의 결정적 `MOCK_QUARTERS`에서 준비해 추천 API에 보낸다. 자치구를 선택하면 `/trade-areas/search`가 점수 산출 가능한 상권으로 후보를 좁히고, 상권명 키워드는 프론트에서 부분 일치로 거른다. 추천 점수는 동일 분기·동일 업종의 서울 전체 상권으로 계산한 뒤 지역·검색어로 후보를 제한한다. 검색어가 없을 때는 상위 7개를, 검색어가 있으면 일치 후보를 모두 반환한다. 비교함에는 최대 7개를 담을 수 있지만 비교표에는 최대 3개만 표시한다. 탐색에서 선택한 업종·분기는 Zustand를 통해 비교 화면과 공유하고, 조건을 바꾸면 비교함 초기화 확인을 거친다.

## 6. 핵심 업무 규칙

탐색 점수는 다음 가중치를 사용합니다.

```text
ExplorationScore = GrowthScore × 0.40
                 + TransactionScore × 0.35
                 + CompetitionScore × 0.25

CompetitionScore = StoreCountScore × 0.50
                 + DemandPerStoreScore × 0.30
                 + ClosingRateScore × 0.20
```

관련 기준은 `backend/app/domain/analytics/service.py`, 프론트 mock 반영값은 `frontend/src/shared/api/mockData.ts`, 공식 지표 정의는 `docs/상권 분석 지표 산출 정의서.md`에 있습니다.

## 7. 변경 시 지켜야 할 의존성 규칙

1. API 응답 필드를 바꾸면 백엔드 `schemas.py`, 서비스 반환값, 프론트 `types/index.ts`, `mockData.ts`, 사용 페이지를 함께 확인합니다.
2. 점수 산식을 바꾸면 실제 서비스 계산과 mock 점수, 문서의 가중치를 함께 바꿉니다.
3. 페이지는 `shared/api/client.ts`를 사용하고 `fetch`를 직접 호출하지 않습니다.
4. DB 접근은 repository를 통해서만 합니다. router와 UI에서 SQLAlchemy 모델을 직접 사용하지 않습니다.
5. 공통 UI는 `shared/ui`, 특정 화면에서만 쓰는 UI는 해당 page 폴더에 둡니다.
6. 경쟁 위험은 디자인 규칙상 빨간색을 사용하고, 일반 강조에는 네온 라임을 사용합니다.

## 8. 현재 구조에서 다음에 개선하기 좋은 지점

- 백엔드 도메인 폴더에 `__init__.py`를 명시해 패키지 경계를 더 분명하게 만들기
- 프론트 페이지에 섞인 API 쿼리와 화면 표시 로직을 `features/` 또는 페이지별 hooks로 분리하기
- 백엔드와 프론트의 응답 계약을 OpenAPI 생성 타입 또는 공유 스키마로 자동 동기화하기
- `analytics/service.py`의 하드코딩 후보 데이터를 repository/분석 파이프라인으로 단계적으로 이동하기
- CORS의 `allow_origins=["*"]`를 운영 환경 설정값으로 제한하기

위 항목은 현재 동작을 바꾸지 않고 적용할 수 있는 개선 후보입니다. 우선순위는 API 계약 자동화 → 분석 데이터 분리 → 프론트 feature 분리 순서로 둡니다.
