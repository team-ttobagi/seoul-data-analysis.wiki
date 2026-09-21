# 데이터베이스 ERD

- 기준: 사용자가 제공한 PostgreSQL 스키마
- 범위: 관계·키·분석 단위를 설명합니다. 실행 가능한 DDL은 아닙니다.
- 구현 참고: 분석·동기화·화면 연동 코드는 `sync` 브랜치 `7302b0e` 기준입니다(2026-09-21 확인).
- 스키마 영향: `7302b0e`까지의 추가 커밋은 인사이트 분석·검증과 API 호출 흐름 변경이며, ERD의 테이블·관계는 변경하지 않습니다.
- 용량 최적화 반영: 2026-09-20 Supabase 점검 결과를 반영해 금액은 `bigint`, 거래건수·식별자는 `integer`, 점포 수·점포 증감 수는 `smallint`를 기본 타입으로 기록합니다.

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
        integer sales_id PK "매출 식별자"
        varchar stdr_yyqu_cd "기준 년분기 코드"
        varchar trdar_cd FK "상권 코드"
        varchar svc_induty_cd FK "서비스 업종 코드"
        bigint thsmon_selng_amt "분기 매출 금액"
        integer thsmon_selng_co "분기 매출 거래건수"
    }

    STORE_DATA {
        integer store_id PK "점포 식별자"
        varchar stdr_yyqu_cd "기준 년분기 코드"
        varchar trdar_cd FK "상권 코드"
        varchar svc_induty_cd FK "서비스 업종 코드"
        smallint similr_induty_stor_co "동일 업종 점포 수"
        smallint stor_co "전체 점포 수"
        smallint frc_stor_co "프랜차이즈 점포 수"
        numeric opbiz_rt "개업률"
        numeric clsbiz_rt "폐업률"
        smallint opbiz_stor_co "개업 점포 수"
        smallint clsbiz_stor_co "폐업 점포 수"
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

## 물리 타입 및 용량 기준

PostgreSQL의 물리 타입은 원천값의 의미와 2026-09-20 전수 조사 결과를 기준으로 선택합니다. `integer`는 `int4`, `smallint`는 `int2`, `bigint`는 `int8`에 해당합니다.

| 대상 컬럼                                                                                       | PostgreSQL 타입                     | 선택 기준                                                                                                                |
| ----------------------------------------------------------------------------------------------- | ----------------------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| `sales_data.sales_id`, `store_data.store_id`                                                    | `integer (int4)`                    | 식별자 최대값이 약 1,704만으로 `int4` 범위(최대 2,147,483,647) 안에 있습니다.                                            |
| `sales_data`의 모든 `*_selng_co`                                                                | `integer (int4)`                    | 거래건수 최대값이 약 1,704만으로 `int4` 범위 안에 있습니다. 요일·시간대·성별·연령대별 거래건수도 같은 기준을 적용합니다. |
| `sales_data`의 모든 `*_selng_amt`                                                               | `bigint (int8)`                     | 매출액 최대값이 약 1.3조 원으로 `int4` 범위를 초과하므로 유지합니다.                                                     |
| `store_data.similr_induty_stor_co`, `stor_co`, `frc_stor_co`, `opbiz_stor_co`, `clsbiz_stor_co` | `smallint (int2)`                   | 관측된 점포 수가 수천 개 수준으로 `smallint` 범위(최대 32,767) 안에 있습니다.                                            |
| `store_data.opbiz_rt`, `clsbiz_rt`                                                              | `numeric` 또는 실제 DDL의 비율 타입 | 비율의 정밀도와 실제 스키마를 확인한 뒤 유지합니다. 이번 용량 조정의 다운사이징 대상은 아닙니다.                         |

타입 변경 전에는 대상 컬럼별 `MAX()`와 음수·NULL·분포를 다시 확인합니다. 향후 데이터 범위가 기준을 넘으면 타입을 확대하는 별도 마이그레이션이 필요합니다. 타입을 줄이는 것만으로는 이미 삭제된 행의 공간이 운영체제에 반환되지 않으므로, 대량 삭제나 구조 변경 뒤에는 dead tuple과 실제 디스크 사용량을 함께 점검합니다.

## 분석 사실 테이블의 데이터 단위

`sales_data`와 `store_data`의 업무상 한 행은 다음 세 값의 조합입니다.

```text
기준 분기(stdr_yyqu_cd) + 상권(trdar_cd) + 서비스 업종(svc_induty_cd)
```

같은 조합의 매출과 점포 데이터를 묶어 탐색 점수, 서울 비교 순위, 소비 패턴, 경쟁 여건을 계산합니다.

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

실제 운영 DB에 이 제약이 없으면 동기화의 중복 방지·upsert가 기대대로 작동하지 않을 수 있습니다. 배포 전 실제 DB의 constraint 이름과 키 구성을 애플리케이션 모델의 `uq_sales_data_period_area_industry`, `uq_store_data_period_area_industry`와 대조해야 합니다.

## 2026-09-20 용량 점검 반영 사항

- 2021년 데이터 정리와 타입 다운사이징으로 Supabase `Space used`가 `0.646 GB`에서 `0.455 GB`로 감소했고, 2023년 3분기까지의 추가 삭제 후 최종 `0.287 / 0.5 GB (57%)`까지 낮아졌습니다.
- `DELETE`만으로는 PostgreSQL의 dead tuple이 즉시 제거되지 않으므로, 운영 데이터 정리 뒤에는 `VACUUM (ANALYZE)`를 우선 검토하고 `VACUUM FULL`은 테이블 잠금과 작업 시간을 확인한 유지보수 창에서만 실행합니다.
- 이 문서는 원천 `sales_data`·`store_data`의 기준을 기록합니다.
