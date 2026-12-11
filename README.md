# KB-QA Agent

**A conflict-aware knowledge-base QA agent: the model decides each step, the code enforces the evidence**

![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-3776AB?logo=python&logoColor=white)
![Tests 47 passed](https://img.shields.io/badge/tests-47%20passed-2EA043)
![DeepSeek 45/45 runs passed](https://img.shields.io/badge/DeepSeek-45%2F45%20runs%20passed-4D6BFE)
![OpenAI-compatible](https://img.shields.io/badge/LLM-OpenAI--compatible-412991)

English | [简体中文](README.zh-CN.md)

Employees ask questions about company policies and product FAQs. When documents disagree, are missing or a tool fails, a plain RAG pipeline tends to guess. This agent answers only from text it has actually read, says when two documents conflict and asks which one applies, and stops with a clear status instead of inventing an answer.

The model drives a ReAct loop: it chooses to search, read a full document, rewrite the query or finish. The program runs the tools and **checks every final answer**: citations must be verbatim text read in this turn, a conflict must cite two documents, every number must have a source, and the loop has hard step limits.

<p align="center"><img src="docs/assets/agent_loop.png" width="720" alt="Agent loop: the model chooses actions, the code checks the final answer"></p>

## Results

| Check | Result |
|---|---|
| Offline unit and integration tests | **47/47** pass, no network |
| 15 acceptance cases with DeepSeek `deepseek-chat` | **15/15** pass |
| Stability: 15 cases × 3 runs | **45/45** runs pass, every case 3/3 |
| v1 → v2 prompt and validator changes | Searches under persistent failure 5 → 2; rejected `finish` calls 10 → 1; validator false rejections 4 → 0; answers 8–9% shorter |

Cases cover clear answers, paraphrases, conflicting documents, follow-up questions, out-of-scope questions, query rewriting, transient and permanent tool failures, step limits and partially answerable questions. Details: [evaluation](docs/03-evaluation.md).

## How it works

```mermaid
flowchart TD
    Q["Question + chat history"] --> M["Model picks an action<br/>(with a stated reason)"]
    M -->|search_docs| S["BM25 search<br/>passages, scores, coverage"]
    M -->|read_doc| R["Read full document<br/>register text as read"]
    M -->|finish| V{"Code checks<br/>citations / status / numbers"}
    S --> O["Observation + steps left"]
    R --> O
    V -->|rejected, with reason| O
    O --> M
    V -->|accepted| OUT["Structured answer + trace"]
    M -.->|step budget used| INC["incomplete<br/>step_limit_reached"]
```

There is no hard-coded "search then read the first hit" or "retry on failure" branch: the model sees every result, including errors, and decides what to do next. The code enforces four rules in [`check_finish`](src/kb_agent/agent.py):

1. **Verbatim citations.** Each quote must be a contiguous span of a document read with `read_doc` in this turn (NFKC-normalised). Search snippets cannot be cited, so the model has to read the whole document and see scope clauses.
2. **Status contracts.** `answered` needs at least one citation; `conflict_needs_confirmation` needs two different documents and a question naming both; `insufficient_evidence` and `tool_error` must list gaps and carry no citations.
3. **Grounded numbers.** Every number in the answer must appear in a citation, the question, the history or a document date. Chinese numerals with units ("四十五天") are normalised first.
4. **Budgets.** At most 8 model calls and 12 tool calls per turn by default; exceeding them returns `incomplete` with what was read.

Design notes: [solution](docs/02-solution.md).

## Example: two policies disagree

Question (the knowledge base is in Chinese): *"How long do I have to submit an expense claim?"* Real DeepSeek run, model reasons translated:

| Step | Action | Model's reason |
|---|---|---|
| 1 | `search_docs("报销期限")` and `search_docs("费用报销 提交时间 规定")` in parallel | Search directly, then with wording a policy is likely to use |
| 2 | `read_doc(D01)` and `read_doc(D02)` | Read both full policies to check scope and supersession clauses |
| 3 | `finish(conflict_needs_confirmation)` | The two documents set different deadlines and neither states which applies |

Result: the agent quotes D01 (30 days, 2023-03-01) and D02 (15 days, 2024-05-20) verbatim and asks the user which policy applies, instead of picking one. 3 of 8 steps, 4 of 12 tool calls. Full trace: [C03_conflict.md](examples/runs/deepseek-chat/C03_conflict.md).

## Quick start

Python 3.9+. The offline mock runs on the standard library only.

```bash
python -m venv .venv
.venv/bin/python -m pip install -r requirements.txt     # Windows: .venv\Scripts\python
python main.py ask "报销期限是多久？" --provider mock      # offline, no API key
python -m pytest                                          # 47 offline tests
```

To use a real model, copy [`.env.example`](.env.example) to `.env` and set:

| Variable | Meaning |
|---|---|
| `LLM_PROVIDER` | `openai` (any OpenAI-compatible API) or `mock` |
| `LLM_API_KEY` | API key (`.env` is git-ignored) |
| `LLM_BASE_URL` | e.g. `https://api.deepseek.com` or `https://dashscope.aliyuncs.com/compatible-mode/v1` |
| `LLM_MODEL` | e.g. `deepseek-chat`, `qwen-plus` |
| `LLM_TIMEOUT` | Request timeout in seconds (default 60) |

```bash
python main.py ask "报销期限是多久？" --provider openai     # one question
python main.py chat --provider openai                       # multi-turn chat
python main.py run-cases --provider openai --repeat 3       # all cases, 3 runs each
```

<details>
<summary><strong>More options</strong></summary>

| Option | Effect |
|---|---|
| `--fail search_docs:once` | Fault injection: `tool:once\|always\|N`, `*` for all tools, repeatable |
| `--max-steps 2` | Model calls per turn (default 8); returns `incomplete` when used up |
| `--max-tool-calls N` | Tool calls per turn (default 12) |
| `--exclude-docs D02` | Temporarily remove a document |
| `--overlay-dir data/variants/d02_scoped` | Replace documents with same-ID variants |
| `--docs-dir DIR` | Use another knowledge base |
| `--only C03,C08` | Run selected cases |
| `--history FILE` | Chat history JSON for `ask` |
| `--json` / `--save FILE` | Print or save full JSON, including the trace |

Documents are plain Markdown in `data/docs/` and are re-read on every run, so editing one changes the answer with no re-indexing:

```bash
python main.py ask "报销期限是多久？" --exclude-docs D02
python main.py ask "报销期限是多久？" --overlay-dir data/variants/d02_scoped
```

</details>

## Explore the evidence

| What | Where |
|---|---|
| Acceptance cases (input and expectation) | [examples/cases.json](examples/cases.json) |
| Real-model runs: steps, arguments, results, reasons | [examples/runs/deepseek-chat/summary.md](examples/runs/deepseek-chat/summary.md) |
| Stability runs | [examples/runs/deepseek-chat/stability/summary.md](examples/runs/deepseek-chat/stability/summary.md) |
| v1 vs v2 comparison | [docs/03-evaluation.md](docs/03-evaluation.md#v2-改进前后对比) |
| Offline mock runs | [examples/runs/mock/summary.md](examples/runs/mock/summary.md) |
| Requirements, design, evaluation, AI usage, retrospective | [docs/](docs/) |

## Repository structure

```text
src/kb_agent/        agent.py (loop and checks), tools.py, retrieval.py, docs.py, prompts.py, llm/
tests/               offline tests
data/docs/           synthetic knowledge base (D01–D07); data/variants/ holds document variants
examples/cases.json  15 acceptance cases
examples/runs/       per-case input, output and trace (.md to read, .json full data);
                     deepseek-chat/ is the final version, -v1 … -v2.2 record the iterations
docs/                01 requirements · 02 design · 03 evaluation · 04 AI usage · 05 retrospective
```

<details>
<summary><strong>Limitations</strong></summary>

- The offline mock only exercises the control flow. It cannot rewrite queries semantically (C07) or understand scope (C12) and supersession (C14).
- Retrieval is lexical (BM25 over Chinese character bigrams); synonyms depend on the model rewriting the query. The knowledge base has 7 synthetic documents.
- The model judges whether documents conflict; the code only guarantees that a reported conflict cites both documents.
- Number checks cover Arabic numerals and Chinese numerals with units. Counts without units ("分三档") are not checked. Derived numbers (such as "0 days") are deliberately rejected, costing one extra step.
- Out-of-scope questions often trigger one more search than necessary (C06).
- There is no vector retrieval or UI.

More in [docs/03-evaluation.md](docs/03-evaluation.md).

</details>
