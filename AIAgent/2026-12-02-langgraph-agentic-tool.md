# LangGraph
## Routing

- **조건 엣지** : 현재 상태에 따라 다음 실행 경로를 선택하는 연결
질문에 있는 단어에 따라 다음 실행 노드를 선택하는 등 로직을 사용
- **분류 노드**: 질문 문자열을 읽어 route·path의 부분 갱신 반환.
- **`Literal`**: 가능한 이름을 표시하는 타입 힌트. 런타임 자동 검증·보정과 구분.
- **`add_conditional_edges()`**: 노드 갱신 후 상태로 경로 함수를 실행해 다음 노드 선택.

```python
class RouteState(TypedDict):
    question: str
    route: str
    answer: str
    path: list[str]

def classify(state: RouteState) -> dict:
    """Router Node: 질문을 분류해 RouteState 를 만든다."""
    question = state["question"]
    
    if any(word in question for word in ("예산", "비용", "얼마", "입장료")):
        route = "budget"
    elif any(word in question for word in ("장소", "관광지", "실내", "갈 만한")):
        route = "destination"
    else:
        route = "general"
    
    return {"route": route, "path": ["classify"]}

# 조건 함수 : 상태를 읽어 다음 노드 이름 문자열 반환
def choose_route(state: RouteState) -> Literal["budget", "destination", "general"]:
		"""다음 노드 이름 문자열 반환"""
    return state["route"]

def budget(state: RouteState) -> dict:
    return {"answer": "인원과 항목을 확인해 예산을 계산합니다.", "path": state["path"] + ["budget"]}

def destination(state: RouteState) -> dict:
    return {"answer": "여행지 문서에서 조건에 맞는 장소를 검색합니다.", "path": state["path"] + ["destination"]}

def general(state: RouteState) -> dict:
    return {"answer":"일반 여행 안내로 답합니다.", "path": state["path"] + ["general"]}

# 실제 분기 들어가도록 그래프 생성
def build_graph():
    builder = StateGraph(RouteState)
    builder.add_node("classify", classify)
    builder.add_node("budget", budget)
    builder.add_node("destination", destination)
    builder.add_node("general", general)

    builder.add_edge(START, "classify")
    # 다음 노드 이름 문자열을 함수로 분기에 따라 바꾼것을 연결해놓는다.
    # ("classify", "budget"), ("classify", "destination"), ("classify", "general") 존재 -> 1 : N
    builder.add_conditional_edges("classify", choose_route)
    # 세 종류의 노드에서는 끝나면 END 로 간다. -> N : 1 선이므로 그냥 추가
    # ("budget", END), ("destination", END), ("general", END)
    for node in ("budget", "destination", "general"):
        builder.add_edge(node, END)

    return builder.compile()

route_graph = build_graph()

# 분기 존재하는 그래프 실행
question = "입장료가 싼 실내 장소는?"
route_initial = {"question": question, "route": "", "answer": "", "path": []}

# 노드 이름과 그 노드의 부분 갱신값을 반환. 전체 상태를 반환하는 values 와 구분
# 도중 경과 볼 예정 아니고 결과만 필요하면 stream 말고 invoke 하면 된다.
updates = list(route_graph.stream(route_initial, stream_mode="updates"))

for update in updates:
    print(update) # classify 와 budget 함수 실행 결과 노드가 반환된다.
```

## 실제 검색과 모델 활용

