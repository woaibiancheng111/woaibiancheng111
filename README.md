# 你好，我是 Zhilin

我用 **Java 和 Python** 做后端和 AI 应用。这里放了三个可以从演示或实现文档看起的项目，以及我提交并已合并的开源改动。

## 代表项目

- **[Enterprise AI Agent](https://github.com/woaibiancheng111/Enterprise-AI-Agent)** · Java / Spring Boot\
  企业服务台。员工用自然语言查制度、请假和报销，写入前先预览，确认时重新校验权限。报销按规则逐级审批，向 OA、财务和消息端投递失败后可重试。\
  [免模型密钥演示](https://github.com/woaibiancheng111/Enterprise-AI-Agent#快速体验) · [确认流程](https://github.com/woaibiancheng111/Enterprise-AI-Agent/blob/main/docs/service-workflows.md) · [投递演练](https://github.com/woaibiancheng111/Enterprise-AI-Agent/blob/main/docs/delivery.md)

- **[GranuleDB](https://github.com/woaibiancheng111/granuledb)** · Python\
  单文件、零运行时依赖的时序数据库。用 Gorilla 编码压缩时间戳和数值，支持 PromQL 子集，遇到损坏的文件尾部仍能读取完整记录。\
  [快速上手](https://github.com/woaibiancheng111/granuledb#sixty-seconds) · [磁盘格式与恢复规则](https://github.com/woaibiancheng111/granuledb/blob/main/docs/FORMAT.md)

- **[ParcelTrace](https://github.com/woaibiancheng111/ParcelTrace)** · Python\
  物流对账演示。包裹没有揽收记录时，先补齐并核对承运批次，再判断是漏扫还是数据尚未同步。演示使用合成数据。\
  [对账台截图](https://github.com/woaibiancheng111/ParcelTrace/blob/main/docs/reconciliation.png) · [100 组传输扰动结果](https://github.com/woaibiancheng111/ParcelTrace/blob/main/docs/reconcile-sweep.json)

## 已合并的开源贡献

- **[ai-pose-gallery-zh](https://github.com/anhao/ai-pose-gallery-zh)** · TypeScript\
  为 Studio 加入[支持暂停和失败重试的批量生成](https://github.com/anhao/ai-pose-gallery-zh/pull/69)和 [GPT Image 画幅及分辨率选项](https://github.com/anhao/ai-pose-gallery-zh/pull/68)，修复了 [PixAI 缺少 API Key 时的任务恢复问题](https://github.com/anhao/ai-pose-gallery-zh/pull/67)。
- **[doocs/leetcode](https://github.com/doocs/leetcode)** · Java\
  为[天际线问题的中英文题解](https://github.com/doocs/leetcode/pull/6383)补上扫描线与最大堆实现，并用穷举和随机用例与暴力解法对照验证。

[项目索引](./PROJECTS.md)收录其他工具、产品原型和早期实验。也可以[按自建项目浏览仓库](https://github.com/woaibiancheng111?tab=repositories&type=source)。
