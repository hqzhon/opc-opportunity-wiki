# 美国加州与科罗拉多州 SaaS 销售税就绪体检（2027-01-01 起两州同步开征 × 加州应急条例 12-10 获批 × 按月续费不豁免 × 科州仅签字谈判协议可免）

| 字段 | 内容 |
| --- | --- |
| 市场 | SaaS / 订阅 |
| 适配 | 皆可 |
| 优先 | |
| 更新 | 2026-12-18 |

## 一句话

帮向美国客户销售订阅软件的 **SaaS、AI 应用与独立软件开发者**，在 **2027-01-01** 美国加州（SB 122）与科罗拉多州（HB 26-1223）同步将 SaaS 纳入销售与使用税征税范围前，逐项体检两州经济联结（Nexus）、新老合同与按月续费起征点、账单地址溯源、多地使用（MPU）证书与 Stripe Tax / Paddle / Avalara 税务编码配置，输出可直接交给财务与计费团队落地的切换清单。

## 为什么现在

- **加州历史性转向，应急细则刚刚定稿**：加州过去长期对纯电子交付和远程访问的 SaaS 免征销售税。2026-06-29 签署的 **SB 122**（Stats. 2026, Ch. 23）自 **2027-01-01** 起将「数字产品」（含通过实体介质、电子下载或**远程访问的预编软件、SaaS 与 AI 软件**）纳入应税有形动产范围；加州税务与费用管理局（CDTFA）配套应急条例（Regulations 1502.2、1600、1600.1、1600.2、1600.3 及修订条例 1502、1507、1699.6、1802）已于 **2026-12-10** 获加州行政法办公室（OAL）正式批准，自 **2027-01-01** 生效至 2029-01-02。
- **科罗拉多州同日开征，且豁免门槛极窄**：科罗拉多州 **HB 26-1223** 同样自 **2027-01-01** 起生效（州税务局 *Sales and Use Tax Topics: Computer Software* 已于 2026 年 11 月更新发布），无论软件通过光盘、下载、**互联网远程访问（SaaS）还是移动 App** 交付，原则上均须缴纳 2.9% 州销售税及州代征地方税，**自治市（Home-Rule Cities）还须另行核查**。
- **四处最容易踩雷的实操细节，改错或漏配直接产生补税与滞纳金**：
  1. **按月自动续费不享受老合同豁免（加州）**：CDTFA Reg. 1600 明确，2027-01-01 前签署并赋予立即、持续使用权的既有合同在合同期内继续免税（即便分期付款延续到 2027 年）；但**每次续约、延期或扩容都视为一笔新销售**——因此**按月自动续费（month-to-month）订阅从 2027-01-01 当天或之后的首次续费起立即应税**。
  2. **地址溯源与 12 个月历史记录规则（加州）**：非面对面交易按「账单地址 → 收货/交付地址 → 支付工具邮寄地址 → 通用邮寄地址」优先级判定加州归属；若买家只留了一个州外地址，但卖家系统在**过去 12 个月内**曾记录过该买家的加州地址，卖家必须取得免税证明，否则推定归属加州。
  3. **多地使用（MPU）证书与产品边界（加州）**：企业客户若跨州使用软件，可提交「单笔交易 MPU 证书」（卖家仍须代收加州份额）或「一揽子 MPU 证书」（仅限已在 CDTFA 注册的买家，由买家自报）；分摊须按用户数或设备数等合理方式，**按服务器所在地分摊不被认可**。此外 IaaS（数字基础设施）、电子书/音视频/游戏及单独列示的定制开发不属于应税数字产品；可选维护合同若打包更新与支持且价格不高于软件本体，按 **25% 应税 / 75% 免税** 处理；对单一买家的年数字产品销售额超 **$500 万** 时改由买家自报。
  4. **科州「谈判许可协议」豁免不认点击同意**：科州仅豁免「为特定用户定制的软件」或「受谈判许可协议（Negotiated License Agreement）约束的软件」——必须由双方授权代表在获取/使用前或同时**逐案议价并书面签署**（支持 DocuSign 等合规定子签名）；**click-through、browse-wrap、shrink-wrap、注册账号自动勾选一律不算**，绝大多数自助结账 SaaS 均需征税。