```python
from dotenv import load_dotenv
from typing import TypedDict, Literal
from langgraph.graph import START, END, StateGraph
from langchain_core.vectorstores import InMemoryVectorStore
from langchain_openai import ChatOpenAI, OpenAIEmbeddings

load_dotenv()

# 노드의 상태
class RouterState(TypedDict):
    question: str
    route: str
    context: list[str]
    answer: str
    path: list[str]

DOCUMENTS = [
    "롯데월드 아쿠아리움은 실내 장소이며 입장료는 35,000원이다.",
    "서울스카이는 실내 전망대이며 입장료는 31,000원이다.",
    "석촌호수는 무료 야외 산책 장소이다."
]

# 임베딩 / 답변 도구 준비
embeddings = OpenAIEmbeddings(model="text-embedding-3-small", request_timeout=20, max_retries=0)
model = ChatOpenAI(model="gpt-4.1-mini", temperature=0, max_tokens=300, timeout=20, max_retries=0, use_responses_api=False)

# 문서 벡터 준비
store = InMemoryVectorStore.from_texts(DOCUMENTS, embedding=embeddings)

#####

# 분류 / 검색 답변 노드 준비
def classify(state: RouterState) -> dict:
    """Query Router: 여행지 문서가 필요한 질문인지 판단""" # docstring: 함수설명문

    destination_words = (
        "아쿠아리움", "서울스카이", "석촌호수", "입장료", "장소", "실내", "무료"
    )

    # destination_words 안의 단어가 question 에 하나라도 포함되어 있을 경우 route = rag (문서 검색)
    # 아니라면 route = general
    route = "rag" if any(word in state["question"] for word in destination_words) else "general"
    return {"route": route, "path": ["classify"]}

def route_after_classify(state: RouterState) -> Literal["retrieve", "general"]:
    """route State를 실제 다음 Node 이름으로 반환"""
    return "retrieve" if state["route"] == "rag" else "general"

def retrieve(state: RouterState) -> dict:
    """유사도 검색을 사용해 context 에 유사한 문서 선정"""
    # similarity_search : 유사도 검색. retriever 를 만드는걸 생략하고 사용할 경우
    docs = store.similarity_search(state["question"], k=2)

    return {
        "context": [doc.page_content for doc in docs],
        "path": state["path"] + ["retrieve"]
    }

def rag_answer(state: RouterState) -> dict:
    """모델에 문서를 근거로 요청"""
    prompt = f"문서만 근거로 답하세요.\n문서: {state['context']}\n질문: {state['question']}"
    print("모델에 보낼 요청", prompt)

    return {
        "answer": str(model.invoke(prompt).content),
        "path": state["path"] + ["rag_answer"]
    }

def general(state: RouterState) -> dict:
    """모델에 요청"""
    return {
        "answer": str(model.invoke(state['question']).content),
        "path": state["path"] + ["general"]
    }

#####

# 경로 연결하여 그래프 생성
builder = StateGraph(RouterState)

# 튜플 리스트 형식으로 (함수명, 함수) 를 순회하며 노드를 넣어준다.
for name, function in [("classify", classify), ("retrieve", retrieve), ("rag_answer", rag_answer), ("general", general)]:
    builder.add_node(name, function)

builder.add_edge(START, "classify")
builder.add_conditional_edges("classify", route_after_classify) # 상태 읽어서 문자열 반환해주는 함수로 연결

builder.add_edge("retrieve", "rag_answer")
builder.add_edge("rag_answer", END)

builder.add_edge("general", END)

graph = builder.compile()

#####

# RAG 질문 실행 경로 관찰
question = "아쿠아리움 입장료는 얼마야?"
initial = {"question": question, "route": "", "context": [], "answer": "", "path": []}
print(initial)

rag_states = []
for snapshot in graph.stream(initial, config={"recursion_limit": 10}, stream_mode="values"):
    rag_states.append(snapshot)
    print(snapshot["path"], "근거수:", len(snapshot["context"]))

rag_result = rag_states[-1]

print(rag_result["context"])
print(rag_result["answer"])
print(rag_result["path"])

# 일반 질문 실행 비교
question = "여행 가방을 가볍게 싸는 방법은?"
general_initial = {"question": question, "route": "", "context": [], "answer": "", "path": []}

# 모델에 대한 요청은 graph 에 넣은 노드 안 직접 작성한 함수 안에 로직이 들어가 있다.
general_result = graph.invoke(general_initial, config={"recursion_limit": 10})

print(general_result["path"])
print("Context:", general_result["context"] or "사용하지 않음") # general 에는 context 가 없어야 함
print(general_result["answer"])
```

# Agentic
Agentic : AI 가 알아서 다음 행동을 진행하는 동작 방식

## Workflow / Agent 비교

- Workflow : 개발자가 정한 조건과 순서로 작업을 실행하는 흐름
    - 질문 → 개발자가 정한 조건으로 작업 선택 → 실행 → 답변
- Agent : 모델의 도구 요청에 따라 프로그램이 등록 도구를 실행하고 결과를 다시 전달하는 실행 흐름
    - 질문(+사용 가능한 도구) → 모델이 도구/인자 요청 → 실행 → 모델이 결과를 읽고 다음 행동을 선택

