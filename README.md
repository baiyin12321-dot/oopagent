# oopagent
AI 自动代码审查 Agent（完整 Python 项目）
# AI 自动代码审查 Agent（完整 Python 项目）

这是一个可直接运行的 AI 自动代码审查 Agent。

功能：

* GitHub Pull Request 自动审查
* 自动获取 diff
* 调用 LLM 分析代码问题
* 自动评论到 PR
* 支持：

  * Bug 检测
  * 安全问题
  * 性能问题
  * 可读性问题
  * Python / JS / TS / Go 等语言
* 支持 OpenAI API / OpenRouter / 本地 Ollama

技术栈：

* Python 3.11+
* FastAPI
* GitHub Webhook
* OpenAI SDK

---

# 一、项目定位与核心价值

## 1. 项目解决的核心痛点

传统代码审查存在几个典型问题：

### （1）人工 Review 成本高

大型团队每天会产生大量 PR：

```text
开发者提交 PR
→ Reviewer 不够
→ Review 延迟
→ Bug 漏检
→ 上线风险增加
```

尤其：

* 夜间提交
* 跨时区团队
* 高频小 PR
* 大型重构

都会导致人工 Review 无法覆盖。

---

### （2）低级问题重复出现

团队大量时间浪费在：

* 空指针
* SQL 注入
* 未处理异常
* 死循环
* 并发问题
* 未关闭资源
* JWT 验证缺失
* API 参数校验缺失

这些本质上属于：

```text
可模式化识别的问题
```

非常适合 Agent 自动化。

---

### （3）静态分析工具误报严重

传统工具：

* ESLint
* SonarQube
* Bandit
* CodeQL

虽然强大，但：

```text
缺乏上下文理解能力
```

例如：

```python
if is_admin(user):
    dangerous_operation()
```

静态分析不知道：

* is_admin 是否可靠
* 当前业务上下文
* 是否属于内部 API

LLM 则具备：

```text
语义理解能力
```

这是 AI Review Agent 的核心优势。

---

### （4）大型 PR 无法高质量审查

真实企业 PR 往往：

* 数千行 diff
* 多文件修改
* 涉及上下游依赖
* 涉及数据库迁移
* 涉及并发逻辑

人工 Reviewer 很难完整理解。

AI Agent 可以：

* 并行分析
* 风险聚类
* 自动关联上下文
* 自动发现危险调用链

---

### （5）高级代码逻辑难以分析

例如：

* 权限绕过
* Race Condition
* 内存泄漏
* 事务一致性
* Token 失效逻辑
* 多线程死锁

这些已经不是普通 lint 工具能解决的。

需要：

```text
推理能力（Reasoning）
```

这正是 LLM Agent 的价值。

---

# 二、核心逻辑流（系统架构）

## 整体架构

```text
GitHub PR
    ↓
Webhook Receiver
    ↓
Diff Parser
    ↓
文件切片 Chunking
    ↓
静态分析器
    ↓
风险分类器
    ↓
LLM Review Agent
    ↓
长链推理分析
    ↓
结果聚合器
    ↓
PR 自动评论
```

---

## 1. Webhook 接收层

GitHub PR 创建后：

```text
opened
synchronize
reopened
```

Webhook 自动触发。

系统拉取：

```text
PR Diff
Changed Files
Commit 信息
作者信息
```

---

## 2. Diff Parser

Agent 不会直接分析整个仓库。

而是：

```text
只分析变更代码（Incremental Review）
```

这样可以：

* 降低 Token 消耗
* 提高分析精度
* 提高速度

---

## 3. Chunking（大型 PR 切片）

真实企业 PR 经常超过：

```text
10000+ 行 diff
```

因此需要：

```text
Chunking
```

例如：

```python
chunks = split_diff(diff, 20000)
```

然后：

```text
多 Agent 并行分析
```

---

## 4. 静态分析层（非 LLM）

生产级系统不会只依赖 LLM。

会先运行：

### Python

* Ruff
* Bandit
* MyPy

### JS/TS

* ESLint
* TypeScript

### Go

* golangci-lint

目的：

```text
低成本快速发现确定性问题
```

例如：

* 类型错误
* 未使用变量
* 明显危险 API

---

## 5. LLM Review Agent（核心）

这里才进入 AI 推理阶段。

LLM 会结合：

```text
Diff
文件上下文
函数调用关系
业务逻辑
历史规则
```

进行代码审查。

---

## 6. 是否包含长链推理（核心）

包含。

真正高级 AI Review 系统一定包含：

```text
长链推理（Long Chain Reasoning）
```

原因：

很多 Bug 并不是单行代码问题。

例如：

```python
A函数 → B函数 → Token生成 → Redis缓存 → 权限校验
```

