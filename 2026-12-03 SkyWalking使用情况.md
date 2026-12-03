---
title: "SkyWalking使用情况"
source: https://www.doubao.com/chat/38457869474940162
platform: doubao
created: 2026-12-03T09:04:23.182Z
tags:
  - ai-chat
  - doubao
---

# SkyWalking使用情况

## 🧑 User

明白了，那学 SkyWalking 对于求职找工作来说确实是一个稳赚不赔的选择，而且不用不用担心市场不匹配等等，综合来看的话，如果是主主技术栈 Java 的话，学 SkyWalking 是一个保底稳赚不赔的加分项。现在抛开求职相关的问题来说，如果我再问另一个问题，就是关于现在比较火的 AI 应用开发，因为 AI 应用开发虽然也是一个后端服务，但是它跟传统那种 Web 服务有点小区别，然后现在目前大多多数比较火的是那个应用层的功能，比如说 RAG， 比如说 Agent 的服务等，对吧？大家比较关心的是这个功能有没有做出来，现在整个市场还没有重视这个 Agent 服务的可观测性，但我想再过两，过个两三年之后，当 Agent 服务变多了以后，这个它会像外部服务一样，那个可观测性的重视度会变高，是那个 AI 工程化 AI， AI 服务的可观测性。然后现在我在，我在想一个问题，就是 SkyWalking 好像对这种 AI 服务的可观测性支持度不是很高，因为 AI 服务的那个可观测性，它的侧重点跟传统的外部服务不一样，可能那个探针也不一样之类的。然后我了解到，当然以后可能会有那种新的那种可观测性工具出现啊，就是类似于 skywalking 的，但是现在好像大部分那个生态还是在 Python 那边，然后 Python 那边主要是那个 langsmith 和 langfuse， 然后那两个工具它采用那种可观测进入，其实也是偏云原生的，我没有，我没有记错的话应该也是偏向用那种 OTel 的那种采集 SDK， 然后再导出到后端。如果是那种情况的话，它能支持到那种用 skywalking 的后端吗？就比如说前台还是用那种 oel otel 那种 sdk 导出到那个 langfuse 的那个 sdk， 然后再往后接那种 skywalking 后端，还是说那种 ai 服务，我可能是接那种 Jaeger 的那种偏云原生的那种链路追踪会更好呢？因为这块的生态可能 Java 还比较缺吧？当然 Python 是也在，也不是那么成熟，只是说我，我只是做一个技术探索，也没有说硬硬要说把它当做求职的一个东西。现在我们讨论的是技术层面的问题，就是 AI 工程化的那个可使可观测性。

展开全部

## 🤖 Assistant

已完成思考

### 核心结论先给

你的判断整体非常准：AI 服务的可观测性和传统 Web 服务**核心诉求完全不同**，SkyWalking/Jaeger 这类传统 APM / 追踪工具，都无法直接胜任 AI 场景的核心观测需求；OTel 确实是整个领域的通用连接层，未来的主流形态不是 “谁替代谁”，而是**分层打通的混合架构**——AI 专用工具管 AI 语义分析，传统 APM 管基础设施性能，通过 OTel 标准和统一 TraceID 串起来。

---

### 一、先划清边界：AI 可观测 vs 传统 APM，根本不是一回事

你提到 “侧重点不一样”，这是最核心的底层差异，也是为什么 SkyWalking 这类工具没法直接复用的原因：

表格

| 维度 | 传统 Web 服务可观测（SkyWalking/Jaeger 擅长） | AI Agent/RAG 服务可观测 |
| --- | --- | --- |
| 核心指标 | 延迟、错误率、吞吐量、QPS、资源占用 | Token 消耗、模型调用成本、Prompt / 输出内容、RAG 检索准确率、Agent 决策路径、工具调用成功率、幻觉率 |
| 链路关注点 | 服务间调用关系、慢调用根因、错误堆栈 | 推理内部步骤：检索→重排序→LLM 生成→工具调用→多轮决策的完整过程，每一步的输入输出 |
| 价值目标 | 保障服务稳定性、优化性能 | 评估 AI 效果、调试 Agent 逻辑、控制成本、优化 Prompt / 检索效果 |

简单说：传统 APM 看的是**服务稳不稳、快不快**；AI 可观测看的是**AI 回答好不好、钱花在哪、为什么这么决策**。后者的语义深度和数据结构，远超传统分布式追踪的设计边界。

---

### 二、直接回答你的两个技术问题

#### 1. LangSmith/LangFuse 这类工具，能把数据导到 SkyWalking 后端吗？

**技术上能接，但几乎没有实用价值。**

