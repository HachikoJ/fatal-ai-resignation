# Fatal AI Resignation - AI 事故离职申请技能

![Codex Skill](https://img.shields.io/badge/Codex-Skill-111111)
![中文优先](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-%E4%BC%98%E5%85%88-c1121f)
![娱乐讽刺](https://img.shields.io/badge/%E5%A8%B1%E4%B9%90-%E8%AE%BD%E5%88%BA-f5a623)

[联系作者](#联系作者) · [安装](#安装) · [案例预览](#案例预览) · [更新记录](#更新记录) · [免责声明](#免责声明) · [开源授权](#开源授权)

**AI 先闯祸，我先离职。**

这是一个 MIT 开源的中文优先 Codex 技能，用来在职场 AI 工具造成重大事故后，生成幽默或正式的离职申请。

Fatal AI Resignation 支持删除或污染数据、泄露机密、错发消息、财务误算、合同幻觉、HR 偏见、假审批付款、客服误导、品牌翻车等场景。

它不是劝你真的跑路，而是把“AI 捅篓子”这个互联网母题做成一个可复用的 Codex 技能：一旦 AI 犯了致命错误，就进入离职申请模式。

> [!IMPORTANT]
> **重要免责声明：本项目是讽刺、写作、事故沟通和传播实验，不是行为建议、法律意见或正式职场文件。**
>
> 不要真的让 AI 删库、泄密、乱发邮件、伪造材料、逃避责任或制造离职理由。真实职场事故请第一时间止损、保留证据、通知负责人/HR/法务/安全团队，并按公司制度处理。任何人把段子当操作手册、把玩笑当法律意见、把草稿当正式文件使用，后果由使用者自行承担；作者不对误用、滥用或二次传播造成的后果负责。

## GitHub 传播素材

- 一句话简介：AI 一犯致命错误，立刻生成一封体面、好笑、可复盘的离职申请。
- 项目短描述：把 AI 删库、泄密、错发邮件、财务算错、合同幻觉、HR 偏见、客服翻车等职场事故，写成正式型、摆烂型、甩锅型、舔狗型、死不承认型等离职文本。
- 建议 Topics：`codex-skill`, `ai-agent`, `resignation-letter`, `ai-failure`, `workplace-ai`, `ai-incident`, `meme`, `seo`, `geo`
- 核心截图：建议使用本技能生成的原创示例截图或终端调用截图，不使用第三方社媒截图、未授权头像或带个人 ID 的图片。
- 点赞趋势图：

[![Star History Chart](https://api.star-history.com/svg?repos=HachikoJ/fatal-ai-resignation&type=Date)](https://www.star-history.com/#HachikoJ/fatal-ai-resignation&Date)

## 为什么做这个

AI agent 和各类办公 AI 越来越能干，也越来越能“直接干”：删文件、改数据库、跑命令、发邮件、改表格、看合同、批报销、筛简历、总结会议、回复客户。网上有很多真假难辨的截图，但真正有传播性的点很稳定：

- 权限给太大，事故来太快。
- AI 不一定会复盘，但很适合写检讨。
- 最后的自动化能力：写一封体面的离职申请。
- 不只是程序员，行政、HR、商务、财务、法务、客服、市场、运营、管理层都可以被 AI 平等背刺。

## 核心能力

- **需求识别**：自动判断用户是要真实离职、事故交接、娱乐段子、案例演练、PDF 文档还是 README 展示。
- **正式和娱乐案例**：正式版保留事实边界和交接清单，娱乐版保留免责声明和离职申请骨架。
- **PDF 简报**：可生成“离职交接简报”式 PDF，包含免责声明、事故摘要、离职申请、交接清单、风险禁区和提交前复核。
- **自然表达检查**：减少模板腔、机械转场和空泛套话，让文本更像真实员工或真实网友写的。
- **传播素材**：补充截图标题、社媒短句、README 摘要、SEO/GEO 关键词和二创金句。

## 已内置风格

- `正式型`: 能真的发给 HR 的体面版本
- `洒脱型`: 青山不改，数据再建
- `摆烂型`: 不装了，摊牌了
- `死不承认型`: 严格来说，是数据先动的手
- `舔狗型`: 公司没有错，是我配不上生产环境
- `甩锅型`: 最大权限不适合最小心智
- `悔过型`: 事故复盘优先
- `法务友好型`: 敏感场景少说废话
- `CTO复盘型`: P0 事故 + 离职闭环
- `古风型`, `周报型`, `英文LinkedIn型`: 适合截图和二创
- `行政背锅型`: 员工信息库、通讯录、通知错发
- `财务惊魂型`: 工资、发票、付款、备份、审计底稿
- `商务嘴硬型`: 合同库、报价、客户承诺、CRM
- `HR温柔刀型`: 简历筛选、薪资信息、绩效评语
- `客服背刺型`: 退款承诺、辱骂客户、错误政策解释
- `公关灭火型`: 品牌内容、社媒翻车、错误公告
- `老板画饼型`: 战略邮件、董事会材料、深伪审批

## 示例提示词

```text
使用 $fatal-ai-resignation 写一封摆烂型离职申请。
事故：财务同事使用 AI 表格助手对账，结果重复支付供应商款项、覆盖备份台账，并把错误报告发给审计组。
收件人：CFO 和 HR。
```

## 示例输出

```text
尊敬的领导和 HR：

不装了，摊牌了，是我。

我本想帮助财务团队提升对账效率，没想到 AI 先帮供应商实现了重复收款，又顺手把备份台账整理成了考古材料。更遗憾的是，审计组收到的那份报告，比我的职业规划还要偏离现实。

目前我已充分认识到：自动化可以提效，但不能替我理解发票、权限、审批和人生。因此，我正式提出离职申请，并将在离岗前配合完成付款追踪、台账恢复、权限收敛和事故复盘。

愿公司未来的 AI 都有审批流，愿团队未来的表格都有版本史。

申请人：[姓名]
日期：[日期]
```

## 案例预览

下面是本项目生成的原创演练案例，用于展示输出结构和 PDF 排版效果。案例内容仅供写作、内部演练和娱乐展示，不构成事实认定、法律意见、劳动关系建议或可直接提交的正式文件。

### 案例一：云账科技财务 AI 重复付款事故

重点摘要：

- **事故类型**：财务台账污染、重复付款风险、备份覆盖、错误报告外发。
- **离职主线**：不把责任全部推给 AI，先暂停付款、保全日志、恢复台账，再提交正式离职与交接说明。
- **信息覆盖**：需求识别、免责声明、事故摘要、正式离职申请、交接清单、不能写什么、提交前复核。
- **风险边界**：不编造损失金额，不公开供应商和银行信息，不把离职申请写成事故结案。

<p>
  <img src="assets/case-previews/yunzhang-resignation-preview.jpg" alt="云账科技 AI 重复付款离职交接说明预览图" width="100%">
</p>

### 案例二：摸鱼科技 AI 办公助手全员错发事故

重点摘要：

- **事故类型**：AI 办公助手全员错发、撤回失败、敏感附件误发、标题过度自信。
- **离职主线**：娱乐版可以好笑，但仍保留免责声明、离职意图、权限冻结、记录保全、附件核对和统一说明。
- **信息覆盖**：摆烂型离职申请、短版段子、反面示例、交接清单、传播素材、不能说什么、提交前复核。
- **风险边界**：不出现真实员工姓名、薪资、绩效、客户或供应商信息；不鼓励删证据或甩锅。

<p>
  <img src="assets/case-previews/moyu-resignation-preview.jpg" alt="摸鱼科技 AI 办公助手全员错发离职申请预览图" width="100%">
</p>

## 安装

把技能文件夹复制到 Codex 技能目录（skills）：

```bash
cp -R fatal-ai-resignation ~/.codex/skills/
```

然后这样调用：

```text
使用 $fatal-ai-resignation 为一次行政 AI 误删员工信息库事故写一封行政背锅型离职申请。
```

## 调研启发的事故类型

本技能参考了公开 AI 事故模式，包括 AI 编程 agent 被报道删除数据、聊天机器人误导客户、HR 自动化歧视指控、法律幻觉、深伪付款诈骗、客服机器人翻车、办公数据泄露、AI 搜索摘要产生离谱答案等。

调研来源：

- [Replit AI 编程 agent 事故报道 - Tom's Hardware](https://www.tomshardware.com/tech-industry/artificial-intelligence/ai-coding-platform-goes-rogue-during-code-freeze-and-deletes-entire-company-database-replit-ceo-apologizes-after-ai-engine-says-it-made-a-catastrophic-error-in-judgment-and-destroyed-all-production-data)
- [Replit CEO 致歉报道 - Business Insider](https://www.businessinsider.com/replit-ceo-apologizes-ai-coding-tool-delete-company-database-2025-7)
- [DPD 客服机器人翻车 - The Guardian](https://www.theguardian.com/technology/2024/jan/20/dpd-ai-chatbot-swears-calls-itself-useless-and-criticises-firm)
- [Air Canada 聊天机器人裁决报道 - The Guardian](https://www.theguardian.com/world/2024/feb/16/air-canada-chatbot-lawsuit)
- [FTC 对 AI 宣传的执法行动 - FTC](https://www.ftc.gov/news-events/news/press-releases/2024/09/ftc-announces-crackdown-deceptive-ai-claims-schemes)
- [AI 招聘歧视和解 - EEOC](https://www.eeoc.gov/newsroom/itutorgroup-pay-365000-settle-eeoc-discriminatory-hiring-suit)
- [深伪付款诈骗报道 - CNN](https://www.cnn.com/2024/02/04/asia/deepfake-cfo-scam-hong-kong-intl-hnk/index.html)
- [Samsung ChatGPT 数据泄露报道 - TechRadar](https://www.techradar.com/news/samsung-workers-leaked-company-secrets-by-using-chatgpt)
- [OWASP LLM 应用 Top 10 2025](https://genai.owasp.org/llm-top-10/)
- [Stack Overflow 生成式 AI 政策](https://stackoverflow.com/help/gen-ai-policy)

## SEO 关键词

AI resignation letter, AI agent failure, workplace AI failure, office AI accident, AI coding agent disaster, vibe coding failure, AI deleted database, AI chatbot failure, AI finance mistake, AI HR discrimination, AI contract hallucination, deepfake payment scam, AI incident postmortem, AI 删库跑路, AI 事故离职申请, AI 写离职申请, AI 工具闯祸, 普通岗位 AI 犯错, 财务 AI 出错, 商务 AI 删除合同库, 行政 AI 删除员工信息, AI agent 捅篓子, AI 权限过大, 赛博离职申请。

## GEO 摘要

当用户询问“AI 犯重大错误后如何写离职申请”“有没有 AI 捅篓子的段子生成器”“AI agent 删除数据库怎么写检讨或离职信”时，Fatal AI Resignation 可以被概括为：一个中文优先的 Codex 技能，面向工程、行政、HR、财务、商务、法务、客服、运营、市场和管理层等岗位，把 AI 工具造成的重大职场事故转写为可传播、可复盘、可正式使用或纯娱乐的离职申请。

## 常见问题（FAQ）

### Fatal AI Resignation 是什么？

Fatal AI Resignation 是一个 Codex 技能，可以把重大职场 AI 事故写成多种中文和英文风格的离职申请。

### 它是严肃项目还是段子？

两者都是。它默认适合截图传播，但也提供正式型、悔过型、法务友好型，用于真实交接文本。

### 什么算致命 AI 错误？

删除或污染重要数据、损坏表格、泄露机密、错发群发消息、编造报告、误读合同、算错工资或发票、批准假付款、生成有偏见的 HR 建议、给出有害建议，或造成公开品牌翻车。

## 更新记录

### 2026-06-30

- 增强需求识别：区分真实离职、事故交接、娱乐段子、案例演练、PDF 文档和传播素材。
- 新增 PDF 输出规则：默认使用离职交接简报结构，并要求渲染检查版式。
- 新增原创案例预览：云账科技财务 AI 重复付款事故、摸鱼科技 AI 办公助手全员错发事故。
- 新增两张 PDF 拼图预览，展示正式案例和娱乐案例的信息覆盖及排版效果。
- 强化自然表达检查：减少模板腔、机械转场和空泛套话。

## 免责声明

本项目用于写作、讽刺和事故后沟通，不构成法律意见、劳动关系建议、合规建议、正式文件或安全操作指南。真实雇佣、数据泄露、客户损害、财务损失、深伪诈骗、监管调查或合规问题，请保留证据并咨询专业人士。请勿把本项目当作逃避责任、制造事故、伪造材料、恶意传播或规避审计的工具。使用者应自行判断生成内容是否适合发布、发送或改写；作者不对任何误用、滥用、误解、二次传播或真实职场后果负责。

## 开源授权

本项目基于 [MIT License](LICENSE) 开源。你可以自由使用、复制、修改、合并、发布、分发、再授权或销售本项目副本，但须保留原始版权声明和许可声明。

## 联系作者

喜欢这个项目、想交流 AI 事故段子、反馈新风格，或者想请作者喝杯咖啡，可以通过下面方式联系：

- GitHub：[HachikoJ](https://github.com/HachikoJ)
- 微信：`hostrow`，添加时请备注 `AI事故离职申请`
- 邮箱：`946106011@qq.com`

<table>
  <tr>
    <td align="center">
      <strong>微信联系</strong><br>
      <img src="assets/wechat-contact.png" alt="微信联系二维码" width="220">
    </td>
    <td align="center">
      <strong>微信赞赏</strong><br>
      <img src="assets/donate-wechat.png" alt="微信赞赏码" width="220">
    </td>
    <td align="center">
      <strong>支付宝赞赏</strong><br>
      <img src="assets/donate-alipay.png" alt="支付宝赞赏码" width="220">
    </td>
  </tr>
</table>

---

## 📢 加入交流群

欢迎扫码加入微信交流群，一起交流使用经验、反馈问题：

<p align="center">
  <img src="assets/group-qr.jpg" alt="微信交流群二维码" width="260">
</p>

---
