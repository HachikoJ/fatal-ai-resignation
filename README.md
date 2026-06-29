# Fatal AI Resignation - AI 事故离职申请技能

![Codex Skill](https://img.shields.io/badge/Codex-Skill-111111)
![中文优先](https://img.shields.io/badge/%E4%B8%AD%E6%96%87-%E4%BC%98%E5%85%88-c1121f)
![娱乐讽刺](https://img.shields.io/badge/%E5%A8%B1%E4%B9%90-%E8%AE%BD%E5%88%BA-f5a623)

[联系作者](#联系作者) · [安装](#安装) · [免责声明](#免责声明) · [开源授权](#开源授权)

**AI 先闯祸，我先离职。**

Fatal AI Resignation 是一个 MIT 开源的 Codex 技能，用于在职场 AI 工具造成重大事故后，生成幽默或正式的离职申请。它支持删除或污染数据、泄露机密、错发消息、财务误算、合同幻觉、HR 偏见、假审批付款、客服误导、品牌翻车等场景。

它不是劝你真的跑路，而是把“AI 捅篓子”这个互联网母题做成一个可复用的 Codex 技能：一旦 AI 犯了致命错误，就进入离职申请模式。

> [!IMPORTANT]
> **重要免责声明：本项目是讽刺、写作和传播实验，不是行为建议。**
>
> 不要真的让 AI 删库、泄密、乱发邮件、伪造材料、逃避责任或制造离职理由。真实事故请第一时间止损、保留证据、通知负责人/HR/法务/安全团队，并按公司制度处理。任何人把段子当操作手册、把玩笑当法律意见、把生成文本当真实证明使用，后果由使用者自行承担；作者不对误用、滥用或二次传播造成的后果负责。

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

## 免责声明

本项目用于写作、讽刺和事故后沟通，不构成法律意见、劳动关系建议、合规建议或安全操作指南。真实雇佣、数据泄露、客户损害、财务损失、深伪诈骗或合规问题，请保留证据并咨询专业人士。请勿把本项目当作逃避责任、制造事故、伪造材料、恶意传播或规避审计的工具。使用者应自行判断生成内容是否适合发布、发送或改写；作者不对任何误用、滥用、误解、二次传播或真实职场后果负责。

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