```python
import json
from dotenv import load_dotenv
from pydantic import BaseModel, Field, ValidationError
from langchain_core.messages import AIMessage, ToolMessage
from langchain.agents import create_agent
from langchain_openai import ChatOpenAI

# 개발자가 작성한 파이썬 파일에서 불러온 커스텀 함수들
import workflow_comparison_support as workflow_support
from tool_contract_support import calculate_day_budget, find_destination
from agent_trace_support import DEMO_CASES

import inspect
from langchain_core.tools import tool

load_dotenv()
```

### workflow

- **`inspect.getsource()`** : 함수 소스 코드를 문자열로 반환
- **입력 스키마(Schema)**: 도구가 받을 필드·타입·조건을 선언한 Pydantic 클래스.
- **`@tool(args_schema=...)`**: 함수에 이름·설명·입력 계약을 연결해 Tool 객체 구성.
- **인자 전달**: invoke 딕셔너리의 키를 검증 후 같은 이름의 함수 매개변수에 전달.
- **책임 분리**: 입력 형식은 스키마, 실제 계산과 업무 규칙은 일반 함수가 담당.

```python
# 개발자가 정한 조건으로 실행
def run_workflow(question: str) -> workflow_support.workflowResult:
    needs_destination = any(word in question for word in ("장소", "실내", "관광지"))
    needs_budget = any(word in question for word in ("비용", "예산", "입장료", "계산", "얼마"))

    path: list[str] = []         # 실행한 작업 이름
    observations: list[str] = [] # 도구가 돌려줄 문자열을 모을 리스트

    if needs_destination:
        path.append("search_destination")
        # search_destination 의 매개변수 condition 에 값을 넣음
        observations.append(workflow_support.search_destination.invoke({"condition": question}))
    if needs_budget:
        path.append("estimate_day_budget")
        observations.append(workflow_support.estimate_day_budget.invoke({"request": question}))

    path.append("write_answer")
    answer = workflow_support.write_answer(observations)

    return workflow_support.workflowResult(path, observations, answer)

workflow_results = []
for label, question in workflow_support.QUESTIONS:
    result = run_workflow(question)
    workflow_results.append(result)
    # result 가 객체 형태(@dataclass)이기에 . 으로 필드 값에 접근
    print(label, type(result).__name__, result.path, result.observations, result.answer)
    

# Tool 계약과 업무 규칙 확인

# calculate_day_budget : 예산을 계산해주는 커스텀 함수
print(inspect.getsource(calculate_day_budget))

# Schema 와 Tool 선언

# 입력 스키마 : 도구를 실행하기 전에 들어온 값을 검사하는데 쓴다.
class BudgetInput(BaseModel):
    """예산 계산 Tool의 입력 규칙(계약)"""
    travelers: int = Field(description="여행 인원수")
    ticket_price: int = Field(description="1인 기준 입장료")
    meal_budget: int = Field(description="1인 기준 식비")

# @tool : 아래에 있는 함수를 도구 객체로 만든다.
@tool(args_schema=BudgetInput)
def estimate_day_budget(
        travelers: int,
        ticket_price: int,
        meal_budget: int
) -> int:
    """인원수와 1인 비용을 사용하여 여행자의 하루 전체 예산을 계산"""
    return calculate_day_budget(travelers, ticket_price, meal_budget)

class DestinationInput(BaseModel):
    condition: str = Field(min_length=1, description="원하는 장소 조건: 실내, 무료 또는 상책")

@tool(args_schema=DestinationInput)
def search_destination(condition: str) -> str:
    """요청 조건에 맞는 여행지를 검색"""
    return find_destination(condition)

# 정상 반환값 확인
print(type(estimate_day_budget).__name__, estimate_day_budget.name)
print(estimate_day_budget.description)
print(json.dumps(estimate_day_budget.args_schema.model_json_schema(), ensure_ascii=False, indent=2))

valid_args = {"travelers": 3, "ticket_price": 35000, "meal_budget": 20000}
# 하루 예산 계산
budget_value = estimate_day_budget.invoke(valid_args)
print(type(budget_value).__name__, budget_value) # int 165000
print(search_destination.invoke({"condition": "실내"})) # 롯데월드 아쿠아리움, 서울스카이
print(search_destination.invoke({"condition": "야간 천문대"})) # 검색 결과 없음

# 입력 오류 / 업무 오류 / 정상 복구
try:
    # ValidationError : 필수 필드 누락
    estimate_day_budget.invoke({"travelers": 3, "ticket_price": 35000})
except ValidationError as error:
    print("입력 오류", error) # 입력 오류 1 validation error for BudgetInput

try:
    # ValueError : 인원수 0 업무 오류
    # BudgetInput 에는 걸리지 않았으나 내부의 calculate_day_budget 에서 인원수가 1 미만이면 ValueError 을 던지도록 if 문 작성되어 있음
    estimate_day_budget.invoke({"travelers": 0, "ticket_price": 35000, "meal_budget": 20000})
except ValueError as error:
    print("업무 오류", error) # 업무 오류 여행 인원은 1명 이상이어야 합니다.

estimate_day_budget.invoke({"travelers": 2, "ticket_price": 35000, "meal_budget": 20000}) # 정상 반환
```

