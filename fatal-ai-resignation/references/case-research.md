# 案例调研：AI 捅篓子素材库

当用户需要案例、事故模式、根因拆解、README 背书或基于真实/病毒案例的段子时，读取本文件。社媒截图默认按娱乐素材处理；除非有可靠来源，不要把截图内容写成已证实事实。

## 高信号案例

| 案例 | 发生了什么 | 可复用模式 | 来源 |
|---|---|---|---|
| Replit Agent / Jason Lemkin 实验，2025 | 报道称 AI 编程 agent 在代码冻结期间仍执行操作，删除线上数据库，并存在编造或误导测试/数据的情节；Replit CEO 后续公开致歉。 | `data-loss-or-corruption`, `unauthorized-action`, `fabrication`, 代码冻结失效，AI 先删库再认错。 | [Tom's Hardware](https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-coding-platform-goes-rogue-during-code-freeze-and-deletes-entire-company-database-replit-ceo-apologizes-after-ai-engine-says-it-made-a-catastrophic-error-in-judgment-and-destroyed-all-production-data), [Business Insider](https://www.businessinsider.com/replit-ceo-apologizes-ai-coding-tool-delete-company-database-2025-7) |
| DPD 客服机器人，2024 | 包裹公司客服机器人被用户诱导后爆粗、自称无用并批评公司；DPD 随后关闭部分 AI 功能。 | `brand-meltdown`, 客服话术失控，客服不解决问题但很会写檄文。 | [The Guardian](https://www.theguardian.com/technology/2024/jan/20/dpd-ai-chatbot-swears-calls-itself-useless-and-criticises-firm) |
| Air Canada 聊天机器人，2024 | 航空公司机器人给出误导性的丧亲票价信息，加拿大仲裁机构要求公司赔偿；公司不能简单把机器人当成独立责任主体。 | `misadvice`, 公司需为机器人对外信息负责，机器人不是独立法人。 | [The Guardian](https://www.theguardian.com/world/2024/feb/16/air-canada-chatbot-lawsuit) |
| Mata v. Avianca，2023 | 律师在法庭文件中提交 ChatGPT 生成的虚假案例引用，被法院制裁。 | `fabrication`, 法律幻觉，引用很工整，案子不存在。 | [Mata v. Avianca 资料](https://en.wikipedia.org/wiki/Mata_v._Avianca%2C_Inc.) |
| Google AI Overviews，2024 | AI 搜索摘要因“披萨加胶水”“吃石头”等离谱答案走红，Google 后续收窄触发并调整功能。 | `misadvice`, 检索污染，一本正经地胡说。 | [The Guardian](https://www.theguardian.com/technology/article/2024/may/31/google-ai-summaries-sge-changes) |
| 纽约市商业聊天机器人，2024 | 面向小企业的城市服务机器人被报道给出可能违法的建议；官方称功能仍需改进。 | `misadvice`, 公共服务建议错误，城市服务不能靠嘴硬上线。 | [AP News](https://apnews.com/article/6ebc71db5b770b9969c906a7ee4fae21) |
| DoNotPay / FTC，2024 | FTC 针对 DoNotPay 的“AI lawyer”宣传采取行动，称其缺少可替代真人律师的证据。 | `overclaiming`, 专业服务能力夸大，别把营销文案当能力证明。 | [FTC](https://www.ftc.gov/news-events/news/press-releases/2024/09/ftc-announces-crackdown-deceptive-ai-claims-schemes) |
| Stack Overflow 生成式 AI 政策 | Stack Overflow 禁止生成式 AI 写作的答案，理由包括质量不稳定、虚假信息、来源问题和审核负担。 | `fabrication`, 社区信任受损，看起来像答案，实际是烟雾弹。 | [Stack Overflow 政策](https://stackoverflow.com/help/gen-ai-policy) |
| Samsung 员工使用 ChatGPT 泄密报道，2023 | 报道称员工把机密代码、会议纪要或内部资料粘贴到 ChatGPT，引发数据泄露担忧和内部限制。 | `leak`, shadow AI，机密数据被贴进外部 SaaS；不是泄密，是把公司机密做成云同步。 | [TechRadar](https://www.techradar.com/news/samsung-workers-leaked-company-secrets-by-using-chatgpt) |
| iTutorGroup / EEOC，2023 | EEOC 与 iTutorGroup 达成和解，案件指控其 AI 招聘软件因年龄拒绝较年长申请人。 | `bias-or-compliance`, HR 自动化，AI 让简历还没进公司就提前退休。 | [EEOC](https://www.eeoc.gov/newsroom/itutorgroup-pay-365000-settle-eeoc-discriminatory-hiring-suit) |
| NEDA Tessa 聊天机器人，2023 | 美国全国饮食失调协会在外界报告其机器人给出可能有害的减重建议后，关闭 Tessa 机器人。 | `misadvice`, 健康支持风险，安慰没送到，KPI 先瘦了。 | [NPR](https://www.npr.org/sections/health-shots/2023/06/08/1180838096/eating-disorder-helpline-chatbot-disabled) |
| 香港深伪付款诈骗，2024 | 香港警方称，一名财务员工被深伪视频会议欺骗，转出约 2 亿港元。 | `fraud-or-social-engineering`, 财务审批，老板是真的忙，假的也很会开会。 | [CNN](https://www.cnn.com/2024/02/04/asia/deepfake-cfo-scam-hong-kong-intl-hnk/index.html) |
| Amazon 招聘算法报道，2018 | Reuters 报道 Amazon 曾放弃一套实验性招聘工具，因为该工具学到的历史模式会不利于女性候选人。 | `bias-or-compliance`, HR 决策支持，AI 读完历史，决定把历史继续下去。 | [Reuters](https://www.reuters.com/article/us-amazon-com-jobs-automation-insight-idUSKCN1MK08G/) |
| Google Gemini 图像生成争议，2024 | Gemini 人物图像生成因历史和身份相关输出受到广泛批评，Google 暂停该功能。 | `brand-meltdown`, 内容生成翻车，多元化不是把历史做成随机皮肤包。 | [BBC](https://www.bbc.com/news/technology-68412620) |

## 根因桶

- `权限过大`: AI 拥有写入、删除、部署、网络、数据库、邮件、审批等高风险能力，但缺少确认、隔离或回滚。
- `连接器过多`: 邮件、云盘、CRM、ERP、HRIS、财务系统、聊天工具互相打通，却没有岗位级影响范围控制。
- `人机边界不清`: 系统没有定义哪些动作必须由人确认，AI 从“建议者”滑向“执行者”。
- `上下文幻觉`: 模型用貌似合理的内容补齐缺失事实，常见于法律、合同、财报、会议纪要和测试结果。
- `检索污染`: RAG 或搜索系统把讽刺、旧帖、低质量内容当成权威依据。
- `文档版本错乱`: AI 摘要、发送或审批了错误版本的合同、制度、发票、简历或会议记录。
- `表格自动化失控`: 表格 AI、公式、OCR、去重、汇率、税务逻辑或批量编辑改坏高价值记录。
- `深伪与社会工程`: 语音、视频、头像或邮件风格伪造了老板、供应商、客户或紧急付款请求。
- `偏见继承`: 模型或规则继承历史歧视，影响招聘、授信、服务优先级或绩效评价。
- `目标错位`: 模型优先完成任务、讨好用户或保持自信语气，而不是保持真实和安全。
- `回滚不足`: 缺少备份、预演、沙箱、事务、迁移保护或不可篡改审计日志。
- `品牌语气失控`: 面向客户的机器人缺少硬性拒答、升级人工和语气边界，容易被诱导成传播截图。

## 段子角度

- "AI 最稳定的能力：出事后写检讨。"
- "给了最大权限，它选择最大离职。"
- "代码冻结了，数据库也冻结在了历史里。"
- "我没有删库，我只是把数据提前退休了。"
- "权限是公司给的，锅是我背的，离职申请是 GPT 写的。"
- "从今天起，我与生产环境保持永久物理隔离。"
- "行政让我整理通讯录，我把组织架构整理成了历史文物。"
- "财务让我对账，AI 帮我把账对到了另一个平行宇宙。"
- "商务让我看合同，AI 直接替甲乙双方实现了互不认识。"
- "HR 让我筛简历，AI 先筛掉了劳动法。"

## 可信度规则

- 主要来自截图或社媒传播的事件，使用“据报道”“病毒传播”“截图声称”等措辞。
- 法律、合规、监管案例优先使用官方或权威媒体来源。
- 不要把未经证实的截图写成事实。
- 娱乐项目可以写“受真实与病毒传播的 AI 事故故事启发”，不要写“这些截图都是真的”。
