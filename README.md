# SkillForge

垂直领域 AI 技能包的编排与治理运行时：路由匹配技能 → 契约驱动追问 → 分章生成 → 门禁质检 → 定向重写 → 导出 markdown / docx / pptx。

技能包以数据形式声明，生成结果必须过独立门禁，**不编造事实**是这个项目的底线。它不试图"一键生成完美文书"，而是把"缺什么信息、哪里不合格、该改哪一章"显式暴露出来，让人做最后判断。

## 特性

- **技能包即数据**：技能以 `skills/subskills/<name>/SKILL.md`（YAML frontmatter + 正文）声明，`skills/index.json` 注册，不含可执行代码。`output` 支持 `markdown` / `docx` / `pptx` 三种形态。
- **四层引擎**：L4 接入 → L3 编排 → L2 能力 → L1 门禁，单向依赖，`shared/` 提供跨层契约。
- **独立门禁**：5 条规则（`cliche_check` 套话 / `format_check` 格式 / `repetition_check` 重复 / `sensitive_check` 敏感词 / `placeholder_check` 占位符）独立于生成器质检草稿，按权重打分，只对 error 级问题定向重写失败章节。
- **三类宿主**：CLI（`skillforge run`）、FastAPI（`POST /generate`）、Agent 宿主纯函数接口（`agent_host.handle`）。
- **安全内置**：API key 鉴权、per-key/per-IP 固定窗口限流、输出路径白名单、prompt injection 边界清洗（`DATA_BEGIN`/`DATA_END` + 伪造标记中和）、`index.json` 路径不逃逸、结构化日志 + trace_id 贯通。

## 环境要求