## 目标客户

- 在美国加州或科罗拉多州有付费用户、且年销售额接近或已触及两州经济联结门槛（加州 **$50 万**、科州 **$10 万**）或已在当地有远程员工/实体办公的 **B2B / B2C SaaS 与 AI 软件公司**（含中国出海 SaaS 团队）。
- 使用 **Stripe Billing / Stripe Tax、Chargebee、Recurly、Avalara、Anrok** 自行收款（非 MoR 代收）的独立软件团队与插件开发者——过去在税务后台往往把加州、科州 SaaS 编码设为「免税」，若不在 1 月 1 日前核对商品税码（Product Tax Code）与账单地址字段，就会出现漏征或误征。
- 面向中大型企业客户的软件商（需要提前向客户收集加州 MPU 证书，或核对科州企业大单是否满足双签谈判协议豁免条件）。

## 为什么是一人公司机会

- **距生效不足两周，大量中小 SaaS 还没改配置**：加州应急条例 12-10 才获 OAL 最终批准，很多出海与独立 SaaS 团队习惯了「加州 SaaS 免税」的旧常识，甚至不知道按月自动续费 1 月起就要征税，也不清楚自己是否已在加州或科州触发 Nexus。
- **典型「规则核对 + 计费后台巡检」轻交付**：不需要自己写报税软件，也不必冒充注册会计师出具法律意见；一人即可用标准化检查表帮团队把 **Nexus 测算 → 合同/续费类型拆分 → 产品税码核对（SaaS vs IaaS vs 定制开发 vs 维护包）→ 账单地址字段与 MPU 证书流程 → MoR（Paddle / FastSpring）与自征（Stripe Tax）成本对比** 跑一遍，1–2 天交付可执行切换包。
- **可无缝延伸到多州 SaaS 销售税与英国 DMCC（s97）打包**：接完加州与科州体检后，顺手帮客户梳理 2027 年其余高风险州（纽约、德州、华盛顿等）以及英国 2027-01-01 订阅合规，客单价与复购率明显高于单点服务。

## 一人怎么起步（两周验证）

1. **第 1–3 天：做一份《2027-01-01 加州 & 科州 SaaS 销售税切换自查清单》**。基于 CDTFA 12-10 获批条例（Regs. 1502.2 / 1600 / 1600.2）与科州 DOR 11 月指南，整理 1 页纸检查表，涵盖：两州 Nexus 门槛（加州 $50 万 / 科州 $10 万 + 实体/远程员工）、月付续费 vs 年付老合同切分表、Stripe Tax 商品税码核对步骤、加州 12 个月历史地址坑、科州 click-wrap 不豁免提醒，以及「自征 vs 切 MoR」测算表。
2. **第 4–7 天：用「30 分钟 Stripe 导出表免费预检」获客**。面向出海 SaaS 社群、Indie Hackers、r/SaaS、r/startups 和 X 发帖，提供「按州汇总过去 12 个月 CA / CO 收入 + 检查 Stripe Tax 税码与地址采集缺口」的免费 10 分钟预检钩子；重点触达 MRR $1 万–$20 万、用 Stripe 自收款且还没配税务顾问的团队。
3. **第 8–14 天：交付首批 3–5 单「48 小时两州 SaaS 税务就绪体检包」**。交付物包含：CA/CO Nexus 与应税合同拆分表、Stripe Tax / Chargebee 税码与账单地址整改清单、给加州企业客户的 MPU 证书收集邮件模板、给科州企业客户的合同签署合规提示，以及需要转交美国持牌 CPA 注册税号（CDTFA Seller's Permit / Certificate of Registration—Use Tax 与科州 SUTS）的资料包。

## 难度

中。两州法条与官方指南都已定稿且结构清晰，一个人靠数据表与计费后台核对即可做出高感知体检；边界必须写清——**只做产品税码、计费配置与运营就绪排查，不替代美国持牌 CPA 或税务律师出具正式税务意见或代报税**。难点在于区分混合型 AI/云产品的应税边界（SaaS vs IaaS vs 人工服务）以及科州自治市（Home-Rule Cities）的独立税率排查。

