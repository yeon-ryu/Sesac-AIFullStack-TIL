# LangSmith

LangSmith : LLM 기반 어플리케이션과 AI 에이전트의 내부 동작을 추적/디버깅하고 성능을 테스트/평가/모니터링 하는 관찰 가능성 플랫폼

https://smith.langchain.com/

1. Workspace 생성 (기본적으로 존재하면 해당 워크스페이스 사용해도 됨)
2. Settings → API Keys → + API Key → Personal Access Token (개인 실습용)
3. Create API Key

## 환경 설정

env 파일

```json
LANGSMITH_API_KEY=공식 페이지에서 발급 받은 api 키 값
LANGSMITH_TRACING=false
LANGSMITH_LESSON_ALIAS=랭스미스에서 사용할 별칭
```

### 환경 설정 확인

```python
"""환경 확인은 준비된 코드에서 시작합니다. 기본 실행은 로컬 확인입니다."""
import argparse
import os

from langsmith import Client

from workflow_components import LANGSMITH_REQUIRED, langsmith_setting_errors, lesson_project_name

def masked(value: str | None) -> str:
    return "SET" if value and value.strip() else "MISSING"

def main() -> None:
    parser = argparse.ArgumentParser()
    parser.add_argument("--run", action="store_true", help="인증된 프로젝트 조회로 연결을 확인합니다.")
    args = parser.parse_args()
    errors = langsmith_setting_errors()
    print("[환경 변수]")
    for name in LANGSMITH_REQUIRED:
        value = os.getenv(name)
        print(f"{name}: {masked(value) if name == 'LANGSMITH_API_KEY' else value or 'MISSING'}")
    if errors:
        for error in errors:
            print("-", error)
        if args.run:
            raise SystemExit("설정을 수정한 뒤 다시 실행하세요.")
        return
    print("Trace 프로젝트:", lesson_project_name())
    if not args.run:
        print("[DRY RUN] 실제 인증 연결 확인: python D_11_Langsmith/01_setup_check.py --run")
        return
    try:
        list(Client().list_projects(limit=1))
    except Exception as error:
        raise SystemExit(f"LangSmith 인증/연결 확인 실패 ({type(error).__name__}). 키·워크스페이스·연결 주소를 확인하세요.") from None
    print("LangSmith 인증된 프로젝트 조회: OK (Trace 업로드 확인과는 별개입니다.)")

if __name__ == "__main__":
    main()
```

## LangSmith 추적

### 검증 실패 확인

- 검증 실패 : validator 에서 실패 시, LangSmith 의 output 에서 실패한 원인 등을 확인 가능
        
- 실행 예외 : (`—runtime-error —run` ) 으로 예외를 발생시키고 langsmith 로 확인 (version 이 runtime-error 이면 에러 발생하도록 코드 작성)
            

```python
import argparse

from lesson_support import DEMO_INPUTS, lesson_trace
from workflow_components import run_workflow

def main() -> None:
    parser = argparse.ArgumentParser(description="검증 실패와 실행 예외 구분")
    parser.add_argument("--run", action="store_true", help="LangSmith에 실행 기록을 전송합니다.")
    parser.add_argument("--runtime-error", action="store_true", help="초안 작성 직전에 일부러 예외를 발생시킵니다.")
    args = parser.parse_args()
    version = "baseline"
    if args.runtime_error:
        version = "runtime_error"

    # --run을 붙였을 때만 아래 실행의 기록을 LangSmith로 보냅니다.
    with lesson_trace(args.run):
        result = run_workflow(DEMO_INPUTS, version=version)

    print("Draft:", result["draft"])
    print("Validation:", result["validation"])

if __name__ == "__main__":
    main()
```

&nbsp;

커스텀 함수

```python
@contextmanager
def lesson_trace(upload: bool):
    """블록 안의 실행을 필요할 때만 기록하고, 종료 전에 전송을 기다립니다."""
    client = None
    if upload:
        require_langsmith_settings()
        client = Client()

    project = lesson_project_name() if upload else None
    try:
        with tracing_context(enabled=upload, client=client, project_name=project):
            yield
    finally:
        if client is not None:
            client.flush()
            print("Trace 전송 대기를 마쳤습니다. 수신 여부는 LangSmith 화면에서 확인하세요.")

@traceable(name="d-travel-workflow")
def run_workflow(
    inputs: dict, version: Literal["baseline", "fixed", "runtime_error"] = "fixed"
) -> dict:
    request = TripRequest(**inputs)

    # 수정 전에는 장소 검색을 건너뛰어서 비용 계산에 빈 후보 목록이 들어간다.
    places = [] if version == "baseline" else search_destinations(request)
    budget_options = calculate_budget_options(request, places)

    # 예외 실습에서는 초안 작성이 빠져 검증 전에 실행이 끝난다.
    if version == "runtime_error":
        raise ValueError("실행 결과에 Draft가 없습니다. compose Task를 확인하세요.")

    draft = compose_draft(request, places, budget_options)
    report = validate_draft(request, draft, budget_options)
    return {"draft": draft.model_dump(), "validation": report.model_dump()}
```

