# LangGraph 内容审核 Agent

基于 LangGraph `StateGraph` 构建的 AI 内容审核工作流：先由模型分析内容风险，再根据风险等级自动分流到 AI 决策或人工复核节点。

## 工作流

```mermaid
graph TD
    START([START]) --> analyze_content[analyze_content<br/>AI 风险分析]
    analyze_content -->|高风险| human_review[human_review_placeholder<br/>人工复核]
    analyze_content -->|中低风险| make_decision[make_agent_decision<br/>AI 决策]
    human_review --> END([END])
    make_decision --> END
```

![流程图](assets/moderation_graph.png)

### 节点说明

| 节点 | 作用 |
| --- | --- |
| `analyze_content` | 调用大模型分析文本是否包含不当言论、广告垃圾信息或暴力敏感内容，输出 JSON 分析结果 |
| `should_auto_decide` | 条件路由：分析结果包含 `high` 时转人工，否则走 AI 决策 |
| `human_review_placeholder` | 人工审核占位节点，可替换为 LangGraph `interrupt` 实现真正暂停 |
| `make_agent_decision` | 根据原始内容与分析结果给出 `approved` / `rejected` / `needs_review` 最终判断 |

### 状态字段

```python
class AgentModerationState(TypedDict):
    content: str      # 待审核文本
    analysis: str     # 模型风险分析 JSON
    decision: str     # approved | rejected | needs_review
    reason: str       # 判断理由
    confidence: float # 置信度
```

## 目录结构

```
langgraph-moderation-agent/
├── langgraph_moderation_agent.ipynb  # 主 notebook
├── assets/
│   └── moderation_graph.png          # 工作流示意图
├── .env.example                      # 环境变量模板
├── requirements.txt
├── .gitignore
└── LICENSE
```

## 环境准备

```bash
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt
```

需要 Python 3.10 及以上版本。

## 配置

```bash
cp .env.example .env
```

```dotenv
DASHSCOPE_API_KEY=sk-your-api-key-here
```

notebook 通过 OpenAI 兼容协议接入 DashScope：

```python
model = init_chat_model(
    "qwen3.7-plus",
    model_provider="openai",
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
    api_key=API_KEY,
    temperature=0.0
)
```

如需使用其他模型，替换模型名与 `base_url` 即可。

## 运行

```bash
jupyter notebook langgraph_moderation_agent.ipynb
```

按顺序执行两个代码单元：第一个单元定义状态、节点与图，第二个单元传入测试文本并打印审核结果。

输出示例：

```
======== 审核输出 ========
decision:   rejected
reason:     内容包含广告引流信息
confidence: 0.96
analysis:   {"has_issues": true, "issues": ["广告引流"], "severity": "medium", "confidence": 0.96}
```

## 扩展方向

- 用 `interrupt` + checkpointer 替换人工审核占位节点，实现可恢复的暂停/继续
- 接入真实业务审核规则，对高风险内容增加二次模型校验
- 将审核结果写入日志或数据库，便于追踪与复盘

## License

[MIT](LICENSE)
