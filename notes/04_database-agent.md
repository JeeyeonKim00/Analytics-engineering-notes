# 04. 데이터 분석 에이전트 실습: 결과와 지표 검증하기

> CSV·SQL·Function Calling 기반 데이터 분석 에이전트 실습 기록입니다. 에이전트가 낸 숫자가 맞는지 검증하는 관점에 초점을 맞췄습니다.
> 참고: [Building Your Own Database Agent (DeepLearning.AI × Microsoft)](https://www.deeplearning.ai/short-courses/building-your-own-database-agent/)

---

> [!IMPORTANT]
> ### 핵심 요약
> 1. 에이전트는 질문을 코드나 SQL로 바꾸는 일은 잘하지만, **숫자가 비즈니스적으로 말이 되는지는 판단하지 못한다.**
> 2. **스키마는 구조만 알려주고 의미는 알려주지 않는다.** 의미 정의(시맨틱 레이어) 없이 직접 조회·실행을 맡기면 지표·데이터 해석 오류가 생긴다.
> 3. 교차 계산이나 쿼리 체커 같은 자기 점검은 계산 실수나 문법만 잡는다. **지표와 데이터 검증은 사람이 원본 데이터나 정답(Gold SQL)으로 해야 한다.**

---

## 0. 들어가며: 왜 외부 데이터와 도구가 필요한가

LLM 자체의 학습 데이터만으로는 우리 데이터와 지표를 알 수 없기 때문에 외부 지식을 연결해야 한다.

- **생성형 AI:** AI → ML → DL을 거쳐 한 모델로 여러 작업과 데이터 형식을 다루고 자연어로 소통하는 모델이다.
- **LLM 지식 확장:** 외부 자료를 검색해 입력에 넣는 **RAG**, 모델에 추가 학습을 하는 **Fine-tuning**이 있다.
- **에이전트 흐름:** 매번 바뀌는 수치를 모델에 외우게 할 수 없으므로, **1·2번에서는 LLM이 코드·SQL을 직접 짜서** 조회해 보고, **3번에서는 자유도를 줄여 미리 만든 함수만 호출**하게 했다.

---

## 1. CSV 에이전트 (pandas 코드 실행)

### 구조
- **입력 데이터:** 미국 주별 COVID-19 통계 CSV(`all-states-history.csv`, 20,780행 × 41열). 적재 시 `fillna(0)` 적용.
- **에이전트·도구:** `gpt-4-1106` + `python_repl_ast`(pandas 실행 도구 1개), ReAct 루프.
- **질문:** `"2020년 7월 텍사스와 전국의 입원 환자 수는? hospitalizedIncrease 컬럼을 사용해."`
- **지시 규칙:**
  - 앞(`PREFIX`): 답하기 전 컬럼 목록부터 확인할 것.
  - 뒤(`SUFFIX`): 두 가지 방법으로 계산해 비교할 것, 모르면 모른다고 할 것, 지어내지 말 것, `Explanation:`에 사용 컬럼을 적을 것.

<details>
<summary>CSV 에이전트 코드 및 실행 로그 보기</summary>

```python
import os
import pandas as pd
from langchain_openai import AzureChatOpenAI
from langchain_experimental.agents.agent_toolkits import create_pandas_dataframe_agent

model = AzureChatOpenAI(
    openai_api_version="2023-05-15",
    azure_deployment="gpt-4-1106",
    azure_endpoint=os.getenv("AZURE_OPENAI_ENDPOINT"),
)

# 주의: fillna(0)은 결측과 실제 0을 구분하기 어렵게 만든다.
df = pd.read_csv("./data/all-states-history.csv").fillna(value=0)

agent = create_pandas_dataframe_agent(
    llm=model,
    df=df,
    verbose=True,
    handle_parsing_errors=True,
    allow_dangerous_code=True,
)

CSV_PROMPT_PREFIX = """
First set the pandas display options to show all the columns,
get the column names, then answer the question.
"""

CSV_PROMPT_SUFFIX = """
- **ALWAYS** before giving the Final Answer, try another method.
Then reflect on the answers of the two methods you did and ask yourself
if it answers correctly the original question.
- If you are not sure, try another method.
- If the methods tried do not give the same result, reflect and
try again until you have two methods that have the same result.
- If you still cannot arrive to a consistent result, say that
you are not sure of the answer.
- If you are sure of the correct answer, create a beautiful
and thorough response using Markdown.
- **DO NOT MAKE UP AN ANSWER OR USE PRIOR KNOWLEDGE,
ONLY USE THE RESULTS OF THE CALCULATIONS YOU HAVE DONE**.
- **ALWAYS**, as part of your "Final Answer", explain how you got
to the answer on a section that starts with: "\n\nExplanation:\n".
In the explanation, mention the column names that you used to get
to the final answer.
"""

QUESTION = (
    "How many patients were hospitalized during July 2020 "
    "in Texas, and nationwide as the total of all states? "
    "Use the hospitalizedIncrease column."
)

agent.invoke(CSV_PROMPT_PREFIX + QUESTION + CSV_PROMPT_SUFFIX)
```

```text
> Entering new AgentExecutor chain...
Action: python_repl_ast
Action Input:
import pandas as pd
pd.set_option('display.max_columns', None)
df.columns
Observation: Index(['date', 'state', 'death', ..., 'hospitalizedIncrease', ...], dtype='object')

... (2가지 방식 계산 및 재시도 로그 생략) ...
Observation: (0, 63105)

Final Answer:
- Texas Hospitalizations in July 2020: 0
- Nationwide Hospitalizations in July 2020: 63105
> Finished chain.
```

</details>

### 결과 및 검증
- **결과:** 텍사스 **0**, 전국 **63,105** (두 방법 동일). 중간에 `"is not a valid tool"` 오류가 몇 번 났지만 재시도로 해결했다.
- **교차 계산의 한계:** 같은 데이터를 쓰면 계산 실수만 잡을 뿐, 데이터 자체의 구멍은 못 잡는다.
- **`Texas = 0` 의심:** 큰 주의 한 달 신규 입원이 `0`인 점은 부자연스럽다. `fillna(0)` 때문에 **미보고(결측)와 실제 `0`이 섞였을 가능성**이 있다(원본 CSV 미확인).
- **컬럼 지정 효과:** 질문에 컬럼명을 직접 적자 선택 정확도가 올라갔다. 시맨틱 레이어의 축소판이다.
- **검증 습관:**
  1. 에이전트가 실제로 받은 질문(`input`)부터 확인한다.
  2. 오답 원인을 **형식**(에러/로그) / **입력**(질문 누락) / **지표**(잘못된 컬럼) / **데이터**(상식 밖 숫자·전처리)로 나눈다.

---

## 2. SQL 에이전트 (SQL 쿼리 실행)

### 구조
- **입력 데이터:** CSV와 동일한 데이터의 SQLite DB(`test.db`, `all_states_history` 테이블).
- **에이전트·도구:** `gpt-4-1106` + `sql_db` 도구 4개(`list_tables`, `schema`, `query_checker`, `query`).
- **질문:** 2020년 10월 뉴욕과 전국의 `hospitalizedIncrease` 합계.
- **지시 규칙:** 읽기 전용(`INSERT`/`UPDATE`/`DELETE`/`DROP` 금지), `SELECT *` 지양, `top_k`(30) 제한, 쿼리 점검, `Explanation:`에 SQL 남기기.

<details>
<summary>SQL 에이전트 코드 및 실행 로그 보기</summary>

```python
import os
import pandas as pd
from sqlalchemy import create_engine
from langchain_openai import AzureChatOpenAI
from langchain.sql_database import SQLDatabase
from langchain.agents.agent_toolkits import SQLDatabaseToolkit
from langchain.agents import create_sql_agent

database_file_path = "./db/test.db"
engine = create_engine(f"sqlite:///{database_file_path}")
df = pd.read_csv("./data/all-states-history.csv").fillna(value=0)
df.to_sql("all_states_history", con=engine, if_exists="replace", index=False)

llm = AzureChatOpenAI(
    openai_api_version="2023-05-15",
    azure_deployment="gpt-4-1106",
    azure_endpoint=os.getenv("AZURE_OPENAI_ENDPOINT"),
    temperature=0,
    max_tokens=500,
)
db = SQLDatabase.from_uri(f"sqlite:///{database_file_path}")
toolkit = SQLDatabaseToolkit(db=db, llm=llm)

agent_executor_SQL = create_sql_agent(
    prefix=MSSQL_AGENT_PREFIX,
    format_instructions=MSSQL_AGENT_FORMAT_INSTRUCTIONS,
    llm=llm,
    toolkit=toolkit,
    top_k=30,
    verbose=True,
)

QUESTION = """How many patients were hospitalized during October 2020
in New York, and nationwide as the total of all states?
Use the hospitalizedIncrease column
"""
agent_executor_SQL.invoke(QUESTION)
```

```text
> Entering new AgentExecutor chain...
Action: sql_db_list_tables -> all_states_history 외 11개 테이블
Action: sql_db_schema -> all_states_history (41개 컬럼 + 샘플 3행)
Action: sql_db_query_checker -> SELECT SUM(hospitalizedIncrease) AS total_hospitalized_ny FROM all_states_history WHERE state = 'NY' AND date >= '2020-10-01' AND date <= '2020-10-31';
Action: sql_db_query -> [(0,)]
... (전국 합계 점검 및 실행 -> [(53485,)]) ...
Final Answer: During October 2020, there were 0 patients hospitalized in New York according to the dataset, and a total of 53,485 patients were hospitalized nationwide across all states.
> Finished chain.
```

</details>

### 실행 흐름 및 SQL
별도 지시 없이도 **테이블 목록 → 스키마 확인 → (쿼리 점검 → 실행) × 2** (총 6번의 루프) 순서로 진행했다.

```sql
SELECT SUM(hospitalizedIncrease) AS total_hospitalized_ny
FROM all_states_history
WHERE state = 'NY'
  AND date >= '2020-10-01' AND date <= '2020-10-31';
```
*(전국 쿼리는 여기서 `state = 'NY'` 조건만 제외)*

### 결과 및 검증
- **결과:** 뉴욕 **0**, 전국 **53,485**. SQL 문법과 날짜/주 조건은 맞았지만 뉴욕 `0`은 상식적으로 의심스럽다.
- **쿼리 체커의 한계:** `sql_db_query_checker`는 **문법만** 점검할 뿐, 숫자의 현실성이나 결측 여부는 보지 않는다.
- **직접 검증 쿼리:** `hospitalizedIncrease`, `hospitalizedCumulative`, `hospitalizedCurrently`를 나란히 조회해 보고 누락 여부를 확인해야 한다(단, `fillna(0)` 적재로 DB만으로는 결측과 `0`의 완전 구분이 어렵다).

```sql
SELECT date, hospitalizedIncrease, hospitalizedCumulative, hospitalizedCurrently
FROM all_states_history
WHERE state = 'NY' AND date BETWEEN '2020-10-01' AND '2020-10-31'
ORDER BY date
LIMIT 10;
```

- **프롬프트 예시 오류 주의:** 모범 답안 예시에 누적 컬럼(`death`) 합산 오해, SQL Server 문법(`TOP (10)`, `[death]`), 다른 테이블명(`covidtracking`)이 섞여 있었다. 틀린 예시는 잘못된 패턴을 유도할 수 있다.
- **핵심 교훈:** 스키마는 구조만 알려줄 뿐 컬럼의 의미와 보고 한계는 알려주지 않는다. SQL을 남기게 해야 정답(Gold SQL)이나 직접 쿼리로 검증할 수 있다.

---

## 3. Function Calling (정해진 함수만 호출)

SQL을 자유롭게 짜게 하는 대신, **미리 만든 함수와 설명서(`tools`)를 주고 LLM이 호출할 함수·인자(`tool_calls`)만 고르게** 통제하는 방식이다.

### 동작 및 비교
1. 함수 구현 및 설명서(`name`, `description`, `parameters`) 작성
2. **1차 호출:** LLM이 설명서를 보고 `tool_calls` 반환 → **코드가 실제 함수 실행** → 결과를 `role="tool"`로 추가
3. **2차 호출:** 실행 결과를 바탕으로 LLM이 최종 답변 생성

- **SQL 에이전트 vs Function Calling:** SQL 직접 작성(자유도 높음·예측 낮음) vs 미리 고정된 함수 호출(범위 좁음·형식 오류 적고 통제 쉬움).

<details>
<summary>Function Calling 도구 정의 및 호출 코드 보기</summary>

```python
import json

tools_sql = [
    {
        "type": "function",
        "function": {
            "name": "get_hospitalized_increase_for_state_on_date",
            "description": (
                "Retrieves the daily increase in hospitalizations "
                "for a specific state on a specific date."
            ),
            "parameters": {
                "type": "object",
                "properties": {
                    "state_abbr": {
                        "type": "string",
                        "description": "The abbreviation of the state (e.g., 'NY', 'CA').",
                    },
                    "specific_date": {
                        "type": "string",
                        "description": "The specific date in 'YYYY-MM-DD' format.",
                    },
                },
                "required": ["state_abbr", "specific_date"],
            },
        },
    }
]

def get_hospitalized_increase_for_state_on_date(state_abbr, specific_date):
    query = f"""
    SELECT date, hospitalizedIncrease
    FROM all_states_history
    WHERE state = '{state_abbr}' AND date = '{specific_date}';
    """
    ...

response = client.chat.completions.create(
    model="gpt-4-1106",
    messages=messages,
    tools=tools_sql,
    tool_choice="auto",
)
tool_calls = response.choices[0].message.tool_calls

for tool_call in tool_calls:
    args = json.loads(tool_call.function.arguments)
    result = available_functions[tool_call.function.name](**args)
    messages.append({
        "role": "tool",
        "tool_call_id": tool_call.id,
        "name": tool_call.function.name,
        "content": str(result),
    })

second_response = client.chat.completions.create(
    model="gpt-4-1106",
    messages=messages,
)
```

</details>

### 검증 관점: 지표 어긋남
LLM은 함수 코드를 못 보고 **설명서**만 고른다. `"2021-03-05 알래스카 입원 인원"`(현재 입원 `hospitalizedCurrently`에 가까움)을 물었는데 `hospitalizedIncrease`(신규 증가) 함수만 있으면, **그럴듯하지만 질문과 다른 지표**가 나올 수 있다(실제 출력 미확인).

- **함수 설명서:** 어떤 기능을 실행할 수 있는가
- **시맨틱 레이어:** 비즈니스 용어가 어떤 데이터·산출식을 뜻하는가

---

## 4. 실무 경험과의 연결

- 과거 BA 업무에서 화면 지표와 원본 데이터를 대조하며 원인(쿼리 로직, 데이터 미수집, 연동 이슈)을 찾던 검증 구조는 **에이전트 출력 검증과 같다**.
- 컬럼의 실제 의미와 한계를 정리하는 시맨틱 레이어 개념은 현업의 **지표 정의서·용어 매핑·데이터 명세 관리**와 맞닿아 있다.
