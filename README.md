# Analytics Engineering Notes

LLM·AI 에이전트, 프롬프트 엔지니어링, 시맨틱 레이어를 공부하며 정리한 학습 노트입니다.

**학습 목표**: AI 에이전트가 사용자의 질문을 받아 답하기까지 어떻게 동작하는지 이해하는 것

```
질문 이해  →  도구 사용  →  답변
```

1. **질문 이해**: LLM이 자연어를 처리하는 원리와, 원하는 답을 얻기 위한 프롬프트·컨텍스트 설계 (02, 03)
2. **도구 사용**: AI가 필요한 도구를 골라 호출하고, 결과를 보고 다음 행동을 정하는 방식 (02)
3. **답변**: 그럴듯하지만 틀린 답(환각)을 줄이고, 결과를 검증하는 방법 (03, 04)

여기에 데이터 분석과 가까운 사례로, 데이터베이스에 질문하는 에이전트(04)와 시맨틱 레이어(01)를 함께 정리했습니다.

## 핵심 정리

1. **AI는 그럴듯하게 답할 뿐, 맞는지 확인하지 않는다.** 그래서 어떤 정보와 규칙을 주느냐가 답의 정확도를 좌우한다. (02, 03)
2. **에이전트는 혼자 답을 아는 게 아니라, 도구를 써서 답을 찾는다.** AI는 어떤 도구를 어떤 값으로 부를지 정하고, 실제 실행은 프로그램이 한다. (02)
3. **오류 없이 나온 답도 틀릴 수 있다.** 계산이 맞아도 데이터나 기준이 틀리면 숫자가 틀리므로, 결과가 말이 되는지는 사람이 확인해야 한다. (04)
4. **AI가 회사 용어를 정확히 쓰려면 용어 사전이 필요하다.** "매출은 이렇게 계산한다"를 미리 정의해 두는 것이 시맨틱 레이어다. (01)

## 목차

| # | 노트 | 내용 |
| --- | --- | --- |
| 01 | [시맨틱 레이어](./notes/01_semantic-layer.md) | 비즈니스 용어와 계산식을 정의하는 방법, dbt YAML 예시 |
| 02 | [LLM과 AI 에이전트](./notes/02_llm-and-agents.md) | LLM 원리, 에이전트 구조, Function Calling, 에이전틱 RAG, 컨텍스트 엔지니어링 |
| 03 | [프롬프트 엔지니어링](./notes/03_prompt-engineering.md) | 명확한 지시, XML 태그, 단계별 사고, 환각 줄이기 |
| 04 | [데이터베이스 에이전트](./notes/04_database-agent.md) | CSV·SQL·Function Calling 에이전트 실습과 결과 검증 |

## 참고 자료

- [Hugging Face Agents Course](https://huggingface.co/learn/agents-course/unit1/introduction)
- [Microsoft AI Agents for Beginners](https://github.com/microsoft/ai-agents-for-beginners)
- [Anthropic Prompt Engineering Interactive Tutorial](https://github.com/anthropics/prompt-eng-interactive-tutorial)
- [DeepLearning.AI: Building Your Own Database Agent](https://www.deeplearning.ai/short-courses/building-your-own-database-agent/)
- [dbt Semantic Layer (dbt Developer Hub)](https://docs.getdbt.com/docs/use-dbt-semantic-layer/dbt-sl)

> 강의와 문서를 따라 개념을 익힌 학습 기록입니다. 실습 코드와 원문은 각 출처에 있습니다.
