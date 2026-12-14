# 第 2–3 章代码导读：Agent 基础 + MCP 实战

> 面向对象：正在学习本书、准备逐行跑通代码的开发者。
> 目录：`code/chapter_02/`（9 个文件）、`code/chapter_03/`（10 个文件）。
> 对应正文：`cn-book/2.核心组件.md`、`cn-book/3.AI智能体的MCP操作.md`。

---

## 目录

1. [一句话总结](#一句话总结)
2. [这两章在整本书里的位置](#这两章在整本书里的位置)
3. [文件依赖图谱（先看这张图）](#文件依赖图谱先看这张图)
4. [chapter_02 逐文件详解](#chapter_02-逐文件详解)
5. [chapter_03 逐文件详解](#chapter_03-逐文件详解)
6. [贯穿两章的一条主线：从函数到 MCP](#贯穿两章的一条主线从函数到-mcp)
7. [运行指南](#运行指南)
8. [易错点与"坑"](#易错点与坑)
9. [核心 API 速查](#核心-api-速查)
10. [推荐练习顺序](#推荐练习顺序)

---

## 一句话总结

- **chapter_02**：教你用 OpenAI Agents SDK 造出**一个可用的 Agent**——从最小 Agent 出发，依次加上模型参数、结构化输出、Tracing、工具，最后是"工具链 + 追踪"。
- **chapter_03**：教你把这些工具**挪出 Agent 进程**，用 MCP 协议包装成独立服务器，再用 `stdio` / `SSE` 两种方式接回来。同一份 `get_research_sources` 能力贯穿两章，是理解"MCP 到底是什么"的最佳对照。

---

## 这两章在整本书里的位置

```
第 1 章（概念：五层模型、MCP 是什么）
      ↓
第 2 章  ← 你现在看的：Agent 的最小可用形态
   Persona（instructions） + Tools（@function_tool） + 单次运行（Runner）
      ↓
第 3 章  ← 你现在看的：工具从"进程内"搬到"MCP Server"
   stdio / SSE + FastMCP + 标准服务器（filesystem）
      ↓
第 4 章 多智能体：Flow / Handoff / Guardrail / Orchestration
      ↓
第 5–11 章 推理、RAG、评估、部署、循环、认知
```

第 2 章只覆盖五层模型里的 **Persona + Tools** 两层，外加一点 Tracing（可观测性）；第 3 章把 Tools 这一层标准化、外部化。**这两章是后面所有章节的地基**，第 4 章的每个示例都在复用第 3 章的"MCP 服务器 + 客户端"模式。

---

## 文件依赖图谱（先看这张图）

第 3 章的文件不是并列的，而是**服务器 / 客户端成对出现**，读之前先建立这张地图：

```
chapter_02（全部自包含，彼此独立）
├── 01_first_agent.py                    最小 Agent
├── 02_setting_agent_model_parameters.py  + 模型参数
├── 03_output_types_basic.py              + 结构化输出（List）
├── 04_output_types.py                    ✗ 错误示范（dict[int, str]）
├── 05_output_types_fixed.py              ✓ 修正版（TypedDict）
├── 06_agent_with_tracing.py              + trace()
├── 07_agent_with_tool.py                 + 1 个工具
├── 07x_agent_with_tool_extended.py       07 的变体（嵌套结构）
└── 08_agent_with_tools_tracing.py        + 2 个工具链 + trace

chapter_03（成对！箭头表示"被谁启动/连接"）
├── 01_claude_mcp_server.py ──┐          最简 MCP Server（1 个 tool）
│                             ├──▶ 02_mcp_agent_stdio_server.py   （mcp run，stdio）
│                             ├──▶ 03_mcp_agent_sse_server.py     （mcp run -t sse，需先起服务）
│                             └──▶ 04_mcp_agent_local_server_files.py（改用 npx filesystem）
├── 01_complete_mcp_server.py ──▶ 01_complete_agent.py  （tool + resource + prompt 三原语）
├── 05_time_travel_agent.py              纯 @function_tool（对照组 A）
├── 06_mcp_time_travel_tracker.py ──┬──▶ 06_time_travel_agent_mcp_stdio.py（stdio）
│   （自带 mcp.run(transport="sse")）└──▶ 06_time_travel_agent_mcp_sse.py  （SSE，需先起服务）
└── 05 / 06_*_stdio / 06_*_sse 三者功能完全相同，只是工具的部署方式不同（对照组 B）
```

**记住两组对照实验**，这两章就通了：

| 对照组 | 进程内函数版 | MCP 版 | 你要观察的差异 |
|--------|--------------|--------|----------------|
| A：研究工具 | `chapter_02/07_agent_with_tool.py` | `chapter_03/02_mcp_agent_stdio_server.py` | 工具从装饰器变成"另一个文件 + 子进程" |
| B：时间旅行 | `chapter_03/05_time_travel_agent.py` | `06_time_travel_agent_mcp_stdio.py` / `_sse.py` | 同样两个工具，换成 MCP 后 Agent 代码几乎不变 |

---

## chapter_02 逐文件详解

> 全部脚本都是**同步**执行（`Runner.run_sync`），都从 `.env` 读 `OPENAI_API_KEY`，都可以直接在任意目录 `python` 运行。
> 注意：`code/` 里没有 `chapter_01`——第 1 章是纯概念章。

### 01_first_agent.py —— 最小可运行 Agent

```python
agent = Agent(name="Research Planner", instructions=instructions)
result = Runner.run_sync(agent, input="learn about AI agents")
print(result.final_output)
```

**它教什么**：Agent 的最小组成只有"指令 + 名字"。`instructions` 就是 Persona 层。

**关键认知**：
- `Runner.run_sync` 背后是一个"调模型 → 看有没有工具调用 → 有就执行并回传 → 再调模型"的循环，默认最多 10 轮（`max_turns`）。
- `result.final_output` 是最终文本；`result.new_items` 里是中间的工具调用记录（后面章节会用）。

**输出形态**：一段自然语言列表（5 条研究任务）。

---

### 02_setting_agent_model_parameters.py —— 模型与采样参数

```python
agent = Agent(
    name="Research Planner",
    instructions=instructions,
    model="gpt-4.1",
    model_settings=ModelSettings(
        temperature=0.0, max_tokens=150, top_p=1.0,
        frequency_penalty=0.5, presence_penalty=0.5,
    ),
)
```

**它教什么**：如何把"概率性输出"变得可重复。

**关键认知**：
- `temperature=0.0` 让每一步都选概率最高的 Token，但**不保证 100% 一致**（书里两次运行的结果第 5 条略有不同）。
- `max_tokens=150` 限制输出长度——对 Agent 来说这既是成本控制，也是防止跑偏。
- 书中特别提醒：推理模型有 `reasoning_effort` 参数，Agent 的普通步骤建议设低（None/Minimal），只在复杂规划时临时调高。

---

### 03_output_types_basic.py —— 结构化输出（入门）

```python
class ResearchPlanModel(BaseModel):
    tasks: List[str]

agent = Agent(..., output_type=ResearchPlanModel)
```

**它教什么**：用 Pydantic 模型约束输出，`result.final_output` 变成一个**对象**而不是字符串。

**关键认知**：
- 一旦有 `output_type`，Prompt 里就不用再写"请输出 JSON、包含 xx 字段"——SDK 会自动生成 JSON Schema 并强制模型遵守。
- 这是后面所有多智能体流程的基础：**只有结构化输出才能安全地传给下一个 Agent**（第 4 章的 Flow 全靠它）。

---

### 04_output_types.py —— 故意的错误示范 ⚠️

```python
class ResearchPlanModel(BaseModel):
    tasks: dict[int, str]     # ← 这就是问题
```

**它教什么**：什么样的类型定义**不符合严格 JSON Schema**。

**运行结果**：直接抛 `UserError`：

```
Strict JSON schema is enabled, but the output type is not valid.
```

**为什么**：`dict[int, str]` 允许任意键，无法被表达为严格的 JSON Schema。

**书中给出两种解法**：
1. 关掉严格模式（`AgentOutputSchema(..., strict_json_schema=False)`）——**不推荐**，埋坑；
2. 改数据模型（推荐，见下一个文件）。

**学习价值**：这是全书唯一一个"故意跑不通"的文件，用来训练读错误信息的能力。**别花时间试图修它**，直接看 05。

---

### 05_output_types_fixed.py —— 修正版

```python
class Task(TypedDict):
    id: int
    description: str

class ResearchPlanModel(BaseModel):
    tasks: list[Task]
    model_config = ConfigDict(extra='forbid')   # 禁止额外字段
```

**它教什么**：如何写出"严格"的 Schema。

**两个要点**：
- `TypedDict` 表达固定字段结构，比 `dict[K, V]` 严格；
- `extra='forbid'` 禁止模型多输出字段——这是严格模式能通过的关键。

---

### 06_agent_with_tracing.py —— 给一次运行命名

```python
with trace("Deep Research Workflow"):
    result = Runner.run_sync(agent, input=input)
```

**它教什么**：可观测性。

**关键认知**：
- 用 OpenAI API 时 Tracing **默认开启**，`trace("名称")` 只是给这次运行起个名字，方便在 OpenAI 后台（Traces 页面）里找到。
- Trace 里能看到：每次 LLM 调用的输入/输出、Token 数、系统提示词、工具调用及其参数。
- 书里提到生产环境常换用 LangSmith / Langfuse / Arize Phoenix（第 7 章会用 Phoenix）。

---

### 07_agent_with_tool.py —— 第一个工具

```python
@function_tool
def get_research_sources() -> list[str]:
    """Provides a list of research sources."""
    return ["Wikipedia", "Google", "YouTube"]

agent = Agent(..., tools=[get_research_sources])
```

**它教什么**：Agent 获得"行动力"的最小方式。

**关键认知**：
- `@function_tool` 会自动把**函数签名 + docstring + 返回类型**翻译成 JSON Schema。docstring 不是注释，**它是给模型看的 Prompt**——写不好模型就不会调。
- Prompt 里同时明确写了"请先调用 `get_research_sources()`"，这是"工具 + 指令"配合的典型写法。
- 输出类型里新增了 `research_source` 字段，让计划必须标明每条任务用哪个来源。

**书中强调的成本意识**（很重要，后面章节反复出现）：
- 每个注册的工具无论是否被调用，其 Schema 都会随每次请求发给模型 → 占 Token；
- 工具越多，模型选错的概率越大；
- 工具越多，故障点越多；
- 工具 = 决策权，给 Agent 一个"删除文件"的工具，就要做好它删光文件的准备 → **最小权限原则**。

---

### 07x_agent_with_tool_extended.py —— 07 的"嵌套结构"变体

```python
class ResearchSource(TypedDict):
    name: str

class Task(TypedDict):
    step: int
    research_source: ResearchSource   # ← 嵌套 TypedDict
    description: str
```

**它教什么**：结构化输出可以嵌套。`x` 后缀表示"书中的旁注/备选版本"，正文用的是 `07`。

**注意**：这里 `ResearchSource` 只有一个 `name` 字段（没有 `url`），是 08 的简化前身。

---

### 08_agent_with_tools_tracing.py —— 工具链 + 追踪（第 2 章终点）

```python
@function_tool
def get_research_sources() -> list[str]: ...

@function_tool
def get_resource_url(research_soruce: str) -> str:     # 注意拼写，原样保留
    return {"Wikipedia": "https://www.wikipedia.org", ...}[research_soruce]
```

**它教什么**：**Tool Chaining**——第二个工具依赖第一个工具的输出。

**关键认知**：
- 模型会先调 `get_research_sources()`，再对每个来源调 `get_resource_url()`，最后生成带 URL 的计划。
- 与串行相对的是**并行调用**：互不依赖的工具可以同一次响应里并行执行（书里提到，但本文件没演示）。
- 在 Traces 页面能完整看到这条调用链，包括每步耗时——这是排查"Agent 为什么反复调错工具"的第一现场。

**小细节**：参数名 `research_soruce` 是上游原仓库的拼写错误，**不要改**，否则和书中清单对不上。

---

## chapter_03 逐文件详解

> 这一章全部是 **async**（`asyncio.run`），因为 MCP 客户端 API 是异步的。
> 运行前需要：Python 环境里装了 `mcp[cli]`（`mcp` 命令可用）、Node.js（npx 版服务器）、以及第 2 章的环境。

### 先理解三种"MCP 使用方式"

书中表 3.2 总结了四种场景，这两章覆盖了前三种：

| 方式 | 谁启动 Server | 通信 | 代码里的类 | 本章文件 |
|------|---------------|------|-----------|----------|
| 本地子进程（stdio） | Python 进程通过 `mcp run` 拉起子进程 | STDIO | `MCPServerStdio` | `02_*`、`06_*_stdio` |
| 本地独立服务（SSE） | 你先在终端 `mcp run -t sse` 或 `python xxx.py` | HTTP + SSE | `MCPServerSse` | `03_*`、`06_*_sse` |
| 标准第三方服务器 | `npx` 按需下载并拉起 | STDIO | `MCPServerStdio` | `04_*` |

**STDIO vs SSE 的一句话区别**：
- STDIO：一对一，子进程随 `async with` 生灭，延迟低，**每个 Agent 一份独立 Server**；
- SSE：多对一，Server 长期运行，**多个 Agent 共享同一份 Server 状态**（这会导致 `_journal` 变成共享状态，书中专门讨论了这一点）。

---

### 01_claude_mcp_server.py —— 最简 MCP Server

```python
from mcp.server.fastmcp import FastMCP
mcp = FastMCP("Research Tools")

@mcp.tool()
def get_research_sources() -> list[str]:
    """Provides a list of research sources."""
    return ["Wikipedia", "Google", "YouTube"]
```

**它教什么**：把第 2 章的工具包装成 MCP Server。

**关键认知**：
- 与 `07_agent_with_tool.py` 相比，**函数体一模一样**，只有装饰器从 `@function_tool` 换成了 `@mcp.tool()`。
- 这个文件**没有 `if __name__ == "__main__"`**，不要直接 `python` 跑，它不是 CLI 程序——它由 `mcp` 命令行工具加载：
  - `mcp install 01_claude_mcp_server.py` → 装进 Claude Desktop；
  - `mcp dev <绝对路径>` → 打开 MCP Inspector 调试；
  - `mcp run 01_claude_mcp_server.py` → 以 stdio 方式运行（被 Agent 作为子进程拉起）；
  - `mcp run -t sse 01_claude_mcp_server.py` → 以 SSE 方式起一个 HTTP 服务（默认 `:8000/sse`）。
- `FastMCP(名称)` 里的名称就是 Server 名，会在 Inspector / Claude 设置页里显示。

**怎么验证它是好的**：用 MCP Inspector（`mcp dev`）看工具列表、Schema 和返回结果。这是"工具注册了但 Agent 不调用"时的第一诊断手段。

---

### 01_complete_mcp_server.py —— 三原语完整演示

```python
@mcp.resource("greeting://{name}")     # 资源（URI 模板）
def get_greeting(name: str) -> str: ...

@mcp.tool()                             # 工具（可调用动作）
def add(a: int, b: int) -> int: ...

@mcp.prompt()                           # 提示词模板
def welcome(name: str) -> str: ...
```

**它教什么**：MCP Server 的三种原语，不只是 tool。

| 原语 | 是什么 | 类比 |
|------|--------|------|
| `tool` | 模型可主动调用的函数 | 第 2 章的 `@function_tool` |
| `resource` | 通过 URI 读取的数据 | 类似"GET 一个地址拿内容" |
| `prompt` | 可复用的提示词模板 | 类似"预设的对话开场白" |

**注意**：文件里还有一个 `log()` 函数会往 `server_output.log` 写日志——这是为了让你在独立进程模式下也能观察调用（第 3 章讨论过，stdio 子进程的 stdout 不会出现在 Agent 终端里）。

---

### 01_complete_agent.py —— 三原语的客户端

```python
SCRIPT = Path(__file__).with_name("01_complete_mcp_server.py").resolve()

async with MCPServerStdio(
    name="MCP Server",
    params=MCPServerStdioParams(command="mcp", args=["run", str(SCRIPT)]),
) as mcp_server:
    agent = Agent(..., mcp_servers=[mcp_server])
    result = await Runner.run(agent, "Hello, my name is Alice. What is 5 + 7?")
```

**它教什么**：客户端只需注册**服务器**，不需要逐个注册工具。

**关键认知**：
- `mcp_servers=[...]` 之后，SDK 会在连接时调用 `list_tools`，把服务器上的工具自动变成 Agent 的可用工具。
- `async with` 结束时，`mcp run` 子进程自动终止——**Server 的生命周期绑定在代码块上**。
- `Path(__file__).with_name(...)` 是本书的标准写法：**用脚本自身位置定位依赖文件**，所以这个脚本从任何目录运行都可以。

**它会触发什么**：按指令，模型应当调用 `add` 工具算 5+7，并使用 `greeting` 资源/`welcome` 提示词来打招呼。可以从输出里确认这两类原语是否都被正确暴露。

---

### 02_mcp_agent_stdio_server.py —— STDIO 客户端（最标准的 MCP 入门示例）

```python
SCRIPT = Path(__file__).with_name("01_claude_mcp_server.py").resolve()

async with MCPServerStdio(
    name="Research Tools",
    params=MCPServerStdioParams(command="mcp", args=["run", str(SCRIPT)]),
) as research_server:
    agent = Agent(..., mcp_servers=[research_server])
    result = await Runner.run(agent, "Get the available research sources")
```

**它教什么**：**这就是"Agent 使用 MCP"的标准范式**，后面第 4、5、6、9、10 章的绝大多数 MCP 代码都是这个骨架。

**关键认知**：
- 三个要素：`SCRIPT`（服务器文件路径）、`MCPServerStdioParams(command, args)`、`async with`。
- 与第 2 章 `07_agent_with_tool.py` 的本质区别：工具跑在**另一个进程**里，Agent 只看得到 Schema，看不到实现。
- **更容易理解的对比**：`mcp run 文件.py` 等价于"用 CLI 启动这个 FastMCP 服务器"；`MCPServerStdio` 等价于"由 Python 启动它并用管道通信"。

**运行**：`python chapter_03/02_mcp_agent_stdio_server.py`（无需先手动起服务器）。

---

### 03_mcp_agent_sse_server.py —— SSE 客户端

```python
async with MCPServerSse(
    name="SSE Python Server",
    params={"url": "http://localhost:8000/sse"},
) as research_server:
    agent = Agent(..., mcp_servers=[research_server])
```

**它教什么**：换成 SSE 后，代码只改了两处——类名和连接方式。

**运行顺序**（**必须先起服务器**）：

```bash
# 终端 1：起 SSE 服务（默认 8000 端口，路径 /sse）
cd code
mcp run -t sse chapter_03/01_claude_mcp_server.py

# 终端 2：跑客户端
python chapter_03/03_mcp_agent_sse_server.py
```

**关键认知**：
- Server 独立于客户端存在，可以被多个客户端同时连接（这正是与 stdio 的架构差异）。
- 书中的表 3.1 给了选择标准：本地开发/CLI 用 STDIO；云端、远程、需要多客户端、需要绕过 WebSocket 的流式场景用 SSE。

---

### 04_mcp_agent_local_server_files.py —— 连接第三方标准服务器

```python
current_dir = os.path.dirname(os.path.abspath(__file__))

async with MCPServerStdio(
    name="Filesystem Server, via npx",
    params={
        "command": "npx",
        "args": ["-y", "@modelcontextprotocol/server-filesystem", current_dir],
    },
) as server:
    agent = Agent(..., mcp_servers=[server])
```

**它教什么**：**Python Agent 调用 Node.js 写的 MCP Server**，零桥接代码。

**关键认知**：
- `npx -y` = 首次运行时自动下载并执行，**需要联网和 Node.js**。
- 最后一个参数 `current_dir` 是**沙箱目录**——filesystem 服务器只允许访问这个目录，这是最基础的安全边界。
- 官方提供的能力：列目录、读、写、创建、删除。**所以务必只指向一个无关紧要的目录**（书中的警告非常直白）。
- 书中表 3.3 列了常见标准服务器（filesystem、sequential-thinking、gdrive、slack、github、brave-search 等），第 4–10 章会用到其中几个。

---

### 05_time_travel_agent.py —— 对照组 A：纯本地函数工具

```python
_journal = []

@function_tool
def record_event(entry: str) -> dict: ...

@function_tool
def load_journal() -> dict: ...

agent = Agent(..., tools=[record_event, load_journal])

for event in travel_events:
    await Runner.run(agent, event)
result = await Runner.run(agent, "Show my travel history")
```

**它教什么**：一个有意思的语义问题——**每次 `Runner.run` 都是一次全新的对话**，Agent 本身不记忆。

所以这里引入 `_journal` 这个"外部草稿板"（Scratchpad / Journal 模式）：Agent 通过工具把中间结果写出去，下次再读回来。**这是第 6 章"记忆"的雏形**。

**关键认知**：
- 这是"工具与 Agent 同进程"的基线版本，接下来两个 MCP 版本要和它对比着看。
- `_journal` 是模块级变量——单进程单 Agent 时没问题，一旦变成 SSE 多人共享就会出问题（书中明确提醒）。

---

### 06_mcp_time_travel_tracker.py —— 把 05 的工具搬进 MCP Server

```python
from mcp.server.fastmcp import FastMCP
mcp = FastMCP("Time Travel Tracker")
_journal = []

@mcp.tool()
def record_event(entry: str) -> dict: ...
@mcp.tool()
def load_journal() -> dict: ...

if __name__ == "__main__":
    mcp.run(transport="sse")
```

**它教什么**：`@function_tool` → `@mcp.tool()` 的一对一平移，以及**Server 自己决定传输方式**。

**关键认知**：
- 这个文件**可以直接 `python` 运行**（有 `mcp.run`），默认起 SSE 服务在 `:8000/sse`。
- 注意它同时也被下一个文件用 `mcp run` 以 **stdio** 方式启动——同一个文件，两种传输，取决于谁启动它：
  - `python 文件.py` → 走文件里的 `mcp.run(transport="sse")`；
  - `mcp run 文件.py` → CLI 用 stdio，**不执行 `__main__` 块**。
- 架构上的变化：Agent 从此只依赖"工具名 + 参数 + 返回类型"，底层是内存列表、Redis 还是数据库，Agent 都不关心。

---

### 06_time_travel_agent_mcp_stdio.py —— 对照组 B-1：stdio 消费

```python
SCRIPT = Path(__file__).with_name("06_mcp_time_travel_tracker.py").resolve()

async with MCPServerStdio(
    name="Time Tracker Server",
    params=MCPServerStdioParams(command="mcp", args=["run", str(SCRIPT)]),
) as time_tracker_server:
    agent = Agent(..., mcp_servers=[time_tracker_server])
```

**它教什么**：与 `05` 功能完全相同，但工具在子进程里。

**观察点**：
- 输出结果和 `05` 基本一致，但终端里**看不到 Server 内部的 `print`**（例如 `Event recorded: ...`），因为它在另一个进程的 stdout 里。这是判断"我到底有没有跑通 MCP 版本"的一个直观线索。
- 每次运行都会拉起一个新的 Server 进程，`_journal` 是**本进程私有**的。

---

### 06_time_travel_agent_mcp_sse.py —— 对照组 B-2：SSE 消费

```python
SCRIPT = Path(__file__).with_name("06_mcp_time_travel_tracker").resolve()   # 注意：少了 .py

async with MCPServerSse(
    name="Time Tracker Server",
    params={"url": "http://localhost:8000/sse"},
) as time_tracker_server:
    agent = Agent(..., mcp_servers=[time_tracker_server])
```

**它教什么**：SSE 方式消费同一个 Journal Server。

**两个细节**：
- `SCRIPT` 少了 `.py` 后缀，但**这个变量在 SSE 模式下根本没被用到**，所以不影响运行——照着改成 stdio 时要注意。
- `_journal` 现在在**独立的 Server 进程**里，多次运行、多个 Agent 都会写同一份日志，可能出现重复内容。书中用这一点讲"状态放在哪里，决定了并发语义"。

**运行顺序**：

```bash
# 终端 1：起 SSE Server
python chapter_03/06_mcp_time_travel_tracker.py

# 终端 2：跑客户端
python chapter_03/06_time_travel_agent_mcp_sse.py
```

> ⚠️ 书中这一节让你先启动"清单 3.9 中实现的 MCP Server"，给出的命令却写成了 `python 06_time_travel_agent_mcp_sse.py`（应为 `06_mcp_time_travel_tracker.py`），这是译文/原书的一处笔误，按上面的命令执行。

---

## 贯穿两章的一条主线：从函数到 MCP

把同一个能力（列出研究来源）在四个阶段的样子排在一起，这张表就是这两章的全部精华：

| 阶段 | 位置 | 装饰器 | Agent 怎么拿到它 | 进程 |
|------|------|--------|------------------|------|
| ① 硬编码在 Prompt 里 | 第 2 章之前 | — | 模型自己编 | 无 |
| ② 进程内工具 | `chapter_02/07_agent_with_tool.py` | `@function_tool` | `tools=[fn]` | 同一进程 |
| ③ 本地 MCP Server（stdio） | `chapter_03/01_claude_mcp_server.py` + `02_mcp_agent_stdio_server.py` | `@mcp.tool()` | `mcp_servers=[srv]`，`mcp run` 拉起 | 子进程 |
| ④ 独立 MCP 服务（SSE） | `chapter_03/01_claude_mcp_server.py` + `03_mcp_agent_sse_server.py` | `@mcp.tool()` | `mcp_servers=[srv]`，连 URL | 独立进程/远程 |

**每一步多出了什么**：

- ②→③：多了一个进程、一层协议、一点延迟，换来**解耦与复用**（工具可以被多个 Agent 用、可以换实现而不改 Agent）。
- ③→④：多了一个长期运行的服务，换来**多客户端共享、可远程部署**，代价是**状态变成共享的**。

**判断何时该用 MCP**（书中给出的经验法则）：

> 真正属于"外部能力"时才用 MCP——不同团队维护的服务、独立部署的系统、要多个 Agent 共享的能力、第三方 API。
> 当前 Agent 私有的普通业务函数，**直接进程内调用**就好，强行 MCP 化只会让架构图好看、系统更复杂。

---

## 运行指南

### 前置准备

```bash
cd code
python -m venv venv
venv\Scripts\Activate.ps1        # Windows；macOS/Linux: source venv/bin/activate
python -m pip install -r requirements.txt   # 用 python -m pip，避免装到别的解释器
pip install scikit-learn requests  # requirements.txt 漏了这两项（本两章用不到，但整套代码需要）

copy .env.example .env             # macOS/Linux: cp
# 编辑 .env：OPENAI_API_KEY=sk-...
```

另外确认：

```bash
mcp --help        # 由 requirements.txt 里的 mcp[cli] 提供
node -v           # 04 用 npx 下载 filesystem 服务器，需要 Node.js 20+
```

> **强烈建议用仓库自带的 venv，不要用系统/conda 的 base 环境。** 本书代码要求 **Pydantic v2**（`ConfigDict`、`list[Task]` 这类写法在 v1 下直接报错）。如果你的 base 环境是 Pydantic 1.x（例如某些 miniconda 自带的 1.8.x），会出现 `TypeError` / `ImportError`，看起来像代码坏了，其实是环境不对。
> 快速自检：
>
> ```bash
> python -c "import pydantic; print(pydantic.VERSION)"   # 需要 2.x
> python -c "import agents; print('ok')"                  # 需要已安装
> ```
>
> 若 `agents` / `mcp` 报 `ModuleNotFoundError`，说明当前解释器没装依赖——回到上面的 `pip install -r requirements.txt`，并确认 `pip -V` 指向的是 venv 里的 pip。

### chapter_02 运行方式

全部直接运行，无需其他进程：

```bash
python chapter_02/01_first_agent.py
python chapter_02/05_output_types_fixed.py
python chapter_02/08_agent_with_tools_tracing.py
```

> `04_output_types.py` 会报错，这是预期的。

### chapter_03 运行方式（注意有先后顺序）

| 文件 | 命令 | 是否需要先起服务 |
|------|------|------------------|
| `01_claude_mcp_server.py` | `mcp dev <绝对路径>` 或 `mcp run <文件>` | 不需要（它是服务器本身） |
| `01_complete_agent.py` | `python chapter_03/01_complete_agent.py` | 否（自动拉起子进程） |
| `02_mcp_agent_stdio_server.py` | `python chapter_03/02_mcp_agent_stdio_server.py` | 否 |
| `03_mcp_agent_sse_server.py` | 先 `mcp run -t sse chapter_03/01_claude_mcp_server.py`，再跑客户端 | **是** |
| `04_mcp_agent_local_server_files.py` | `python ...` | 否（npx 自动下载） |
| `05_time_travel_agent.py` | `python ...` | 否 |
| `06_mcp_time_travel_tracker.py` | `python ...`（起 SSE 服务） | 它是服务器 |
| `06_time_travel_agent_mcp_stdio.py` | `python ...` | 否 |
| `06_time_travel_agent_mcp_sse.py` | 先 `python chapter_03/06_mcp_time_travel_tracker.py`，再跑客户端 | **是** |

### 调试 MCP 的三个命令

```bash
# 图形化调试：查看工具、Schema、手动调用、JSON-RPC 报文（必须用绝对路径）
mcp dev D:/.../code/chapter_03/01_claude_mcp_server.py

# 装进 Claude Desktop（装完重启 Claude）
mcp install chapter_03/01_claude_mcp_server.py

# 以 SSE 方式运行
mcp run -t sse chapter_03/01_claude_mcp_server.py
```

---

## 易错点与"坑"

### chapter_02

1. **`04_output_types.py` 报 `UserError: Strict JSON schema is enabled` 是故意的**，不是环境坏了。
2. **`temperature=0` 不等于确定性**，别拿它当"结果一定可复现"的保证。
3. **工具 docstring 写不好，模型就不调用**。如果 Agent 一直答非所问而不调工具，先改 docstring 和 instructions，而不是换模型。
4. **`08` 里参数名 `research_soruce` 是拼写错误**（上游原样），改了就与书中清单对不上；但如果你自己写新工具，别照抄这个拼写。

### chapter_03

5. **`01_*_server.py` 没有 `__main__` 块**，直接 `python` 跑什么都不会发生——它们是"库文件"，靠 `mcp` CLI 加载。
6. **SSE 必须先起服务端**，否则客户端报连接失败（`http://localhost:8000/sse` 无人监听）。
7. **stdio 模式下 Server 的 `print` 不会出现在你的终端**，因为它在子进程里；看不到 `Event recorded: ...` 是正常的，不代表没执行。
8. **`06_time_travel_agent_mcp_sse.py` 的 `SCRIPT` 少了 `.py`**，当前无害（未使用），照抄改 stdio 时会出错。
9. **`npx -y` 需要联网**，首次运行会下载 `@modelcontextprotocol/server-filesystem`；离线或企业代理环境会失败。
10. **filesystem 服务器的目录参数就是权限边界**，别指向项目根目录或家目录。
11. **共享 `_journal` 的并发陷阱**：SSE 模式下所有客户端共享 Server 状态，多次运行会看到重复记录——这是设计如此，不是你写错了。
12. **`mcp run` 的 `-t` 选项**：书中写法为 `mcp run -t sse 文件.py`。如果报参数错误，先跑 `mcp run --help` 看当前版本 CLI 的选项位置（不同版本的 `mcp` 包参数定义可能略有差异）。
13. **Windows 路径**：`mcp dev` 要求绝对路径；在 PowerShell 里用引号包住含空格的路径。
14. **Pydantic 版本**：`05`、`07`、`08` 用到 `ConfigDict` 与 `list[Task]`，**必须 Pydantic v2**。用错环境时最先报错的就是这几个文件，别误判成代码问题。
15. **`pip` 装到了别处**：Windows 上常见 `pip install` 装进系统 Python、`python` 却指向 venv（或反过来）。用 `python -m pip install -r requirements.txt` 可以避免这种错配。

---

## 核心 API 速查

### Agents SDK（chapter_02）

| API | 作用 | 出现在 |
|-----|------|--------|
| `Agent(name, instructions, model, model_settings, output_type, tools)` | 定义一个 Agent | 全部 |
| `Runner.run_sync(agent, input)` | 同步运行 | 全部 ch02 |
| `Runner.run(agent, input, max_turns=...)` | 异步运行 | ch03、后续章节 |
| `result.final_output` | 最终输出（文本或 Pydantic 对象） | 全部 |
| `result.new_items` | 中间步骤（工具调用记录） | 第 7 章起常用 |
| `@function_tool` | 把函数注册为工具 | `07`、`08`、`05_time_travel` |
| `ModelSettings(...)` | 采样参数 | `02` |
| `trace("名称")` | 给一次运行命名 | `06`、`08` |
| `output_type=PydanticModel` | 结构化输出 | `03`、`05`、`07`、`08` |

### MCP（chapter_03）

| API | 作用 |
|-----|------|
| `FastMCP("Server 名")` | 创建服务器 |
| `@mcp.tool()` / `@mcp.resource("uri://{x}")` / `@mcp.prompt()` | 注册三种原语 |
| `mcp.run(transport="sse")` | 以 SSE 启动（默认 `:8000/sse`） |
| `MCPServerStdio(name, MCPServerStdioParams(command, args))` | 以子进程方式连接 |
| `MCPServerSse(name, params={"url": ...})` | 以 HTTP/SSE 方式连接 |
| `async with server as srv:` | 管理连接与子进程生命周期 |
| `Agent(..., mcp_servers=[srv])` | 注册服务器（自动发现工具） |
| `await srv.list_tools()` | 列出服务器工具（第 3 章正文 + 后续章节用到） |

### CLI

| 命令 | 作用 |
|------|------|
| `mcp dev <绝对路径>` | 打开 MCP Inspector |
| `mcp install <文件>` | 装进 Claude Desktop |
| `mcp run <文件>` | 以 stdio 运行 |
| `mcp run -t sse <文件>` | 以 SSE 运行 |

---

## 推荐练习顺序

按这个顺序做，每一步都用"能解释清楚增量"作为通过标准：

1. **跑通最小 Agent**：`chapter_02/01_first_agent.py`，改 `instructions` 看输出变化。
2. **感受随机性**：跑两次 `02`，再跑两次 `01`，对比一致性差异。
3. **故意制造错误**：跑 `04`，读 `UserError`，再去 `05` 里找修正点。
4. **加工具**：跑 `07`，然后在 Traces 页面里找到那次工具调用。
5. **工具链**：跑 `08`，在 Traces 里数一数一共有几次 LLM 调用、几次工具调用。
6. **包成 MCP**：把 `07` 的 `get_research_sources` 复制成 `chapter_03/01_claude_mcp_server.py` 那样的文件，用 `mcp dev` 看清 Schema。
7. **stdio 接回来**：跑 `02_mcp_agent_stdio_server.py`。
8. **改成 SSE**：起 `mcp run -t sse ...`，跑 `03_mcp_agent_sse_server.py`，感受"两处改动"。
9. **第三方服务器**：跑 `04`，注意它列出的是 `chapter_03/` 目录。
10. **对照组实验**：依次跑 `05_time_travel_agent.py` → `06_..._stdio.py` → `06_..._sse.py`，写下三者在"状态存在哪、能看到哪些日志、能否多客户端"上的差异。

完成这 10 步，第 4 章的多智能体代码（`handoffs` + `mcp_servers`）就能直接读懂了。

---

*本文档基于仓库当前状态（分支 `mydev`）整理；文件内容与译文如有更新，以实际文件为准。*
