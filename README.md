# Analytics Engineering Notes

자연어 질문을 정확한 데이터 조회(SQL)와 분석 결과로 연결하기 위해 **LLM·AI 에이전트, 컨텍스트·프롬프트 엔지니어링, 시맨틱 레이어, 데이터베이스 에이전트**를 공부하며 정리한 학습 노트입니다.


## 학습 목표
AI 에이전트가 복잡한 데이터베이스와 비즈니스 용어를 올바르게 이해하고, 신뢰할 수 있는 데이터 답변을 생성하기까지의 전체 구조와 검증 과정을 이해하는 것

```
질문 및 컨텍스트 설계  →  비즈니스 기준(시맨틱 레이어) 적용  →  SQL 실행 및 결과 검증
```

## 학습 내용

| # | 핵심 역할 | 노트 | 주요 내용 |
| --- | --- | --- | --- |
| 01 | 에이전트 구조, 컨텍스트 설계 | [LLM과 AI 에이전트](./notes/01_llm-and-agents.md) | LLM 원리, 에이전트 구조, Function Calling, 에이전틱 RAG, 컨텍스트 엔지니어링 |
| 02 | 지시 구조화, 환각 제어 | [프롬프트 엔지니어링](./notes/02_prompt-engineering.md) | 기본 구조와 구성 순서, 규칙 |
| 03 | 비즈니스 용어·지표 정의 | [시맨틱 레이어](./notes/03_semantic-layer.md) | Entity·Dimension·Measure 구조, Metric 타입, dbt YAML 예시 |
| 04 | DB 연동, SQL·결과 검증 | [데이터베이스 에이전트](./notes/04_database-agent.md) | CSV·SQL·Function Calling 에이전트 실습 및 결과 검증 |

> [!NOTE]
> ## 핵심 정리
> 
> 1. **에이전트는 혼자 답을 아는 것이 아니라, 도구를 호출해 데이터를 찾는다.** LLM은 어떤 도구를 어떤 값으로 부를지 결정하고, 실제 조회와 실행은 프로그램이 담당한다.
> 2. **AI는 그럴듯하게 답할 뿐, 맞는지 스스로 확인하지 않는다.** 어떤 컨텍스트와 규칙을 설계해 주느냐가 응답의 정확도를 좌우한다.
> 3. **기업 데이터 환경에서는 '용어 사전(시맨틱 레이어)'이 필수다.** "매출은 어떻게 계산한다" 같은 비즈니스 기준을 사전에 정의해 두어야 에이전트가 엉뚱한 지표를 만들지 않는다.
> 4. **오류 없이 실행된 쿼리도 틀린 답을 낼 수 있다.** 문법이 맞아도 데이터 기준이나 조건이 틀리면 숫자가 틀리므로, 생성된 SQL과 결과의 타당성을 반드시 검증해야 한다.

## 참고 자료

- [Hugging Face Agents Course](https://huggingface.co/learn/agents-course/unit1/introduction)
- [Microsoft AI Agents for Beginners](https://github.com/microsoft/ai-agents-for-beginners)
- [Anthropic Prompt Engineering Interactive Tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial)
- [DeepLearning.AI: Building Your Own Database Agent](https://www.deeplearning.ai/short-courses/building-your-own-database-agent/)
- [dbt Semantic Layer (dbt Developer Hub)](https://docs.getdbt.com/docs/use-dbt-semantic-layer/dbt-sl)

> 강의와 문서를 따라 개념을 익히고 실습한 학습 기록입니다. 실습 코드와 원문은 각 출처에 있습니다.