## 추적 예시

### Graph

```python
import argparse

from typing import NotRequired, TypedDict

from langchain_core.tracers.langchain import wait_for_all_tracers
from langgraph.graph import END, START, StateGraph

from lesson_support import lesson_trace

class BudgetState(TypedDict):
    people: int
    budget: int
    estimated_cost: NotRequired[int]
    passed: NotRequired[bool]

def executor(state: BudgetState) -> dict:
    # 1인 식비 2만 원과 교통비 5천 원을 합산한다.
    return {"estimated_cost": state["people"] * 25_000}

def validator(state: BudgetState) -> dict:
    return {"passed": state["estimated_cost"] <= state["budget"]}

def run_graph(inputs: dict) -> dict:
    builder = StateGraph(BudgetState)
    builder.add_node("executor", executor)
    builder.add_node("validator", validator)
    builder.add_edge(START, "executor")
    builder.add_edge("executor", "validator")
    builder.add_edge("validator", END)
    result = builder.compile().invoke(inputs, config={"run_name": "lesson-budget-graph"})
    wait_for_all_tracers()
    return result

if __name__ == "__main__":
    parser = argparse.ArgumentParser(description="LangGraph 노드별 입력과 출력 확인")
    parser.add_argument("--run", action="store_true", help="LangSmith에 실행 기록을 전송합니다.")
    args = parser.parse_args()
    inputs = {"people": 3, "budget": 200_000}
    # --run을 붙였을 때만 아래 실행의 기록을 LangSmith로 보냅니다.
    with lesson_trace(args.run):
        result = run_graph(inputs)
    print(f"예상 비용: {result['estimated_cost']:,}원 / 예산 통과: {result['passed']}")
```

## 같은 사례 수정 전후 평가

```python
from langsmith import tracing_context

from workflow_components import EVALUATION_CASES, run_workflow, workflow_evaluator

case = EVALUATION_CASES[0]
inputs = case["inputs"] # 여행 코드에 넘길 조건
reference_outputs = case["outputs"] # 채점할 기대값

# version 만 바꿔서 같은 inputs 으로 실행
with tracing_context(enabled=False): #LangSmith 에 기록하지 않는다.
    baseline_output = run_workflow(inputs, version="baseline")
    fixed_output = run_workflow(inputs, version="fixed")

for version, output in [("baseline", baseline_output), ("fixed", fixed_output)]:
    print(version, "선택 장소", output["draft"]["selected_place"])
    print("검증", output["validation"]) # baseline 은 False, fixed 는 True 로 나온다.

baseline_score = workflow_evaluator(baseline_output, reference_outputs)
fixed_score = workflow_evaluator(fixed_output, reference_outputs)
print("수정 전", baseline_score["score"]) # 0
print("수정 후", fixed_score["score"]) # 1
```

&nbsp;

커스텀 함수 / 변수

```python
def workflow_evaluator(outputs: dict, reference_outputs: dict) -> dict:
    """PASS/FAIL뿐 아니라 실패 이유가 기대 조건과 같은지도 평가합니다."""
    # Workflow의 실제 검증 결과와 Dataset에 적어 둔 기대 결과를 나누어 읽는다.
    actual_pass = bool(outputs["validation"]["passed"])
    expected_pass = bool(reference_outputs["expected_pass"])
    selected_place = outputs["draft"]["selected_place"]
    failures = list(outputs["validation"]["failed_conditions"])
    # 예산 부족으로 거절한 것과 Task를 빠뜨려 실패한 것을 구분한다.
    has_missing_task = any(
        "Task의 실행 결과가 없습니다." in failure for failure in failures
    )
    passed = actual_pass == expected_pass
    # 성공해야 하는 사례는 장소가 선택되고 실패 이유도 없어야 정답이다.
    if expected_pass:
        passed = passed and selected_place is not None and not failures
    else:
        # 실패해야 하는 사례는 기대한 이유로 거절해야 정답이다. Task 누락은 정답이 아니다.
        expected_failure = reference_outputs.get("expected_failure_keyword", "")
        passed = passed and bool(expected_failure) and any(
            expected_failure in failure for failure in failures
        ) and not has_missing_task
    return {
        "key": "workflow_requirement_match",
        # Workflow의 성공 여부가 아니라, 기대 기준과 일치하면 1점이다.
        "score": int(passed),
        "comment": (
            f"expected_pass={expected_pass}, actual_pass={actual_pass}, "
            f"selected_place={selected_place}, failures={failures}"
        ),
    }

# 입력과 기대 기준을 짝지어 둔다. 예산이 부족한 세 번째 사례는 거절이 정답이다.
# 이런 데이터를 묶어 놓은 것을 Dataset 이라 한다.
EVALUATION_CASES = [
    {
        "inputs": {
            "goal": "비 오는 날 아이와 갈 송파 하루 일정을 만들어줘.",
            "weather": "rain",
            "people": 3,
            "budget": 200_000,
            "children": True,
        },
        "outputs": {"expected_pass": True},
    },
    {
        "inputs": {
            "goal": "맑은 날 2명이 갈 송파 하루 일정을 만들어줘.",
            "weather": "clear",
            "people": 2,
            "budget": 100_000,
            "children": False,
        },
        "outputs": {"expected_pass": True},
    },
    {
        "inputs": {
            "goal": "비 오는 날 3명이 5만원으로 갈 일정을 만들어줘.",
            "weather": "rain",
            "people": 3,
            "budget": 50_000,
            "children": True,
        },
        "outputs": {
            "expected_pass": False,
            "expected_failure_keyword": "예산 50,000원을 초과",
        },
    },
]
```

