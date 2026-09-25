# 데이터베이스 ERD

- 기준: 사용자가 제공한 PostgreSQL 스키마
- 범위: 관계·키·분석 단위를 설명합니다. 실행 가능한 DDL은 아닙니다.
- **최종 업데이트**: 2026-09-26
- **버전**: 5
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
        int8 sales_id PK "매출 식별자"
        varchar stdr_yyqu_cd "기준 년분기 코드"
        varchar trdar_cd FK "상권 코드"
        varchar svc_induty_cd FK "서비스 업종 코드"

        int8 thsmon_selng_amt "분기 매출 금액"
        int4 thsmon_selng_co "분기 매출 거래건수"

        int8 mdwk_selng_amt "주중 매출 금액"
        int8 wkend_selng_amt "주말 매출 금액"
        int4 mdwk_selng_co "주중 매출 거래건수"
        int4 wkend_selng_co "주말 매출 거래건수"

        int8 mon_selng_amt "월요일 매출 금액"
        int8 tues_selng_amt "화요일 매출 금액"
        int8 wed_selng_amt "수요일 매출 금액"
        int8 thur_selng_amt "목요일 매출 금액"
        int8 fri_selng_amt "금요일 매출 금액"
        int8 sat_selng_amt "토요일 매출 금액"
        int8 sun_selng_amt "일요일 매출 금액"

        int4 mon_selng_co "월요일 매출 거래건수"
        int4 tues_selng_co "화요일 매출 거래건수"
        int4 wed_selng_co "수요일 매출 거래건수"
        int4 thur_selng_co "목요일 매출 거래건수"
        int4 fri_selng_co "금요일 매출 거래건수"
        int4 sat_selng_co "토요일 매출 거래건수"
        int4 sun_selng_co "일요일 매출 거래건수"

        int8 tmzon_00_06_selng_amt "00~06시 매출 금액"
        int8 tmzon_06_11_selng_amt "06~11시 매출 금액"
        int8 tmzon_11_14_selng_amt "11~14시 매출 금액"
        int8 tmzon_14_17_selng_amt "14~17시 매출 금액"
        int8 tmzon_17_21_selng_amt "17~21시 매출 금액"
        int8 tmzon_21_24_selng_amt "21~24시 매출 금액"

        int4 tmzon_00_06_selng_co "00~06시 매출 거래건수"
        int4 tmzon_06_11_selng_co "06~11시 매출 거래건수"
        int4 tmzon_11_14_selng_co "11~14시 매출 거래건수"
        int4 tmzon_14_17_selng_co "14~17시 매출 거래건수"
        int4 tmzon_17_21_selng_co "17~21시 매출 거래건수"
        int4 tmzon_21_24_selng_co "21~24시 매출 거래건수"

        int8 ml_selng_amt "남성 매출 금액"
        int8 fml_selng_amt "여성 매출 금액"
        int4 ml_selng_co "남성 매출 거래건수"
        int4 fml_selng_co "여성 매출 거래건수"

        int8 agrde_10_selng_amt "10대 매출 금액"
        int8 agrde_20_selng_amt "20대 매출 금액"
        int8 agrde_30_selng_amt "30대 매출 금액"
        int8 agrde_40_selng_amt "40대 매출 금액"
        int8 agrde_50_selng_amt "50대 매출 금액"
        int8 agrde_60_above_selng_amt "60대 이상 매출 금액"

        int4 agrde_10_selng_co "10대 매출 거래건수"
        int4 agrde_20_selng_co "20대 매출 거래건수"
        int4 agrde_30_selng_co "30대 매출 거래건수"
        int4 agrde_40_selng_co "40대 매출 거래건수"
        int4 agrde_50_selng_co "50대 매출 거래건수"
        int4 agrde_60_above_selng_co "60대 이상 매출 거래건수"
    }

    STORE_DATA {
        int8 store_id PK "점포 식별자"
        varchar stdr_yyqu_cd "기준 년분기 코드"
        varchar trdar_cd FK "상권 코드"
        varchar svc_induty_cd FK "서비스 업종 코드"

        int2 similr_induty_stor_co "동일 업종 점포 수"
        int2 stor_co "전체 점포 수"
        int2 frc_stor_co "프랜차이즈 점포 수"

        numeric opbiz_rt "개업률"
        int2 opbiz_stor_co "개업 점포 수"

        numeric clsbiz_rt "폐업률"
        int2 clsbiz_stor_co "폐업 점포 수"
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

