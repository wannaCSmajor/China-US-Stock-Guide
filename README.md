# 中国大陆用户美股投资指南：加密入金路线与成本实测

> 一份以**加密货币入金、资金中转和真实损耗**为重点的美股投资操作指南。核心目标是：用尽量低的综合成本，把人民币转换为美元资产，并建立可持续的入金、交易与出金路径。

**最后更新：2026-12-08**

本文主要整理个人操作经验、平台官方费率、客服书面回复及公开资料。不同平台的开户资格、费率和支持地区会变化，实际操作时以账户内显示和官方最新规则为准。

> **邀请链接说明：**本文部分链接是作者的邀请链接。通过链接注册，作者可能获得手续费返佣、现金奖励或会员奖励；具体优惠以注册页面最终显示为准。邀请链接不会替代你对平台资质、费用和风险的判断。

## 目录

- [一、先看结论：三条主要路线](#一先看结论三条主要路线)
- [二、共同起点：人民币 C2C 买入稳定币](#二共同起点人民币-c2c-买入稳定币)
- [三、欧元路线：Kraken / Neverless → iFAST → 嘉信](#三欧元路线kraken--neverless--ifast--嘉信)
- [四、美元路线：Pulsar / Elios → ACH → 嘉信](#四美元路线pulsar--elios--ach--嘉信)
- [五、直达路线：稳定币 → Backpack → 美股](#五直达路线稳定币--backpack--美股)
- [六、法币入金补充：港卡与银行路径](#六法币入金补充港卡与银行路径)
- [七、出金：怎样把美元资产变回人民币](#七出金怎样把美元资产变回人民币)
- [八、税务与风险提示](#八税务与风险提示)
- [九、官方费率与资料入口](#九官方费率与资料入口)

---

## 一、先看结论：三条主要路线

目前我主要围绕两个美股交易目的地展开：**Charles Schwab（嘉信）**和 **Backpack**。

- **嘉信**是传统美国券商，支持 W-8BEN、美元 ACH 等传统金融功能；美股线上股票交易通常为零佣金，但个别监管费用、产品费用仍可能适用；不支持直接用加密货币入金。适合希望使用传统券商账户、长期持有美股的人。
- **Backpack**可以直接接收 USDT/USDC，再在平台内换成美元交易美股，流程短、开户快；但证券账户的税务文件、资产持有结构和投资者保护安排，需要按其实际开户实体及协议理解。

### 三条路线怎么选

| 路线 | 资金路径 | 主要优势 | 主要成本 / 注意事项 |
|---|---|---|---|
| 欧元路线 | C2C → USDT/USDC → Kraken 或 Neverless → EUR → iFAST → 嘉信 | 选择多；可通过 SEPA 转账；适合没有美元 ACH 中转账户的人 | 兑换价差、SEPA 费用；嘉信接收 EUR 后兑换 USD 还有额外损耗 |
| 美元 ACH 路线 | C2C → USDC → Pulsar / Elios → ACH → 嘉信 | 避免先换 EUR；路径更短 | Pulsar 有比例费用；Elios 目前暂不能用中国护照新开户 |
| Backpack 直达路线 | C2C → USDT/USDC → Backpack → USD → Backpack Stocks | 步骤最少；稳定币直接进入交易平台 | 平台和证券业务结构与传统券商不同；美元与稳定币兑换仍要看实际报价 |

### 路线示意

```mermaid
flowchart TD
    A[人民币] --> B[交易所 C2C 买入 USDT / USDC]
    B --> C1[Kraken / Neverless]
    C1 --> D[EUR]
    D --> E[iFAST Global Bank]
    E --> F[Charles Schwab]
    B --> C2[Pulsar / Elios]
    C2 --> G[美元 ACH]
    G --> F
    B --> H[Backpack]
    H --> I[兑换 USD]
    I --> J[Backpack Stocks]
```

**先记住一个比较原则：**C2C 买入稳定币的折溢价，是所有加密路线共有的成本。比较 Kraken、Neverless、Pulsar、Elios 和 Backpack 时，应该先比较它们各自增加的兑换、转账和提现成本，不要把共同成本重复计算。

## 二、共同起点：人民币 C2C 买入稳定币

加密路线的共同起点，是在支持 C2C 的交易平台用人民币买入 USDT 或 USDC。常见平台包括 Binance、OKX 和 Gate。

### 邀请注册入口

| 平台 | 邀请链接 / 邀请码 | 邀请优惠 |
|---|---|---|
| Binance 币安 | [邀请链接 1](https://www.bsmkweb.net/referral/earn-together/refer2earn-usdc/claim?hl=zh-CN&ref=GRO_28502_TL1FU&utm_source=referral_entrance) · [邀请链接 2](https://www.bsmkweb.net/activity/referral-entry/CPA?ref=CPA_00TRP5GULR)  邀请码：`CPA_00TRP5GULR` | 以注册链接展示的活动为准 |
| OKX 欧易 | [邀请注册](https://www.toppvxhrkjs.net/join/KCVHSTY6)  邀请码：`KCVHSTY6` | 以注册链接展示的活动为准 |
| Gate | [主邀请入口](https://www.gate.com/zh/referral/earn-together/invite/VFHBAVBAUQ?ref=VFHBAVBAUQ&ref_type=103&utm_cmp=rXJBDjtJ&activity_id=1796127766833) · [备用入口 1](https://www.gatesites.cc/zh/referral/registry?ref=VFHBAVBAUQ&ref_type=103&page=superRebate) · [备用入口 2](https://www.gatesites.cc/zh/referral/registry?ref=VFHBAVBAUQ&ref_type=103&page=earnVoucher&utm_cmp=PEYEQdSb)  邀请码：`VFHBAVBAUQ` | 以注册链接展示的活动为准 |

通过以上邀请链接注册，作者可能获得手续费返佣。感谢支持，也欢迎先比较各平台的实际买币报价和手续费，再决定使用哪一家。

### USDT 和 USDC 怎么选？

USDT、USDC 都是美元稳定币，但**市场价格并不保证始终等于 1 美元**。C2C 报价会受到人民币汇率、市场供需、平台流动性及稳定币自身价格波动影响。

我观察到的 USDT 人民币溢价率通常在 **-0.7% 至 +1.2%** 区间内波动。这个范围是市场观察值，不是固定报价或未来保证。买入时应该比较当时实际成交价，而不是简单认为某一种稳定币永远更便宜。

建议把两个价格分开看：

1. **人民币买入成本**：你实际支付多少人民币买到 1 USDT / USDC。
2. **稳定币美元价格**：当时 1 USDT / USDC 相对于 1 USD 的市场价格。

只有把这两者结合，才能判断自己买到的是折价还是溢价。

### USDT 和 USDC 互换

如果交易所内有 USDT/USDC 现货交易对，可以优先查看订单簿，使用限价单挂在买一或卖一附近成交。不要只看“闪兑”按钮给出的结果：闪兑报价通常已经包含平台的报价价差。

稳定币交易对的手续费和价差仍要以当时交易对、账户等级和订单类型为准。**零手续费不等于零成本，成交价格本身也很重要。**

---

## 三、欧元路线：Kraken / Neverless → iFAST → 嘉信

欧元路线适合希望用欧洲金融机构作为中转，再把 EUR 汇入嘉信的人。核心平台是 Kraken Pro 和 Neverless，后续通过 SEPA 转入 iFAST Global Bank。

### 1. Kraken Pro：USDe 中转后换 EUR

**邀请注册链接：**[Kraken 邀请注册](https://invite.kraken.com/JDNW/crd5r67k)  
**邀请码：** dws943yf  
使用邀请链接注册，有机会获得 **5–200 美元随机奖励**，以活动页面实际规则为准。

操作思路：

1. 将 USDT 或 USDC 从原交易所提币到 Kraken Pro。
2. 在 Kraken Pro 中，先将 USDT/USDC 与 USDe 进行中转。
3. 再通过 USDe/EUR 交易对挂单兑换欧元。
4. 将 EUR 通过 SEPA 提现到 iFAST Global Bank。

我整理这条路线时关注的关键点，是 USDe 中转交易对的手续费优惠。按我记录的活动规则，USDT/USDC → USDe → EUR 这条中转路线在活动期内可以做到 **0 交易手续费**。普通稳定币与法币交易对的基础档费率为 **0.20%**，Maker 和 Taker 相同，具体见 [Kraken Pro 官方稳定币与外汇交易费率](https://www.kraken.com/pro/fees)。

Kraken 的 SEPA 提现费用按我查阅时的规则为 **€1**。

### 2. Neverless：兑换方便，主要成本是点差

**邀请注册链接：**[Neverless 邀请注册](https://neverless.com/referral?code=Hxow)

通过该链接注册，可享受 **2 年交易费优惠**，以注册页面和账户内显示为准。Neverless 的特点是操作简单，身份验证流程较短。

我查看 USDT / USDC 兑换 EUR 的实际报价时，记录到的价差大致如下：

| 兑换方向 | 观察到的价差 / 损耗 |
|---|---:|
| USDT → EUR | 约 0.28% |
| USDC → EUR | 约 0.10%–0.13% |
| SEPA 提现 | 免费 |

Neverless 客服还向我确认，账户里的美元余额实际以 **USDC** 的形式存在。Neverless 的交易费优惠不代表兑换没有成本，它主要通过报价价差获利。

### 3. Kraken 和 Neverless 怎么选？

按上述观察值，将 Kraken 的 €1 SEPA 固定费用与 Neverless 的兑换价差比较，可以得到一个简单的盈亏平衡点：

| 兑换币种 | Neverless 价差 | Kraken €1 固定费对应的平衡金额 | 超过该金额后 |
|---|---:|---:|---|
| USDT → EUR | 约 0.28% | 约 €357 | Kraken 通常更划算 |
| USDC → EUR | 约 0.10%–0.13% | 约 €770–€1,000 | Kraken 通常更划算 |

计算方式：固定费用 ÷ Neverless 价差。例如 €1 ÷ 0.28% ≈ €357。

这是按特定时点报价得到的比较，不是永远固定的阈值。实际下单时仍应把两边的最终可成交报价放在一起比较。

### 4. iFAST Global Bank：接收 EUR 的中转账户

**邀请注册链接：**[iFAST Global Bank 邀请申请](https://www.ifastgb.com/tellafriend/honghaiw3857)  
**推荐码：**`R6A138URZI`  
按邀请活动规则，累计存入 **£500** 可获得 **£5** 奖励，实际资格和到账条件以活动页面为准。

这里说的 iFAST，通常指 iFAST Corporation 旗下的英国持牌银行 **iFAST Global Bank**，而不是泛指集团旗下所有财富管理业务。

完成开户后，可以将 Kraken 或 Neverless 中的 EUR 通过 SEPA 汇入 iFAST。之后主要有两种用法：

**方案 A：iFAST 直接汇 EUR 到嘉信**

嘉信可通过其德国花旗银行收款路径接收 EUR，入账时再折算为 USD。我的三次中等金额转账记录中，EUR → USD 的折算损耗约为 **0.43%**。由于嘉信的兑换并非实时自动按你指定的汇率成交，实际到账时间和最终汇率会受到工作日及等待期间汇率变化影响。

**方案 B：iFAST → Wise → 嘉信**

也可以先通过 SEPA 将 EUR 免费转入 Wise，再在 Wise 内将 EUR 兑换为 USD，然后通过 ACH 入金嘉信。我记录到的 EUR → USD 即时兑换损耗约为 **0.46%**。

Wise 邀请链接：[注册 Wise](https://wise.com/invite/ahpn/mrbdv0m)

按我此前看到的邀请活动，累计完成每 **1,800 元人民币等值**的付款或跨币种汇款，可获得 **90 元人民币奖励**；企业账户可获得 **450 元人民币奖励**。这里特别提醒注册节点：我当时开着日本节点注册，拿到的是日元奖励，对我没什么用；后来联系客服想改成美元，对方只给我改成人民币，比较吃亏。因此，打开邀请链接前，建议先开启美国节点；如果你需要其他币种，就开启对应国家的节点，这样拿到的奖励币种才更符合自己的需求。

Wise 对加密货币相关资金来源有自己的接受政策，**不要直接把交易所或个人钱包的加密资产汇入 Wise**。

---

## 四、美元路线：Pulsar / Elios → ACH → 嘉信

相较于先将稳定币兑换成 EUR，再走 SEPA 和嘉信人工换汇，美元 ACH 路线少了一层欧元兑换。只要能获得可用的美国 ACH 账户信息，这条路通常更直接。

### 1. Pulsar Money：可向嘉信主动发起 ACH

**邀请注册链接：**[Pulsar Money 邀请注册](https://pulsar.money/i/JSXNT)

使用邀请链接注册，可**免费获得 1 个月 Pro 会员**。我选择的是英区账户，可以同时使用美元 ACH 和 SEPA；香港地区没有 SEPA，如果你也需要这两种转账功能，注册地区要留意。

Pulsar 的定位更接近带有美元账户和支付功能的金融科技产品。它可以主动向嘉信发起 ACH Credit，但通常不能像传统银行账户一样绑定嘉信 MoneyLink，让嘉信主动从 Pulsar 拉取资金。

#### Pulsar 费用

Pulsar 的官方费率页面于 **2026 年 12 月 2 日**前后调整。按我整理的费率表：

| 计划 | 月度额度 | 包含转账笔数 | 额度内费用 | 超出任一额度后的费用 |
|---|---:|---:|---:|---:|
| Free | $100 | 1 笔 | 0.15% | $1 + 0.35% |
| Pro | $1,000 | 5 笔 | 0.15% | $1 + 0.30% |
| Ultra | $50,000 | 20 笔 | 0.15% | $1 + 0.25% |

官方费率及套餐说明：[Pulsar Pricing & Fees](https://help.pulsar.money/en/articles/16752647-pricing-fees)

我曾用 $25 测试转账，额外扣费 $0.04，约为 0.15% 按美分取整。也就是说，**Pro 额度内并非真正免费**，还会产生 0.15% 的处理费；超过额度后则按更高的固定费用加比例费用计算。

Pulsar 还有 U 卡消费功能，可用于境外日常消费。具体返现、额度和卡片规则以 App 为准。

### 2. Elios：USDC 与 ACH 的费用结构

Elios 的核心余额以 USDC 计价。根据客服书面回复：

| 操作 | Elios 收费规则 |
|---|---|
| USDC 链上转入 | 不收兑换费或平台费；按 1 USDC = 1 USD 计入余额 |
| USDC 链上转出 | Elios 不收取转出平台费；发送链可能产生 Gas |
| ACH 入金 | 免费，最低金额 $5；低于 $5 可能导致资金损失 |
| ACH 出金 | Elios 一侧免费 |
| USDT 链上转入 | 到账后自动兑换为 USDC，网络费和兑换成本从到账金额扣除 |
| USDT 兑换报价 | App 入金前提供参考报价，最终汇率以实际到账时为准；报价允许最高 0.2% 的价格波动 |

Elios 建议 USDT 单次存入 **$50 或以上**，以降低网络费和兑换成本对小额转账的相对影响。若目标只是把资金转进美元账户，优先考虑 USDC：它不会在 Elios 内再次兑换，按 1:1 美元价值记账。

根据 Elios 官方客服回复，单次美元 ACH 出金需要 **大于 $10**。我建议每次 ACH 入金和出金都保持在 **$10 以上**，避免金额过小导致资金损失。

目前 Elios 又暂时不能用中国护照开户了，等可以重新开户了，我会第一时间通知大家。

### 3. 美元 ACH 路线怎么选？

| 对比 | Pulsar | Elios |
|---|---|---|
| ACH 入金 | 按套餐收费 | Elios 一侧免费，最低 $5 |
| ACH 出金 | 按套餐收费 | Elios 一侧免费 |
| USDC 入金 | 取决于支持的入金方式 | 1:1 入账，不收兑换费 |
| USDT 入金 | 按具体支持情况 | 自动换成 USDC，有网络和兑换成本 |
| 嘉信转账方式 | 主要由 Pulsar 主动 ACH 推送 | 以 Elios 提供的美元虚拟账户及 ACH 功能为准 |
| 当前开户可用性 | 按地区和证件 | 目前暂不能用中国护照新开户 |

如果能够开通 Elios，且实际 ACH 通道与嘉信账户双向匹配，Elios 的费用结构明显更适合低成本美元中转。Pulsar 的优势是已有较明确的账户和卡片功能，但需要把 0.15% 及超额费用纳入计算。

---

## 五、直达路线：稳定币 → Backpack → 美股

**邀请注册链接：**[Backpack 邀请注册](https://backpack.exchange/join/4nw4yy2w)

Backpack 将加密交易、稳定币和美股交易放在同一个平台内。对于已经持有 USDT/USDC 的用户，这条路线可以跳过 Kraken、Neverless、iFAST 和 Wise 等中间环节。

### 入金与交易步骤

1. 在 Binance、OKX 或 Gate 买入 USDT / USDC。
2. 在 Backpack 内查看充值页面支持的币种和网络。
3. 从原交易所提币到 Backpack，网络必须完全一致。
4. 在 Backpack 内将稳定币兑换为 USD。
5. 使用 USD 交易美股。

Backpack 官网目前宣传美股交易 **0 股票交易费、0 佣金、0 平台费**，并宣传 USDT 可零显性手续费兑换 USD。官方页面：[Backpack Markets](https://backpack.exchange/markets)。

我自己观察过，美东时间白天正盘交易期间，Backpack 支持碎股委托和交易，流动性也不错，报价基本能对接行情软件。虽然深度和流动性还是比嘉信差一些，但不像 Neverless 美股那样存在明显的大价差，正常正盘时段可以放心使用。夜盘流动性就不好说了，而且夜盘不能挂碎股单。因此建议优先在美东正盘时间交易，并尽量使用限价单。

### Backpack 的优点与需要理解的差异

| 项目 | Backpack |
|---|---|
| 稳定币入金 | 支持的 USDT / USDC 币种和网络以充值页面为准 |
| 换成 USD | 平台提供稳定币兑换美元功能，注意实际报价和价差 |
| 美股交易 | 官网当前宣传 0 佣金、0 平台交易费 |
| 开户速度 | 流程通常较传统国际券商简短 |
| 税务表格 | W-8BEN、1042-S 等具体支持情况，应按证券账户开户实体和税务文件确认 |
| 资金保护 | 不能直接按传统银行存款或嘉信证券账户的保护安排理解，应阅读 Backpack 证券账户协议和风险披露 |

Backpack 适合追求步骤少、稳定币直接入金的人；嘉信则更接近传统券商体系。两者不是简单的“谁手续费更低”，还要比较证券账户法律实体、资产托管方式、税务文件、投资者保护和出金能力。

---

## 六、法币入金补充：港卡与银行路径

如果已经有香港银行卡，传统银行转账也值得比较。它不依赖 C2C，也不必把稳定币兑换成 EUR。

### 1. 港币路线

#### 购汇渠道：兴业寰宇人生借记卡

一般银行购汇的汇率损耗通常在 **0.2% 及以上**。我更推荐兴业寰宇人生借记卡：它长期有相对于中间价 **5 折**的购汇优惠，人民币购汇港币或美元，损耗都可以做到约 **0.1%**，其中港币购汇更容易通过。这里的约 0.1% 是兴业寰宇的优惠，不是所有银行都能做到。

办理兴业寰宇人生借记卡时，第一张卡的开户行要慎重选择，因为不同地区、不同网点的跨境汇款审核松紧可能不同。按我目前收集到的信息，北京、苏州相对宽松，上海、云南偏严格，浙江大致居中；没有绝对规律，开户网点也可能有影响，而且政策会变化。

#### 港币路径

一种常见思路是：内地人民币通过跨境支付通或银行购汇汇入香港账户，再由港卡向嘉信的香港收款路径汇入港币，最后由嘉信折算成 USD。

- 1 万元人民币以下，可以考虑通过跨境支付通将人民币快速汇入支持该服务的香港银行卡，再兑换为港币；实际损耗约 **0.1%–0.2% 或以上**，取决于渠道和报价。
- 如果先在内地购汇港币再汇入香港，尽量选择有跨境汇款优惠的银行；例如内地中行汇往中银香港、工行汇往工银亚洲等同集团渠道，通常更容易减少中转费用，兴业寰宇也可以作为选择。
- 港币汇入嘉信后，人工换汇的观察损耗约 **0.16%**。如果前端使用兴业寰宇购汇，综合损耗约 **0.26%**。

### 2. 美元路线：恒生 Global Money+

恒生香港账户的 Global Money+ 可以用于多币种资金管理及跨境转账。美元可以从恒生 Global Money+ 发起 ACH 转入嘉信美国账户，优势是直接使用 USD，不必先兑换 EUR；若美元已经在恒生账户内，恒生这一段的转账成本可以很低，整体损耗主要取决于人民币兑换美元时的汇率。

**反向出金也有银行路径：**嘉信向恒生香港汇款时，通常使用恒生提供的 SWIFT / CHIPS 收款资料。它与恒生向嘉信发起的 ACH 不是同一个方向的清算服务，因此不能简单认为反向也免费。恒生收到美元后，还可以根据账户资格和当时可用服务，继续汇入内地同名账户。这样就不必把“肉身带现金回内地”当作唯一选择。

香港金管局的跨境支付通参与机构和服务说明：[HKMA Payment Connect](https://www.hkma.gov.hk/chi/smart-consumers/payment-connect/)。

---

## 七、出金：怎样把美元资产变回人民币

入金只是一半，长期投资还要考虑退出成本。比较出金路线时，应该把券商卖出股票后的美元余额、稳定币兑换成本、银行转账费用、外汇损耗和境内收款限制一起计算。

### 1. 嘉信出金：USD → Wise → 人民币，或 USD → 恒生香港

一种操作方式是卖出美股，待资金可用后通过 ACH 转到 Wise，再由 Wise 汇成人民币到境内支持的收款渠道。

另一种思路是从嘉信直接向恒生香港美元账户发起国际电汇。恒生提供 SWIFT / CHIPS 收款信息；这条路径不需要把美元先换成 EUR，但汇出行、中间行和收款行的费用需要分别确认。恒生收到美元后，再根据账户资格和当时可用服务转入内地同名账户。

我在 Wise App 看到过以下报价：

| 汇款方向 | 汇款金额 | 手续费 | 费用占比 |
|---|---:|---:|---:|
| USD → CNY | $1,000 | $13.53 | 1.353% |
| USD → CNY | $7,500 | $72.71 | 0.969% |
| EUR → CNY | €1,000 | €13.20 | 1.320% |
| EUR → CNY | €7,000 | €72.60 | 1.037% |

这些是 App 某一时点的实际报价，汇款费用会随金额、汇率和支付方式变化。通常金额越小，固定费用占比越高。

### 2. Backpack 出金：USD → USDT/USDC → 其他通道

Backpack 的思路与入金相反：

1. 卖出股票，取得可用 USD。
2. 在平台内将 USD 兑换为 USDT 或 USDC。
3. 将稳定币提币到 Kraken / Neverless 等支持的平台。
4. 兑换 EUR，通过 SEPA 转入 iFAST，再选择后续回国渠道。

这条路线可以绕开 Backpack 的 USD SWIFT 电汇，但会重新产生稳定币兑换、链上转账和 EUR 兑换成本。若走 Neverless，按前文的观察值，USDT → EUR 约有 0.28% 点差；若走 Kraken，可能承担约 €1 的 SEPA 提现费。

直接通过 C2C 卖出 USDT 获取人民币，虽然路径最短，但**卖 U 的风险远高于买 U**，因为可能收到黑钱，银行卡也可能被冻结。所以不要只为了多卖几个点就轻易走这条路。

### 3. 小额出金：直接用 U 卡消费

小额出金没必要专门折腾银行汇款。可以把资金放在 U 卡里，日常消费时直接刷卡，相当于消费形式出金，而且不少卡还有返现。

### 4. 大额出金：考虑 SWIFT 或银行路径

大额出金可以考虑 SWIFT。它通常是固定费用，成本不够透明，中间行还可能额外扣费，但一般也就是几十到几百美元的量级。汇出前最好先问清楚费用承担方式。若走 SWIFT，可以优先考虑中国银行；中行境外业务网络较强，部分离岸人民币中转环节本身就可能经过中行，减少中转行有助于降低费用。

---

## 八、税务与风险提示

### 1. 美国股息税与 W-8BEN

对符合条件的中国税收居民，美国与中国之间的税收协定对美国公司支付的股息规定了 **10% 的协定税率**。但这不是所有平台开户后自动适用：通常需要向扣缴机构提交有效的 W-8BEN，并由相关机构接受协定待遇申请。

如果没有适用的协定待遇，非居民外国人的美国来源股息通常适用 30% 的预提税率。IRS 说明：[Nonresident Alien Income Withholding](https://www.irs.gov/individuals/international-taxpayers/federal-income-tax-withholding-and-reporting-on-other-kinds-of-us-source-income-paid-to-nonresident-aliens)；美国国税局协定税率表：[Tax Treaty Table 1](https://www.irs.gov/pub/irs-lbi/tax-treaty-table-1.pdf)。

嘉信国际账户会要求非美国客户填写 W-8BEN，相关说明见：[Schwab W-8BEN FAQ](https://international.schwab.com/faqs)。Backpack 的 W-8BEN 和 1042-S 支持情况，应以具体证券账户实体和账户内税务文件为准，不要直接假设与嘉信相同。

### 2. 资本利得与中国税务居民申报

美国对非居民外国人的美股资本利得通常有不同于股息的税务规则；IRS 的一般说明是，非居民外国人在美国停留未达到特定条件时，资本利得通常不征美国联邦所得税，但存在例外：[IRS Publication 519](https://www.irs.gov/publications/p519)。

这不代表在中国没有纳税义务。中国居民个人原则上就境内、境外所得承担个人所得税义务；境外财产转让所得、股息红利等应按境外所得相关规定计算和申报，境外已缴税额在规定限额内可以抵免。可参考：[个人所得税法](https://www.chinatax.gov.cn/chinatax/n810219/n810744/n3752930/n3752974/c3970366/content.html) · [境外所得个人所得税政策](https://www.chinatax.gov.cn/chinatax/n810219/n810744/n3752930/n3752974/c5143076/content.html)。

因此，不能把“券商没有代扣中国税款”理解为“不需要申报”，也不能把平台是否参与 CRS 当作判断个人纳税义务的依据。

### 3. 稳定币与中转平台风险

加密路线的主要风险包括：

- **链上转账风险：**网络选错、地址错误或转账到不支持的网络，可能导致资产无法找回。每次首次转账先小额测试。
- **稳定币风险：**USDT / USDC 不等于银行存款，存在发行方、储备资产、冻结、脱锚和监管风险。
- **平台风险：**交易所、钱包、支付机构和银行合作方可能调整服务、限制账户或停止业务。中转账户不宜长期沉淀大额资金。
- **C2C 风险：**买入与卖出风险并不对称；卖出时尤其要重视交易对手方资金来源和银行卡风控风险。
- **费率变化：**返佣、免费提现、交易费优惠和支持地区都可能变化。以实际交易确认页及官方费率页面为准。

建议保留 C2C 订单、交易所充提币记录、链上 TxID、银行 ACH 记录和券商入金记录，形成完整资金来源链条。

---

## 九、官方费率与资料入口

| 平台 / 机构 | 官方网站 / 费率入口 | 邀请链接 / 邀请码 |
|---|---|---|
| Binance 币安 | [官网](https://www.binance.com/) | [邀请链接](https://www.bsmkweb.net/activity/referral-entry/CPA?ref=CPA_00TRP5GULR) · 邀请码：CPA_00TRP5GULR |
| OKX 欧易 | [官网](https://www.okx.com/) | [邀请链接](https://www.toppvxhrkjs.net/join/KCVHSTY6) · 邀请码：KCVHSTY6 |
| Gate | [官网](https://www.gate.com/) | [邀请链接](https://www.gate.com/zh/referral/earn-together/invite/VFHBAVBAUQ?ref=VFHBAVBAUQ&ref_type=103&utm_cmp=rXJBDjtJ&activity_id=1796127766833) · 邀请码：VFHBAVBAUQ |
| Kraken Pro | [官网](https://www.kraken.com/) · [Kraken Pro 官方稳定币与外汇交易费率](https://www.kraken.com/pro/fees) | [邀请链接](https://invite.kraken.com/JDNW/crd5r67k) · 邀请码：dws943yf |
| Neverless | [官网](https://neverless.com/) | [邀请链接](https://neverless.com/referral?code=Hxow) · 邀请码：Hxow |
| iFAST Global Bank | [官网](https://www.ifastgb.com/) | [邀请链接](https://www.ifastgb.com/tellafriend/honghaiw3857) · 推荐码：R6A138URZI |
| Wise | [官网](https://wise.com/) | [邀请链接](https://wise.com/invite/ahpn/mrbdv0m) |
| Pulsar Money | [官网](https://pulsar.money/) · [费率页面](https://help.pulsar.money/en/articles/16752647-pricing-fees) | [邀请链接](https://pulsar.money/i/JSXNT) · 邀请码：JSXNT |
| Elios | [官网](https://eliospay.com/) · [Help Center](https://help.eliospay.com/) | 暂无邀请链接 |
| Backpack | [官网](https://backpack.exchange/) · [美股与市场页面](https://backpack.exchange/markets) | [邀请链接](https://backpack.exchange/join/4nw4yy2w) · 邀请码：4nw4yy2w |
| Charles Schwab | [国际账户](https://international.schwab.com/) · [W-8BEN FAQ](https://international.schwab.com/faqs) | 无 |

---

## 更新记录

| 日期 | 更新内容 |
|---|---|
| 2026-12-08 | 首次整理发布；加入 Kraken / Neverless、Pulsar、Elios、Backpack 路线及出金费用记录 |

这份指南是我花了几个月整理的研究心血，尽量把自己实测的数据、官方费率和客服回复都写清楚。整理和维护并不容易，如果这份内容对你有帮助，还请通过文中的邀请链接注册，多多支持；我也会继续更新费率、流程和邀请链接。