# 데이터베이스 ERD

- 기준: 사용자가 제공한 PostgreSQL 스키마
- 범위: 관계·키·분석 단위 설명용 문서입니다. 이 문서는 실행 가능한 DDL이 아닙니다.
- 구현 참고: 분석·동기화·화면 연동 코드는 `sync` 브랜치 `1433011` 기준입니다(2026-09-17 확인).
- 스키마 영향: `1433011`까지의 추가 커밋은 검색·추천·비교 UI와 API 호출 흐름 변경이며, ERD의 테이블·관계는 변경하지 않습니다.

## 전체 관계

```mermaid
erDiagram
    DISTRICT ||--o{ TRADE_AREA : "소속 자치구"
    TRADE_AREA_TYPE ||--o{ TRADE_AREA : "상권 구분"
    TRADE_AREA ||--o{ SALES_DATA : "분기·업종별 매출"
    SERVICE_INDUSTRY ||--o{ SALES_DATA : "분석 업종"
    TRADE_AREA ||--o{ STORE_DATA : "분기·업종별 점포"
    SERVICE_INDUSTRY ||--o{ STORE_DATA : "분석 업종"

    DISTRICT {
        varchar signgu_cd PK "자치구 코드"
        varchar signgu_cd_nm "자치구명"
    }

    TRADE_AREA_TYPE {
        varchar trdar_se_cd PK "상권 구분 코드"
        varchar trdar_se_cd_nm "상권 구분명"
    }

    TRADE_AREA {
        varchar trdar_cd PK "상권 코드"
        varchar trdar_se_cd FK "상권 구분 코드"
        varchar trdar_cd_nm "상권명"
        varchar signgu_cd FK "자치구 코드"
    }

    SERVICE_INDUSTRY {
        varchar svc_induty_cd PK "서비스 업종 코드"
        varchar svc_induty_cd_nm "서비스 업종명"
    }

    SALES_DATA {
        bigint sales_id PK "매출 식별자"
        varchar stdr_yyqu_cd "기준 년분기 코드"
        varchar trdar_cd FK "상권 코드"
        varchar svc_induty_cd FK "서비스 업종 코드"
        bigint thsmon_selng_amt "분기 매출 금액"
        bigint thsmon_selng_co "분기 매출 거래건수"
    }

    STORE_DATA {
        bigint store_id PK "점포 식별자"
        varchar stdr_yyqu_cd "기준 년분기 코드"
        varchar trdar_cd FK "상권 코드"
        varchar svc_induty_cd FK "서비스 업종 코드"
        bigint similr_induty_stor_co "동일 업종 점포 수"
        bigint stor_co "전체 점포 수"
        bigint frc_stor_co "프랜차이즈 점포 수"
        numeric opbiz_rt "개업률"
        numeric clsbiz_rt "폐업률"
    }
```

## 테이블별 역할

| 테이블             | 기본키          | 역할                                                           |
| ------------------ | --------------- | -------------------------------------------------------------- |
| `district`         | `signgu_cd`     | 서울 자치구 코드와 이름의 기준정보입니다.                      |
| `trade_area_type`  | `trdar_se_cd`   | 골목상권·발달상권 등 상권 구분의 기준정보입니다.               |
| `trade_area`       | `trdar_cd`      | 개별 상권과 상권 구분·자치구를 연결합니다.                     |
| `service_industry` | `svc_induty_cd` | 분석 대상 서비스 업종의 기준정보입니다.                        |
| `sales_data`       | `sales_id`      | 상권·업종·분기별 매출 및 소비 패턴 원천값을 저장합니다.        |
| `store_data`       | `store_id`      | 상권·업종·분기별 점포 수와 개업·폐업 관련 원천값을 저장합니다. |

## 분석 사실 테이블의 데이터 단위

`sales_data`와 `store_data`의 업무상 한 행은 다음 세 값의 조합입니다.

```text
기준 분기(stdr_yyqu_cd) + 상권(trdar_cd) + 서비스 업종(svc_induty_cd)
```

같은 조합의 매출과 점포 데이터를 결합해 탐색 점수, 서울 비교 순위, 소비 패턴, 경쟁 여건을 계산합니다.

### `sales_data` 필드 그룹

| 그룹      | 컬럼                                                                    |
| --------- | ----------------------------------------------------------------------- |
| 전체 매출 | `thsmon_selng_amt`, `thsmon_selng_co`                                   |
| 주중·주말 | `mdwk_selng_amt`, `wkend_selng_amt`, `mdwk_selng_co`, `wkend_selng_co`  |
| 요일별    | `mon`~`sun`의 `*_selng_amt`, `*_selng_co`                               |
| 시간대별  | `tmzon_00_06`~`tmzon_21_24`의 `*_selng_amt`, `*_selng_co`               |
| 성별      | `ml_selng_amt`, `fml_selng_amt`, `ml_selng_co`, `fml_selng_co`          |
| 연령대별  | `agrde_10`·`20`·`30`·`40`·`50`·`60_above`의 `*_selng_amt`, `*_selng_co` |

### `store_data` 필드 그룹

| 그룹      | 컬럼                                              |
| --------- | ------------------------------------------------- |
| 점포 규모 | `similr_induty_stor_co`, `stor_co`, `frc_stor_co` |
| 개업      | `opbiz_rt`, `opbiz_stor_co`                       |
| 폐업      | `clsbiz_rt`, `clsbiz_stor_co`                     |

## 무결성과 적재 시 주의사항

제공된 DDL에는 `sales_data`와 `store_data`의 복합 유니크 제약이 포함되지 않았습니다. 반면 `sync`의 동기화 코드는 다음 업무 키를 기준으로 upsert하도록 구현돼 있습니다.

```text
sales_data: (stdr_yyqu_cd, trdar_cd, svc_induty_cd)
store_data: (stdr_yyqu_cd, trdar_cd, svc_induty_cd)
```

실제 운영 DB에 이 제약이 존재하지 않으면 동기화의 중복 방지·upsert가 기대대로 동작하지 않을 수 있습니다. 배포 전 실제 DB의 constraint 이름과 키 구성을 애플리케이션 모델의 `uq_sales_data_period_area_industry`, `uq_store_data_period_area_industry`와 확인해야 합니다.