- Python **3.11+**
- [uv](https://docs.astral.sh/uv/)

## 安装

```bash
git clone https://github.com/ikunabc/skillforge.git
cd skillforge

# 核心依赖（python-docx、python-dotenv、pyyaml）+ 开发工具（ruff / mypy / pytest / poe）
uv sync

# 需要 API、跑 API 测试或真实调用 LLM 时
uv sync --extra api
```

### 配置环境变量

首次使用时复制 `.env.example` 为 `.env`，填入配置；已有 `.env` 时直接编辑，避免覆盖：

```bash
# Linux/macOS
cp .env.example .env

# Windows PowerShell
Copy-Item .env.example .env
```

运行时**自动加载** `.env`——`load_project_dotenv()` 从当前工作目录向上查找第一个 `.env` 并加载，不需要 `uv run --env-file`。**shell 已设置的变量优先**，`.env` 不会覆盖它们；CI 注入的 secret 不会被本地 `.env` 覆盖。

`.env` 已在 `.gitignore` 中，不会被提交。

### LLM 配置

`OpenAICompatibleClient` 走 OpenAI 兼容接口，读取以下环境变量：

| 变量               | 说明                             |
| :----------------- | :------------------------------- |
| `OPENAI_API_KEY`   | LLM 提供商的 API key（**必需**） |
| `OPENAI_BASE_URL`  | 兼容端点（可选，默认官方端点）   |
| `SKILLFORGE_MODEL` | 模型名，默认 `gpt-4o-mini`       |

优先级：shell 环境变量 > `.env` > 代码默认值。

### 本地 Ollama

先用 `ollama list` 查看已安装模型，将完整模型名称（包括标签）填入 `.env`：

```dotenv
OPENAI_API_KEY=ollama
OPENAI_BASE_URL=http://127.0.0.1:11434/v1
SKILLFORGE_MODEL=替换为本机模型完整名称
```

项目要求 API key 非空，本地 Ollama 使用 `ollama` 作为占位值即可。
实际调用的模型由 `SKILLFORGE_MODEL` 决定，`config/settings.yaml` 中的 `model` 不参与客户端模型选择。
端点使用 `/v1`，参见 [Ollama OpenAI 兼容接口说明](https://github.com/ollama/ollama/blob/main/docs/api/openai-compatibility.mdx)。

Ollama 未运行时，在单独终端执行 `ollama serve`。若提示 `11434` 端口已占用，
通常表示后台服务已经启动，可在 PowerShell 中验证：

```powershell
Invoke-RestMethod http://127.0.0.1:11434/api/tags
```

安装依赖并单独测试模型连接：

```bash
uv sync --extra api
uv run --extra api python -c "from skillforge.l4_interface.llm_client import OpenAICompatibleClient; print(OpenAICompatibleClient().complete('你好，请简短回复'))"
```

返回模型回复后，再执行下面的完整生成示例。若修改 `.env` 后仍使用旧配置，检查终端是否设置了同名环境变量。

### API 服务端配置

FastAPI 接入额外读取：

| 变量                               | 说明                                                       |
| :--------------------------------- | :--------------------------------------------------------- |
| `SKILLFORGE_API_KEY`               | `/generate` 的 `X-API-Key` 鉴权密钥                        |
| `SKILLFORGE_RATE_LIMIT_PER_MINUTE` | 每分钟请求上限，默认 30，`0` 表示禁用                      |
| `SKILLFORGE_OUTPUT_DIR`            | 允许的文件输出目录；未配置时携带 `out_path` 的请求返回 403 |

## 快速开始（CLI）

当前注册了 Markdown 测试技能 `test-skill`（必填 `topic`）和 PPT 技能 `hnu-digital-circuit-seminar-ppt`。下面先运行 Markdown 示例，PPT 示例见后文。

```bash
# 列出已注册技能
uv run skillforge skills list

# 校验技能包契约与 index.json 一致性
uv run skillforge validate
```

创建 `input.json`：

**Linux / macOS**

```bash
cat > input.json <<'EOF'
{
  "request": "使用 test-skill 测试技能生成内容",
  "collected": {"topic": "示例主题"},
  "out_path": "result.md"
}
EOF
```

**PowerShell 7+**（无 BOM；Windows PowerShell 5.1 可使用 `Set-Content -Encoding UTF8`，CLI 也支持读取 BOM）

```powershell
@'
{
  "request": "使用 test-skill 测试技能生成内容",
  "collected": {"topic": "示例主题"},
  "out_path": "result.md"
}
'@ | Set-Content -Encoding utf8NoBOM input.json
```

执行生成：

```bash
uv run --extra api skillforge run --skill test-skill --input input.json

# 限制输出目录（也可用 SKILLFORGE_OUTPUT_DIR，命令行参数优先）
uv run --extra api skillforge run --skill test-skill --input input.json --output-dir ./outputs
```

`.env` 自动加载，无需 `--env-file`。

### `input.json` 字段

`skillforge run` 必须传入 `--skill`。它直接选择指定的技能，跳过关键词路由；省略 JSON 中的 `request` 时，CLI 用技能名作为请求文本。可以直接使用[仓库中的示例](examples/test-request.json)：

```bash
uv run --extra api skillforge run --skill test-skill --input examples/test-request.json
```

通过 API 只传 `request`、不传 `skill` 时，才由路由器匹配技能。分数不足也可能返回 `needs_clarification`。

| 字段        | 类型             | 说明                                                        |
| :---------- | :--------------- | :---------------------------------------------------------- |
| `request`   | `str`            | 可选的请求文本，不覆盖命令行指定的技能                              |
| `collected` | `dict[str, str]` | 已采集字段，**只保留目标技能 `required_fields` 中声明的键** |
| `out_path`  | `str \| null`    | 输出相对路径；`.md`、`.docx` 或 `.pptx`，需匹配技能声明的 `output`。省略或为 `null` 时只返回草稿，不落盘 |

`collected` 的字段由目标技能的 `required_fields` 决定，**契约外字段会被白名单过滤丢弃**。用 `uv run skillforge skills list` 查看已注册技能，或直接读对应 `SKILL.md` 的 `required_fields`。

### CLI 输出

Markdown 技能生成成功后会直接在终端显示标题、章节和正文。省略 `out_path` 时不保存文件；
需要保存时，在输入 JSON 中设置 `"out_path": "result.md"`。配置了
`SKILLFORGE_OUTPUT_DIR=./outputs` 时，文件保存在 `outputs/result.md`。
Markdown、Word 和 PowerPoint 技能分别使用 `.md`、`.docx` 和 `.pptx` 后缀，
文件输出均经过目录白名单和路径校验。

普通生成模式先打印 JSON 摘要，不包含 `draft`。Markdown 正文和提示会另起行输出，因此不要将整个标准输出直接交给 JSON 解析器。

| 摘要字段 | 交付成功时的值 |
| --- | --- |
| `status` | `delivered` |
| `session_id`、`skill` | 本次会话 ID 和实际使用的技能名 |
| `gate` | `GateResult` 的字符串表示，不能按 JSON 对象读取 `gate.score` |
| `output_path` | 实际写入路径；未写入文件时为 `null` |

需要结构化门禁结果时，使用下方的 [API 模式](#api-模式)。

缺信息时 `status` 为 `needs_input`，`missing` 列出缺失字段，CLI 会**交互式追问**并读取终端输入后继续。门禁不通过且重写轮次用尽时 `status` 为 `fallback`，返回降级模板和失败原因。

返回码：`0` 交付成功，`1` 降级/失败，`2` LLM 初始化失败或输出路径非法，`3` 信息不足。

`delivered` 表示加权得分达到门禁阈值，不代表每条检查均通过；请查看 `gate` 中的 `failures`。
例如测试技能的篇幅要求与全局字数目标可能不一致，产生 `format_check` 扣分后仍可交付。

### PPT 示例

仓库提供 [examples/ppt-request.json](examples/ppt-request.json)，主题为“二选一多路选择器：从 Verilog 设计到功能验证”。
请求包含 PPT 技能的全部八个必填字段：`member_info`、`topic_category`、`topic_title`、
`quartus_version`、`problem_description`、`screenshots`、`code_snippet`、`discussion_focus`。
这些字段的值均为字符串；使用下方命令时可直接修改题目，无需保留路由关键词。
示例为快速导出测试：每页最多 3 条要点、每条不超过 20 字，不生成讲稿。
仍需逐章调用模型生成 12 个章节；本地模型耗时取决于硬件与模型大小，门禁重写会增加调用次数。

```bash
uv run --extra api skillforge run --skill hnu-digital-circuit-seminar-ppt --input examples/ppt-request.json --output-dir ./outputs
```

通过门禁后输出 `outputs/mux2-seminar.pptx`，使用技能包中的 `assets/template.pptx`。
示例使用虚构成员、示例环境和逻辑推导的预期结果，没有真实实验截图或实测数据。
当前 PPT 渲染器主要填充标题和正文，不会根据 `screenshots` 字符串自动插图或画红框；
正式汇报前需补充真实截图并检查排版。

### 说明

- `skillforge run` **需要装 `[api]` extra**——它使用 `OpenAICompatibleClient`，依赖 `openai` 包。
- 生成结果是**草稿**，`gate` 与 `failures` 随 JSON 输出，提交前须自行核对。
- `out_path` 走 `shared/paths.py` 校验：拒绝 `..`、非 `.md` / `.docx` / `.pptx` 后缀、含控制字符（无论是否配置输出根目录）。**CLI 模式未配置输出根目录时，绝对路径和深层路径原样放行**——本地工具，用户即操作者。如需限制，设 `SKILLFORGE_OUTPUT_DIR` 或加 `--output-dir`（命令行参数优先于环境变量），此时绝对路径、符号链接逃逸、超过 3 层的相对路径都会被拒。API 模式未配置 `SKILLFORGE_OUTPUT_DIR` 时，携带 `out_path` 的请求返回 **403**；已配置时，绝对路径、`..`、符号链接逃逸等非法路径返回 **400**。

## API 模式

`create_app` 的 `llm` 参数不会自动构造——**零参调用得到的是一个 `/generate` 永远返回 503 的应用**（`check_ready` 拦在入口）。生产用法是写一个入口脚本，显式传入 `OpenAICompatibleClient`：

```python
# server.py
from skillforge.l4_interface.api import create_app
from skillforge.l4_interface.llm_client import OpenAICompatibleClient

app = create_app(llm=OpenAICompatibleClient())
```

先在服务端配置 `SKILLFORGE_API_KEY`，并按前文配置模型凭据 `OPENAI_API_KEY`。前者用于调用本服务，后者只供服务端访问模型。省略 `api_key` 等参数时，`create_app` 才会读取对应的环境变量。

启动：

```bash
uv run --extra api uvicorn server:app --port 8000
```

`.env` 由 `create_app()` 内部自动加载，启动命令不需要 `--env-file`。

端点：

| 端点             | 鉴权        | 说明                                   |
| :--------------- | :---------- | :------------------------------------- |
| `POST /generate` | `X-API-Key` | 生成草稿，超限返回 429 + `Retry-After` |
| `GET /healthz`   | 无          | 健康检查，不需要鉴权                   |

调用示例：

```bash
# 把 <your-api-key> 换成 .env 里 SKILLFORGE_API_KEY 的值
curl -X POST http://127.0.0.1:8000/generate \
  -H "X-API-Key: <your-api-key>" \
  -H "X-Trace-Id: trace-123" \
  -H "Content-Type: application/json" \
  -d '{"request": "使用 test-skill 测试技能生成内容", "collected": {"topic": "示例主题"}}'
```

服务端读取 `.env` 不会设置另一个终端的变量。调用时请使用服务端配置的 `SKILLFORGE_API_KEY`，不要把模型提供商的密钥放进 `X-API-Key`。

已知技能时可直接传 `"skill": "test-skill"`，此时可省略 `request`。指定的技能不存在时返回 404，`out_path` 后缀与技能格式不符时在调用模型前返回 400。

文件写入成功后，响应里的 `output_path` 只回显**相对路径**；未生成文件时为 `null`。续传时如需保存文件，请再次传入 `out_path`。`X-Trace-Id` 头可选，为空时服务端自动生成 UUID，并贯通该请求的所有日志。

## Agent 宿主

`agent_host.handle` 是同步接口。它不会从终端读取输入，模型调用仍可能耗时。宿主收到 `needs_input` 后，可显示 `questions`，按 `missing` 中的字段名收集回答，再携带完整资料重新调用：

```python
from skillforge.l4_interface.agent_host import handle
from skillforge.l4_interface.llm_client import OpenAICompatibleClient

client = OpenAICompatibleClient()
request = "使用 test-skill 测试技能生成内容"
collected = {}
result = handle(request=request, collected=collected, llm=client)
if result["status"] == "needs_input":
    for key, question in zip(result["missing"], result["questions"]):
        collected[key] = input(question + " ")  # 在图形宿主中换成表单输入
    result = handle(request=request, collected=collected, llm=client)
print(result["status"])
```

示例中的 `OpenAICompatibleClient()` 会加载 `.env`。`handle` 返回的字典已移除 `draft`，不要从中读取草稿对象。

## 项目结构

```text
skillforge/
├── l1_governance/    # 门禁规则 + 打分（GateRunner / scoring / observability）
├── l2_capability/    # 技能加载、prompt 组装、sanitize、markdown/docx/pptx 渲染
├── l3_orchestration/ # 路由、状态机、并发生成、重写、降级
├── l4_interface/     # CLI / FastAPI / Agent 宿主 / LLM 客户端
└── shared/           # 契约类型、配置、错误、日志、路径校验

skills/               # 技能包（index.json + subskills/<name>/SKILL.md）
config/
├── settings.yaml     # 模型、超时、重写轮次、并发
├── routing.yaml      # 关键词、相似度阈值、澄清策略
├── gates.yaml        # 5 条规则的开关、权重、词表
└── logging.yaml      # 级别、采样率、trace 头名

tests/                # unit + integration（不触网，LLM mock）
docs/CONTRIBUTING.md  # 贡献指南
CHANGELOG.md          # 变更记录
.env.example          # 环境变量模板
```

## 开发

```bash
uv run poe format    # 格式化（会实际修改文件）
uv run --extra api poe check     # lint → fmt-check → typecheck → validate → test
```

`poe check` 不含 `format`，五步都是只读检查，本地和 CI 结果一致。提交前先跑 `poe format` 再跑 `poe check`。

### 测试

```bash
uv run --extra api pytest tests/unit -q                       # 只跑单元
uv run --extra api pytest -q                                  # 全量，--cov 已在 addopts 中
uv run --extra api pytest tests/unit/test_api_security.py -q  # 需要 --extra api
```

测试不触网，LLM 调用通过 mock 固定。API 测试用 `pytest.importorskip("fastapi")` 保护，没装 `[api]` extra 时整体跳过。

贡献指南见 [`docs/CONTRIBUTING.md`](docs/CONTRIBUTING.md)，变更记录见 [`CHANGELOG.md`](CHANGELOG.md)。

## PPT 模板感知编辑（可选）

在生成命令后增加 `--pptx-agent`，让模型读取实际模板页面的元素、字体和位置，
再分轮执行文字、排版、形状、图片和淡入动画操作，每轮重新检查修改结果。
默认保留模板风格，允许调整排版。

```powershell
uv run --extra api skillforge run --skill hnu-digital-circuit-seminar-ppt --input examples/ppt-request.json --output-dir ./outputs --pptx-agent
```

也可以通过 `skillforge pptx-edit` 编辑已有文件。真实页面预览、素材配置、
能力范围和输出记录见 [PPT 编辑代理说明](docs/PPTX_AGENT.md)。

## License

[MIT](./LICENSE)


### API 会话续传

`POST /generate` 返回 `needs_input` 后，下一次请求可省略 `request`，
仅发送 `{"session_id": "上次返回的 ID", "collected": {"缺失字段": "补充内容"}}`，
并携带相同的 API 鉴权头。服务端保留之前采集的字段，返回同一个会话 ID。
只有采集阶段支持续传；已交付或降级的会话会新建 ID 并重新采集。
未知或过期 ID 不恢复旧数据：有原请求时重新路由，没有时返回路由澄清。

默认会话存储为单进程内存，最后保存后 1 小时过期，最多 1000 条，满额时
淘汰最久未保存的会话；重启丢失，多 worker/多实例不共享。
跨实例部署需通过 `SessionStore` 接口接入 Redis/SQLite 等外部存储。
同一会话请串行续传，并发保存采用最后写入覆盖语义。
