# 01. 시맨틱 레이어 (Semantic Layer)

> 강의·공식 문서를 보며 개념을 익히고 정리한 학습 노트입니다.
> 참고: [dbt Semantic Layer (dbt Developer Hub)](https://docs.getdbt.com/docs/use-dbt-semantic-layer/dbt-sl)

## 핵심 요약

1. 시맨틱 레이어는 DW 위에서 **비즈니스 개념("매출", "신규 고객")과 그 계산 방법을 정의해 두는 층**이다.
2. 자연어와 데이터베이스 사이의 **중간 표현**이다. 누가 물어도 같은 지표를 같은 방식으로 계산하게 해 준다.
3. 사람(데이터팀)이 YAML로 지표와 데이터 위치(모델, 컬럼, 연결 키)를 정의해 두면, 엔진(MetricFlow)이 질문마다 그 정의를 보고 JOIN과 SQL을 만든다.

---

## 1. 왜 필요한가

"매출", "고객", "활성 사용자" 같은 말은 회사마다, 부서마다 뜻이 다르다.
사람에게도 AI에게도 **"우리 회사에서 이 말은 이 데이터를 이렇게 계산한 것"**이라고 정의해 줄 곳이 필요하다. 그 역할을 하는 것이 시맨틱 레이어다.

## 2. 구조

```
Semantic Layer
├── Semantic Model
│   ├── Entities    → "무엇/누구인가?"  (식별·연결 키)
│   ├── Dimensions  → "어떤 기준으로 볼 것인가?"
│   └── Measures    → "어떤 숫자를 어떻게 집계할 것인가?"
└── Metrics         → 위 요소들을 조합한 "비즈니스 지표"
```

> **버전 주의 (2026-10 확인)**: 최신 dbt YAML 스펙에서는 Measure가 deprecated되고, `type: simple` metric(`agg` + `expr`)으로 대체되었다. 개념("어떤 숫자를 어떻게 집계할지")은 같고, 쓰는 위치가 바뀌었다.
> 참고: dbt Docs의 Measures 문서, Migrate to the latest YAML spec 문서

## 3. Semantic Model: Entity · Dimension · Measure

| 구성 | 질문 | 예시 (`fct_orders`) |
| --- | --- | --- |
| Entity | 누구/무엇? | `order_id`(primary), `customer_id`(foreign) |
| Dimension | 어떤 기준? | `status`(categorical), `ordered_at`(time) |
| Measure | 얼마나? | `SUM(amount)` |

**질문을 쪼개 보면**

```
"2026년 1월에 Premium 고객의 완료된 주문 매출은 얼마야?"

2026년 1월    → Time Dimension
Premium 고객  → Customer Entity + Customer Dimension
완료된 주문    → Status Dimension
매출          → Measure / simple metric (SUM(amount))
```

**YAML 예시 (최신 스펙 기준으로 정리)**

```yaml
models:
  - name: fct_orders
    semantic_model:
      enabled: true
    agg_time_dimension: ordered_at

    columns:
      - name: order_id
        entity:
          type: primary
          name: order_id
      - name: customer_id
        entity:
          type: foreign
          name: customer_id
      - name: status
        dimension:
          type: categorical
      - name: ordered_at
        dimension:
          type: time
        granularity: day

    metrics:
      - name: order_total
        type: simple
        agg: sum
        expr: amount
```

## 4. Metrics: 5가지 타입

| 타입 | 뜻 |
| --- | --- |
| simple | 컬럼 하나(또는 식 하나)를 집계하는 기본 지표 |
| ratio | 분자 metric ÷ 분모 metric |
| cumulative | 정해진 기간 동안 누적 |
| derived | 다른 metric들로 계산 (예: revenue − cost = gross_profit) |
| conversion | 기준 이벤트 뒤 일정 기간 안의 전환 비율 |

```yaml
metrics:
  - name: revenue
    description: "완료된 주문의 주문 금액 합계"   # 사람과 LLM이 읽는 설명
    type: simple
    label: Revenue
    agg: sum
    expr: order_amount
```

`description`은 LLM이 어떤 지표를 고를지 판단할 때 읽는 설명이다. 그래서 **설명 문구를 정확하게 쓰는 것도 지표 정의의 일부**라고 이해했다.

---

## 실무 경험과의 연결

하이퍼라운지에서 BA로 일할 때 작성한 문서들이 시맨틱 레이어와 비슷한 역할을 했다.

| 당시 작성한 것 | 시맨틱 레이어에서 대응하는 것 |
| --- | --- |
| 지표 정의서 (지표명, 산출식, 필요 데이터) | metric 정의 (`name`, `expr`, `description`) |
| 태그 라이브러리 매핑 (고객사 컬럼명 → 표준 용어) | 컬럼에 비즈니스 의미를 붙이는 작업 |
| 분석축 정의 (예: '수익원') | dimension |

차이는 **읽는 주체**다. 당시에는 사람(개발자, 나)이 이 문서를 보고 SQL을 썼고, 시맨틱 레이어에서는 엔진과 LLM이 읽는다.
