# Content Analysis: Harness engineering for coding agent users

## Domain

Software engineering, AI-assisted development, coding agents, control theory (cybernetics). The article introduces a mental model for building trust in AI coding agents through systematic feedforward and feedback controls.

## Tone & Voice

- Professional but accessible thought-leadership piece
- First-person perspective (Birgitta Böckeler)
- Uses metaphors and analogies to explain abstract concepts
- Balanced between practical examples and conceptual framework
- Target audience: software developers and engineering leaders

## Key Terminology

| English | Chinese | Notes |
|---------|---------|-------|
| harness | 约束框架 / harness | 核心隐喻，源自马具的"缰绳/ harness"，文中外harness指用户构建的约束系统。保留英文或译为"约束框架" |
| harness engineering | 约束工程 | 新兴术语，与 context engineering 对应 |
| feedforward controls / guides | 前馈控制 / 引导 | 控制论术语，在agent行动前施加影响 |
| feedback controls / sensors | 反馈控制 / 传感器 | 控制论术语，在agent行动后检测并自我修正 |
| computational | 计算性的 | 确定性、CPU执行、快速可靠 |
| inferential | 推理性的 | 语义分析、LLM判断、非确定性 |
| steering loop | 操控循环 | 人类通过迭代改进harness来引导agent |
| coding agent | 编码智能体 | AI coding agent 的标准译法 |
| context engineering | 上下文工程 | 已有标准译法 |
| bounded context | 限界上下文 | DDD术语，已有标准译法 |
| cybernetic governor | 控制论调节器 | 控制论核心概念 |
| harnessability | 可约束性 | 代码库被harness约束的容易程度 |
| harness templates | 约束模板 | 预定义的harness配置包 |
| ambient affordances | 环境可供性 | 来自 affordance theory |
| Ashby's Law of Requisite Variety | 阿什比必要多样性定律 | 控制论经典定律 |
| fitness functions | 适应度函数 | 架构适应度函数，已有标准译法 |
| approved fixtures | 核准夹具 | 一种测试模式 |
| greenfield | 绿地项目 | 从零开始的新项目 |
| legacy | 遗留项目 | 已有技术债务的旧项目 |
| SLO | 服务水平目标 | Service Level Objective |
| LSP | 语言服务器协议 | Language Server Protocol |
| MCP | MCP | Model Context Protocol，保留缩写 |
| shift left | 左移 | DevOps 概念，将检查提前到开发流程早期 |
| keep quality left | 质量左移 | 衍生自 shift left |
| janitor army | 清洁工军团 | 比喻自动清理代码的agent群 |
| elephant in the room | 房间里的大象 | 习语，指显而易见但被回避的问题 |

## Translation Challenges

1. **"Harness" 的翻译一致性**: 这是全文最核心的隐喻，需要在"保留英文+中文注释"、"约束框架"、"缰绳"之间选择。建议首次出现时译为"约束框架（harness）"，后文统一使用"harness"或"约束框架"。

2. **控制论术语**: feedforward/feedback 在控制论中有标准译法（前馈/反馈），但文中将其与软件工程实践结合，需要保持术语一致性同时让读者理解其含义。

3. **隐喻和习语**: "elephant in the room", "janitor army", "keep quality left", "shift feedback left" 等需要找到中文对应的表达或保留原意进行解释。

4. **长句拆分**: 英文原文有多处复杂长句，需要拆分为符合中文阅读习惯的短句。

5. **技术缩写**: LSP, MCP, SLO, NPU 等缩写需要根据受众（技术读者）决定是否注释。

6. **Sidebar 格式**: 原文有多处侧边栏（sidebar），需要保留其特殊格式并在译文中清晰区分。

7. **图片 alt 文本**: 图片的 alt 文本描述详细，需要翻译以帮助读者理解图表内容。