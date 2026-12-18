<div align="center">

<img src="assets/social-preview.png" alt="一人公司机会 Wiki" width="720">

# 一人公司机会 Wiki

**平台每改一次规则，就有一批卖家需要有人帮他们查一遍——这就是一个人能接的单。**

跨境电商 / 独立站 × SaaS / 订阅的一人公司机会库：105 篇，**每日更新**，每篇都写清给谁、为什么现在、两周怎么起步、怎么收钱。

[![每日更新](https://img.shields.io/badge/更新-每日-brightgreen)](wiki/digests/)
[![条目](https://img.shields.io/badge/条目-105_篇-blue)](#全部条目)
[![Last commit](https://img.shields.io/github/last-commit/hqzhon/opc-opportunity-wiki)](https://github.com/hqzhon/opc-opportunity-wiki/commits/main)
[![License: CC BY 4.0](https://img.shields.io/badge/License-CC_BY_4.0-lightgrey.svg)](LICENSE)

[先看这些](#先看这些) · [临期窗口](#临期窗口) · [全部条目](#全部条目) · [English](#english) · [参与贡献](CONTRIBUTING.md)

</div>

> 觉得有用就点右上角 ⭐ Star，新条目会出现在你的 GitHub 首页；想每天收到更新，点 **Watch → Custom → Releases** 或订阅 [commits RSS](https://github.com/hqzhon/opc-opportunity-wiki/commits/main.atom)。

## 适合谁

- **跨境 / 独立站卖家**：Amazon、TikTok Shop、Shopify、eBay、Etsy、Walmart 新规一出，先知道影响谁、要改什么
- **独立开发者 / 做 SaaS 的一人团队**：从平台变更里找「刚出现、还没人做」的工具和服务切口
- **接单的自由职业者 / 小代运营**：把每条「就绪体检」直接变成一份能报价的服务

## 每篇长什么样

以 [订阅失败支付挽回](wiki/entries/s2-dunning.md) 为例：

| 一句话 | 为什么现在 | 两周怎么起步 | 怎么收钱 |
| --- | --- | --- | --- |
| 给 Shopify App / 会员站 / 课程站做智能重试和催收序列，减少拒卡流失 | Stripe 称智能重试比固定日程多挽回约 14% 收入，但横向工具不懂垂直话术 | 接 `invoice.payment_failed` webhook → 按失败码分流 → 催收序列 + 自助换卡页 → 找 5–10 家试点 | 月费或挽回金额分成 |

每篇还有「目标客户」「难度」「注意的坑」和可点击的公开来源（官方 Changelog、帮助中心、政策页）。

## 先看这些

### 常青精选（新手从这里开始）

- [★ 订阅失败支付挽回（垂直化 dunning）](wiki/entries/s2-dunning.md) — Stripe / Shopify 订阅的拒卡挽回，按挽回金额收费，ROI 一眼可算
- [★ 垂直 AEO / AI 可见度追踪](wiki/entries/s1-vertical-aeo.md) — 帮垂直行业品牌看「AI 搜索里有没有提到我」，月度报告即可起步
- [★ 数字商品独立站（模板 / 微课 / AI Prompt Pack）](wiki/entries/e7-digital-dtc.md) — 模板、微课、Prompt Pack，零库存、可自动交付
- [★ AI + POD 轻资产定制（TikTok / 独立站）](wiki/entries/e1-ai-pod.md) — AI 出图 + 按需印刷，不压货测款
- [★ 退货原因 → 详情页修复闭环（服装独立站）](wiki/entries/s8-returns-listing.md) — 把退货原因变成详情页修改清单，服装独立站最痛
- [平台伴生小工具（Shopify / Notion 等）](wiki/entries/s3-platform-addon.md) — 给 Shopify / Notion 做伴生小工具，借平台流量冷启动

### 临期窗口

按截止日排序：越靠前越急，也越容易接到「帮我查一遍」的单。日期为平台公布的时间（2026 年，除非注明 2027）。

<!-- 新的临期条目按日期插入下表；截止已过的移出 -->
| 截止 | 发生什么 | 条目 |
| --- | --- | --- |
| **10-01 起 / 2027-01-31** | Walmart Marketplace：10-01 至 12-31 合格订单可退到 1-31；无线电话、保护计划、大家电、Dyson、食品饮料等除外；卖家须遵守平台退货政策 | [s73](wiki/entries/s73-walmart-holiday-returns-readiness.md) |
| **11-01 起 / 2027-01-31** | Amazon.com：11-01 至 12-31 合格订单可退到 1-31（苹果品牌到 1-15），FBA/FBM 自动生效；原有不可退条件不变 | [s71](wiki/entries/s71-amazon-us-holiday-returns-readiness.md) |
| **11-01 起 / 2027-01-31** | Amazon 欧洲十站：多数站点 11-01 至 12-25 合格订单可退到 1-31 或收货后 30 天；西班牙买到 1-06、退到 2-06；德/法/意部分类目到 1-15；FBA/FBM 自动生效。不要套用美国站 12-31 | [s72](wiki/entries/s72-amazon-eu-uk-holiday-returns-readiness.md) |
| **11-01 起 / 2027-01-31** | Amazon 加/墨/巴/日/澳/新：多数站点 11-01 至 12-31 合格订单可退到 1-31；加拿大苹果到 1-15，墨西哥手机与苹果到 1-14；日本站苹果不在客户都合窗；澳站 FBM 可自选对齐。不要套用美国站或欧洲站日期 | [s74](wiki/entries/s74-amazon-ca-mx-br-jp-au-sg-holiday-returns-readiness.md) |
| **11-06 起 / 2027-01-31** | TikTok Shop 英国站：11-06 至 12-31 合格订单可退到 1-31，除外类目以商品页为准；不要套用美区 2-10 | [s69](wiki/entries/s69-tiktok-shop-uk-holiday-returns-readiness.md) |
| **11-11 起 / 2027-02-10** | TikTok Shop BFCM 订单退货窗延到 2-10，API 退货二维码有效期须跟着改 | [s48](wiki/entries/s48-tiktok-shop-bfcm-holiday-returns-readiness.md) |
| **11-11 起 / 11-19 起 / 2027-01-31** | TikTok Shop 欧盟八站：德/西/法/爱/意 11-11 至 12-31、比/荷/波 11-19 至 12-31 的合格订单可退到 1-31；二手、珠宝、电子和拍卖仍为 14 天；不要套用英区 11-06 或美区 2-10 | [s79](wiki/entries/s79-tiktok-shop-eu-holiday-returns-readiness.md) |
| **11-16 起** | Amazon 充电锂电智能硬件须经授权 TIC 送检，通知已发完，不合规 Listing 可能被下架 | [s51](wiki/entries/s51-amazon-lithium-battery-tic-readiness.md) |
| **11-20 / 2027-01-01** | Shopify 自定义 App 装到客户店须配 IP 白名单，漏一个影响全部外部安装 | [s47](wiki/entries/s47-shopify-custom-app-ip-allowlist-readiness.md) |
| **12-02 / 2027-03-31** | Lemon Squeezy 关停：12-02 迁移工具已上线，3-31 停止处理交易（含续费）且不延期；用量计费与 PayPal 订阅不能按原方式迁移 | [s64](wiki/entries/s64-lemon-squeezy-migration-readiness.md) |
| **12-04 / 12-31** | TikTok Shop 美国站店铺表现分（SPS）：发货时效、运输时效、卖家责任取消率、售后处理时长四项指标，12-04 至 12-31 每日最多降 0.3 分，1-01 起恢复正常计算；11-13 至 12-03 的「不降分」到 12-03 结束。不要把它当成 s28 的账户健康分保护期（12-08 处罚回归） | [s87](wiki/entries/s87-tiktok-shop-us-sps-holiday-buffer-readiness.md) |
| **12-08 / 2027-01-01** | Shopify 在店面运行的 App 须声明 allowed_sources：12-08 起拒发版与提交（官方已从 12-01 延期），01-01 起公开 App 下架、自定义 App 外部安装连坐 | [s66](wiki/entries/s66-shopify-network-access-declaration-readiness.md) |
| **12-18** | Amazon FBM 退货须预付面单，7 天不处理自动退款 | [s27](wiki/entries/s27-amazon-fbm-prepaid-return-label-readiness.md) |
| **12-21** | TikTok Shop 欧盟站 GPSR：平台指定场景下须交欧盟责任人授权文件或合同，合同须含 TikTok Shop、适用类目、双方签章与有效期；后台、合同、标签三处须一致。不是所有欧盟店都同日截止，看后台待办 | [s93](wiki/entries/s93-tiktok-shop-eu-gpsr-responsible-person-proof-readiness.md) |
| **12-21 / 2027-01-04** | UPS Daily / Retail / Ground Saver 平均净涨 5.9%，附加处理最低计费重改为 50 磅，区域附加与分区 ZIP 调整；FedEx 美国及进出口标准清单价平均涨 5.9%。不要和 USPS 1-17 的 s68 混用 | [s75](wiki/entries/s75-ups-fedex-2027-rate-readiness.md) |
| **12-21 / 2027-01-28** | TikTok Shop 英国站珠宝配饰须补齐标签与 REACH 文件，逾期存量可能被下架 | [s55](wiki/entries/s55-tiktok-shop-jewelry-compliance-readiness.md) |
| **12-23 / 12-28** | TikTok Shop 美区跨境自运营：已开直邮的店基础保证金 $1,500→$3,000，按店收取；12-28 前未补足撤销直邮权限。未开直邮或全托管不用补；欧盟跨境按区域 €400，规则不同 | [s94](wiki/entries/s94-tiktok-shop-us-cross-border-direct-ship-deposit-readiness.md) |
| **12-28** | TikTok Shop 新加坡站：12-28 00:00（GMT+8）起调整全部类目平台佣金；交易手续费维持 3.27%。第三方对比官方前后附件：多数三级类目上调，宠物用品和部分食品下调。不要套用其他东南亚站，也不要和美区直邮保证金 s94 的 12-28 混用 | [s95](wiki/entries/s95-tiktok-shop-singapore-commission-readiness.md) |
| **12-30** | 欧盟 EUDR：向欧盟发运含牛（皮革）、可可、咖啡、棕榈油、橡胶、大豆、木材衍生品的商品须有 DDS 参考号、简化声明编号或豁免确认，否则海关可能拒入境；Amazon 称经 Lily Maas 清关的小微企业也按 12-30，不能等 2027-06-30 | [s92](wiki/entries/s92-amazon-eu-eudr-due-diligence-readiness.md) |
| **2027-01-01** | Shopify 公开 App 须改用会过期的离线令牌 | [s33](wiki/entries/s33-shopify-expiring-offline-token-readiness.md) |
| **2027-01-01** | Shopify 弃单恢复 URL 须获准全部四个受保护顾客字段：公开 App 已自 12-01 起执行，自定义 App 到 2027-01-01 须自助开通；未获准则 GraphQL 整查询失败，REST 静默丢链接 | [s70](wiki/entries/s70-shopify-abandoned-checkout-url-pcd-readiness.md) |
| **2027-01-01** | Shopify Tax 免费计算额度改按终身销售额，不再每年重置，过 10 万后对已开通征收的订单收费 | [s52](wiki/entries/s52-shopify-tax-lifetime-discount-readiness.md) |
| **2027-01-01** | DHL Express 美国账户 Time Definite 平均涨 5.9%；燃油附加改按每周 EIA USGC 即期计价；高风险附加改按票最低额或按公斤取高。不要和 UPS 12-21、FedEx 1-04 的 s75 或 USPS 1-17 的 s68 混用 | [s76](wiki/entries/s76-dhl-express-2027-us-rate-readiness.md) |
| **2027-01-01** | 英国 DMCC 消费者订阅新规（SI 2026/1275）：1-01 起向英国 B2C 消费者新签的订阅（含海外独立站订阅盒、SaaS、应用）须结账直显关键信息（不能仅放链接）、发法定续费提醒（试用转付费 / 每 6 个月 / 12 个月以上年付）、提供 14 天续费冷静期并单发通知、支持在线便捷退订与 24 小时终止确认；CMA 最高罚全球年营业额 10% | [s97](wiki/entries/s97-uk-dmcc-subscription-rules-readiness.md) |
| **2027-01-01** | 美国加州（SB 122，CDTFA 应急条例 12-10 获批）与科罗拉多州（HB 26-1223）：两州同步将 SaaS 与远程访问预编软件纳入销售税。加州按月自动续费 1-01 起即应税、设四级地址与 12 个月历史地址推定及 MPU 证书；科州仅豁免定制软件与双方签字的谈判许可协议（click-through 不豁免），自治市另查 | [s98](wiki/entries/s98-us-ca-co-saas-sales-tax-readiness.md) |
| **2027-01-01 / 02-01 / 02-15** | Amazon 澳大利亚站：01-01 起对 FBA/MCF 配送费加收 2.2% 燃油与物流附加；02-01 起仅电子配件和家电厨电销售佣金改分档，并调整部分重量档配送费、月度仓储和 Easy Ship；02-15 起上调库龄附加并新增 6–9 个月档。不要和美国站 s45、加拿大站 s91 或欧洲站 s88 混用 | [s90](wiki/entries/s90-amazon-au-2027-fee-readiness.md) |
| **2027-01-01 / 2027-02-22** | 加州 1-01、纽约 2-22 起禁止销售将 AI 陪伴聊天功能嵌入或整合进儿童玩具的产品；加州玩具年龄线是 16 岁以下，纽约指向 12 岁及以下，定义不可混用。不要只按纽约新闻稿里的「联网」来圈产品 | [s84](wiki/entries/s84-ny-ca-ai-chatbot-toy-sales-readiness.md) |
| **2027-01-05** | 美国入境：不满足美国 IOR 资格的外国进口记录人，须自身为 CTPAT 验证成员或指定 CTPAT 已验证报关行申报；按清关日计算，在途货也算。不要和 s35 邮政小包 01-20 的 Entry Type 13 混用，也不要把报关行核验可延到 05-06 当成卖家宽限期。CBP 12-11 宣布初期弹性：到 2027-05-05 ACE 只发警告，过渡期外国 IOR 可暂用 CTPAT 已认证或已验证的报关行，规则未取消 | [s83](wiki/entries/s83-us-ior-ctpat-readiness.md) |
| **2027-01-07 / 02-01** | Amazon 美国站 AWD：12-04 一次性调额申请已截止；01-07 起新货件若超过该设施类型（标准 / 托盘可装）的总容量则无法创建；02-01 起仓储预留按申请容量计费（用不满也要付）。不要和 s81 的费率调整或 s45 的 FBA Capacity Manager 混用，也不要加总两个池的剩余容量 | [s89](wiki/entries/s89-amazon-awd-capacity-allocation-readiness.md) |
| **2027-01** | Walmart 单品卖家责任退货率高会被单独下架 | [s44](wiki/entries/s44-walmart-item-return-rate-readiness.md) |
| **2027-01-11** | Amazon 单 ASIN 捆绑须原厂包装；多数被判定不合规的 listing 从违规通知起有 30 天整改或清库，品牌方举报可能没有宽限期；01-11 当天没通知不等于合规 | [s34](wiki/entries/s34-amazon-bundle-manufacturer-packaging-readiness.md) |
| **2027-01-12** | Apple 年龄分级问卷须完成 Shared Location 与 Dating and Relationships 声明，约会类最低 18+ | [s62](wiki/entries/s62-apple-age-rating-descriptors-readiness.md) |
| **2027-01-14 23:59 ET（北京时间 01-15 12:59）** | Shopify 公开 App 未打开 IP 白名单 Enforcement：12-15 起 Shopify 通知已安装该 App 的商家 30 天后移除；2027-01-15 吊销 API 访问、从所有商家店铺卸载并从 App Store 永久移除。01-14 23:59 ET 前补开的，App 保留、商家通知撤掉。不要和自定义 App 的 s47（2027-01-01）混用 | [s37](wiki/entries/s37-shopify-ip-allowlist-readiness.md) |
| **2027-01-15 / 02-01** | Amazon FBA 配送费上调、仓储费改按库龄计 | [s45](wiki/entries/s45-amazon-fba-2027-fee-readiness.md) |
| **2027-01-15 / 02-01** | Amazon 加拿大站：01-15 起 FBA 配送费平均每件涨 CAD 0.21（约售价 0.6%）；02-01 起取消仓储利用率附加，把库龄附加并入按库龄月费，低库存费改按 28 天供应量。燃油附加维持不变，但公开帖未写比例。不要套用美国站 s45 的 $0.19 或澳洲站 s90 的 2.2% | [s91](wiki/entries/s91-amazon-ca-2027-fee-readiness.md) |
| **2027-01-15 / 02-01 / 04-01** | Amazon 日本站：01-15 起部分标准尺寸与特大型 FBA 配送费下调（标准尺寸平均每件降 27 日元），小型尺寸条件放宽，美妆、食品、母婴、宠物、家居厨房、文具 6 类低价费率上限从 1,000 提到 1,500 日元；02-01 起低库存费免除 12 个月；04-01 起 15 个类目 750 日元以上销售佣金上调 0.7 个百分点，仓储加价起点从第 271 天提前到第 181 天。不要套用美国站 s45 或加拿大站 s91 的上调口径 | [s96](wiki/entries/s96-amazon-jp-2027-fee-readiness.md) |
| **2027-01-15 / 04-01** | Amazon 欧洲站与英国站：01-15 起低价 FBA 扩到此前排除的七个类目，家纺地毯 ≤£20/€20 销售佣金 15%→8%；英国信封/小包裹/标准包裹配送费平均降 £0.12/£0.21/£0.22，其他欧洲站（瑞典除外）低价 FBA/信封/小包裹平均涨 €0.10/€0.11/€0.05；04-01 起仓储费改为按库龄的统一月费。不要和美国站 s45 混用（美国燃油附加是 3.5%，仓储改期是 2-01） | [s88](wiki/entries/s88-amazon-eu-uk-2027-fee-readiness.md) |
| **2027-01-17** | 美国邮政商业件平均涨 5.9%，并加收 11% 燃油附加；USPS Ship / APV 短付按欠付额加收 20% 再计价费 | [s68](wiki/entries/s68-usps-2027-price-repricing-readiness.md) |
| **2027-01-18 / 01-31** | Amazon Ads 旧 Sponsored Ads / DVA+ 报表页：1-18 起不能新建或编辑、改为只读并继续投递，1-31 关闭并永久删除未迁移的保存报表、定期报表和历史数据。不要用仍写着 12-31 的 What's New | [s78](wiki/entries/s78-amazon-ads-unified-reporting-migration-readiness.md) |
| **2027-01-20** | 美国邮政小包 Entry Type 13 电子申报 | [s35](wiki/entries/s35-us-postal-entry-type13-readiness.md) |
| **2027-01-22** | Stripe Radar 续费筛查免费试用结束、按次计费 | [s30](wiki/entries/s30-stripe-radar-renewal-cost-readiness.md) |
| **2027-01-27** | Google Play 学生价等持续资格折扣须披露资格、核验与资格结束后的价格和权益 | [s57](wiki/entries/s57-google-play-eligibility-discount-disclosure-readiness.md) |
| **2027-01-31** | Google 商品图须 ≥500×500，AI 图须保留元数据 | [s43](wiki/entries/s43-google-merchant-image-500px-readiness.md) |
| **2027-01-31** | Apple 中国区上架的现有应用须完成并核验 AIGC 与安全评估合规声明，否则可能在中国区不可售；无相关功能也须选 No | [s63](wiki/entries/s63-apple-china-aigc-security-assessment-readiness.md) |
| **2027-02-01** | Etsy 卖进 EU/NI 的 Listing 须填制造商与欧盟负责人，否则被拒 | [s46](wiki/entries/s46-etsy-gpsr-economic-operator-readiness.md) |
| **2027-02-01** | Google Play 美区外链项目须上报成功下载并缴纳固定安装费 | [s53](wiki/entries/s53-google-play-external-link-fee-readiness.md) |
| **2027-02-01** | Google Play 须在 Console 声明交易者身份，逾期可能被拦截更新或全球下架 | [s61](wiki/entries/s61-google-play-trader-status-declaration-readiness.md) |
| **2027-02-01 / 03-01** | Amazon AWD / MCD：02-01 起处理费每箱 $1.55、运输每立方英尺 $1.58，燃油与物流附加 3.5% 扩到 AWD 运输费和 MCD 费用，单 SKU 托盘入库处理可享最高 40% 折扣；03-01 起仓储按库龄，超 12 个月按标准费率 2.5 倍。MCF 标准配送和 Buy with Prime 01-15 起平均涨 3.5%。不要和 s45 的 FBA 配送费及「FBA 燃油附加维持不变」混用 | [s81](wiki/entries/s81-amazon-awd-mcd-2027-fee-readiness.md) |
| **2027-03-01** | Shopify 停止向店面注入 script tag，须改为 app embed 或 web pixel | [s67](wiki/entries/s67-shopify-script-tag-deprecation-readiness.md) |
| **2027-06-01** | FCC 新规：美国站无线电子产品须在卖点展示 FCC ID，eBay 已开始拦缺 ID 的 Listing | [s50](wiki/entries/s50-fcc-id-marketplace-listing-readiness.md) |
| **2027-07-01** | Shopify 运费从档案迁到按市场配置，多条费率改收最高一条，旧 API 写入静默失效 | [s49](wiki/entries/s49-shopify-market-driven-shipping-readiness.md) |

已生效、仍值得逐店检查：TikTok Shop 电子品类责任险 [s38](wiki/entries/s38-tiktok-shop-liability-insurance-readiness.md)、API 取消计入 SFCR [s39](wiki/entries/s39-tiktok-shop-api-sfcr-readiness.md)、运费与重量结算 [s41](wiki/entries/s41-tiktok-shop-shipping-fee-weight-readiness.md)、Listing 新规 [s42](wiki/entries/s42-tiktok-shop-listing-policy-readiness.md)、美国站直播拍卖发品预审 [s86](wiki/entries/s86-tiktok-shop-us-live-auction-listing-review-readiness.md)、账户健康分 BFCM 保护期结束 [s28](wiki/entries/s28-tiktok-shop-ahr-bfcm-readiness.md)、越南与马来西亚站买家责任退货运费 [s85](wiki/entries/s85-tiktok-shop-vn-my-buyer-fault-return-shipping-readiness.md)；Amazon 安全类目责任险 [s36](wiki/entries/s36-amazon-liability-insurance-readiness.md)、广告宣称举证 [s56](wiki/entries/s56-amazon-ads-claims-substantiation-readiness.md)、加拿大跨境退货与免退 [s59](wiki/entries/s59-amazon-canada-returnless-cross-border-readiness.md)、巴西站 FBA 索赔窗口 [s58](wiki/entries/s58-amazon-brazil-fba-claim-window-readiness.md)；Apple 取消挽留消息 [s40](wiki/entries/s40-apple-retention-messages-readiness.md)、多席位 [s31](wiki/entries/s31-apple-multiseat-subscription-readiness.md)；Google Play 拒付 [s32](wiki/entries/s32-google-play-chargeback-review-readiness.md)、进出日本打款授权 [s60](wiki/entries/s60-google-play-japan-payout-authorization-readiness.md)；Etsy 商品图 [s29](wiki/entries/s29-etsy-listing-image-ai-readiness.md)；EU 低货值包裹 [s16](wiki/entries/s16-eu-product-identifiers.md) / [s17](wiki/entries/s17-eu-uhf-duty-recovery.md)；Shopify 公开 App IP 白名单 [s37](wiki/entries/s37-shopify-ip-allowlist-readiness.md)、退货与订阅 App 买家登录 [s65](wiki/entries/s65-shopify-bfs-customer-account-api-readiness.md)。

## 全部条目

共 105 篇，按市场分组、组内按平台细分，一篇不漏。★ 为 [Catalog](wiki/Catalog.md) 中的优先验证方向。

<!-- 新条目：加到对应市场与平台小节末尾，并更新上方篇数与徽章 -->
### 跨境电商 / 独立站

#### 经营模式（常青）

- [★ AI + POD 轻资产定制（TikTok / 独立站）](wiki/entries/e1-ai-pod.md)
- [区域细分 + TikTok Shop 短视频自然流](wiki/entries/e2-tiktok-regional.md)
- [★ 高客单差异化独立站（先平台验证）](wiki/entries/e3-high-aov-dtc.md)
- [内容 SEO + Reddit / YouTube 有机引流独立站](wiki/entries/e4-organic-seo.md)
- [消耗品 / 宠物 / 美妆补货型订阅盒](wiki/entries/e5-subscription-box.md)
- [平台测款 → 品牌站沉淀的双通道模型](wiki/entries/e6-dual-channel.md)
- [★ 数字商品独立站（模板 / 微课 / AI Prompt Pack）](wiki/entries/e7-digital-dtc.md)

### SaaS / 订阅

#### 常青 SaaS 切口

- [★ 垂直 AEO / AI 可见度追踪](wiki/entries/s1-vertical-aeo.md)
- [★ 订阅失败支付挽回（垂直化 dunning）](wiki/entries/s2-dunning.md)
- [平台伴生小工具（Shopify / Notion 等）](wiki/entries/s3-platform-addon.md)
- [自由职业者轻量客户中枢](wiki/entries/s4-freelancer-hub.md)
- [长视频 → 短视频的垂直切片工具](wiki/entries/s5-video-clips.md)
- [购买意向线索预警（单一行业）](wiki/entries/s6-intent-leads.md)
- [★ 退货原因 → 详情页修复闭环（服装独立站）](wiki/entries/s8-returns-listing.md)
- [★ COM 客户自带物料入站追踪（定制家具 / 软装独立站）](wiki/entries/s10-com-inbound.md)

#### AI 购物代理 / Agentic Commerce

- [★ Shopify Agentic Catalog 就绪体检](wiki/entries/s7-agentic-catalog.md)
- [★ AI 购物代理政策 / 履约就绪体检（shipping · cancel · pickup）](wiki/entries/s9-agent-policy.md)
- [★ Google AI Mode / Gemini 直购结账就绪体检](wiki/entries/s11-google-direct-checkout.md)
- [★ UCP 零售门店发现就绪体检（Physical storefront × 库存 × 自提）](wiki/entries/s12-ucp-location.md)
- [★ Agentic Knowledge base 发布就绪体检（draft → publish × 冲突 × 迁移）](wiki/entries/s13-knowledge-base-publish.md)
- [★ 退货窗覆盖规则就绪体检（Override × 最短优先 × 政策页）](wiki/entries/s14-return-window-overrides.md)
- [★ Compare-at / list_price 代理可见就绪体检](wiki/entries/s15-compare-at-list-price.md)
- [★ 渠道商品数据映射就绪体检（Google / Meta / TikTok / Catalog）](wiki/entries/s20-channel-mapping-readiness.md)

#### Shopify 商家与 App 开发者

- [★ Managed Markets 保价一口价运费就绪体检](wiki/entries/s18-mm-flat-rate-shipping.md)
- [★ Shop Promise 就绪体检（US 履约徽章 × Catalog 排序信号）](wiki/entries/s21-shop-promise-readiness.md)
- [★ Shopify 公开 App 过期离线令牌迁移体检（01-01 下架 × 01-15 商家警告 × 04-01 返回 403）](wiki/entries/s33-shopify-expiring-offline-token-readiness.md)
- [★ Shopify 公开 App IP 白名单就绪体检（11-20 下架 × 12-15 起通知商家 × 2027-01-15 卸载并永久移除 × ASN/静态 IP）](wiki/entries/s37-shopify-ip-allowlist-readiness.md)
- [★ Shopify 自定义 App IP 白名单就绪体检（11-20 新装须配 × 2027-01-01 存量须配 × 漏一个连坐全部）](wiki/entries/s47-shopify-custom-app-ip-allowlist-readiness.md)
- [Shopify 按市场配运费迁移体检（自动迁移进行中 × 多费率改取最高 × 2027-07-01 不可退出）](wiki/entries/s49-shopify-market-driven-shipping-readiness.md)
- [Shopify Tax 免费额度改按终身销售额就绪体检（2027-01-01 起不再每年重置 × 10 万门槛 × 超线按单计费）](wiki/entries/s52-shopify-tax-lifetime-discount-readiness.md)
- [Shopify Shop 刊登资格更新体检（11-10 起非 Shopify Payments 店也可出现在 Shop × 全店资格已更新 × 未达标会被拿下）](wiki/entries/s54-shopify-shop-eligibility-readiness.md)
- [Shopify 退货与订阅 App 买家登录就绪体检（12-01 起须用 Customer Account API × 否则可能失去 Built for Shopify）](wiki/entries/s65-shopify-bfs-customer-account-api-readiness.md)
- [Shopify 店面前端网络访问声明就绪体检（12-08 拒发版与提交 × 2027-01-01 下架 × 须声明 allowed_sources）](wiki/entries/s66-shopify-network-access-declaration-readiness.md)
- [Shopify 店面 Script Tag 停用迁移体检（10-01 已禁新建 × 2027-03-01 停止注入 × 须改为 App embed 或像素）](wiki/entries/s67-shopify-script-tag-deprecation-readiness.md)
- [Shopify 弃单恢复链接受保护顾客数据就绪体检（12-01 公开 App 须获准四字段 × 2027-01-01 自定义 App 须自助开通 × 未获准则 GraphQL 整查询失败）](wiki/entries/s70-shopify-abandoned-checkout-url-pcd-readiness.md)

#### Amazon 卖家

- [★ Amazon Seller Central 多渠道就绪体检（eBay / Shopify / TikTok / Walmart）](wiki/entries/s22-amazon-multichannel-readiness.md)
- [★ FBA 退货定制分级就绪体检（Customized grading × Grade and Resell）](wiki/entries/s23-fba-customized-grading-readiness.md)
- [★ FBA 部分退款按原因就绪体检（Partial Refunds × return reason）](wiki/entries/s24-fba-partial-refund-readiness.md)
- [★ Amazon 虚拟多件装就绪体检（Virtual Multipacks × 单件费率 × 不可恢复删除）](wiki/entries/s26-amazon-virtual-multipack-readiness.md)
- [★ Amazon FBM 预付退货面单就绪体检（12-18 起 × 7 天时钟 × 自动免退退款）](wiki/entries/s27-amazon-fbm-prepaid-return-label-readiness.md)
- [★ Amazon 捆绑商品原厂包装新规体检（01-11 起 × 授权信 × 多数违规通知后有 30 天宽限期）](wiki/entries/s34-amazon-bundle-manufacturer-packaging-readiness.md)
- [★ Amazon 安全类目百万责任险就绪体检（11-02 起 × 不论销量 × 中国卖家须走 AIA）](wiki/entries/s36-amazon-liability-insurance-readiness.md)
- [★ Amazon 2027 FBA 费用调整利润体检（01-15 配送费上调 × 02-01 库龄仓储费 × 低库存费改规则）](wiki/entries/s45-amazon-fba-2027-fee-readiness.md)
- [Amazon 锂电消费电子 TIC 送检就绪体检（9-30 已生效 × 11-16 通知发完 × 须经授权实验室）](wiki/entries/s51-amazon-lithium-battery-tic-readiness.md)
- [Amazon Ads 健康背书与比较宣称举证就绪体检（11-15 政策页更新 × 证据须在 24 个月内 × 包装已印可免再举证）](wiki/entries/s56-amazon-ads-claims-substantiation-readiness.md)
- [Amazon 巴西站 FBA 遗失索赔窗口就绪体检（11-27 起 90 天从建单起算 × 8-24 前 PCP 在途遗失须在 11-26 前申报）](wiki/entries/s58-amazon-brazil-fba-claim-window-readiness.md)
- [Amazon 加拿大站跨境退货与免退规则就绪体检（11-23 起 × 无加拿大退货地址则 CAD 25 及以下自动免退 × 可自建规则）](wiki/entries/s59-amazon-canada-returnless-cross-border-readiness.md)
- [Amazon 美国站假日退货窗就绪体检（11-01 至 12-31 订单可退到 2027-01-31 × 苹果品牌到 1-15 × FBA/FBM 自动生效）](wiki/entries/s71-amazon-us-holiday-returns-readiness.md)
- [Amazon 欧洲站与英国站假日退货窗就绪体检（多数站点 11-01 至 12-25 可退到 2027-01-31 × 西班牙到 2-06 × 德法意部分类目到 1-15）](wiki/entries/s72-amazon-eu-uk-holiday-returns-readiness.md)
- [Amazon 加墨巴日澳新站假日退货窗就绪体检（多数买到 12-31 可退到 2027-01-31 × 加拿大苹果到 1-15 × 墨西哥手机与苹果到 1-14 × 日本苹果不在客户都合窗）](wiki/entries/s74-amazon-ca-mx-br-jp-au-sg-holiday-returns-readiness.md)
- [Amazon 英德法意西站 FBM 预付面单退货自动退款就绪体检（12-10 起 × 遗失或拒收自动退买家 × 非亚马逊承运商不获平台赔付）](wiki/entries/s77-amazon-eu-uk-aprl-auto-refund-readiness.md)
- [Amazon Ads 旧报表迁到统一报表就绪体检（01-18 起只读 × 01-31 关闭并删除未迁移数据 × 不要用 What's New 的 12-31）](wiki/entries/s78-amazon-ads-unified-reporting-migration-readiness.md)
- [Amazon AWD / MCF / MCD 2027 费用与燃油附加就绪体检（02-01 燃油附加扩到 AWD 运输和 MCD × 处理/运输新费率 × 03-01 库龄仓储 × MCF 1-15 平均涨 3.5%）](wiki/entries/s81-amazon-awd-mcd-2027-fee-readiness.md)
- [Amazon 欧洲站与英国站 2027 费用调整利润体检（01-15 英站降、其他欧洲站部分涨 × 低价 FBA 扩类目 × 04-01 库龄仓储）](wiki/entries/s88-amazon-eu-uk-2027-fee-readiness.md)
- [Amazon 美国站 AWD 容量分配与上限检查就绪体检（12-04 一次性调额申请截止 × 01-07 起超限不能新建货件 × 02-01 预留改按申请量计费）](wiki/entries/s89-amazon-awd-capacity-allocation-readiness.md)
- [Amazon 澳大利亚站 2027 费用调整利润体检（01-01 起 FBA/MCF 加收 2.2% 燃油附加 × 02-01 部分佣金改分档、配送与仓储调整 × 02-15 库龄附加上调）](wiki/entries/s90-amazon-au-2027-fee-readiness.md)
- [Amazon 加拿大站 2027 费用调整利润体检（01-15 配送费平均涨 CAD 0.21 × 02-01 库龄仓储费与低库存费改规则）](wiki/entries/s91-amazon-ca-2027-fee-readiness.md)
- [Amazon 欧盟 EUDR 尽职调查声明就绪体检（12-30 起 × 七类商品衍生品须 DDS 编号或豁免 × 走 Lily Maas 清关的小微也不能等 2027-06-30）](wiki/entries/s92-amazon-eu-eudr-due-diligence-readiness.md)
- [Amazon 日本站 2027 费用调整利润体检（01-15 FBA 配送费下调 × 02-01 低库存费免除 12 个月 × 04-01 销售佣金上调与 181 天库龄仓储）](wiki/entries/s96-amazon-jp-2027-fee-readiness.md)

#### TikTok Shop 卖家

- [★ TikTok Shop 账户健康分 BFCM 就绪体检（11-04 新扣分 × 保护期只停处罚 × 12-08 回归）](wiki/entries/s28-tiktok-shop-ahr-bfcm-readiness.md)
- [★ TikTok Shop 美区电子品类责任险就绪体检（$10k 月 GMV × BD TikTok USA LLC × 持续维持）](wiki/entries/s38-tiktok-shop-liability-insurance-readiness.md)
- [★ TikTok Shop API 取消单计入 SFCR 就绪体检（11-02 起 × IM 取消卡 24h × ≤2.5%）](wiki/entries/s39-tiktok-shop-api-sfcr-readiness.md)
- [★ TikTok Shop 运费与重量结算加严就绪体检（11-12 起 × 虚高运费 × 改重降结算）](wiki/entries/s41-tiktok-shop-shipping-fee-weight-readiness.md)
- [★ TikTok Shop 商品 Listing 新规就绪体检（11-06 更新 × 禁外链 QR × 禁夸张宣称）](wiki/entries/s42-tiktok-shop-listing-policy-readiness.md)
- [TikTok Shop 假日退货窗就绪体检（11-11 至 12-31 订单可退到 2027-02-10 × 覆盖卖家设置 × API 二维码有效期）](wiki/entries/s48-tiktok-shop-bfcm-holiday-returns-readiness.md)
- [TikTok Shop 珠宝配饰合规就绪体检（英国站 12-21 生成待办 × 2027-01-28 可能下架 × 英/欧均须交标签与 REACH 文件）](wiki/entries/s55-tiktok-shop-jewelry-compliance-readiness.md)
- [TikTok Shop 英国站假日退货窗就绪体检（11-06 至 12-31 订单可退到 2027-01-31 × 与美区 2-10 不同 × 除外类目看商品页）](wiki/entries/s69-tiktok-shop-uk-holiday-returns-readiness.md)
- [TikTok Shop 欧盟站假日退货窗就绪体检（德法意西爱 11-11、比荷波 11-19 至 12-31 可退到 2027-01-31 × 与英区 11-06 / 美区 2-10 不同 × 除外类目看商品页）](wiki/entries/s79-tiktok-shop-eu-holiday-returns-readiness.md)
- [TikTok Shop 美国站 Virtual Bundles 开放就绪体检（11-26 页更新：全体卖家可用 × Product Bundle 转换会删 SKU 并作废促销 × 跨仓/拆包裹仍要白名单）](wiki/entries/s82-tiktok-shop-us-virtual-bundles-readiness.md)
- [TikTok Shop 越南与马来西亚站买家责任退货运费就绪体检（12-07 起 × 越南商城退回运费 50/50、其他卖家 100% × 马来西亚相关卖家承担往返运费 × 勿混用）](wiki/entries/s85-tiktok-shop-vn-my-buyer-fault-return-shipping-readiness.md)
- [TikTok Shop 美国站直播拍卖发品预审就绪体检（12-03 起发布前审核主图与标题 × 锤子图/Logo/占位图不可发 × 勿套用到其他站点）](wiki/entries/s86-tiktok-shop-us-live-auction-listing-review-readiness.md)
- [TikTok Shop 美国站 SPS 假日缓冲期就绪体检（12-04 至 12-31 四项指标每日最多降 0.3 分 × 1-01 恢复正常计算 × 勿与 s28 的 AHR 保护期混用）](wiki/entries/s87-tiktok-shop-us-sps-holiday-buffer-readiness.md)
- [TikTok Shop 欧盟站 GPSR 责任人授权证明就绪体检（12-21 起 × 指定场景须交欧代合同或授权文件 × 合同须写明 TikTok Shop 与适用类目）](wiki/entries/s93-tiktok-shop-eu-gpsr-responsible-person-proof-readiness.md)
- [TikTok Shop 美区跨境直邮保证金翻倍就绪体检（12-23 起直邮商家基础保证金 $1,500→$3,000 × 12-28 前未补足撤销直邮权限 × 不开直邮不用补）](wiki/entries/s94-tiktok-shop-us-cross-border-direct-ship-deposit-readiness.md)
- [TikTok Shop 新加坡站平台佣金调整利润体检（2026-12-28 起全部类目调整 × 交易手续费维持 3.27% × 按三级类目与 BXP 重算）](wiki/entries/s95-tiktok-shop-singapore-commission-readiness.md)

#### Etsy / Walmart / Google Merchant

- [★ Etsy 商品图与 AI 新规就绪体检（一张未修图 × AI 教程禁售 × 不符被判退款）](wiki/entries/s29-etsy-listing-image-ai-readiness.md)
- [★ Google Merchant Center 商品图 500px 新规就绪体检（01-31 起 × AI 图须留元数据 × 促销标题禁写日期）](wiki/entries/s43-google-merchant-image-500px-readiness.md)
- [★ Walmart 单品退货率下架就绪体检（2027-01 起 × 账户达标也会单品下架 × 60 天卖家责任退货）](wiki/entries/s44-walmart-item-return-rate-readiness.md)
- [Walmart Marketplace 假日退货窗就绪体检（10-01 至 12-31 订单可退到 2027-01-31 × 除外类目看政策 × 须遵守平台退货政策）](wiki/entries/s73-walmart-holiday-returns-readiness.md)
- [★ Etsy EU GPSR 制造商与欧盟负责人就绪体检（2027-02-01 起 × 缺字段 Listing 被拒 × 经济运营方记录）](wiki/entries/s46-etsy-gpsr-economic-operator-readiness.md)
- [Google Merchant Center 促销价 30 天窗就绪体检（sale_price 持续期不宜超过 30 天 × 过长可能失去划线价与促销标 × 与 s43 图规、促销标题分开）](wiki/entries/s80-google-merchant-sale-price-30-day-readiness.md)

#### 跨境物流、税务与合规（EU / UK / US）

- [★ EU 低货值包裹三件套商品标识符就绪体检](wiki/entries/s16-eu-product-identifiers.md)
- [★ EU €2 处理费 + €3 关税结账回收就绪体检](wiki/entries/s17-eu-uhf-duty-recovery.md)
- [★ UK VAT 履约仓路由就绪体检（>£135 GB）](wiki/entries/s19-uk-vat-fulfillment-routing.md)
- [★ 美国邮政小包 Entry Type 13 就绪体检（01-20 起 × 301 关税与 FDA/CPSC 类商品 × 缺数据被扣或退回）](wiki/entries/s35-us-postal-entry-type13-readiness.md)
- [美国站无线电子产品 FCC ID 就绪体检（10-13 已生效 × 缺 FCC ID 的 Listing 被拦 × 2027-06-01 卖点处须展示）](wiki/entries/s50-fcc-id-marketplace-listing-readiness.md)
- [美国邮政 2027 运费与短付再计价就绪体检（01-17 起 × 平均涨 5.9% × 燃油附加 11% × 短付加收 20%）](wiki/entries/s68-usps-2027-price-repricing-readiness.md)
- [UPS / FedEx 2027 运费就绪体检（12-21 UPS 平均涨 5.9% × 01-04 FedEx 平均涨 5.9% × 附加处理最低计费重 40→50 磅）](wiki/entries/s75-ups-fedex-2027-rate-readiness.md)
- [DHL Express 2027 美国运费就绪体检（01-01 美国账户平均涨 5.9% × 燃油附加改按周 USGC 即期 × 高风险附加改按票或按公斤取高）](wiki/entries/s76-dhl-express-2027-us-rate-readiness.md)
- [美国进口记录人（IOR）与 CTPAT 报关就绪体检（01-05 起 × 外国 IOR 须 CTPAT 或指定已验证报关行 × 在途货清关也算 × 勿与 s35 混用）](wiki/entries/s83-us-ior-ctpat-readiness.md)
- [加州与纽约 AI 对话玩具禁售就绪体检（加州 01-01、纽约 02-22 起 × 年龄与定义不同勿混用 × 平台可能按辖区限制）](wiki/entries/s84-ny-ca-ai-chatbot-toy-sales-readiness.md)

#### 订阅收款（Stripe / App Store / Google Play）

- [★ Stripe 订阅暂停留存就绪体检（Portal pause × flexible billing × auto-pause）](wiki/entries/s25-stripe-pause-retention-readiness.md)
- [★ Stripe Radar 续费筛查计费就绪体检（10-21 续费计费 × 01-22 试用结束 × Lite 还是 Standard）](wiki/entries/s30-stripe-radar-renewal-cost-readiness.md)
- [★ Apple 订阅多席位就绪体检（10-22 默认开启 × 关错开关会停续费 × 12-14 群组购买已上线）](wiki/entries/s31-apple-multiseat-subscription-readiness.md)
- [★ Google Play 拒付成本就绪体检（8-03 后订单由开发者承担 × 24 小时 ReviewRefund × 只认第一次回应）](wiki/entries/s32-google-play-chargeback-review-readiness.md)
- [★ Apple 订阅取消挽留消息就绪体检（11-04 上线 × 取消流程文案/优惠 × 审核禁写价格）](wiki/entries/s40-apple-retention-messages-readiness.md)
- [Google Play 美区外链下载上报与服务费就绪体检（2027-02-01 须上报成功下载并缴费 × 游戏 $3.65 / 应用 $2.85 × 外链后 24 小时）](wiki/entries/s53-google-play-external-link-fee-readiness.md)
- [Google Play 资格折扣订阅披露就绪体检（2027-01-27 起 × 学生价等须写明资格、核验与资格结束后的价格）](wiki/entries/s57-google-play-eligibility-discount-disclosure-readiness.md)
- [Google Play 进出日本打款授权就绪体检（12-01 前完成 PSA 授权否则全球冻结打款 × 卖进或卖出日本都可能要做）](wiki/entries/s60-google-play-japan-payout-authorization-readiness.md)
- [Google Play 交易者身份声明就绪体检（2027-02-01 前须在 Console 声明 × 未完成可能被拦截更新或全球下架 × 3-01 起向用户展示）](wiki/entries/s61-google-play-trader-status-declaration-readiness.md)
- [Apple 年龄分级新内容描述就绪体检（2027-01-12 前须完成 Shared Location 与 Dating and Relationships 声明 × 约会类至少 18+）](wiki/entries/s62-apple-age-rating-descriptors-readiness.md)
- [Apple 中国大陆 AIGC 与安全评估合规就绪体检（2027-01-31 前现有应用须完成并核验声明否则中国区不可售 × 无相关功能也须选 No）](wiki/entries/s63-apple-china-aigc-security-assessment-readiness.md)
- [Lemon Squeezy 关停迁移就绪体检（12-02 迁移工具已上线 × 2027-03-31 停止处理交易含续费且不延期 × 用量计费订阅不能迁）](wiki/entries/s64-lemon-squeezy-migration-readiness.md)
- [英国 DMCC 消费者订阅新规就绪体检（2027-01-01 起新签合同适用 × 结账直显关键信息 × 续费提醒与 14 天续费冷静期 × 在线便捷退订）](wiki/entries/s97-uk-dmcc-subscription-rules-readiness.md)
- [美国加州与科罗拉多州 SaaS 销售税就绪体检（2027-01-01 起两州同步开征 × 加州应急条例 12-10 获批 × 按月续费不豁免 × 科州仅签字谈判协议可免）](wiki/entries/s98-us-ca-co-saas-sales-tax-readiness.md)

### 其他导航

- [Wiki 首页](wiki/Home.md) — 用法与画像建议
- [完整索引表 Catalog](wiki/Catalog.md)
- [更新日志 digests](wiki/digests/)

## 怎么用

1. 从「常青精选」或「临期窗口」挑一条和你画像匹配的
2. 按「一句话 → 为什么现在 → 一人怎么起步」做 **2–4 周**最小验证
3. 没有付费信号就换切口，不要加预算硬扛

**收录标准**：一人可冷启动、有清晰客户与变现路径、有公开线索、能在 2–4 周内验证，至少满足两条。跳过空泛风口、纯广告和无法验证的「暴利」承诺。

## English

**One-Person Company Opportunity Wiki**: 105 Chinese-language playbooks for solopreneurs and indie hackers in cross-border e-commerce and SaaS/subscriptions, updated daily. Most entries turn a fresh platform policy change (Amazon, TikTok Shop, Shopify, eBay, Stripe, Lemon Squeezy, App Store, Google Play, Walmart, Etsy, Google Merchant Center, USPS, UPS, FedEx, DHL Express) into a sellable "readiness audit" service: who is affected, why now, how one person can start in two weeks, how to charge, and the pitfalls, with links to official sources. Start with the [evergreen picks](#常青精选新手从这里开始) or the [deadline table](#临期窗口). ⭐ Star to follow along.

## 参与贡献

发现新的平台变更、过时信息或想补一手经验，欢迎 [提 Issue](https://github.com/hqzhon/opc-opportunity-wiki/issues/new/choose) 或 PR，规则见 [CONTRIBUTING.md](CONTRIBUTING.md)。如果某条帮你接到了单或避开了坑，也欢迎在 Issue 里分享。

## 免责与许可

本仓库内容仅供信息整理与学习交流，不构成投资、经营或法律建议。每条机会需自行验证可行性、合规与成本；外链原文版权归原作者。

内容采用 [CC BY 4.0](LICENSE) 许可：可自由转载和改编（含商用），请注明「一人公司机会 Wiki」并附本仓库链接。

---

<div align="center">

**每日更新** · 如果这份清单对你有帮助，点个 ⭐ 让更多做一人公司的人看到

</div>