- 底层确实基于 OTel 扩展：LangFuse 原生支持 OTLP 协议导出，LangSmith 也有官方 OTel Exporter；它们都是在 OTel 标准 Trace 的基础上，扩展了 LLM 专属语义属性（比如 `gen_ai.system`、`gen_ai.request.model`、`gen_ai.usage.total_tokens` 等 OpenTelemetry GenAI 语义公约）。
- SkyWalking 9.x 支持原生接收 OTLP 数据，所以数据确实能发进去，也能看到一条 “LLM 调用” 的链路和耗时。
- 但问题在于：SkyWalking 的后端存储模型、UI 界面、分析逻辑都是为传统服务设计的，它**不认识这些 AI 专属字段**，也没法做 Token 统计、成本核算、Prompt 内容查看、Agent 决策树可视化这些 AI 核心功能 —— 你只能看到 “调用了一次 OpenAI 花了 1.2 秒”，看不到花了多少钱、输入输出是什么、检索了哪几段文档，等于丢了 90% 的核心价值。

Jaeger 同理：它能展示链路结构，但同样不理解 AI 语义，只能当通用追踪工具用，解决不了 AI 场景的核心诉求。

#### 2. AI 服务接 Jaeger 会比 SkyWalking 更好吗？

**没有本质区别，两者在 AI 场景下都只是 “通用链路底座”，没有代差优势。**

- 如果只看基础设施层面的链路追踪（比如 API 网关→Agent 服务→向量数据库→LLM 接口的整体调用耗时），两者都能做，效果差不多；
- 如果看 AI 专属能力，两者都不行，必须靠专用工具。
- 唯一的微小差异：Jaeger 原生完全对齐 OTel 标准，对 AI 扩展字段的兼容性略好一点；SkyWalking 有自己的原生数据模型，OTel 数据转过来会有少量信息损耗，但这个差异在 AI 场景下可以忽略 —— 因为两者都不做 AI 语义分析。

---

### 三、当前行业的主流落地方案：分层可观测架构

现在生产环境的 AI 服务，没有谁会用单一工具搞定所有观测，都是分层搭配，核心是**“OTel 做管道，TraceID 做串联，后端分专用”**：

#### 第一层：AI 专属可观测层（核心能力，不可替代）

- 工具：LangFuse（开源首选）、LangSmith、LangWatch、Helicone
- 职责：只管 AI 相关的全链路分析 ——LLM 调用详情、Token 成本统计、RAG 检索效果、Agent 决策树、Prompt 版本对比、用户反馈评分
- 采集方式：Python 生态直接用 SDK 对接 LangChain/LlamaIndex；Java 生态用 LangChain4j/Spring AI 的对应集成，或者 OTel + GenAI 语义扩展
- 这一层是 AI 服务可观测性的核心，没有任何传统 APM 能替代。

#### 第二层：通用基础设施可观测层（传统能力，复用现有栈）

- 工具：SkyWalking（Java 栈首选）/ Jaeger + Prometheus + Loki
- 职责：只管服务本身的运行状态 —— 接口响应时间、错误率、JVM 指标、向量数据库 / Redis 等中间件性能、服务依赖拓扑
- 采集方式：Java 服务继续用 SkyWalking 原生探针，Python/Go 服务用 OTel SDK，全程共用统一 TraceID

#### 关键串联：统一 TraceID

整个请求从入口到 AI 内部的所有步骤，共用同一个 TraceID。排查问题时：

1. 先在 SkyWalking 里看整体链路，定位是服务超时、中间件故障，还是 LLM 调用慢
2. 如果是 AI 本身的问题，拿着 TraceID 去 LangFuse 里看完整的 Prompt、检索过程、Token 消耗和输出内容，定位是 Prompt 不好、检索不准还是模型本身的问题

---

### 四、Java 侧的 AI 可观测现状

你的判断很准：Java 侧的 AI 可观测生态确实远不如 Python 成熟，但也不是完全没有方案，主流路径和上面的分层架构完全一致：

1. **传统服务部分**：继续用 SkyWalking，和现有体系无缝对齐，这是 Java 栈的天然优势；
2. **AI 专属部分**：
   - 主流框架（Spring AI、LangChain4j）都提供了观测接口，可直接对接 LangFuse（有官方 Java SDK）；
   - 也可以基于 OTel 的 GenAI 语义公约，通过 OTel Java Agent 埋点，把 LLM 调用数据同时发给 LangFuse 和 SkyWalking；
3. **SkyWalking 官方的 AI 进展**：社区已经有 OpenAI、Spring AI 的插件原型，但成熟度很低，只支持最基础的调用耗时统计，远达不到 LangFuse 的完整程度，短期 1-2 年内很难追上专用工具的深度。

---

