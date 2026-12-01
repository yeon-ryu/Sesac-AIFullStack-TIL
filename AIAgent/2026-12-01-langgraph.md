# LangGraph
LangGraph : 상태를 전달하며 작업 노드와 연결 경로를 실행하는 라이브러리

## State / Node / Endge

작업 연결

- 노드 : 현재 상태를 읽고 필요한 변경값을 반환하는 작업 함수
- 엣지 : 작업 사이의 이동, START/END 는 시작/종료 지점
- 상태 : 노드 사이에 전달하는 작업 데이터

체인과 그래프 ****: 같은 고정 작업도 표현 가능. **연결 방식**과 **상태 반영 방식**에 차이가 있다.

- 부분 반환 : context/answer/path 등 갱신할 키만 반환
- StateGraph(클래스) : 어떤 모양의 State 를 공유할지 정함
    - `compile()` : 연결을 실행 가능한 그래프 구성. 실행은 `invoke()`
    - `add_node(”노드명”, 함수)` : 함수를 그래프 노드로 등록. 변경 사항이 있는 것만 상태를 알아서 변경해준다.
    - `add_edge(시작 노드, 다음 작업 노드)` : 그래프가 실행될 순서 표현 (작업 노드 연결). 이 시점에서 실행되지는 않는다.

```python
from dotenv import load_dotenv
from langchain_core.runnables import RunnableLambda

from typing import TypedDict
from langgraph.graph import START, END, StateGraph

load_dotenv()

# 노드에 전달하기 위한 State 의 구조
# TypedDict 를 상속받은 클래스
class LessionState(TypedDict): # TypedDict : 딕셔너리 타입 선언
    """Chain 과 Graph 가 공통으로 전달하는 여행 작업 데이터"""
    question: str
    context: str
    answer: str
    path: list[str] # 작업 실행 기록

# 검색 도구 역할
def retrieve(state: LessionState) -> dict:
    if "무료" in state["question"] or "산책" in state["question"]:
        context = "석촌호수는 무료 야외 산책 장소입니다."
    else:
        context = ("롯데월드 아쿠아리움은 실내 장소이고 "
                   "성인 기준 입장료는 35,000원 입니다.")
    
    return {"context": context, "path": state["path"] + ["retrieve"]}

# 답변 역할
def generate(state: LessionState) -> dict:
    answer = f"여행 질문: {state['question']}\n검색 근거: {state['context']}"
    return {"answer": answer, "path": state["path"] + ["generate"]}

# 체인 연결
def retrieve_chain_step(state: LessionState) -> LessionState:
    # **: 딕셔너리 안에 있는 key 와 value 들을 펼쳐서 넣는다. key 값이 중복될 경우, 앞쪽 키는 뒤쪽 키에 덮어씌여진다.
    # {"question":"aa", "context":"", "answer":"", path:[], "context":"a", path=["retrueve"]}
    # -> {"question":"aa", "answer":"", "context":"a", path=["retrueve"]}
    return {**state, **retrieve(state)}

def generate_chain_step(state: LessionState) -> LessionState:
    return {**state, **generate(state)}

def build_langchain():
    return RunnableLambda(retrieve_chain_step) | RunnableLambda(generate_chain_step)

# 그래프 연결
def build_graph():
    # 어떤 모양의 State 를 공유할지 정한다.
    builder = StateGraph(LessionState)
    
    # 함수를 그래프의 노드로 등록
    # 상태를 알아서 갱신해준다.
    builder.add_node("retrieve", retrieve)
    builder.add_node("generate", generate)

    # 그래프 실행될 순서 표현
    builder.add_edge(START, "retrieve")
    builder.add_edge("retrieve", "generate")
    builder.add_edge("generate", END)
    
    # invoke() 할 수 있는 그래프 반환
    return builder.compile()

# 체인과 그래프 비교
comparison_chain = build_langchain()
comparison_graph = build_graph()

question = "비 오는 날 송파에서 갈 만한 실내 장소는?"

# 초기 상태
initial = {"question": question, "context": "", "answer": "", "path": []}

# 체인 실행과 그래프 실행의 결과값은 동일하게 나온다.
# 체인 실행
chain_result = comparison_chain.invoke(initial)
# 그래프 실행
graph_result = comparison_graph.invoke(initial)
```

부분 갱신과 전체 상태 관찰

- `stream_mode="values"`: 단계별로 결합된 전체 상태를 반환.
그래프가 진행될 때마다 Graph 에 설정해놓은 객체를 보여준다. (초기 상태 → 다음 노드 후 상태 → 다음 노드 후 상태)

