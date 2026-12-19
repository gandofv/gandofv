# 你好，我是 gandofv 👋

**AI Agent 开发 · 后端工程**  
University of Leeds · MSc Advanced Computer Science

我在做能调用工具、核对信息来源的 AI Agent。我常问自己，Agent 给出一条线索时，用户能不能查到依据？一次模型调用中途断开时，系统能不能说清它执行到了哪一步、花了多少钱？

## [MarketLens](https://github.com/gandofv/MarketLens) · 市场研究 Agent

**一只股票突然大涨，值得先查什么？**

MarketLens 会先对齐行情时间，比较个股和市场基准的涨跌幅。发现异常时，它会追加对照标的，再从当时已经发布的新闻中筛选线索。打开「调查过程」，就能逐步核对数据和新闻原文。

- **模型能做什么** — 可选的 Ollama 本地模型只能从已有新闻标题中选出最多三条线索，每条都要对应有效的证据编号。
- **模型失效怎么办** — 模型不可用或返回无效编号时，系统回退到关键词筛选。报告保留原始出处，方便读者判断新闻与行情的关系。

## [MiniGateway](https://github.com/gandofv/MiniGateway) · 模型网关

为小团队搭建的轻量网关，把模型选择、用量统计和费用结算放在一起。

- **调用前** — 比较模型单价和近期首字延迟，按成员预算预留费用。
- **调用后** — 查看每次请求的 Token 用量和实际扣费。断线时，客户端先用原请求编号查询处理状态，避免盲目重发。

**常用工具**　Python · Java · Go · JavaScript · FastAPI · Spring Boot · SQLite · Docker

<details>
<summary>更多项目 · 后端、测试开发与算法</summary>

我有两段企业实习经历，做过业务自动化测试，也开发过团队共用的测试平台。

| 项目 | 可以试什么 |
| --- | --- |
| [DanmuReplay · 弹幕重连测试](https://github.com/gandofv/danmu-replay) | 在第 5 条弹幕显示后、客户端发出确认前断开 WebSocket，用 pytest 检查重连后的消息顺序，并验证开启去重后这条弹幕只显示一次。 |
| [TestPilot · 接口自动化平台](https://github.com/gandofv/testpilot-go) | 配置一组 HTTP 请求及预期响应，用 Go 测试引擎执行用例，从日志和报告中查看哪些响应未通过断言。 |
| [测试管理平台](https://github.com/gandofv/test-management-platform-new) | 创建测试项目、分配任务，再跟踪进度。后端用 Spring Boot、MyBatis-Plus 和 MySQL，前端用 Vue 3 和 TypeScript。 |
| [FlowRecorder · 桌面流程录制器](https://github.com/gandofv/FlowRecorder) | 将桌面点击流程录成可编辑的脚本，回放时按按钮附近的图像定位。界面改版后，可以单独重录失效的步骤。 |
| [PairScope · 最近点对实验室](https://github.com/gandofv/pairscope) | 离分割线最近的两个点，彼此也最近吗？拖动点的位置，逐步观察分治算法比较了哪些点。下载后直接打开 `index.html` 就能试。 |

</details>
