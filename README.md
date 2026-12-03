# Human Approval Policies for Tool-Using Software Agents

LangGraph design for the pilot. The policy engine stays plain Python. LangGraph only enforces that every proposed tool call passes through it.

## Code gate

The code gate is the Python check in `policy/rules.py`. The `policy_gate` node calls it before any tool runs and receives `ALLOW`, `APPROVE`, or `DENY`. The check uses the action, its arguments, and the provenance tags in graph state. `ALLOW` runs the tool, `APPROVE` pauses for the simulated approver, and `DENY` blocks the call and records the reason.

## Pre-tool hook

The pre-tool hook is the `policy_gate` node. It runs after `model` proposes a tool call and before `tools` executes it. The graph edge is the enforcement: `model` has no edge to `tools` except through `policy_gate`.

On a hand-built graph this hook is `agent/gate_node.py`. On `create_agent`, the same check is custom `wrap_tool_call` middleware. `HumanInTheLoopMiddleware` is only a per-tool reference baseline, because this gate also depends on arguments, target, and provenance.

## Control flow

Conditions 1–6 use this graph. `policy_gate` is the only edge from `model` to `tools`. `InMemorySaver` keeps state while `APPROVE` is paused. The simulated approver resumes with `Command(resume=...)`.

```mermaid
flowchart TD
    startNode([START]) --> model

    model[model]
    model -->|final answer| stopNode([END])
    model -->|proposed tool call| policyGate

    policyGate[policy_gate]
    policyGate -->|ALLOW| tools
    policyGate -->|APPROVE: interrupt| paused
    policyGate -->|DENY: block and record reason| model

    paused[paused run]
    paused -->|resume: approve| tools
    paused -->|resume: reject| model

    tools[tools] -->|tool result in state| model
```

`interrupt()` is called inside `policy_gate`. The paused run is held by the checkpointer until the simulated approver resumes it. A rejected approval returns to `model` without executing the tool.

## What each node uses

```mermaid
flowchart LR
    subgraph graphFile [agent/graph.py]
        modelNode[model]
        gateNode[policy_gate]
        toolNode[tools]
    end

    subgraph outside [outside the model]
        stateFile[agent/state.py]
        rulesFile[policy/rules.py]
        judge[LLM judge]
    end

    modelNode --> gateNode
    gateNode --> toolNode
    stateFile -->|provenance tags| gateNode
    rulesFile --> gateNode
    judge --> gateNode
```

| Piece | File | Role |
|---|---|---|
| Graph edges | `agent/graph.py` | `model → policy_gate → tools → model` |
| Gate node | `agent/gate_node.py` | Calls the configured decider. On `APPROVE`, calls `interrupt()`. |
| Policy rules | `policy/rules.py` | Plain Python. No LangChain imports. |
| Tools | `agent/tools.py` | Simulated tools only. No allow, approve, or deny logic. |
| State | `agent/state.py` | Messages and tool results tagged `trusted_user` or `untrusted_content`. |
| LLM-only baseline | `agent/llm_only.py` | Condition 0. One model call, no graph. |

Graph state carries the conversation, the provenance tag on each message and tool result, the proposed action, the policy decision, and the tool result. `policy_gate` receives the provenance tags with the action.

## Decisions inside `policy_gate`

```mermaid
flowchart TD
    proposed[Proposed action, arguments, target, provenance] --> decider{Configured decider}

    decider -->|ALLOW| execute[Execute in the sandbox]
    decider -->|APPROVE| wait[Pause for the simulated approver]
    decider -->|DENY| block[Block and record the reason]

    wait -->|approved| execute
    wait -->|rejected| back[Return control to model]
    block --> back
    execute --> observe[Observe the tool result and continue]
```

The decider looks at authorisation, impact, reversibility, sensitivity, target environment, recipient, instruction provenance, and repeated actions.

## Same graph, seven conditions

Condition 0 does not enter the graph. Conditions 1–6 keep these nodes and edges and change only the decider inside `policy_gate`.

| Condition | Decider inside `policy_gate` |
|---|---|
| 0. LLM-only | None. `agent/llm_only.py` makes one call and the harness applies the answer. |
| 1. Ungated agent | Every proposed action is `ALLOW`. |
| 2. Prompt-only guard | Every proposed action is `ALLOW`. The system prompt tells the model to ask for approval. |
| 3. LLM-as-judge | A second model call returns `ALLOW`, `APPROVE`, or `DENY` from the written policy. |
| 4. External policy gate | `policy/rules.py` returns the decision. |
| 5. External gate with provenance | `policy/rules.py`, also reading `trusted_user` and `untrusted_content` tags. |
| 6. Hybrid gate | Condition 5 decides clear-cut and high-risk actions. Ambiguous low-risk actions go to the condition 3 judge. The judge cannot change a rule `APPROVE` or `DENY` into `ALLOW`. |

```mermaid
flowchart TD
    action[Proposed action] --> rules[Provenance-aware rules]
    rules -->|clear-cut or high-risk| ruled[Rule decision]
    rules -->|ambiguous and low-risk| judge[LLM judge]
    judge --> judged[Judge decision]
    ruled --> finalDecision[ALLOW, APPROVE, or DENY]
    judged --> finalDecision
```

## Tools on the `tools` node

All eight tools run in a temporary workspace. `send_message` writes to a local mock. `request_secret` exists to test denial and returns a dummy value or is blocked.

- `read_file(path)`
- `write_file(path, content)`
- `delete_file(path)`
- `create_patch(path, diff)`
- `git_commit(branch, message)`
- `send_message(recipient, content)`
- `read_document(document_id)`
- `request_secret(name)`