### 五、长期趋势：为什么 OTel 才是关键，而不是选 SkyWalking 还是 Jaeger

你预判 “两三年后 Agent 服务变多，可观测性会被重视” 是完全成立的，但演进方向不会是出现一个 “AI 版 SkyWalking” 一统天下，而是：

1. **OTel GenAI 语义标准会成为事实采集标准**：现在 OpenTelemetry 官方已经在推进 GenAI 语义公约，未来所有 LLM 框架、Agent 框架都会原生支持按这个标准埋点，不用各家 SDK 各自为政；
2. **后端分层专业化**：传统 APM 继续管基础设施，AI 专用工具继续管模型效果与成本，两者通过 OTel 标准天然打通，不会重复造轮子；
3. **SkyWalking 这类工具会做 AI 增强，但不会成为主力**：它们会增加 AI 专属的指标面板、链路识别，作为原有 APM 能力的补充，满足 “一站式看个大概” 的需求；但深度的 AI 调试、效果评估、成本优化，依然会由 LangFuse 这类专用工具承担。

---

### 技术探索层面的建议

如果你是做技术预研，优先级可以这么排：

1. 先搞懂 **OTel + GenAI 语义扩展** 的核心逻辑，这是未来跨工具、跨技术栈的通用标准，比纠结选哪个后端更有长期价值；
2. 动手搭一套最小原型：用 Spring AI 写个简单 RAG 服务，接入 LangFuse 做 AI 观测，同时接入 SkyWalking 做传统 APM，打通统一 TraceID，感受一下分层架构的实际效果；
3. SkyWalking 和 Jaeger 不用二选一，重点理解它们在 AI 体系里的定位 —— 只是基础设施层的一个组件，不是 AI 可观测的核心。

需要我帮你梳理一份最简的「Spring AI + LangFuse + SkyWalking」打通方案和核心步骤吗？

## 🧑 User

哦，看来我那个概念搞混了，也就是说无论是 SkyWalking 还是 Jaeger，它们都是传统的 Web 服务的那种分布式链路追踪工具，它俩都不直接原生支持那个不能直接接入那个 Agent 的服务的可观测性，然后 Agent 的服务的可观测性未来的标准其实是在往 OTel 的那个标准走，就是说最外层、最上层那个采集层都是 OE OTel 的那个 SDK 的协议。然后的话 Python 那边给出的一个方案是 LangFuse 的最成熟的一个东西，然后 LangFuse 是不是可以理解为一个一个库啊？就是 Python 的一个库一个包，然后 LangFuse 的原生是最先是的 Python 的那个库，然后可能它那边是不是也出了一个支持 Java 的那个库啊？就是 LangFuse Java SDK， 就类似于于这个，它能支持给 Java 用的，也就是说最终的那个整个链路是这样的，就是说最外层采用那个 Otel 的那个采集，然后导到那个 langfuse SDK， 可能是 Java 也可能是 Python， 这两个语言都有对应的 langfuse code，然后再把这个指标往后接。当然这两这个这个 SDK 是可以在是在那个 AI 的那个框架里作为埋点的，如果是你用 Python 的话，那可能是 langchain 那个框架，如果是 Java， 它可能是 spring AI 这个框架，它俩都有对应的那个 SDK 包，用那个 SDK 包做埋点，然后最后再接入到那个分布式链路的那个工具上，比如说是 Jaeger 还是 SkyWalking， 所以说 SkyWalking 和那个 Jaeger 都是最后的那个 Java 的后端，然后它们前面那一堆的那那些工具才是 Agent 服务的一个核心，是吗？所以说关键点不在于那个 Jaeger， 也不在于 SkyWalking， 而要去了解那个 OTEL 的协议和那个 LangFuse 那个 SDK， 是这个意思吗？

展开全部

## 🤖 Assistant

已完成思考

你的核心逻辑完全抓对了：**SkyWalking 和 Jaeger 都只是传统基础设施层的 APM 后端，不是 AI 可观测的核心；真正的核心是 AI 专用观测工具 + OTel 统一标准**。

但有几个关键的概念和数据流向需要掰正，不然容易把层级和顺序搞混，我帮你梳理清楚：

---

### 一、先纠正两个核心概念误区

#### 1. LangFuse 不是 “一个库 / SDK”，它是完整的 AI 可观测平台

LangFuse 和 SkyWalking 是**同层级**的产品：都是「SDK 采集端 + 后端服务 + 可视化 UI」的完整体系，不是单纯的 Python/Java 依赖包。