问题可能出现在：

```text
整个调用链的状态传递
```

因此 Agent 会进行：

```text
跨函数推理
跨文件推理
状态流推理
数据流推理
```

而不是只看单行代码。

---

## 7. 长链推理示例

例如：

```python
user_id = request.json()["user_id"]
query = f"SELECT * FROM users WHERE id = {user_id}"
```

高级 Agent 的推理链：

```text
输入来源
→ 用户可控
→ 未参数化 SQL
→ 存在 SQL 注入
→ 高危漏洞
```

再比如：

```python
if role == "admin":
    return token
```

Agent 会继续推理：

```text
role 从哪里来？
是否可信？
是否来自 JWT？
JWT 是否验证签名？
```

这已经是：

```text
多跳推理（Multi-hop Reasoning）
```

---

## 8. 是否支持 Multi-Agent（推荐）

企业级建议：

```text
多 Agent 协作
```

而不是单 Agent。

---

## 推荐 Agent 架构

```text
Coordinator Agent
    ├── Security Agent
    ├── Performance Agent
    ├── Readability Agent
    ├── Architecture Agent
    ├── Concurrency Agent
    └── DB Agent
```

每个 Agent：

```text
只负责一个领域
```

最后：

```text
统一聚合结果
```

---

## 9. Multi-Agent 工作流

例如：

```text
PR Diff
   ↓
Coordinator
   ↓
并行分发
   ├── Security Agent
   ├── Performance Agent
   ├── Bug Agent
   └── Architecture Agent
   ↓
结果聚合
   ↓
风险评分
   ↓
最终评论
```

优势：

* 更专业
* 更稳定
* 更低误报
* 更强扩展性

---

## 10. 风险评分系统

高级版本会加入：

```text
Risk Score
```

例如：

| 分数    | 风险       |
| ----- | -------- |
| 0-20  | Low      |
| 20-50 | Medium   |
| 50-80 | High     |
| 80+   | Critical |

影响因素：

* 是否涉及鉴权
* 是否涉及支付
* 是否涉及数据库
* 是否涉及并发
* 是否涉及公网接口

---

## 11. 企业级 RAG 能力

高级版本通常会增加：

```text
Repository RAG
```

即：

```text
整个代码仓库向量化
```

这样 Agent 可以：

* 查历史实现
* 查团队规范
* 查旧版本逻辑
* 查公共函数
* 查历史 Bug

这是普通 Chat 模式做不到的。

---

## 12. 企业级真正核心

真正企业级 AI Review 核心是：

```text
静态分析 + AST + 长链推理 + Multi-Agent + RAG
```

而不是：

```text
把 diff 直接丢给 GPT
```

---

# 三、项目结构

```bash
ai-review-agent/
│
├── app/
│   ├── main.py
│   ├── config.py
│   ├── github_api.py
│   ├── review_agent.py
│   ├── prompts.py
│   └── models.py
│
├── .env
├── requirements.txt
├── Dockerfile
└── README.md
```

---

# 二、安装依赖

## requirements.txt

```txt
fastapi==0.116.1
uvicorn==0.35.0
httpx==0.28.1
openai==1.99.9
python-dotenv==1.1.1
pydantic==2.11.7
```

安装：

```bash
pip install -r requirements.txt
```

---

# 三、环境变量

## .env

```env
# OpenAI
OPENAI_API_KEY=sk-xxxx
OPENAI_MODEL=gpt-5-mini
OPENAI_BASE_URL=https://api.openai.com/v1

# GitHub
GITHUB_TOKEN=github_pat_xxx
GITHUB_WEBHOOK_SECRET=your_secret

# Server
HOST=0.0.0.0
PORT=8000
```

如果使用 OpenRouter：

```env
OPENAI_BASE_URL=https://openrouter.ai/api/v1
```

如果使用 Ollama：

```env
OPENAI_BASE_URL=http://127.0.0.1:11434/v1
OPENAI_API_KEY=ollama
OPENAI_MODEL=qwen3-coder
```

---

# 四、配置文件

## app/config.py

```python
from pydantic import BaseModel
from dotenv import load_dotenv
import os

load_dotenv()


class Settings(BaseModel):
    openai_api_key: str = os.getenv("OPENAI_API_KEY", "")
    openai_model: str = os.getenv("OPENAI_MODEL", "gpt-5-mini")
    openai_base_url: str = os.getenv(
        "OPENAI_BASE_URL",
        "https://api.openai.com/v1"
    )

    github_token: str = os.getenv("GITHUB_TOKEN", "")
    github_webhook_secret: str = os.getenv(
        "GITHUB_WEBHOOK_SECRET",
        ""
    )

    host: str = os.getenv("HOST", "0.0.0.0")
    port: int = int(os.getenv("PORT", 8000))


settings = Settings()
```