## 变现路径

- **单次两州就绪体检包**：$399–$899 / 公司（含过去 12 个月 CA/CO 收入与 Nexus 测算、月付/年付合同拆分、Stripe Tax / 计费后台配置核对、MPU 证书收集模板与 CPA 对接清单）。
- **计费后台配置落地 / 切 MoR 协助**：$900–$2,000 / 项目（帮团队补齐结账账单地址采集、按产品拆分 SaaS 与定制/维护税码，或评估并迁移至 Paddle 等 Merchant of Record）。
- **季度多州 SaaS 税务监控**：$199–$399 / 月（按月追踪各州经济联结接近度与税码异常，快触线前预警）。
- 上面价格只是示意，需自行验证。

## 主要风险与避坑

- **严守非持牌边界**：所有报告与页面须明确标注「运营与计费系统就绪体检，不构成法律或税务建议」，涉及税号注册、正式税性裁定与申报须交由美国持牌 CPA 或合规税务平台处理。
- **不要把加州与科州规则混用**：加州豁免 2027-01-01 前已签的固定期老合同但月付续费照征，且不征 IaaS 与音视频/电子书；科州不按老合同切，而是只豁免**定制软件**和**双方签字的逐案谈判许可协议**，自助点击同意的 SaaS 无论 B2B 还是 B2C 一律应税。
- **别漏掉科州自治市与 MoR 情况**：如果客户全量通过 Paddle / FastSpring / App Store 等 Merchant of Record 收款，销售税代收代缴义务通常在 MoR 方，不要乱卖不需要的自征配置；若是 Stripe 自收款，科州还需单独核对 Denver 等自治市规则。

## 来源线索

- [CDTFA：Emergency Regulations for the Application of Sales and Use Tax to Digital Products（2026-12-10 OAL 正式批准 Regs. 1502.2 / 1600 / 1600.1 / 1600.2 / 1600.3 等应急条例，2027-01-01 生效至 2029-01-02）](https://cdtfa.ca.gov/taxes-and-fees/digital-products-emergency.htm)
- [CDTFA Special Notice L-1049：Reminder—Sales and Use Tax Applies to Digital Products Beginning January 1, 2027（2026-11，官方汇总 SB 122 征税范围、IaaS/定制软件排除项与注册要求）](https://cdtfa.ca.gov/formspubs/L1049.pdf)
- [Colorado Department of Revenue：Sales and Use Tax Topics: Computer Software（2026-11 修订，详解 HB 26-1223 自 2027-01-01 起对下载/远程访问 SaaS/移动 App 征税，以及「谈判许可协议」须双签、不认 click-through 与自治市另查规则）](https://tax.colorado.gov/sites/default/files/2026-11/SUTT_Computer_Software_Nov_2026.pdf)
- [Deloitte Tax Alert：California adopts emergency regulations for sales and use tax on digital products（2026-12-16，逐条拆解 12-10 获批条例中的 AI 软件、可选维护 25%/75% 切分、90 天使用推定与 $500 万单一买家门槛）](https://www.deloitte.com/content/dam/assets-zone3/us/en/docs/services/tax/2026/us-multistate-tax-alert-california-proposes-emergency-regulations.pdf)
- [Alston & Bird：California and Colorado Expand Sales Tax to SaaS（2026-12-07，对比加州与科州 2027-01-01 新规、加州四级地址溯源与 12 个月历史地址推定、两种 MPU 证书及按月续费起征规则）](https://www.alston.com/en/insights/publications/2026/12/california-and-colorado-expand-sales-tax-to-saas)
- 相关但独立：[s52 Shopify Tax 终身免费额度改制就绪体检](s52-shopify-tax-lifetime-discount-readiness.md)、[s64 Lemon Squeezy 关停迁移就绪体检](s64-lemon-squeezy-migration-readiness.md)、[s97 英国 DMCC 消费者订阅新规就绪体检](s97-uk-dmcc-subscription-rules-readiness.md)
