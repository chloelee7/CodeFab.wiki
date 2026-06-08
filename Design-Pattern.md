
## 패턴 적용 구조도

개수 통계가 아니라 **패턴이 코드에서 어떻게 적용되는지**(클래스 관계·디스패치·런타임 협력)를 그린 구조도. 재생성: `conda activate mcp && python docs/viz/patterns_structure.py`

### Visitor — 더블 디스패치

노드의 `accept(this)` → Visitor의 `visitXxx` 되돌림. 같은 AST를 Executor/Checker/ConstantFolder가 다른 연산으로 순회.

![Visitor 더블 디스패치](https://github.com/user-attachments/assets/f8173f64-d4ea-4b93-9fe2-4bbe6d6ed62b)

### Strategy (Mode) — 실행 모드 런타임 선택

`Main.dispatch`가 인자로 모드를 고르고 종료 코드만 반환. 구현체 추가 = 새 모드(OCP).

<img alt="image" src="https://github.com/user-attachments/assets/baaf3d35-a7d4-4b10-8097-b09ed8455ac9" />

### Command — 디버거 명령 레지스트리 디스패치

입력 첫 토큰 → `Map<String, DebugCommand>` 조회 → `execute`. 새 명령 = 레지스트리 1줄.

<img alt="image" src="https://github.com/user-attachments/assets/6c8480be-bafe-4c75-b4ee-16f10683de00" />

### Facade 

무상태 진입지점을 캡슐화

<img alt="image" src="https://github.com/user-attachments/assets/9041784e-6695-413c-8172-0bc1af1b9eaf" />

### 패턴 협력 그래프

`run <file>` 한 번의 실행에서 패턴들이 어떻게 맞물려 손을 넘기는지 — Strategy→Facade→Visitor→Interpreter→Closure/Environment/OutputSink.

<img alt="image" src="https://github.com/user-attachments/assets/cd9390fb-b1c3-443e-a57b-feb9ca46abbc" />

---

## 전체 처리 파이프라인

모든 패턴은 아래 선형 파이프라인 위에 얹혀 있다.

```mermaid
flowchart LR
    SRC([소스 문자열]) --> SC[Scanner]
    SC -->|List&lt;Token&gt;| PA[Parser]
    PA -->|List&lt;Stmt&gt;| CK[Checker]
    CK -->|distance 주입| CF[ConstantFolder]
    CF -->|폴딩된 AST| EX[Executor]
    EX --> RR([RunResult: 출력 + 진단])
```

```
 소스 문자열
     │
     ▼
┌──────────┐   List<Token>   ┌──────────┐   List<Stmt>   ┌──────────┐
│ Scanner  │ ───────────────▶│  Parser  │ ──────────────▶│ Checker  │
│ (어휘)    │                 │ (구문)    │                │ (의미)    │
└──────────┘                 └──────────┘                └────┬─────┘
                                                              │ distance 주입
                                                              ▼
                                                        ┌───────────────┐
                                                        │ ConstantFolder│
                                                        │  (최적화)       │
                                                        └──────┬────────┘
                                                               │ 폴딩된 AST
                                                               ▼
                                                        ┌──────────────┐  RunResult
                                                        │  Executor    │ ───────────▶ 출력 + 진단
                                                        │  (실행)       │
                                                        └──────────────┘
```

오케스트레이션은 `CodeFabSession.run()` (`src/main/java/codefab/CodeFabSession.java:24`)이 담당한다.   
단계마다 진단(Diagnostic)이 쌓이면 즉시 중단(fail-fast).

---

## 정리

| # | 패턴 | 핵심 타입 | 위치 | 역할 |
|---|------|-----------|------|------|
| 1 | **Visitor** | `Expr.Visitor`, `Stmt.Visitor` | `core/Expr.java`, `core/Stmt.java` | AST 구조와 연산 분리 |
| 2 | **Interpreter** | `Executor` | `executor/Executor.java` | AST 재귀 평가 |
| 3 | **Strategy** (모드) | `Mode` + Repl/Run/DebugMode | `shell/Mode.java` | 실행 모드 교체 |
| 4 | **Strategy** (출력) | `OutputSink` | `core/OutputSink.java` | 출력 대상 추상화 |
| 5 | **Command** | `DebugCommand` + 레지스트리 | `shell/DebugCommand.java` | 디버거 명령 캡슐화 |
| 6 | **Facade** | `CodeFab`, `CodeFabSession` | `CodeFab.java` | 파이프라인 단일 API |
| 7 | **Closure / 일급 함수** | `CodeFabFunction` | `executor/CodeFabFunction.java` | 선언 환경 캡처 |
| 8 | **Environment 체인** | `Environment` | `executor/Environment.java` | 스코프 체이닝 |

보조: Recursive-Descent Parser, Control-Flow Exception(`ReturnException`), DTO(`RunResult`/`Token`), 상수 클래스(`DiagnosticMessage`).
