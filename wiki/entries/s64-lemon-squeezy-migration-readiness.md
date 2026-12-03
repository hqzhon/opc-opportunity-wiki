# Lemon Squeezy 关停迁移就绪体检（12-02 迁移工具已上线 × 2027-03-31 停止处理交易含续费且不延期 × 用量计费订阅不能迁）

| 字段 | 内容 |
| --- | --- |
| 市场 | SaaS / 订阅 |
| 适配 | 皆可 |
| 优先 | |
| 更新 | 2026-12-03 |

## 一句话

帮还在用 Lemon Squeezy 收款的独立开发者、数字商品和 SaaS 一人公司，在 **2027-03-31** 平台停止处理交易（**含订阅续费**，官方写明**不延期**）之前，对照已上线的 Migration Hub / Migration Toolkit，盘点能不能迁到 Stripe Managed Payments、哪些订阅和功能迁不过去（**用量计费与 PayPal 订阅不能按原方式迁移**）、结账链接 / webhook / 文件履约要改哪里；官方建议不晚于 **2027 年 1 月中**启动，以免走不完所说的 4–8 周流程。

## 为什么现在

- Lemon Squeezy 官方迁移指南与关停 FAQ（文档页标题即为 *Lemon Squeezy is winding down*）：平台正在关停，**所有现有店铺都必须在 2027-03-31 前迁到 Stripe Managed Payments 或其他服务商**。当天起停止处理交易，**包括订阅续费**；FAQ 写明 **不会延长** 这一截止日。现有店铺在此之前仍可照常收款，官方会发提醒。
- 官方关键日期：
  - **2026-11-16**：已停止接受新用户和新店铺注册（本条只面向已有店铺）；
  - **2026-12-02**：面向符合条件店铺的 Managed Payments 迁移工具在 [app.lemonsqueezy.com/migration](https://app.lemonsqueezy.com/migration) 上线；
  - **本轮复核（2026-12-03）**：官方关停 FAQ 已改口为 *Guided migration to Stripe Managed Payments is now available for eligible stores*，并指向 [Lemon Squeezy Migration Hub](https://app.lemonsqueezy.com/migration)；[Managed Payments 迁移 FAQ](https://docs.lemonsqueezy.com/migration/guide/faqs) 写明 *Migration tooling is available now*。总览页仍残留 “On December 2, 2026, we'll launch… We'll email you when it's ready” 以及 “Use the time before December 2” 的将来时措辞，**以 FAQ 与迁移指南的现在时为准**，不要再把它写成「还没上线、等邮件再动手」。
  - **2027 年 1 月中**：官方建议的最晚启动时点（端到端含顾客通知、换链和残留订阅清理，预计 **4–8 周**）；
  - **2027-03-31**：停止处理交易，无延期。
- 官方把工具分成两个界面：[迁移指南](https://docs.lemonsqueezy.com/migration/guide) 写明 **Migration Hub** 在 Lemon Squeezy 后台（设置页写从左侧栏选 Migration，点 Start migration → Copy to sandbox），**Lemon Squeezy Migration Toolkit** 装进 Stripe，用来准备账户、复制顾客记录和迁移订阅。流程是四步：**Set up**（创建或连接 Stripe 账户并领取 sandbox）→ **Test**（在 sandbox 核对产品、支付链接、结账与履约）→ **Go live**（把 sandbox 配置拷到 live、迁移顾客记录、把新购买切到 Stripe Managed Payments）→ **Migrate subscriptions**（在顾客通知期之后迁移符合条件的现有订阅）。
- 官方迁移 FAQ 对工具能力的表述：会创建带有产品与结账链接副本的 sandbox 供测试；自动在 Stripe 创建产品；自动迁移顾客并提供 Lemon Squeezy 与 Stripe ID 对照报告；在你核对订阅资格并完成产品对应后，自动触发订阅迁移；并自动通知顾客。历史订单**不会**迁移。顾客迁移与订阅迁移是分开的：FAQ 明确 *Does migrating customers also migrate their subscriptions? No.* 符合条件的有效订阅要在产品对应、资格审核和顾客通知期之后单独迁移；顾客迁移最多可能要 **72 小时**，Toolkit **不会**把 Lemon Squeezy 顾客匹配到已有 Stripe 记录，因此可能产生重复；叙利亚、Ascension Island 和 Tristan da Cunha 的顾客记录不会被复制。
- 启动订阅迁移前，须先把新销售切到 Managed Payments。FAQ 写明：开始订阅迁移后，Lemon Squeezy 会拦截创建新订单的 API 请求，**对 Lemon Squeezy 关闭新订单是永久性的**。14 天顾客通知按批次计算，分批迁移则每批都有自己的通知期。在把任何顾客迁进 live Stripe 账户之前，还可以从 Migration Hub 重启（会删除初始 sandbox 并新建一个，但不会删除 live Stripe 账户）；**一旦开始向 live 账户迁移顾客，就不能再重启**，因此连错账户要在这一步之前发现。
- 官方推荐目的地是 Stripe 的 Merchant of Record 方案 **Managed Payments**（数字商品：SaaS、软件、电子书、数字下载、自助课程等）。指南写明：须对照资格页核对企业所在地和产品类型；若所在地不受支持，或依赖 Managed Payments 目前没有的能力，则须在同一天前改迁其他服务商。Migration Hub **只对符合条件的店铺可见**；若所在地不受支持，后台不会出现该入口，需要改迁其他服务商，或在符合条件的地点成立实体后联系 Lemon Squeezy Support 申请工具权限。
- 对比页、关停 FAQ 与迁移 FAQ / 资格页点名的能力缺口（迁之前就要盘）：**PayPal 目前不支持**，现有 PayPal 订阅**不能迁移**，顾客须用受支持的支付方式重新订阅，并协调取消原订阅以免重复扣款；**用量计费（usage-based）订阅也不能迁移**，同样须让顾客在 Managed Payments 重新订阅并协调取消原订阅；没有支付方式的已取消订阅不能迁移；缺少或无效的顾客信息、未付余额、逾期、或正在核验 / 筛查中的订阅，要先处理完才能进入最终迁移批次。试用中、或被永久 100% 折扣完全覆盖的订阅，官方写明可以在没有支付方式的情况下迁移。**不包含**托管店铺、文件 / 许可证交付、联盟分销、邮件营销；结账改为 Stripe Checkout / Payment Links。印度发卡可能在迁到 Stripe 后的下一次续费需要重新授权或完成 3D Secure，官方要求事先打开付款失败邮件和 Stripe 托管确认链接。Cash App Pay 订阅可以迁到 Managed Payments，但**不能迁到其他服务商**。Lemon Squeezy 的结账链接、店铺 URL、嵌入结账、API 和 webhook **都不会自动跳转**。
- 另有一处不要和「不符合 Managed Payments」混用：买家可在中国或科索沃的订阅，官方允许改迁到 **普通 Stripe Billing（不是 Managed Payments）**；若在 Toolkit 里选择这一项，**商家自己成为 Merchant of Record**，并承担相应的税务、合规、争议和支付责任。可以选择退出该项，退出不会取消这些订阅，它们仍留在 Lemon Squeezy，除非另行处理。
- 产品迁移时还有几处格式变化：每个 Lemon Squeezy 的 product-and-variant 会变成独立的 Stripe 产品；描述会去掉 HTML，较长描述会被缩短到约 **490** 字符（官方现写 *about 490 characters*）；每个产品只迁前 8 张图；数字履约不会自动接上，须另接方案。Lemon Squeezy 与 Stripe 上对产品的后续修改**不会**自动同步。Managed Payments 要在每条 Payment Link 或 Checkout Session 上确认已启用（Dashboard 显示 Enabled，或 API 里 `managed_payments[enabled]` 为 `true`），**不会**自动套到该账户里的每一笔付款。
- 费用会变：FAQ 写 Lemon Squeezy 为每笔 5% + 50¢（另有部分附加费）；Managed Payments 标准价为每笔 3.5%，**另加** Stripe 支付处理费；从 Lemon Squeezy 迁过去的商户，在安装迁移工具后可获 **1.5%** 的 Managed Payments 优惠费率，截至 **2027-12-01**，**标准处理费仍要另计**，订阅还可能产生 Stripe Billing 费用。和 Lemon Squeezy 一样，Managed Payments 在覆盖范围内代算、代收、代缴间接税；若改迁**非** Merchant of Record 的服务商，税务合规责任会回到商家自己身上。
- 顾客侧也会变：至少提前 **14 天**收到迁移通知，并可在该窗口内选择退出；账单描述从 `LEMSQZY*` 店铺标识改为 `LINK.COM*` 加你的 statement descriptor；订阅和支付方式改到 Link（Stripe 面向消费者的平台）管理，而不再是 Lemon Squeezy Customer Portal；下载和许可证走你接好的履约方案。

与 `s25`（Stripe 订阅暂停）、`s30`（Radar 续费筛查计费）不同：本条只覆盖 **仍在 Lemon Squeezy 上收款、必须在 03-31 前迁走** 的店铺，不覆盖已经完全在 Stripe 上运行、与这次关停无关的订阅产品。

## 目标客户

正在用 Lemon Squeezy 卖 SaaS、软件、模板、电子书、课程或数字下载的独立开发者和一人公司，尤其是：结账里开了 PayPal、有用量计费订阅、用官方店铺或文件 / 许可证交付、有联盟链接，或 webhook / 邮件序列里还写死 Lemon Squeezy 链接的人。已经不用 Lemon Squeezy、或只在 Stripe 上收款的店铺不是本条首批。本条也不覆盖「新注册一个 Lemon Squeezy 店铺」——11-16 起已经不能新开店。后台看不到 Migration Hub 的店铺，要先按官方资格页判断是所在地不受支持，还是需要联系 Support，不能假定工具对所有旧店铺都可见。

## 一人怎么起步

两周 concierge（工具已上线，直接对照官方流程做盘点）：先发一份自查表（「你现在是否还在用 Lemon Squeezy 收款？后台能否看到 Migration Hub？有多少有效订阅，其中有多少是 PayPal / 用量计费 / Cash App Pay / 印度发卡？有没有用官方店铺、文件或许可证交付、联盟分销？结账链接、邮件序列、应用内购买和 webhook 分别写在哪里？企业注册地是否在 Managed Payments 支持范围？产品是不是官方所说的合格数字商品？是否已经把任何顾客迁进了某个 Stripe 账户？」）到独立开发者社群、数字商品群和 X。对报名的 5–10 家店铺：只根据对方导出或只读展示的后台信息，对照官方迁移指南、迁移 FAQ、资格页、对比页和 Stripe 资格页，列出「能否走 Managed Payments / 须改其他服务商」、迁不过去的订阅和功能（至少单独标出 PayPal 与用量计费）、新购买切走的时机（开始订阅迁移后不可再经 Lemon Squeezy 下新单）、以及链接与履约的替换清单。只出书面对照和分步核对表，不代登录、不代提交迁移、不代建法律实体、不代做税务登记，也不保证 Stripe 审核结果或订阅能否自动迁出。先收一次性体检费；若要对照 Migration Hub / Toolkit 的资格报告、产品对应或顾客对照表再复查，另报价。

## 难度

中（官方已确认工具上线，并把四步流程、通知期和迁不出的订阅类型写清楚了；真正费时的是盘清支付方式、用量计费与链接依赖，以及判断所在地 / 产品是否符合 Managed Payments 资格。PayPal、用量计费和自建履约是硬缺口，不能当成「点一下工具就结束」）

## 变现路径

一次性迁出体检（示意 $99–$299 / 店铺，按订阅量和集成复杂度分档）；对照 Migration Hub / Toolkit 的资格报告、产品对应和顾客对照表再复查，或陪跑顾客通知与换链清单（示意 $200–$500）；需要另接文件履约、许可证或联盟工具的，作为独立小改造单另报。不包含代提交迁移、代注册 Stripe 或 Atlas、代做税务登记，也不保证资格审核或订阅迁移结果。

## 注意的坑

不要写成「所有 Lemon Squeezy 商户都能一键迁到 Stripe」：官方要求对照 Managed Payments 资格页核对企业所在地、产品类型和客户国家，这三份名单不是同一份；不符合的须改其他服务商，且只有卡支付订阅才能迁到其他服务商；Hub 只对符合条件的店铺可见。不要把顾客迁移写成「订阅也一起过去了」——官方明确这两步是分开的，而且开始订阅迁移后会永久关闭 Lemon Squeezy 新订单。不要在已经向 live 账户迁移顾客之后还说「再重启一次就好」。不要漏掉用量计费：它和 PayPal 一样，现有订阅不能迁，必须让顾客重新订阅并协调取消原订阅，以免重复扣款。不要把「中国 / 科索沃买家改走普通 Stripe Billing」写成仍由 Stripe 当 Merchant of Record——官方写明这时商家自己承担责任。不要把 1.5% 优惠费率写成「全包价」——官方写明还要另计 Stripe 支付处理费，订阅还可能有 Billing 费用。不要默认保留 PayPal：官方建议现在就从 Lemon Squeezy 结账里拿掉 PayPal，以免继续新增迁不走的订阅。不要以为旧链接会自动跳转；也不要假定文件、许可证、店铺、联盟或历史订单会跟着过去。不要替顾客在 Stripe 后台编造或代改缺失的身份和地址信息，官方要求顾客在 Lemon Squeezy 的 My Orders 里自行更正。不要把「1 月中」写成平台强制日，那只是官方建议的最晚启动时点，硬截止仍是 03-31。不要把 Stripe Atlas 说成默认方案，官方只是提到「可能是一个选项」，并要求先咨询税务和法律顾问。不要只看总览页上尚未改口的将来时句子，判断工具是否上线应以关停 FAQ 和迁移指南为准。不要和已经在 Stripe 上的暂停挽留（s25）或 Radar 计费（s30）混成同一份交付。完成交易的收入在账户状态正常时会全额打款，但要提醒客户核对待打款账户，并在 03-31 失去后台访问前下载税务与订单记录（税务文件走原打款账户，如 Stripe Express、PayPal 或 Wise）。你不是律师或税务顾问，也不代表 Lemon Squeezy 或 Stripe；不代登录，不保证审核或迁移结果。价格只是示意，需自行验证。

## 来源线索

- [Lemon Squeezy 官方迁移指南：Lemon Squeezy is winding down（03-31 停止处理交易含续费且不延期；11-16 已停新注册；12-02 迁移工具上线；建议不晚于 1 月中启动；总览页仍有 12-02 前的将来时措辞）](https://docs.lemonsqueezy.com/migration)
- [Lemon Squeezy 官方关停 FAQ（已改口：符合条件店铺的引导式迁移现已可在 Migration Hub 开始；3-31 不延期；费率与税务；PayPal 不支持）](https://docs.lemonsqueezy.com/migration/faq)
- [Lemon Squeezy 官方迁移指南：迁到 Stripe Managed Payments（Migration Hub 与 Migration Toolkit 两个界面；Set up / Test / Go live / Migrate subscriptions 四步）](https://docs.lemonsqueezy.com/migration/guide)
- [Lemon Squeezy 官方 Managed Payments 迁移 FAQ（工具现已可用；顾客迁移与订阅迁移分开；72 小时与重复顾客；关闭新订单不可逆；14 天通知按批次计算）](https://docs.lemonsqueezy.com/migration/guide/faqs)
- [Lemon Squeezy 官方：Set up Stripe for your migration（后台左侧栏 Migration；Start migration → Copy to sandbox；装 Toolkit；迁错账户须在迁顾客前 Restart；历史订单不迁移）](https://docs.lemonsqueezy.com/migration/guide/setup)
- [Lemon Squeezy 官方：Resolving subscription eligibility（PayPal 与用量计费订阅不能迁；缺失信息须由顾客在 My Orders 自行更正；印度发卡续费可能要重新授权 / 3DS）](https://docs.lemonsqueezy.com/migration/guide/eligibility)
- [Lemon Squeezy 官方对比页：Comparing Lemon Squeezy and Stripe Managed Payments（店铺 / 履约 / 联盟 / 邮件营销缺口，支付方式与费率，顾客门户与账单描述变化）](https://docs.lemonsqueezy.com/migration/comparison)
- [Stripe 文档：Managed Payments eligibility（企业所在地、客户国家与合格数字商品类型，须按此页核对，不得自行推定）](https://docs.stripe.com/payments/managed-payments/eligibility)
- [Stripe 文档：Managed Payments 总览](https://docs.stripe.com/payments/managed-payments)
- 相关但独立：[s25 Stripe 订阅暂停留存就绪体检](s25-stripe-pause-retention-readiness.md)、[s30 Stripe Radar 续费筛查计费就绪体检](s30-stripe-radar-renewal-cost-readiness.md)
