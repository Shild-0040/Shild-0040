<a href="https://shild-0040.github.io/ShieldZZZ-github.io/"><img src="./field-notes.png" width="100%" alt="Shild-0040 · AI 产品与模型评测 · 个人作品集"></a>

我关注 **AI 产品和模型评测**，也写 Python、Java 和 Vue。做评测时，我更想知道一个指标在什么情况下会失效。

[个人作品集](https://shild-0040.github.io/ShieldZZZ-github.io/) · [评测手记](https://juejin.cn/post/7695725609003843647) · [全部仓库](https://github.com/Shild-0040?tab=repositories)

## 两个模型水平接近时，可以让 GPT-4 当裁判吗？

我对齐了 MT-Bench 的 **1,612 组**人工与 GPT-4 评审结果。总体一致率是 **71.28%**，但按模型胜率差分组后，差距悬殊时为 **81.23%**，水平接近时只有 **59.11%**。

更值得看的是那 463 组分歧：其中 338 组是一方判平、另一方判出胜负。设计评测流程时，我会先把「平局」的判断标准写清楚，再把水平接近的模型交给人工复核。

[切换统计口径看结果 →](https://shild-0040.github.io/ShieldZZZ-github.io/#judge) · [分析脚本](https://github.com/Shild-0040/llm-judge-agreement-check) · [留一法结果](https://github.com/Shild-0040/llm-judge-agreement-check/blob/main/loo_result.json)

## 工程实践

- **[农产品仓储管理系统](https://github.com/Shild-0040/agri-warehouse)**　从入库到损耗登记，追踪库存变化的数量、原因和操作人。`Spring Boot` `Vue 3` `MySQL`
- **[评论服务](https://github.com/Shild-0040/comment)**　跟着一条新增评论，从 HTTP 请求读到数据库写入。`Java` `MyBatis`
- **[JSON 校验](https://github.com/Shild-0040/JSON-Validator) / [区域截图](https://github.com/Shild-0040/Screenshot-Tool)**　两个解决日常重复操作的 Python 小工具。
