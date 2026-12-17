# 美国进口记录人（IOR）与 CTPAT 报关就绪体检（01-05 起 × 外国 IOR 须 CTPAT 或指定已验证报关行 × 在途货清关也算 × 勿与 s35 混用）

| 字段 | 内容 |
| --- | --- |
| 市场 | SaaS / 订阅 |
| 适配 | 运营 |
| 优先 | |
| 更新 | 2026-12-17 |

## 一句话

帮把货物运进美国的跨境卖家（FBA / FBM 补货、独立站美仓、DDP 货代清关），在 **2027-01-05** 前向货代书面确认三件事：谁是进口记录人（Importer of Record, IOR）、它是否满足美国 IOR 三项测试、若不是则由哪家 **CTPAT 已验证**的持牌报关行申报——并核对照 CBP 名单。不合格的申报可能被拒，**在途货只要 01-05 当天或之后清关也算**。不要和 [s35](s35-us-postal-entry-type13-readiness.md) 的邮政小包 Entry Type 13（01-20）混成同一件事。

## 为什么现在

CBP 于 2026-11-06 发布临时最终规则（Interim Final Rule，91 FR 69977）《Heightened Requirements for Foreign Importers of Record》，**2027-01-05** 生效。不满足美国 IOR 资格的，视为外国 IOR：自身须是 CTPAT 验证成员（Tier 2 或 Tier 3）才能自行申报，否则必须指定一家经 CTPAT 验证的持牌报关行报关。已获 CTPAT 验证的外国 IOR 可以自行申报，也可以另行委托报关行。

Amazon 已在 Seller Central 官方论坛发文提醒卖家：先向货代要书面答复。美国 IOR 须同时满足三项——是美国公司、位于美国，以及由美国公民或绿卡持有人至少 51% 所有并控制，或在美国拥有重要不动产；**仅有美国地址不够**。规则按货物在美国**清关当日**计算，包含已经在途、但 01-05 当天或之后才清关的货。不符合要求的进口可能被拒。Amazon 写明：改货代或换报关行可能要几周，建议现在就查。

CBP 允许报关行申请把「核实客户是否为美国 IOR」的内部核验与记录保存义务延迟到 **2027-05-06**，这只针对报关行的核验手续，**并不把 01-05 的入境规则本身延后**；官方也写明，获准延期并不免除新的申报字段。不要把 5 月 6 日当成卖家的宽限期。

**2026-12-11 补充**：CBP 在同一主题页宣布对初期实施采取弹性安排，规则仍 **2027-01-05** 生效：

- **分阶段执行**：01-05 起 IOR 须申报自己是美国 IOR 还是外国 IOR；到 **2027-05-05** 为止，ACE 只发出警告信息，不拒收申报。
- **报关行临时豁免**：过渡期内，外国 IOR 可暂用 **CTPAT certified（已认证）或 CTPAT validated（已验证）** 的报关行进口；报关行须在 CBP 另行公布的截止日前提交 CTPAT 申请才有资格享受这项临时豁免，该截止日尚未公布。
- 这降低了 01-05 当天被直接拒收的风险，但**规则没有取消**，05-05 之后警告期结束。05-05（ACE 警告期结束）与 05-06（报关行核验与记录保存义务的延期终点）是两项不同安排，不要混写。

对一人公司来说，切口很具体：卖家通常不知道自己的 IOR 是谁（常常是货代），也分不清「持牌报关行」和「CTPAT 已验证报关行」。两周内可以按 Amazon 给的三个问题出一份书面核对清单，对照 CBP 名单，标出「已合规 / 须换报关行 / 须换货代 / 证据不足」。

## 目标客户

从中国或其他境外向美国补货的 Amazon FBA / FBM 卖家、把库存发到美仓或 3PL 的独立站卖家，以及使用 DDP 货代、但从未书面确认过 IOR 和报关行 CTPAT 状态的中小卖家。已经确认 IOR 是合格美国 IOR、并留存书面证明的店不是首要客户。只做邮政小包直邮、不走商业报关的卖家，应先看 [s35](s35-us-postal-entry-type13-readiness.md)，不要把两套规则套在同一批货上。

## 一人怎么起步

