# 你好，我是 gandofv 👋

**AI Agent 开发 · 后端工程**  
University of Leeds · MSc Advanced Computer Science

## [TestPilot Go](https://github.com/gandofv/testpilot-go) · Agent 驱动的综合测试平台

**Go · Agent Engineering · Automated Testing**

一站式测试管理与自动化平台，覆盖用例设计、任务执行、实时日志、质量报告与缺陷跟踪。

- **自主测试执行**：从 OpenAPI 或自然语言生成可审核用例，按依赖和优先级执行，支持 SSE / WebSocket 实时日志。
- **可靠性与故障诊断**：校验模型决策、拒绝循环依赖，结合历史和受控复测诊断故障，模型异常时降级至本地规则。
- **Agent Evaluation**：10 个分类场景 + 9 个隔离执行场景，评测分类准确率、误报漏报、调度及复测行为；接入 GitHub Actions 自动验证。执行评测使用模拟模型响应。

## [MarketLens](https://github.com/gandofv/MarketLens) · AI 金融研究 Agent

**Python · Tool Calling · Evidence Grounding**

面向股票和 ETF 的本地研究工作台，结合行情、基准和新闻生成可核查的异动调查与市场简报。

- **自主研究**：对齐交易时段、比较基准与相关标的，从多源新闻中筛选异动线索。
- **工具调用与上下文**：简报 Agent 按需读取区间回撤、上期表现、已有调查与研究笔记，使用本地 SQLite 保存研究记忆。
- **证据约束与降级**：校验引用、部分事实和归因措辞；模型不可用或输出异常时回退至规则与原始证据。

## [MiniGateway](https://github.com/gandofv/MiniGateway) · 高可靠性 LLM API 网关

**Python · API Gateway · Reliability Engineering**

面向小团队的轻量模型网关，统一模型调用、成员额度、使用记录与费用结算。

- **调用链路**：流式响应、模型选择、首字延迟统计与并发控制。
- **计量与风控**：Token 计量、预算预扣、幂等请求编号与异常对账，避免盲目重试及重复结算。
- **稳定性设计**：模型级故障隔离、恢复探测、健康巡检与加密备份，支持 Docker Compose 部署。

<details>
<summary>更多项目 · 后端、测试开发与算法</summary>

我有两段企业实习经历，做过业务自动化测试，也开发过团队共用的测试平台。

| 项目 | 可以试什么 |
| --- | --- |
| [DanmuReplay · 弹幕重连测试](https://github.com/gandofv/danmu-replay) | 在第 5 条弹幕显示后、客户端发出确认前断开 WebSocket，用 pytest 检查重连后的消息顺序，并验证开启去重后这条弹幕只显示一次。 |
| [测试管理平台](https://github.com/gandofv/test-management-platform-new) | 创建测试项目、分配任务，再跟踪进度。后端用 Spring Boot、MyBatis-Plus 和 MySQL，前端用 Vue 3 和 TypeScript。 |
| [FlowRecorder · 桌面流程录制器](https://github.com/gandofv/FlowRecorder) | 将桌面点击流程录成可编辑的脚本，回放时按按钮附近的图像定位。界面改版后，可以单独重录失效的步骤。 |
| [PairScope · 最近点对实验室](https://github.com/gandofv/pairscope) | 离分割线最近的两个点，彼此也最近吗？拖动点的位置，逐步观察分治算法比较了哪些点。下载后直接打开 `index.html` 就能试。 |

</details>