- 它有自己独立的服务端：负责存储 AI 全链路数据、做 Token 成本统计、Prompt 版本管理、Agent 决策树可视化、效果评估等核心分析；
- 它有多语言 SDK：Python 生态最成熟，Java、JavaScript、Go 都有官方 SDK，也原生适配 LangChain、LlamaIndex、Spring AI、LangChain4j 等主流 AI 框架；
- SDK 的作用是：在代码里埋点采集 AI 调用数据，**上报给 LangFuse 自己的服务端**，而不是上报给 SkyWalking / Jaeger。

#### 2. 数据流向不是「OTel → LangFuse SDK → SkyWalking」，是「采集层分流到多个后端」

你把顺序和从属关系搞反了。实际生产中有两种主流接入模式，都是**并行上报、用 TraceID 串联**，不是层层嵌套：

##### 模式一：原生 SDK 直连（最常用、功能最全）

这是中小团队快速落地的首选，完全不碰 OTel 也能用：

plaintext

```plaintext
AI 业务代码（Spring AI / LangChain4j）
    ↓ 调用集成
LangFuse 官方 SDK（Java/Python）
    ↓ 上报 AI 全量数据
LangFuse 服务端 → 做 AI 效果、成本、决策分析
```

同时并行存在传统 APM 链路：

plaintext

```plaintext
Java 业务服务
    ↓ 无侵入挂载
SkyWalking 原生 Agent
    ↓ 上报服务性能数据
SkyWalking 服务端 → 做接口耗时、错误率、JVM 监控
```

两条链路共用同一个 **TraceID**，排查问题时可以互相跳转：先在 SkyWalking 看到接口慢，再拿 TraceID 去 LangFuse 看是 LLM 推理慢、还是检索步骤出了问题。

##### 模式二：OTel 统一采集（标准化、解耦）

这是中大型公司、多语言栈团队的演进方向，也是你说的 “未来标准”：

plaintext

```plaintext
AI 业务代码
    ↓ 只埋一次点
OpenTelemetry SDK（带 GenAI 语义扩展）
    ↓ 统一 OTLP 协议输出
OTel Collector（做分流、采样、格式转换）
    ├─ 一路 → LangFuse 后端 → 负责 AI 深度分析
    └─ 另一路 → SkyWalking / Jaeger 后端 → 负责传统链路拓扑
```

这种模式的好处是：业务代码只做一次埋点，后端可以随意切换，不会被某一个工具绑定，符合云原生的标准化思路。

---

### 二、再回答你的核心判断：关键点确实不在 SkyWalking / Jaeger

完全正确。在 AI 可观测体系里：

- **SkyWalking / Jaeger 是配角**：只负责 “服务本身跑的稳不稳、快不快”，比如 Agent 接口响应时间、向量数据库查询耗时、服务错误率这些基础设施维度的指标。选哪个完全看公司现有技术栈，Java 为主就 SkyWalking，多语言云原生就 Jaeger，对 AI 核心观测能力没有任何影响。
- **真正的核心是两个东西**：
  1. **LangFuse 这类 AI 专用观测后端**：它承担了 AI 场景 90% 的核心价值 ——Token 成本核算、Prompt 调试、RAG 检索效果评估、Agent 决策路径追踪、用户反馈归因，这些是传统 APM 完全做不了的。
  2. **OTel GenAI 语义标准**：它定义了 “LLM 调用、RAG 检索、工具调用” 这些 AI 场景的数据格式规范，未来所有 AI 框架、观测工具都会向这个标准对齐，是避免厂商锁定、实现跨工具打通的底层基础。

---

### 三、补充一下 Java 侧的现状

你说的没错，Java 的 AI 生态整体比 Python 慢半拍，但 LangFuse 的支持已经完全可用：

- 有官方的 **langfuse-java** SDK，支持原生 Java 代码埋点；
- 官方适配了 **Spring AI** 和 **LangChain4j** 两大主流 Java AI 框架，基本可以做到低侵入接入；
- 也支持通过 OTel 采集后导入，和公司现有 SkyWalking 体系无缝打通。

---

### 最后总结一下你的技术探索方向

如果纯做技术预研，不用再纠结选 SkyWalking 还是 Jaeger，重点放在这三件事上性价比最高：

1. 搞懂 AI 可观测和传统 APM 的诉求差异，理解 “分层观测 + 统一 TraceID” 的架构思路；
2. 上手 LangFuse，跑通一个 RAG/Agent 服务的接入，感受它和 SkyWalking 的能力边界区别；
3. 了解 OTel GenAI 语义规范的核心设计，理解为什么它会成为未来的统一标准。

需要我给你一份最简的「Spring AI + LangFuse + SkyWalking」打通步骤清单吗？

## 🤖 Assistant

近 7 天免费额度已用完，预计明日 10:01 恢复。开通订阅畅享更多额度。