### Dataset

Dataset : 분석, 머신러닝(AI) 모델 학습, 보고 등의 목적으로 체계적으로 모아 둔 관련 데이터의 집합

- `client.evaluate()` : 평가 기준 설정
    - baseline_target 이나 fixed_traget 등을 설정에 넣어줘서 사용한다.
- Dataset 을 생성 : `--create-dataset` (코드에서 설정한 옵션) → LanSmith 의 Datasets & Experiments 에서 확인 가능
    
    !image.png
    
    같은 데이터셋, 같은기준으로 다른 target 을 넣으면 비교할 수 있다.
    
    !image.png
    
    check → compare
    
    !image.png
    
    마지막 항목에서, fixed 는 다 찾아왔지만 실패 이유를 제대로 알려준 건 fixed 이기에 fixed 만 1점 점수를 준다. baseline 은 아예 장소 자체를 못 찾아왔기에 0점이다.
    
- 수정 전 버전 평가 : `--evaluate-baseline` (코드에서 설정한 옵션)

```python
import argparse

from langsmith import Client

from lesson_support import (
    BASELINE_EXPERIMENT_PREFIX, ensure_dataset,
    experiment_names, lesson_dataset_name, show_local_scores,
)
from workflow_components import baseline_target, require_langsmith_settings, workflow_evaluator

def main() -> None:
    parser = argparse.ArgumentParser(description="평가 Dataset과 수정 전 실험 준비")
    mode = parser.add_mutually_exclusive_group()
    mode.add_argument("--create-dataset", action="store_true", help="세 평가 사례를 LangSmith에 저장합니다.")
    mode.add_argument("--evaluate-baseline", action="store_true", help="수정 전 버전을 평가합니다.")
    parser.add_argument("--new-experiment", action="store_true", help="기존 실험이 있어도 새 실험을 만듭니다.")
    args = parser.parse_args()
    if args.new_experiment and not args.evaluate_baseline:
        parser.error("--new-experiment는 --evaluate-baseline과 함께 사용합니다.")
    if not (args.create_dataset or args.evaluate_baseline):
        show_local_scores()
        print("[LOCAL] 서버 작업 없음. --create-dataset 또는 --evaluate-baseline으로 서버 작업을 선택하세요.")
        return
    require_langsmith_settings()
    client = Client()
    if args.create_dataset:
        ensure_dataset(client)
        return

    existing = experiment_names(client, BASELINE_EXPERIMENT_PREFIX)
    if existing and not args.new_experiment:
        print("기존 baseline 실험을 먼저 확인하세요:", existing)
        return
    client.evaluate(
        baseline_target,  # 수정 전 코드 실행
        data=lesson_dataset_name(),  # 입력과 기대값이 담긴 Dataset 이름
        evaluators=[workflow_evaluator],  # 실제 결과와 기대값을 비교하는 채점 함수
        experiment_prefix=BASELINE_EXPERIMENT_PREFIX,  # 실험 이름 앞부분: workflow-baseline
        max_concurrency=1,  # 사례를 한 번에 하나씩 처리
        upload_results=True,  # 실제 결과와 점수를 LangSmith에 저장
        metadata={"version": "baseline", "lesson": "workflow-evaluation"},  # 실험에 남길 버전과 용도
    )
    print("baseline 평가를 마쳤습니다. 서버 화면에서 세 사례의 점수와 오류를 확인하세요.")

if __name__ == "__main__":
    main()
```

- [LangSmith](#langsmith)
  - [환경 설정](#환경-설정)
    - [환경 설정 확인](#환경-설정-확인)
  - [LangSmith 추적](#langsmith-추적)
    - [검증 실패 확인](#검증-실패-확인)
  - [추적 예시](#추적-예시)
    - [Graph](#graph)
  - [같은 사례 수정 전후 평가](#같은-사례-수정-전후-평가)
    - [Dataset](#dataset)