两周 concierge：先发一张公开自查表（「谁是你的 IOR？货代有没有书面证明它符合美国 IOR 三项测试？如果不是，报关行的注册名和 filer code 是什么？是否在 CBP 的 CTPAT 已验证报关行名单上？01-05 前后有没有在途货会在美国清关？」），发到 Seller Central 相关帖、r/FulfillmentByAmazon、跨境卖家社群和 X 换 waitlist。给 5–10 个报名卖家：按 Amazon 官方的三个问题起草给货代的书面问询；对照 CBP 的 CTPAT 已验证报关行名单核对回复；按「合格美国 IOR（有书面证明）/ 外国 IOR + CTPAT 报关行 / 证据不足或报关行未验证」分类，并标出 01-05 前必须改的航次。先收一次性核对费，再做「美国入境规则变更」月度提醒。

## 难度

中（主要是政策解读、向货代要书面证据和对照官方名单；无需写代码。IOR 资格的法律判断和报关本身必须留给持牌报关行，不能代做）

## 变现路径

一次性 IOR / 报关行就绪核对（示意 $99–$299 / 店）；按货代或航线帮卖家整理问询与证据包（示意加收）；之后做美国入境与关税规则变更月报订阅（示意 $49–$149 / 月）。可与持牌、且在 CBP 名单上的报关行做转介，但不要装成报关行。可与 [s35](s35-us-postal-entry-type13-readiness.md)（邮政小包 Entry Type 13）组成「美国入境合规」系列，但条目分开。

## 注意的坑

你不是报关行：不要代客申报、不要在报关单上勾选美国 IOR，也不要承诺「保证清关」。只出问询清单、证据核对和行动分类，由卖家和持牌报关行执行。

不要建议「注册一家美国 LLC、挂一个虚拟地址」来充美国 IOR——Amazon 写明仅有美国地址不够，三项测试要同时满足；CBP 还可能要求提供证明文件。也不要只听货代口头保证，Amazon 要求书面答复，并建议核对 CBP 名单。持牌报关行不等于 CTPAT 已验证报关行。

不要把报关行可申请的 **05-06** 核验延期当成卖家可以拖到五月再改安排；入境规则仍从 **01-05** 起算，在途货也算。不要和 [s35](s35-us-postal-entry-type13-readiness.md) 的 01-20 邮政 Entry Type 13 混用，也不要把公众意见征询期（可在 01-05 前就该临时最终规则提交意见）理解成规则会自动延期。Amazon 不背书特定货代或报关行。以 CBP 临时最终规则、CBP「Strengthening Customs Enforcement」说明页，以及 Seller Central 官方原文为准。

## 来源线索

- [Amazon Seller Forums: New US import rule starts January 5, 2027: Check your importer of record status](https://sellercentral.amazon.com/seller-forums/discussions/t/e9dc1aa7-436b-49f5-a3ba-5ba30687cf79)
- [Federal Register 2026-22735：Heightened Requirements for Foreign Importers of Record（临时最终规则，91 FR 69977）](https://www.federalregister.gov/documents/2026/11/06/2026-22735/heightened-requirements-for-foreign-importers-of-record)
- [CBP：宣布对外国进口记录人提出更高要求（新闻稿，2026-11-05）](https://www.cbp.gov/newsroom/national-media-release/cbp-announces-heightened-requirements-foreign-importers-record)
- [CBP：Strengthening Customs Enforcement（资格判定、申报字段与 FAQ）](https://www.cbp.gov/trade/strengthening-customs-enforcement)
- [CBP：Delayed Compliance（报关行核验延期至 2027-05-06，不免除申报字段）](https://www.cbp.gov/trade/strengthening-customs-enforcement/delayed-compliance)
- [CBP：Heightened Requirements for Foreign Importers of Record（2026-12-11 宣布初期实施弹性：ACE 到 2027-05-05 只发警告；过渡期可用 CTPAT certified 或 validated 报关行）](https://www.cbp.gov/trade/strengthening-customs-enforcement/heightened-requirements-foreign-importers-record)
- [CBP：Foreign IOR IFR Reference Guide](https://www.cbp.gov/document/guidance/foreign-importer-record-interim-final-rule-reference-guide)