```python
class TripState(TypedDict):
    place: str
    travelers: int
    ticket_price: int
    total_price: int
    message: str
    path: list[str] # 작업 순서

def calculate_total(state: TripState) -> dict:
    total = state["travelers"] * state["ticket_price"]
    return {"total_price": total, "path": ["calculate_total"]}

def make_message(state: TripState) -> dict:
    message = (
        f"{state['place']} 여행자 {state['travelers']}명의 예상 입장료는 "
        # `:` : 천 단위로 쉼표 넣어서 표시
        f"{state['total_price']:,}원 입니다."
    )

    return {"message": message, "path": state["path"]+ ["make_mesage"]}

trip_initial = {"place": "서울 스카이", "travelers" : 3, "ticket_price": 31000, "total_price" : 0, "message": "", "path": []}

partial_update = calculate_total(trip_initial)

def build_graph():
    builder = StateGraph(TripState)

    builder.add_node("calculate_total", calculate_total)
    builder.add_node("make_message", make_message)

    builder.add_edge(START, "calculate_total")
    builder.add_edge("calculate_total", "make_message")
    builder.add_edge("make_message", END)

    return builder.compile()

trip_graph = build_graph()

# 실행 중 상태 확인
trip_states = []
for snapshot in trip_graph.stream(trip_initial, stream_mode="values"):
    trip_states.append(snapshot)
    print(snapshot)

trip_result = trip_states[-1]

print("원래 입력 총액:", trip_initial["total_price"]) # 원래 입력 총액: 0
print("결과 총액:", trip_result["total_price"]) # 결과 총액: 93000
# 서울 스카이 여행자 3명의 예상 입장료는 93,000원 입니다. ['calculate_total', 'make_mesage']
print(trip_result["message"], trip_result["path"])

for place, travelers, price in [("아쿠아리움", 1, 35000), ("석촌호수", 4, 0)]:
    case = {"place": place, "travelers": travelers, "ticket_price": price, "total_price": 0, "message": "", "path": []}
    case_result = trip_graph.invoke(case)
    # 아쿠아리움 여행자 1명의 예상 입장료는 35,000원 입니다.
    # 석촌호수 여행자 4명의 예상 입장료는 0원 입니다.
    print(case_result["message"])
```

## Reducer / Routing

누적과 조건 분기

### Reducer

리듀서(reducer) : 상태의 기존 값과 새 갱신값을 결합하는 규칙

- 리듀서를 설정하지 않으면 기본적으로는 새 목록으로 교체하여 순차 실행 후 마지막 메모만 남는다.
- 리듀서를 설정하면 이전 리스트에 새 리스트가 합해진다.
- **`Annotated[타입, 규칙]`** : 타입 선언에 추가 정보를 덧붙여 적게 해주는 파이썬 도구
LangGraph 가 결합 규칙을 읽음
- **`operator.add`** : 기존 리스트와 새 리스트를 이어 붙이는 리듀서

```python
from dotenv import load_dotenv
from typing import Annotated, TypeDice, Literal
from langgraph.graph import START, END, StateGraph

import operator

load_dotenv()

class ResearchState(TypedDict):
    topic: str
    notes: Annotated[list[str], operator.add] # 새 리스트를 주면 리듀서로 결합

def find_destination(state: ResearchState) -> dict:
    # 새 메모만 반환해야 한다. 이미 저장된 메모까지 합쳐 반환하면 중복될 수 있다.
    return {"notes": [f"관광지 조사: {state['topic']}의 실내 장소를 찾았습니다."]}

def find_budget(state: ResearchState) -> dict:
    return {"notes": [f"예산 조사: {state['topic']}의 입장료 정보를 찾았습니다."]}

def find_meal(state: ResearchState) -> dict:
    return {"notes": [f"식사 조사: {state['topic']}의 주변 식당 정보를 찾았습니다."]}

def build_graph():
    builder = StateGraph(ResearchState)

    builder.add_node("destination", find_destination)
    builder.add_node("budget", find_budget)
    builder.add_node("meal", find_meal)

    builder.add_edge(START, "destination")
    builder.add_edge("destination", "budget")
    builder.add_edge("budget", "meal")
    builder.add_edge("meal", END)

    return builder.compile()

research_graph = build_graph()
# 그래프 실행하고 작업 진행 사항을 list 형태로 반환
raesearch_states = list(research_graph.stream({"topic": "청량리 여행", "notes":[]}, stream_mode="values"))

for state in raesearch_states:
    print(len(state["notes"]), state["notes"]) # 0 ~ 3 개 까지 출력된다.
```

- [LangGraph](#langgraph)
  - [State / Node / Endge](#state--node--endge)
  - [Reducer / Routing](#reducer--routing)
    - [Reducer](#reducer)