---

# 五、Prompt

## app/prompts.py

```python
SYSTEM_PROMPT = """
你是世界级高级代码审查专家。

你的任务：
1. 检测 Bug
2. 检测安全风险
3. 检测性能问题
4. 检测并发问题
5. 检测空指针/异常问题
6. 检测 SQL 注入/XSS/路径注入
7. 提高代码可读性
8. 给出明确修复建议

要求：
- 只审查 diff 代码
- 不要泛泛而谈
- 不要夸奖代码
- 只输出真正有价值的问题
- 输出 markdown
- 每个问题包括：
  - 严重级别
  - 文件
  - 行号
  - 问题描述
  - 修复建议

严重级别：
- Critical
- High
- Medium
- Low

如果没有问题：
输出：LGTM
"""
```

---

# 六、GitHub API

## app/github_api.py

```python
import httpx
from app.config import settings


class GitHubAPI:
    def __init__(self):
        self.headers = {
            "Authorization": f"Bearer {settings.github_token}",
            "Accept": "application/vnd.github+json"
        }

    async def get_pr_diff(
        self,
        owner: str,
        repo: str,
        pull_number: int
    ):
        url = (
            f"https://api.github.com/repos/"
            f"{owner}/{repo}/pulls/{pull_number}"
        )

        headers = self.headers.copy()
        headers["Accept"] = "application/vnd.github.v3.diff"

        async with httpx.AsyncClient(timeout=60) as client:
            response = await client.get(url, headers=headers)
            response.raise_for_status()
            return response.text

    async def create_pr_comment(
        self,
        owner: str,
        repo: str,
        pull_number: int,
        body: str
    ):
        url = (
            f"https://api.github.com/repos/"
            f"{owner}/{repo}/issues/{pull_number}/comments"
        )

        payload = {
            "body": body
        }

        async with httpx.AsyncClient(timeout=60) as client:
            response = await client.post(
                url,
                headers=self.headers,
                json=payload
            )

            response.raise_for_status()
            return response.json()
```

---

# 七、AI Review Agent

## app/review_agent.py

````python
from openai import AsyncOpenAI
from app.config import settings
from app.prompts import SYSTEM_PROMPT


class ReviewAgent:
    def __init__(self):
        self.client = AsyncOpenAI(
            api_key=settings.openai_api_key,
            base_url=settings.openai_base_url
        )

    async def review_code(self, diff_text: str):
        if len(diff_text) > 120000:
            diff_text = diff_text[:120000]

        user_prompt = f"""
请审查以下 Pull Request diff：

```diff
{diff_text}
````

"""

```
    response = await self.client.chat.completions.create(
        model=settings.openai_model,
        messages=[
            {
                "role": "system",
                "content": SYSTEM_PROMPT
            },
            {
                "role": "user",
                "content": user_prompt
            }
        ],
        temperature=0.1,
        max_tokens=4000
    )

    return response.choices[0].message.content
```

````

---

# 八、Webhook 数据模型

## app/models.py

```python
from pydantic import BaseModel


class RepositoryOwner(BaseModel):
    login: str


class Repository(BaseModel):
    name: str
    owner: RepositoryOwner


class PullRequest(BaseModel):
    number: int


class GitHubWebhookPayload(BaseModel):
    action: str
    repository: Repository
    pull_request: PullRequest
````

---

# 九、FastAPI 主程序

## app/main.py

```python
from fastapi import FastAPI, Request, HTTPException
from app.models import GitHubWebhookPayload
from app.github_api import GitHubAPI
from app.review_agent import ReviewAgent
import hmac
import hashlib
from app.config import settings


app = FastAPI()

github_api = GitHubAPI()
review_agent = ReviewAgent()


@app.get("/")
async def root():
    return {
        "status": "running"
    }


async def verify_signature(request: Request, body: bytes):
    signature = request.headers.get("X-Hub-Signature-256")

    if not signature:
        raise HTTPException(401, "Missing signature")

    sha_name, signature = signature.split("=")

    if sha_name != "sha256":
        raise HTTPException(401, "Invalid signature type")

    mac = hmac.new(
        settings.github_webhook_secret.encode(),
        msg=body,
        digestmod=hashlib.sha256
    )

    if not hmac.compare_digest(mac.hexdigest(), signature):
        raise HTTPException(401, "Invalid signature")


