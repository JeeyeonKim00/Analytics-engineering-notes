# Analytics Engineering Notes

시맨틱 레이어, LLM·AI 에이전트, 프롬프트 엔지니어링을 공부하며 정리한 학습 노트입니다.
B2B 대시보드 구축 현장에서 고객 질문을 지표와 SQL로 바꾸고 검증해 온 경험을 바탕으로,
**"AI가 데이터 질문에 정확하게 답하려면 무엇이 필요한가"**라는 관점에서 정리했습니다.

## 이 노트에서 붙잡은 생각

1. **같은 질문이라도 회사마다 정답 SQL이 다르다.** "매출"이 무엇을 뜻하는지는 데이터 스키마가 아니라 그 회사의 운영 맥락이 정한다.
2. **스키마는 구조만 알려주고 의미는 알려주지 않는다.** 그 빈틈을 채우는 것이 시맨틱 레이어와 컨텍스트다.
3. **SQL이 문법적으로 맞아도 숫자는 틀릴 수 있다.** 결과는 정답(Gold SQL)과 비교해 검증해야 한다.

## 목차

| # | 노트 | 내용 |
| --- | --- | --- |
| 01 | [시맨틱 레이어](./notes/01_semantic-layer.md) | Entity·Dimension·Metric, dbt YAML 예시, 실무 문서와의 대응 |
| 02 | [LLM과 AI 에이전트](./notes/02_llm-and-agents.md) | 에이전트 구조, Function Calling, 에이전틱 RAG, 컨텍스트 엔지니어링 |
| 03 | [프롬프트 엔지니어링](./notes/03_prompt-engineering.md) | 명확한 지시, XML 태그, 환각 줄이기, 프롬프트 구성 순서 |
| 04 | [데이터베이스 에이전트](./notes/04_database-agent.md) | CSV·SQL·Function Calling 에이전트 실습을 결과 검증 관점으로 정리 |

## 참고 자료

- [dbt Semantic Layer (dbt Developer Hub)](https://docs.getdbt.com/docs/use-dbt-semantic-layer/dbt-sl)
- [Hugging Face Agents Course](https://huggingface.co/learn/agents-course/unit1/introduction)
- [Microsoft AI Agents for Beginners](https://github.com/microsoft/ai-agents-for-beginners)
- [Anthropic Prompt Engineering Interactive Tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial)
- [DeepLearning.AI: Building Your Own Database Agent](https://www.deeplearning.ai/short-courses/building-your-own-database-agent/)

> 강의와 문서를 따라 개념을 익힌 학습 기록입니다. 실습 코드와 원문은 각 출처에 있습니다.
