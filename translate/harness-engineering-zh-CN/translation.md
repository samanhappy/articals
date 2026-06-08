---
sourceUrl: https://martinfowler.com/articles/harness-engineering.html
sourcePublished: 2026-04-02
sourceAuthor: Birgitta Böckeler
---

# 面向编码智能体用户的约束工程

*要让编码智能体在更少监督下工作，我们需要方法增强对其产出结果的信心。作为软件工程师，我们对 AI 生成的代码有一种天然的信任障碍——LLM 是非确定性的，它们不了解我们的上下文，它们并不真正理解代码，它们只是在处理 token。本文探讨一种思维模型，将上下文工程和约束工程中的新兴概念结合起来，帮助建立这种信任。*

2026 年 4 月 2 日

---

![Birgitta Böckeler 的照片](https://martinfowler.com/articles/exploring-gen-ai/bb.jpg)

**Birgitta Böckeler** — Birgitta 是 Thoughtworks 的杰出工程师和 AI 辅助交付专家。她拥有超过 20 年的软件开发、架构和技术领导经验。

标签：[generative AI](https://martinfowler.com/tags/generative%20AI.html)

## 目录

- [前馈与反馈](#FeedforwardAndFeedback)
- [计算性 vs 推理性](#ComputationalVsInferential)
- [操控循环](#TheSteeringLoop)
- [时机：质量左移](#TimingKeepQualityLeft)
- [规约分类](#RegulationCategories)
  - [可维护性约束](#MaintainabilityHarness)
  - [架构适应度约束](#ArchitectureFitnessHarness)
  - [行为约束](#BehaviourHarness)
- [可约束性](#Harnessability)
- [约束模板](#HarnessTemplates)
- [人类的角色](#TheRoleOfTheHuman)
- [起点——与待解问题](#AStartingPoint-AndOpenQuestions)

### 侧边栏

- [隐喻的局限](#MetaphorsOnlyGoSoFar)
- [约束工程与上下文工程的关系](#HowDoesHarnessEngineeringRelateToContextEngineering)
- [环境可供性](#AmbientAffordances)
- [阿什比定律](#AshbysLaw)

---

本文[更新了此前的一篇备忘录](https://martinfowler.com/articles/exploring-gen-ai/harness-engineering-memo.html)，那篇备忘录概述了我对约束工程的最初印象。

"harness"（约束框架）这个词已经成为一个简写，用来指代 AI 智能体中除模型本身之外的一切——[智能体 = 模型 + Harness](https://blog.langchain.com/the-anatomy-of-an-agent-harness/)。这是一个非常宽泛的定义，因此值得针对常见的智能体类别加以细化。我想在这里冒昧地将其定义限定在编码智能体这一限界上下文中。在编码智能体中，harness 的一部分已经内置好了（例如通过系统提示词、所选的代码检索机制，甚至是一个[复杂的编排系统](https://www.anthropic.com/engineering/effective-harnesses-for-long-running-agents)）。但编码智能体也为我们这些用户提供了许多功能，让我们能够针对自己的用例和系统构建一个**外层的** harness。

> **侧边栏：隐喻的局限**
>
> 有人向我指出，在 harness 外面再套 harness 在逻辑上说不通："你见过有人把缰绳套在狗身体里面的吗？"所以这确实有点拉伸了隐喻的边界，但如果它能帮助我们有效使用这个词，我愿意接受这种延伸。

![三个同心圆，核心是模型（最终被约束的对象），往外一层是编码智能体构建者的 harness，最外层是编码智能体用户的 harness](https://martinfowler.com/articles/harness-engineering/harness-bounded-contexts.png)
*图 1："harness" 这个词在不同限界上下文中有不同的含义。*

一个构建良好的外层 harness 服务于两个目标：提高智能体一次就做对的概率，同时提供一个反馈回路，在问题到达人类眼前之前尽可能多地自我修正。最终，它应该能减少审查负担、提升系统质量，同时还能减少浪费的 token。

![Harness 工程总览图](https://martinfowler.com/articles/harness-engineering/harness-overview.png)

## 前馈与反馈

要约束一个编码智能体，我们既要预判不期望的输出并设法预防，也要部署传感器让智能体能够自我修正：

- **引导（前馈控制）**——预判智能体的行为，在其行动*之前*进行引导。引导能提高智能体一次就产生好结果的概率。
- **传感器（反馈控制）**——在智能体行动*之后*进行观察，帮助其自我修正。当传感器能产生针对 LLM 消费优化的信号时尤为强大，例如自定义 linter 消息中包含自我修正的指令——一种正向的提示注入。

孤立地看，只有反馈你会得到一个不断重复同样错误的智能体（纯反馈），只有前馈你会得到一个编码了规则却永远不知道规则是否奏效的智能体（纯前馈）。

## 计算性 vs 推理性

引导和传感器有两种执行类型：

- **计算性的**——确定性的、快速的，由 CPU 运行。测试、linter、类型检查器、结构分析。运行时间从毫秒到秒级；结果可靠。
- **推理性的**——语义分析、AI 代码审查、"LLM 作为裁判"。通常由 GPU 或 NPU 运行。更慢、更昂贵；结果更具非确定性。

计算性引导通过确定性工具提高产生好结果的概率。计算性传感器足够便宜和快速，可以在每次变更时与智能体一起运行。推理性控制当然更昂贵且非确定性，但它们让我们既能提供丰富的指导，又能增加额外的语义判断。尽管存在非确定性，推理性传感器在使用强模型（或者说适合当前任务的模型）时，尤其能增强我们的信任。

**示例**

| | 方向 | 计算性 / 推理性 | 示例实现 |
|---|---|---|---|
| 编码规范 | 前馈 | 推理性 | AGENTS.md、Skills |
| 如何启动新项目的说明 | 前馈 | 两者兼有 | 包含说明和启动脚本的 Skill |
| 代码修改 | 前馈 | 计算性 | 可访问 OpenRewrite 配方的工具 |
| 结构测试 | 反馈 | 计算性 | 在 pre-commit（或编码智能体）hook 中运行 ArchUnit 测试，检查模块边界违规 |
| 如何审查的说明 | 反馈 | 推理性 | Skills |

> **侧边栏：约束工程与上下文工程的关系？**
>
> [上下文工程](https://martinfowler.com/articles/exploring-gen-ai/context-engineering-coding-agents.html)为我们提供了让引导和传感器对智能体可用的手段。为编码智能体构建用户 harness，是上下文工程的一种特定形式。

## 操控循环

人类在这其中的工作是**操控**智能体，通过迭代改进 harness 来实现。每当某个问题多次出现，前馈和反馈控制就应该被改进，以降低该问题未来出现的概率，甚至彻底杜绝。

在操控循环中，我们当然也可以使用 AI 来改进 harness。编码智能体如今使得构建更多自定义控制和自定义静态分析变得便宜得多。智能体可以帮助编写结构测试、从观察到的模式生成规则草案、搭建自定义 linter 脚手架，或者通过代码库考古来创建操作指南。

## 时机：质量左移

[持续集成](https://martinfowler.com/articles/continuousIntegration.html)团队一直面临一个挑战：根据成本、速度和关键程度，将测试、检查和人工审查分布到开发时间线的不同阶段。当你追求[持续交付](https://martinfowler.com/bliki/ContinuousDelivery.html)时，理想情况下你甚至希望每个提交状态都是可部署的。你希望检查尽可能靠左——即尽可能靠近通往生产的路径的起点——因为越早发现问题，修复成本越低。反馈传感器，包括新的推理性传感器，也需要相应地分布在生命周期的各个阶段。

**变更生命周期中的前馈与反馈**

- 哪些检查足够快，应该在集成之前、甚至在提交创建之前运行？（例如 linter、快速测试套件、基础代码审查智能体）
- 哪些检查更昂贵，因此应该只在集成之后在流水线中运行，同时重复快速控制？（例如变异测试、能够考虑更广泛图景的更全面的代码审查）

![变更生命周期中前馈与反馈的示例](https://martinfowler.com/articles/harness-engineering/harness-change-lifecycle-examples.png)

**持续漂移与健康传感器**

- 什么类型的漂移是逐渐累积的，应该由在变更生命周期之外持续对代码库运行的传感器来监控？（例如死代码检测、测试覆盖率质量分析、依赖扫描器）
- 智能体可以监控哪些运行时反馈？（例如让它们关注降级的 SLO 以提出改进建议，或让 AI 裁判持续采样响应质量并标记日志异常）

![持续反馈传感器示例](https://martinfowler.com/articles/harness-engineering/harness-continuous-feedback-examples.png)

## 规约分类

智能体的 harness 就像一个[控制论](https://en.wikipedia.org/wiki/Cybernetics)调节器，结合前馈和反馈将代码库调节到期望的状态。区分这个期望状态的多个维度是有用的，按 harness 应该规约什么来分类。区分这些类别之所以有帮助，是因为可约束性和复杂度在不同类别之间差异很大，而且给这个词加上限定语，能让我们对一个原本非常泛化的术语有更精确的表达。

以下是我目前认为有用的三个类别：

### 可维护性约束

我在这篇文章中给出的几乎所有例子，都是关于规约内部代码质量和可维护性的。这是目前最容易构建的 harness 类型，因为我们可以利用大量现成的工具。

为了反思这些可维护性约束的想法在多大程度上增加了我对智能体的信任，我将其与我之前梳理的[常见编码智能体失效模式](https://martinfowler.com/articles/exploring-gen-ai/13-role-of-developer-skills.html)进行了对照。

计算性传感器能可靠地捕获结构性问题：重复代码、圈复杂度、缺失测试覆盖率、架构漂移、风格违规。这些手段便宜、经过验证且具有确定性。

LLM 可以部分解决需要语义判断的问题——语义重复代码、冗余测试、暴力修复、过度工程化的方案——但成本高昂且是概率性的。不适合每次提交都运行。

有些影响较大的问题，两者都无法可靠捕获：问题误诊、过度工程化和不必要的功能、误解指令。它们有时能捕获到，但不够可靠，不足以减少人工监督。如果人类一开始就没有明确说明他们想要什么，正确性就不在任何传感器的能力范围之内。

### 架构适应度约束

这个类别将定义和检查应用架构特征的引导和传感器归为一组。基本上就是：[适应度函数](https://www.thoughtworks.com/en-de/radar/techniques/architectural-fitness-function)。

示例：

- 前馈我们性能需求的 Skill，以及反馈给智能体性能是改善还是退化的性能测试。
- 描述更好可观测性编码规范（如日志标准）的 Skill，以及要求智能体反思其可用日志质量的调试说明。

### 行为约束

这是房间里的大象——我们如何引导和感知应用在功能上是否按我们需要的方式运行？目前，我看到大多数给予编码智能体高度自主权的人是这样做的：

- 前馈：一份功能规格说明（详细程度各异，从简短的提示词到多文件描述）
- 反馈：检查 AI 生成的测试套件是否通过、是否有合理的高覆盖率，有些人甚至会用变异测试监控其质量。然后结合手动测试。

这种方法对 AI 生成的测试寄予了太多信任，目前还不够好。我的一些同事在[核准夹具](https://lexler.github.io/augmented-coding-patterns/patterns/approved-fixtures/)模式上看到了不错的效果，但它在某些领域比其他领域更容易应用。他们在适合的地方有选择地使用它，这不是测试质量问题的整体解决方案。

所以总的来说，我们仍然有很多工作要做，才能为功能行为找出好的 harness，足以增强我们的信心，从而减少人工监督和手动测试。

![Harness 类型概览](https://martinfowler.com/articles/harness-engineering/harness-types.png)

## 可约束性

并非每个代码库都同样适合被约束。用强类型语言编写的代码库天然具有类型检查作为传感器；清晰可定义的模块边界提供了架构约束规则的条件；像 Spring 这样的框架抽象掉了智能体根本不需要担心的细节，因此隐式地提高了智能体成功的机会。没有这些特性，这些控制手段就无法构建。

> **侧边栏：环境可供性**
>
> 我的同事 Ned Letcher 使用"环境可供性"（ambient affordances）这个术语来描述使智能体环境更可约束的属性："环境本身的结构属性，使其对在其中运行的智能体而言是可读的、可导航的和可处理的。"

这在绿地项目和遗留项目上有不同的表现。绿地团队可以从第一天起就把可约束性融入其中——技术决策和架构选择决定了代码库的可治理程度。遗留团队，尤其是那些积累了大量技术债务的应用，面临着更困难的问题：最需要 harness 的地方，恰恰是最难构建它的地方。

## 约束模板

大多数企业都有几种常见的服务拓扑，覆盖了 80% 的需求——通过 API 暴露数据的业务服务、事件处理服务、数据仪表盘。在许多成熟的工程组织中，这些拓扑已经被编码为服务模板。未来，这些可能演变为约束模板：一整套引导和传感器，将编码智能体拴在某个拓扑的结构、规范和技术栈上。团队可能开始部分基于哪些 harness 已经可用来选择技术栈和结构。

![Harness 模板示意图](https://martinfowler.com/articles/harness-engineering/harness-templates.png)

> **侧边栏：阿什比定律**
>
> [阿什比必要多样性定律](https://en.wikipedia.org/wiki/Variety_(cybernetics)#Law_of_requisite_variety)是支持这些预定义拓扑的另一个有趣论据。该定律指出，调节器必须至少具有与被调节系统同等程度的多样性，而且它只能调节它拥有模型的系统。基于 LLM 的编码智能体几乎可以产生任何东西，但承诺一种拓扑就缩小了可能性空间，使得全面的 harness 更容易实现。定义拓扑是一种多样性缩减举措。

当然，我们将面临与服务模板类似的挑战。一旦团队实例化它们，就会开始与上游改进脱节。约束模板将面临相同的版本管理和贡献问题，甚至可能更糟，因为非确定性的引导和传感器更难测试。

## 人类的角色

作为人类开发者，我们将自己的技能和经验作为隐式的 harness 带入每个代码库。我们吸收了规范和良好实践，我们感受过复杂性带来的认知痛苦，我们知道提交记录上有我们的名字。我们还带着组织一致性——了解团队试图达成什么目标、哪些技术债务因业务原因被容忍、以及在这个特定上下文中"好"是什么样子。我们以小步和人类的节奏前进，这创造了让这些经验被触发和应用所需的思考空间。

编码智能体完全没有这些：没有社会责任感，没有对 300 行函数产生的审美厌恶，没有"我们这里不这么做"的直觉，也没有组织记忆。它不知道哪个规范是承重的、哪个只是习惯，也不知道技术上正确的方案是否符合团队正在努力达成的目标。

Harness 是一种尝试，将人类开发者的经验外化并显式化，但它只能做到一定程度。建立一个由引导、传感器和自我修正回路组成的连贯系统成本高昂，所以我们必须带着明确的目标来排定优先级：一个好的 harness 不应该追求完全消除人工输入，而是应该将人工输入引导到最重要的地方。

## 起点——与待解问题

我在这里阐述的思维模型描述了一些已经在实践中发生的技术，并帮助框定了我们还需要解决哪些问题的讨论。其目标是将对话提升到功能层面之上——从 skill 和 MCP 服务器，上升到我们如何战略性地设计一个控制系统，让我们对智能体产出的内容产生真正的信心。

以下是当前讨论中一些与 harness 相关的例子：

- [OpenAI 的一个团队记录了他们的 harness 长什么样](https://openai.com/index/harness-engineering/)：通过自定义 linter 和结构测试强制执行的分层架构，以及定期进行"垃圾回收"扫描漂移并让智能体建议修复。他们的结论是："我们最困难的挑战现在集中在设计环境、反馈回路和控制系统上。"
- [Stripe 关于其 minions 的文章](https://stripe.dev/blog/minions-stripes-one-shot-end-to-end-coding-agents)描述了诸如基于启发式运行相关 linter 的 pre-push hook，他们强调了"将反馈左移"对他们有多重要，他们的"蓝图"展示了如何将反馈传感器集成到智能体工作流中。
- 变异测试和结构测试是计算性反馈传感器的例子，过去使用不足，但现在正在复兴。
- 开发者之间关于在编码智能体中集成 LSP 和代码智能的讨论越来越多，这是计算性前馈引导的例子。
- 我从 Thoughtworks 的团队那里听到了一些故事，关于用计算性和推理性传感器来应对架构漂移，例如通过智能体和自定义 linter 的组合来提高 API 质量，或者通过"清洁工军团"来提高代码质量。

还有很多问题需要解决，不仅仅是已经提到的行为约束。随着 harness 的增长，我们如何保持其连贯性，使引导和传感器保持同步，而不是相互矛盾？当指令和反馈信号指向不同方向时，我们能在多大程度上信任智能体做出合理的权衡？如果传感器从未触发，这是高质量的标志还是检测机制不足的标志？我们需要一种评估 harness 覆盖率和质量的方法，类似于代码覆盖率和变异测试对测试的作用。前馈和反馈控制目前分散在交付的各个步骤中，确实存在工具化的潜力，可以帮助将它们作为一个系统来配置、同步和推理。构建这种外层 harness 正在成为一项持续的工程实践，而非一次性配置。

---

## 致谢

衷心感谢 Doppler 团队在我们上次技术雷达会议上的精彩讨论，特别是 Kief Morris 提出的控制论视角。感谢 Ned Letcher、Chris Ford 和 Ben O'Mahoney 关于 harness 到底是什么的对话，以及 Matteo Vaccari 对行为约束的洞见。感谢所有花时间阅读草稿并提供大量宝贵反馈的人：Christoph Burgmer、Jörn Dinkla、Michael Feathers、Karrtik Iyer、Swapnil Phulse、Paul Sobocinski、Zhenjia Zhou。

GenAI（Claude 和 Claude Code）被用于研究、从现有笔记中提取相关想法，以及润色语言。

## 早期备忘录

我在二月初写了[一篇备忘录](https://martinfowler.com/articles/exploring-gen-ai/harness-engineering-memo.html)，包含了我在"约束工程"这个术语首次出现时的初步思考。那篇文章吸引了很多流量。本文取代了那篇备忘录，因此我们将原始备忘录的 URL 重定向到了本页面，因为我们相信本页面是更好的读者资源。

## 重要修订

*2026 年 4 月 2 日：* 发布完整文章，包括引入引导、传感器、计算性和推理性元素，以及约束模板

*2026 年 2 月 17 日：* 发布了关于约束工程的[初始备忘录](https://martinfowler.com/articles/exploring-gen-ai/harness-engineering-memo.html)