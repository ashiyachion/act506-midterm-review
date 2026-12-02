# ACT506 Managerial Finance 期末复习知识图谱与学习记录

> **跨科总调度表**：开场拉取或收尾同步本记录时，顺带用 `gh api` 读取并更新 `ashiyachion/macc-exam-hub` 的 `TODAY_QUEUE.md`（提醒今日其他科目 `[课/考]`/`[温故]`/`[主攻]`，并在完工后打勾 `[x]`）。

- **课程名称**：ACT506 Managerial Finance（Lingnan University, Master of Accountancy）
- **已核对期末考试范围**：**开卷考试（Open Book）；仅考期中后 7 章（Ch 13, 16, 17, 18, 20, 23, 28）**；不考期中已测的 Ch 01–09（仅自然复用已掌握的 PV 折现与 EAR 复利工具）。
- **核心资料**：[Course Syllabus](file:///Users/ashiyachion/Downloads/506midtrem/ACT506%20Managerial%20Finance_Course%20Syllabus%202026-27%20(20260325)%20(1)-2.pdf)、Ch 13/16/17/18/20/23/28 讲义、[Exercises 3](file:///Users/ashiyachion/Downloads/506midtrem/ACT506%20Exercises%203%20questions%202026-2.docx)
- **当前学习阶段**：`Practice`（Ch 13–28 全 7 章教学与原子命题清零完成，转入 Stage 4 脱标签混排模拟冲刺）
- **交互协议（LearnHarness 模式）**：中文精讲 + 标准英文出题；每题附 **答案 + 自信度（1–5 分）+ 一句话推理**；`Gap`/`Shaky` 节点须通过靶向微测方可标为 `Verified`
- **最近更新时间**：2026-12-02 15:27

---

## 一、模块进度总览

| 阶段 | 章节范围 | 状态 | 完成日期 | 备注 |
| :--- | :--- | :--- | :--- | :--- |
| 考纲核对 | 锁定期末 7 章范围（剔除 Ch 01–09） | 已完成 | 2026-11-24 | 课件与 Exercises 3 均对应 Ch 13–28 |
| 第一关 | Ch 13: Return, Risk, and the Security Market Line | 已通过 | 2026-11-16 | 5 道主测验题及靶向加固全部通过 |
| 第二关 | Ch 16 & 17: Capital Structure & Dividend Policy | 已通过 | 2026-11-20 | 5 道主测验题及全部靶向纠偏通过 |
| 第三关 | Ch 18 & 20: Short-Term Finance, Credit & Inventory | 已通过 | 2026-11-24 | 5 道主测验题及靶向纠偏全部通过 |
| 第四关 | Ch 23 & 28: Risk Management & Sustainable Finance | 已通过 | 2026-12-02 | Ch 23 已通关；Ch 28 Mini-Check 4 清零（P28.2–P28.4 全部 Verified） |
| 第五关 | Stage 4 Practice: Ch 13–28 脱标签混排模拟冲刺 | 待开始 | — | 无章节提示全真演练 + 实体计算器完整出数 |

---

## 二、知识依赖路径图（Dependency DAG）

- `Foundations (PV / EAR / Balance Sheet Identity)`
  - -> `Ch 13: State Probabilities -> E(R) & Portfolio Variance -> Total vs Systematic Risk -> Beta -> CAPM & SML`
  - -> `Ch 16: Balance Sheet Restructuring -> Leverage on ROE/EPS -> M&M Prop I & II (No Tax) -> Pecking-Order Theory`
  - -> `Ch 17: PV of Dividends -> Dividend Irrelevance -> Payout Preferences & Signaling -> Cash vs Stock Dividend / Split`
  - -> `Ch 18: Balance Sheet Cash Identity -> Operating & Cash Cycle -> ST Policy & Maturity Hedging -> CB & Factoring EAR`
  - -> `Ch 20: EAR Mechanics -> Trade Credit Cash Discount Cost -> 5 Cs & Collection -> Inventory EOQ & Reorder Point`
  - -> `Ch 23: FX Base-Currency Quote -> Appreciation/Depreciation & Exporter Impact -> Forwards vs Futures -> Long/Short Hedging`
  - -> `Ch 28: Traditional Profit -> TBL (3Ps) & SDGs -> Short-termism vs ESG & UN PRI -> Green Bonds (GBP) vs SLBs`

---

## 三、原子命题状态账本（Atomic Proposition Ledger）

状态定义：`Verified`（稳固掌握） | `Misconception-Fixed`（曾有误区已修复，考前须复看） | `Shaky`（基本会但关键词/实操偏弱） | `Gap`（尚未主动掌握，优先攻坚）

| ID | 章节 | 核心原子命题与推理链 | 前置依赖 | 当前状态 | 实测依据与考前提示 |
| :--- | :---: | :--- | :--- | :--- | :--- |
| P13.1 | Ch 13 | 期望收益 $E(R)=\sum p_i R_i$ 是长期均值，不必等于任一现实状态取值；方差须统一化为小数计算。 | None | `Misconception-Fixed` | Q1 初判错，加固后通过；注意小数与 `%` 一致 |
| P13.2 | Ch 13 | 组合方差严禁单资产方差加权，必须先算各状态 $R_{P,s}$ 再求方差，且 $R_{P,s}$ 必介于成分股收益率之间。 | P13.1 | `Misconception-Fixed` | 示范+变式后列式全对；曾误把 `0.3` 按成 `0.03` |
| P13.3 | Ch 13 | 总风险由 $\sigma$ 衡量，系统性风险由 $\beta$ 衡量；同行业 50 股未分散；市场只补偿 $\beta$ 不补偿非系统性风险。 | P13.1 | `Misconception-Fixed` | 两次受“高 $\sigma$=高收益”直觉干扰，Mini-Check 2（5/5）彻底纠偏 |
| P13.4 | Ch 13 | CAPM $E(R_i)=R_f+\beta_i[E(R_M)-R_f]$ 与组合 $\beta_P=\sum w_i \beta_i$；可由收益率反推 $\beta$，方差为干扰项。 | P13.3 | `Verified` | Q4 一次性列出反推方程并识破 variance 干扰项 |
| P13.5 | Ch 13 | SML 斜率等于市场风险溢价 $E(R_M)-R_f$；“平均系统性风险资产”即 $\beta=1.0$、回报等于 $E(R_M)$。 | P13.4 | `Verified` | Q5 一次性满分通过（含心算出数） |
| P16.1 | Ch 16 | 资本重组不改变 Assets；发债回购股票使 Equity 与 Shares 减少（减号），增加固定利息并放大 ROE/EPS 波动。 | Balance Sheet | `Misconception-Fixed` | 回购方向曾误写加号；ROE/EPS 算式正确但曾漏零与减法笔误 |
| P16.2 | Ch 16 | 无税 M&M Prop I：公司价值 $V$ 不受资本结构影响；Prop II：WACC 恒等于 $R_A$ 不变。 | P16.1 | `Verified` | Q1 & Q3 均一次性正确 |
| P16.3 | Ch 16 | $R_E=R_A+(R_A-R_D)(D/E)$；$R_A$ 为经营风险，$(R_A-R_D)(D/E)$ 为财务风险；须由 $D/V$ 换算 $D/E$。 | P16.2 | `Verified` | Q3 一次性精准换算并拆解两类风险 |
| P16.4 | Ch 16 | 优序融资理论：内部 -> 债务 -> 新股；无目标 $D/E$；高盈利企业负债更少；发新股传递股价 overvalued 信号。 | None | `Misconception-Fixed` | Q1 两次踩坑，经靶向加固与原理复述已修复 |
| P17.1 | Ch 17 | 现金股利四日期：Declaration Date 形成负债；Ex-dividend Date（`ex-`=不含）当天及之后买入无股利，股价下跌。 | None | `Misconception-Fixed` | Q1 曾误判除息日当天含权，加固后通过 |
| P17.2 | Ch 17 | 股利无关论：若公司留存资金再投资恰好赚取要求回报率 $R$，则股利发放时点不影响公司现值。 | PV | `Verified` | Q4 精准列出 Policy A/B 现值并点破核心前提 |
| P17.3 | Ch 17 | 低派息（deferred tax / flotation costs / dividend restrictions）vs 高派息（current income / uncertainty resolution / tax-exempt）及削减股利负向 signaling。 | P17.2 | `Shaky` | 商业直觉对但缺英文讲义得分关键词，须在 Stage 4 简答复测 |
| P17.4 | Ch 17 | 现金股利不增股数但减股票市值；股票股利与股票拆细本质相同，增股数、按比例降股价、不改总市值。 | P17.1 | `Misconception-Fixed` | Q5(b) 曾混淆股票股利与现金股利，Mini-Check 5 满分修复 |
| P18.1 | Ch 18 | 营业周期 $=$ 存货期 $+$ 应收期；现金周期 $=$ 营业周期 $-$ 应付期；存货/应付用 COGS，应收用 Net Sales；现金周期越短越好。 | None | `Verified` | Q2 公式与管理措施全对（仅 Net Sales 漏写一个零） |
| P18.2 | Ch 18 | Flexible（高 CA、多长债，低持有/高短缺成本）vs Restrictive（低 CA、多短债，高持有/低短缺成本）；期限匹配短配短、长配长；正常短期利率低于长期利率。 | None | `Misconception-Fixed` | Q1 第 3 题曾答反利率与匹配方向，Mini-Check 1（2/2）修复 |
| P18.3 | Ch 18 | 应收账款 Assigning（借款人仍担违约风险）vs Factoring（保理卖断，保理商承担违约风险）。 | None | `Verified` | Q1 第 4 题一次识破反转陷阱 |
| P18.4 | Ch 18 | 补偿性余额：需借总额 $= L_{\text{need}}/(1-c)$，有效利率 $= r_{\text{quoted}}/(1-c)$（严禁乘以 $1+c$）。 | None | `Misconception-Fixed` | Q3 初算误乘 `1.2`，拆解后 Mini-Check 3(a) 全对 |
| P18.5 | Ch 18 | 保理有效利率：$m=\text{Credit Sales}/\text{Avg AR}$，单期利率 $=d/(1-d)$，$\text{EAR}=(1+d/(1-d))^m-1$。 | EAR | `Verified` | Mini-Check 3(b) 一次性准确列式 |
| P20.1 | Ch 20 | 商业信用折扣（如 `3/15 net 55`）：额外天数 $=D_{\text{net}}-D_{\text{disc}}$，$m=365/\text{额外天数}$，单期利率 $=d/(1-d)$，复利得 EAR。 | P18.5 | `Verified` | Q4(a) 一次性全对（提示指数加括号） |
| P20.2 | Ch 20 | 信用分析 Five Cs（Character, Capacity, Capital, Collateral, Conditions）及账龄表/催收升级。 | None | `Verified` | Q4(b) 中英文定义满分默写 |
| P20.3 | Ch 20 | $\text{EOQ}=\sqrt{2TF/CC}$（单位是 units）；EOQ 处总持有成本 $(Q/2)CC$ 恒等于总订货成本 $F(T/Q)$。 | None | `Verified` | Q5(a) 一次列对；已补核成本相等性质 |
| P20.4 | Ch 20 | 安全库存提高持有成本；再订货点须结合每日消耗与交货提前期（`delivery time`）；MRP / JIT。 | P20.3 | `Shaky` | Q5(c) 答出每日消耗但漏掉讲义关键词 `delivery time`，需在混排题复测 |
| P23.1 | Ch 23 | 汇率标价与苹果标价法：斜杠前/`per X` 后为基准货币；涨跌幅 $=(\text{New}-\text{Old})/\text{Old}$；本币升值令出口商品在海外变贵。 | None | `Misconception-Fixed` | Q2(b) 曾把 `EUR/USD` 上涨误判为欧元贬值，Mini-Check 2（4/4）秒杀纠偏 |
| P23.2 | Ch 23 | Forwards（OTC、大型高信用企业）vs Futures（交易所、margin 保证金、clearinghouse 担保履约）。 | None | `Verified` | Q1 第 1 题一次正确 |
| P23.3 | Ch 23 | Long（买方，涨价盈利）vs Short（卖方，跌价盈利）；采购方怕涨价做多（航司/咖啡链），销售方怕跌价做空（农场主/矿企）。 | P23.2 | `Verified` | Q1 第 2 题与 Q3 方向全部一次正确 |
| P23.4 | Ch 23 | 对冲结果三句英文模板（涨价时一边盈一边亏、跌价时反向相抵、总体风险降低）；对冲通常不能完全消除全部风险。 | P23.3 | `Shaky` | 知道无法完全消除风险，但三句英文论述模板尚未独立复写，需在 Stage 4 实操 |
| P28.1 | Ch 28 | 短期主义弊端（泡沫、金融不稳定、忽视创新与 ESG）；传统投资更易受短期主义影响；ESG 考量 risk/return/impact 且无全球统一标准；UN PRI。 | None | `Verified` | Q1 第 3 题与 Q4(b) 3 道选择题全对 |
| P28.2 | Ch 28 | 传统会计只看 Profit（Slide 7）；三重底线 TBL 扩展为 3Ps：People (Social)、Planet (Environmental)、Profit (Governance) 及对应 SDGs（Slide 3–8）。 | None | `Verified` | 2026-12-02 Mini-Check 4 主动回忆通过；注意 `Planet` 拼写与课件对应关系（Slide 8） |
| P28.3 | Ch 28 | ICMA 绿色债券原则（GBP）四大准则：Use of Proceeds、Process for Project Evaluation and Selection、Management of Proceeds、Reporting（Slide 18）。 | None | `Verified` | 2026-12-02 Mini-Check 4 四项英文原词完全准确匹配（Slide 18） |
| P28.4 | Ch 28 | Green Bonds 资金专款专用（`ring-fenced`，Slide 17 & 20）；SLBs 资金不限定用途（`NOT ring-fenced` / general obligation bonds），未达标通常付更高票息（`higher coupon`，Slide 20）。 | P28.3 | `Verified` | 2026-12-02 Mini-Check 4 主动回忆通过（资金用途与 KPI/SPT 未达标财务惩罚机制准确；英文简答落词 `NOT ring-fenced` 与 `pay a higher coupon`） |

---

## 四、跨模块共性错误模式追踪（Error Patterns）

| 错误模式 | 历史触发记录 | 强制防错规程 |
| :--- | :--- | :--- |
| **位数漏零 / 小数点笔误** | Ch 13（`0.3`->`0.03`、漏 `%`）；Ch 16（`6,000,000`->`600,000`、减法差 10 万）；Ch 18（`1,600,000`->`160,000`、`18,000`->`180,000`） | 所有十万以上金额必须写千分位逗号或统一以 `k` 计；方差统一先化小数；指数加括号 `^(365/40)`；Stage 4 必须使用考场实体计算器出数 |
| **跳过或弱化英文简答关键词** | Ch 17 Q4(b)/Q5(a)、Ch 20 Q5(c)、Ch 23 Q3(a)3、Ch 28 Q4(a)(c) | 简答题强制先写出 2–3 个英文得分关键词（`flotation costs`, `signaling`, `delivery time`, `ring-fenced`, `higher coupon`），再用 1–2 句串联 |
| **受直觉误导的反直觉结论** | 高 $\sigma$ vs 高 $\beta$；高盈利企业负债更少；发新股=overvalued；除息日当天无股利；补偿性余额除以 $1-c$；汇率数字上升未必贬值 | 凡遇判断题先停 3 秒核对这 6 条反直觉清单，禁止凭生活直觉秒选 |

---

## 五、分次学习日志（Session Log）

### Session 1：2026-11-16（11:02 – 13:42）
- **阶段与内容**：考纲盘点；Ch 13 精讲与 5 题过关测验。
- **诊断与推进**：修复期望值概念、$\sigma$ vs $\beta$ 风险定价、组合方差三步法；Q4 与 Q5 一次性满分，Ch 13 通过。

### Session 2：2026-11-17（15:33 – 17:20）
- **阶段与内容**：创建学习记录文档；Ch 16 & 17 精讲与 Q1。
- **诊断与推进**：修复优序融资（高盈利负债更少、发新股 = overvalued）与除息日当天无股利两处盲区。

### Session 3：2026-11-20（10:40 – 11:45）
- **阶段与内容**：完成 Ch 16 & 17 Q2–Q5 并通关，启动 Ch 18 & 20 精讲。
- **诊断与推进**：修复资本重组回购加减号、股票股利 vs 现金股利混淆（Mini-Check 5 满分）；MM II 与股利无关论一次通过。

### Session 4：2026-11-23（13:39 – 16:48）
- **阶段与内容**：前两关防错清单回顾；完成 Ch 18 Q1–Q2。
- **诊断与推进**：修复短期利率低于长期利率及期限匹配（Mini-Check 1 全对）；营业周期与现金周期公式准确。

### Session 5：2026-11-24（10:08 – 17:09）
- **阶段与内容**：完成 Ch 18 Q3、Ch 20 Q4–Q5 通关；推进 Ch 23 全部通关及 Ch 28 选择题；核对确认期末不考 Ch 01–09。
- **诊断与推进**：修复补偿性余额除以 $1-c$、外汇“苹果标价法”（Mini-Check 2 4/4 秒杀）、SLB 不限定用途辨析；识别 Ch 28 主动回忆（`P28.2`–`P28.4`）为最后 3 个 `Gap` 节点。

### Session 6：2026-11-25（14:52 – 15:07）
- **阶段与内容**：研究并蒸馏 `amosblomqvist/learnharness` 为全局技能 `~/.gemini/config/skills/learn-harness/`；将本文件升级为 LearnHarness 知识图谱与原子命题账本格式，剔除不考的 Ch 01–09。

### Session 7：2026-12-02（15:04 – 15:27）
- **阶段与内容**：跨设备完成 Ch 28 `Mini-Check 4` 验收，清零最后 3 个 `Gap` 节点（`P28.2` TBL 3Ps、`P28.3` ICMA GBP 四准则、`P28.4` Green Bonds vs SLBs），全部升级为 `Verified`；确认全部六科（含 ACT506）均为开卷考试，补充 Ch 28 讲义精确页码（Slide 6–8, 17, 18, 20）。
- **下次接续点**：按总调度队列于 12-04 下课后开展 **Stage 4：Ch 13–28 脱标签混排快检**（重点复测 `P17.3`、`P20.4`、`P23.4` 英文简答得分关键词与 6 条反直觉清单）。
