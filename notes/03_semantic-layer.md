# 03. 시맨틱 레이어 (Semantic Layer)

> 강의·공식 문서를 보며 개념을 익히고 정리한 학습 노트입니다.
> 참고: [dbt Semantic Layer (dbt Developer Hub)](https://docs.getdbt.com/docs/use-dbt-semantic-layer/dbt-sl)

---

> [!IMPORTANT]
> ### 핵심 요약
> 1. 시맨틱 레이어는 DW 위에서 **비즈니스 개념("매출", "신규 고객")과 그 계산 방법을 정의해 두는 층**이다.
> 2. 자연어와 데이터베이스 사이의 **중간 표현**이다. 누가 물어도 같은 지표를 같은 방식으로 계산하게 해 준다.
> 3. 사람(데이터팀)이 YAML로 지표와 데이터 위치(모델, 컬럼, 연결 키)를 정의해 두면, 엔진(MetricFlow)이 질문마다 그 정의를 보고 JOIN과 SQL을 만든다.

---

### 1. 왜 필요한가

"매출", "고객", "활성 사용자" 같은 말은 회사마다, 부서마다 뜻이 다르다.
사람에게도 AI에게도 "**우리 회사에서 이 말은 이 데이터를 이렇게 계산한 것**"이라고 정의해 줄 곳이 필요하다. 그 역할을 하는 것이 `시맨틱 레이어`다.

---

### 2. 구조

```text
Semantic Layer
├── Semantic Model
│   ├── Entities    → "무엇/누구인가?"  (식별·연결 키)
│   ├── Dimensions  → "어떤 기준으로 볼 것인가?"
│   └── Measures    → "어떤 숫자를 어떻게 집계할 것인가?"
└── Metrics         → 위 요소들을 조합한 "비즈니스 지표"
```

---

---

### 3. Semantic Model: Entity · Dimension · Measure

시맨틱 모델은 **데이터 테이블을 "누구/무엇의 데이터인지, 어떤 기준으로 자를 수 있는지, 어떤 숫자를 더할지"로 나눠 설명하는 틀**이다.

예를 들어 주문 테이블 `fct_orders`가 아래처럼 생겼다고 가정해 보자.

| `order_id` | `customer_id` | `status` | `ordered_at` | `order_amount` |
| --- | --- | --- | --- | --- |
| 1001 | 501 | completed | 2026-01-05 | 45,000 |
| 1002 | 502 | cancelled | 2026-01-06 | 30,000 |
| 1003 | 501 | completed | 2026-01-12 | 80,000 |

이 테이블의 각 컬럼을 역할별로 나누면 다음과 같다.

| 구성 | 쉬운 뜻 | 질문 | `fct_orders` 예시 |
| --- | --- | --- | --- |
| **Entity** | 데이터를 연결·식별하는 **주인공(키)** | 누구/무엇의 기록인가? | `order_id`(주문 고유 ID), `customer_id`(고객 연결 ID) |
| **Dimension** | 데이터를 자르거나 묶는 **필터·분류 기준** | 어떤 조건·기준으로 볼까? | `status`(주문 상태: 완료/취소), `ordered_at`(주문 일시) |
| **Measure** | 실제로 계산·집계할 **숫자(값)** | 얼마나(합계·건수 등)? | `order_amount`(주문 금액) |

### 질문을 쪼개 보면

자연어 질문 한 문장을 시맨틱 모델 요소로 분해해 보면 역할이 훨씬 선명해진다.

> *"2026년 1월에 Premium 고객의 완료된 주문 매출은 얼마야?"*

- **매출 (`order_amount` 합계)** → **Measure** (계산할 숫자)
- **2026년 1월** → **Time Dimension** (시간 기준 필터)
- **완료된 주문** → **Dimension** (주문 상태 기준 필터)
- **Premium 고객** → **Entity + Dimension** (`customer_id`로 고객 데이터와 연결한 뒤 등급 기준으로 필터)

### YAML 예시 (개념 이해용)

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
        expr: order_amount
```
---

### 5. 실무 경험과의 연결
BA로 일할 때 작성한 문서들이 시맨틱 레이어와 비슷한 역할을 했다.

| 당시 작성한 것 | 시맨틱 레이어에서 대응하는 것 |
| --- | --- |
| 지표 정의서 (지표명, 산출식, 필요 데이터) | metric 정의 (`name`, `expr`, `description`) |
| 태그 라이브러리 매핑 (고객사 컬럼명 → 표준 용어) | 컬럼에 비즈니스 의미를 붙이는 작업 |
| 분석축 정의 (예: '수익원') | dimension |

차이는 **읽는 주체**다. 당시에는 사람(개발자, 나)이 이 문서를 보고 SQL을 썼고, 시맨틱 레이어에서는 엔진과 LLM이 읽는다.