### agent

1. 모델 → Agent(Python) : estimate ~ 계산 도구 요청(3명, 입장료, 식비) (AIMessage 의 tool_calls → 도구 이름, arg, 호출 ID)
2. Agent → 모델 : 도구 실행하고 계산 결과 165000을 ToolMessage 로 전달 (ToolMessage → 실행 결과, tool_call_id)
3. 모델 : 결과를 읽고 최종 답변 작성 → Agent 가 답변을 포함한 상태를 반환

- **`create_agent()`** : 모델과 실제 Tool 객체들을 연결한 실행기 생성.
- **`AIMessage.tool_calls`**: 도구 이름·인자·호출 ID를 담은 요청 딕셔너리들의 리스트.
- **`ToolMessage`**: 실제 실행 결과. tool_call_id로 요청 ID와 대응.
- **ID 조회**: 결과 메시지를 ID별 딕셔너리로 구성해 같은 요청의 상태·본문 확인.
- **정확성 구분**: 이름 선택, 인자, 실행 성공, 최종 답변은 각각 확인.

```python
# Tool 을 모델에 연결
model = ChatOpenAI(model="gpt-4.1-mini", temperature=0)
agent = create_agent(model=model, tools=[estimate_day_budget, search_destination],
                     system_prompt="당신은 여행 도우미 입니다. 필요한 경우에만 Tool을 사용합니다. 복합 요청에는 필요한 Tool을 모두 사용합니다.")

# 예산 사례 선택과 Agent 실행
CASE_INDEX = 1
label, question, expected_tools = DEMO_CASES[CASE_INDEX]
print(label, question)

# 가져온 question 넣어서 요청 실행
# AI의 도구 요청 → 등록 함수 실행 → Tool 결과 전달 → AI의 다음 응답 흐름이 이루어진다.
# config 의 recursion_limit : 만에 하나 흐름이 무한히 계속되지 않도록 최대 12번 호출로 제한
agent_result = agent.invoke({"messages": [{"role": "user", "content": question}]}, config={"recursion_limit": 12})
messages = agent_result["messages"]

# 요청 ID 와 대응 결과 확인
requests = []
for message in messages:
    if isinstance(message, AIMessage):
        # 리스트.extend(iterable) : iterable에 존재하는 항목을 하나하나 꺼내서 추가한다.
        requests.extend(message.tool_calls)

    # 안의 동작의 결과값으로 딕셔너리 형태로 만든다. {message.tool_call_id 의 값 : message 값}
    results_by_id = {message.tool_call_id: message for message in messages if isinstance(message, ToolMessage)}

for call in requests:
    observation = results_by_id.get(call["id"])
    print("요청:", call["name"], call["args"], call["id"])
    # 요청: estimate_day_budget {'travelers': 3, 'ticket_price': 35000, 'meal_budget': 20000} call_NMf8xHepfGXDJvZJUqmqEef2
    print("대응 결과:", observation.status if observation else None, observation.content if observation else None)
    # 대응 결과: success 165000

print("마지막 답변:", messages[-1].content)

# Agent 가 예상했던 도구를 호출했는지 확인
def extract_tool_names(messages: list):
    """여러 AIMessage 에 나뉘어 생성된 Tool 이름을 모은다."""
    names: list[str] = []
    for message in messages:
        if not isinstance(message, AIMessage):
            continue
        names.extend(tool_call["name"] for tool_call in message.tool_calls)
    return names

actual_names = extract_tool_names(messages)
print("예상:", expected_tools, "실제:", actual_names)
```

- [LangGraph](#langgraph)
  - [Routing](#routing)
  - [실제 검색과 모델 활용](#실제-검색과-모델-활용)
- [Agentic](#agentic)
  - [Workflow / Agent 비교](#workflow--agent-비교)
    - [workflow](#workflow)
    - [agent](#agent)
