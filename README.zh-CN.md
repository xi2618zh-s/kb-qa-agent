# KB-QA Agent：冲突感知的企业知识问答 Agent

![Python 3.9+](https://img.shields.io/badge/python-3.9%2B-3776AB?logo=python&logoColor=white)
![Tests 47 passed](https://img.shields.io/badge/tests-47%20passed-2EA043)
![DeepSeek 45/45 runs passed](https://img.shields.io/badge/DeepSeek-45%2F45%20runs%20passed-4D6BFE)
![OpenAI-compatible](https://img.shields.io/badge/LLM-OpenAI--compatible-412991)

[English](README.md) | 简体中文

> Conflict-aware knowledge-base QA agent: a model-driven ReAct loop over search / read tools, with code-enforced citation checks, conflict handling and step limits.

**企业知识问答 Agent。** 帮助员工从制度和产品 FAQ 中找到有原文依据的答案。资料冲突、资料缺失或工具故障时，Agent 会明确说明，不编造答案。

每一步做什么由模型决定：模型选择检索、读取原文、改写查询或结束，程序执行工具，模型看到结果后再决定下一步。程序负责校验：引用必须是本轮读过的原文；报冲突时必须拿出两份文档；答案里的数字必须有出处；步数有上限。

<p align="center"><img src="docs/assets/agent_loop.png" width="720" alt="Agent 循环：模型选择动作，程序校验最终答案"></p>

## 结果

| 验证 | 结果 |
|---|---|
| 离线测试 | 47/47 通过 |
| 15 个用例 · 离线 Mock | 15/15 符合预期（只验证流程） |
| 15 个用例 · DeepSeek `deepseek-chat` | 15/15 通过 |
| 稳定性 · 15 个用例 × 3 次 | 45/45 次通过，每个用例 3/3 |
| v1 → v2 | 持续失败时的检索次数 5 → 2；冲突追问改为列出选项；部分可答不再在两种状态间摇摆；3 次重复运行中 `finish` 被退回的次数从 10 次降到 1 次，校验误判从 4 次降到 0 次；回答字数约减少 8–9%。详见 [03-evaluation.md](docs/03-evaluation.md#v2-改进前后对比) |

## 工作原理

```mermaid
flowchart TD
    Q["问题 + 对话历史"] --> M["模型选择动作<br/>（必须带 reason）"]
    M -->|search_docs| S["BM25 检索<br/>返回段落、得分、coverage"]
    M -->|read_doc| R["读取原文<br/>记录已读文本"]
    M -->|finish| V{"程序校验<br/>引用 / 状态 / 数字"}
    S --> O["观察结果 + 剩余步数"]
    R --> O
    V -->|不通过| O
    O --> M
    V -->|通过| OUT["结构化结果 + trace"]
    M -.->|步数用完| INC["incomplete<br/>step_limit_reached"]
```

详细设计见 [docs/02-solution.md](docs/02-solution.md)。真实模型处理文档冲突的完整过程见 [C03_conflict.md](examples/runs/deepseek-chat/C03_conflict.md)。

## 证据入口

| 想看什么 | 去哪里 |
|---|---|
| 验收用例（输入和预期） | [examples/cases.json](examples/cases.json) |
| 真实模型运行记录（步骤、参数、返回摘要、决策依据） | [examples/runs/deepseek-chat/summary.md](examples/runs/deepseek-chat/summary.md) |
| 稳定性（每个用例跑 3 次） | [examples/runs/deepseek-chat/stability/summary.md](examples/runs/deepseek-chat/stability/summary.md) |
| v1 基线和 v2 改进前后对比 | [docs/03-evaluation.md#v2-改进前后对比](docs/03-evaluation.md#v2-改进前后对比) |
| 离线 Mock 运行记录 | [examples/runs/mock/summary.md](examples/runs/mock/summary.md) |
| 测试结果 | [examples/test_results.txt](examples/test_results.txt) |
| 需求、方案、评估、AI 使用、复盘 | [docs/](docs/) |
| 决策循环和校验代码 | [src/kb_agent/agent.py](src/kb_agent/agent.py) |

## 环境与安装

需要 Python 3.9 及以上。离线 Mock 只用标准库，**不装任何依赖也能运行**。

```bash
python -m venv .venv
```

```bash
.venv/Scripts/python -m pip install -r requirements.txt
```

macOS / Linux 把 `.venv/Scripts/python` 换成 `.venv/bin/python`。下面的命令统一写 `python`，在虚拟环境里请用上面的完整路径（这样不需要 activate，可以避开 PowerShell 执行策略的问题）。

## 配置

不配置任何变量时默认使用离线 Mock。要用真实模型，把 [.env.example](.env.example) 复制为 `.env` 并填写：

| 变量 | 说明 |
|---|---|
| `LLM_PROVIDER` | `openai`（任意 OpenAI 兼容接口）或 `mock` |
| `LLM_API_KEY` | 模型服务的 key（`.env` 已在 `.gitignore` 中，不会被提交） |
| `LLM_BASE_URL` | DeepSeek 为 `https://api.deepseek.com`；通义千问为 `https://dashscope.aliyuncs.com/compatible-mode/v1` |
| `LLM_MODEL` | 如 `deepseek-chat`、`qwen-plus` |
| `LLM_TIMEOUT` | 单次请求超时，单位秒，默认 60 |

## 运行

问一个问题（离线）：

```bash
python main.py ask "报销期限是多久？" --provider mock
```

用真实模型（需要先配置 `.env`）：

```bash
python main.py ask "报销期限是多久？" --provider openai
```

多轮对话，可以接着追问，空行退出：

```bash
python main.py chat --provider openai
```

跑全部验收用例，运行记录写到 `examples/runs/<模型名>/`：

```bash
python main.py run-cases --provider openai
```

每个用例独立跑 3 次，统计稳定性，结果写到 `examples/runs/<模型名>/stability/`：

```bash
python main.py run-cases --provider openai --repeat 3
```

只跑部分用例：

```bash
python main.py run-cases --provider mock --only C03,C08
```

### 常用参数

| 参数 | 作用 |
|---|---|
| `--fail search_docs:once` | 故障注入。格式为 `工具:once\|always\|N`，`*` 表示所有工具，可以重复写多个 |
| `--max-steps 2` | 每轮最多调用模型的次数，默认 8；达到上限返回 `incomplete` |
| `--max-tool-calls N` | 每轮最多业务工具调用次数，默认 12 |
| `--exclude-docs D02` | 临时移除文档 |
| `--overlay-dir data/variants/d02_scoped` | 用目录中的同 ID 文档替换原文档 |
| `--docs-dir DIR` | 换一个知识库目录 |
| `--history FILE` | `ask` 时传入对话历史 JSON |
| `--json` / `--save FILE` | 输出或保存完整 JSON（含 trace） |

### 替换文档、观察答案变化

文档就是 `data/docs/` 下的 Markdown 文件，每次运行都会重新读取，不需要重建索引。把 D01 的"30 天"改成别的数字，或执行下面的命令，可以看到答案和动作的变化：

```bash
python main.py ask "报销期限是多久？" --exclude-docs D02
```

```bash
python main.py ask "报销期限是多久？" --overlay-dir data/variants/d02_scoped
```

## 测试

```bash
python -m pytest
```

共 47 个离线测试，不访问网络，覆盖：

- 文档解析和检索；
- 循环与校验：引用、数字、冲突、追问、部分可答、步数上限、工具失败不自动重试、协议错误；
- 15 个验收用例（用 Mock 跑）；
- 修改文档后答案随之改变；
- 适配器（用假客户端）和命令行入口。

## 目录

```text
src/kb_agent/        代码：agent.py（循环与校验）、tools.py、retrieval.py、docs.py、prompts.py、llm/
tests/               离线测试
data/docs/           合成知识库（D01–D07）；data/variants/ 是文档变体
examples/cases.json  15 个验收用例
examples/runs/       每个用例的输入、输出和 trace（.md 方便阅读，.json 是完整数据）
                     deepseek-chat/ 是最终版（v2.3）；deepseek-chat-v1/、-v2.0/、-v2.1/、-v2.2/ 是改进过程中的记录
docs/                01 需求 · 02 方案 · 03 评估 · 04 AI 使用 · 05 复盘
```

<details>
<summary><strong>局限性</strong></summary>

- **离线 Mock 只验证流程。** 它是读取工具结果的启发式规则，不代表真实模型的决策效果：做不了语义改写（C07），也读不懂适用范围（C12）和替代关系（C14）。
- 检索是字面匹配（BM25 + 中文字二元组），同义词要靠模型改写查询。知识库只有 7 份合成文档。
- 文档冲突由模型判断，程序只保证"报冲突时必须引用两份文档的原文"。
- 数字校验只检查阿拉伯数字和带单位的中文数字（"三年""四十五天"）。"分三档""两种情况"这类不带单位的计数不检查。推导出的数字（如"0 天"）会被有意退回，每次多花 1 步。
- 资料外问题常比规定多检索一次（C06）。
- 没有向量检索和界面。
- 更多限制和失败情况见 [docs/03-evaluation.md](docs/03-evaluation.md)。

</details>