@app.post("/github/webhook")
async def github_webhook(request: Request):
    body = await request.body()

    await verify_signature(request, body)

    payload = GitHubWebhookPayload.model_validate_json(body)

    if payload.action not in ["opened", "synchronize"]:
        return {
            "ignored": True
        }

    owner = payload.repository.owner.login
    repo = payload.repository.name
    pr_number = payload.pull_request.number

    diff_text = await github_api.get_pr_diff(
        owner,
        repo,
        pr_number
    )

    review_result = await review_agent.review_code(diff_text)

    final_comment = f"""
# 🤖 AI Code Review

{review_result}
"""

    await github_api.create_pr_comment(
        owner,
        repo,
        pr_number,
        final_comment
    )

    return {
        "success": True
    }
```

---

# 十、启动项目

```bash
uvicorn app.main:app --host 0.0.0.0 --port 8000
```

访问：

```bash
http://localhost:8000
```

---

# 十一、GitHub Webhook 配置

GitHub 仓库：

```text
Settings
→ Webhooks
→ Add webhook
```

Webhook URL：

```text
https://your-domain.com/github/webhook
```

Content type：

```text
application/json
```

Secret：

```text
your_secret
```

Events：

```text
Pull requests
```

---

# 十二、Docker 部署

## Dockerfile

```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

EXPOSE 8000

CMD [
    "uvicorn",
    "app.main:app",
    "--host",
    "0.0.0.0",
    "--port",
    "8000"
]
```

构建：

```bash
docker build -t ai-review-agent .
```

运行：

```bash
docker run -d -p 8000:8000 --env-file .env ai-review-agent
```

---

# 十三、生产级优化（重要）

真正生产环境建议增加：

## 1. Diff Chunking

大型 PR 自动切片：

```python
chunks = split_diff(diff, max_chars=20000)
```

避免上下文爆炸。

---

## 2. 文件过滤

忽略：

```text
package-lock.json
pnpm-lock.yaml
*.min.js
*.svg
*.png
*.jpg
```

减少 Token 消耗。

---

## 3. 并行审查

多个文件并发调用：

```python
asyncio.gather(...)
```

---

## 4. Review Memory

记录历史误报：

```text
这个项目允许 print
这个项目允许 any
```

降低误报率。

---

## 5. AST 分析

不要只靠 LLM。

建议增加：

Python：

* Ruff
* Bandit
* MyPy

JS：

* ESLint
* TypeScript Compiler

Go：

* golangci-lint

---

# 十四、真正高级版本架构（推荐）

高级 AI Review 系统通常是：

```text
Webhook
   ↓
Diff Parser
   ↓
静态分析
   ↓
规则引擎
   ↓
LLM Review
   ↓
风险评分
   ↓
自动评论
```

而不是直接把 diff 扔给模型。

---

# 十五、推荐模型（2026）

代码审查效果最好的一线模型：

## 顶级

* GPT-5
* Claude Opus 4.1
* Gemini 2.5 Pro

## 性价比高

* GPT-5-mini
* Qwen3-Coder
* DeepSeek-Coder-V3

## 本地部署推荐

* Qwen3-Coder-480B-A35B
* DeepSeek-Coder-V3

---

# 十六、误报降低 Prompt（非常重要）

建议增加：

```text
不要提出风格问题。
不要提出主观偏好。
只有在真正可能导致 bug / 安全问题 / 性能问题时才提出。
```

否则 AI 会疯狂误报。

---

# 十七、最终效果

PR 创建后：

```text
开发者提交 PR
    ↓
GitHub Webhook
    ↓
AI 获取 diff
    ↓
LLM 分析
    ↓
自动评论
```

最终会在 PR 中看到：

```markdown
## High
文件：auth.py
行号：84

这里可能导致 JWT 未验证签名。

建议：
使用 jwt.decode(..., verify=True)
```

---

# 十八、后续可扩展方向

可以继续升级：

* 自动修复代码
* 自动生成 Patch
* 自动提交 Commit
* MCP Agent
* 多 Agent 协作
* 向量数据库记忆
* 项目规范学习
* CI/CD 集成
* Slack / Discord 通知
* 本地 IDE Agent
* VSCode 插件
* JetBrains 插件
* Kubernetes 部署

---

# 十九、企业级路线（真正大厂方案）

如果你想做真正企业级：

建议：

```text
LLM + 静态分析 + AST + RAG + 项目规范学习
```

而不是纯 Prompt。

真正大厂都会：

* AST
* CFG
* Data Flow
* Security Scan
* Symbol Index
* Repository Graph
* Embedding Retrieval
* Incremental Review

联合使用。

---

# 二十、下一步推荐

你下一步可以继续做：

1. 多 Agent 审查系统
2. 自动修复 Agent
3. PR 风险评分系统
4. AST 智能分析
5. 企业级 CodeQL + LLM 混合审查
6. Cursor 风格本地代码 Agent
7. MCP 工具链
8. 本地代码知识库
9. 代码向量搜索
10. 自定义团队规范学习
