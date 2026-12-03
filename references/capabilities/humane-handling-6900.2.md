# 能力卡：人道处置与屠宰的操作层（FSIS Directive 6900.2 Rev.2）——HATS 九类、执法阶梯与系统性方案

> 源文件简称：【6900.2】= `sources/FSIS-Directive-6900.2-Rev2-2011-Humane-Handling.md`（2011-08-15 签发，2011-09-15 执行，40 页 / 9 章 + 5 附件）｜【313】= `sources/9-CFR-Part-313-Humane-Slaughter-Livestock-2026eCFR.md`（法条层）｜【313卡】= `references/capabilities/humane-slaughter-313.md`
> 说明：每条关键事实后标注页码/章节。任何标注无法在源中找到的事实一律加 [待核实]。

## 定位

`humane-slaughter-313` 讲**法条说了什么**（Part 313 的义务、四种致晕方式、为什么不管家禽）；**本卡讲「FSIS 的人道处置制度怎么运转」**——检查员（IPP/PHV）查什么、怎么记、查到不 compliant 怎么办、企业自称有「稳健系统性方案」时 FSIS 怎么对待。

三层关系：

| 层 | 文件 | 回答什么 |
| --- | --- | --- |
| **上位法** | **HMSA 7 U.S.C. 1901 / 1902 / 1906**（⭐ **本件附件 1 全文收录，本包首次**） | 什么算 humane、宗教屠宰豁免 |
| **法条** | 9 CFR Part 313（§313.1/.2/.5/.15/.16/.30/.50） | 企业的义务与禁用行为 |
| **操作（本卡）** | **6900.2 Rev.2** | IPP 怎么验、怎么记、怎么执法；HATS 九类、04C02、NOIE/suspension |

⛔ **物种边界：本指令与 Part 313 一样只管牲畜（livestock：牛、羊、猪、山羊、马、骡等）**。家禽不走本件——家禽是 **6100.3 + §381.80 的 IIC 裁量权**（见 `inspection-directives-6100`、`poultry-381`）。

⚠️ **时效边界**：本件签发于 **2011-08-15**，正文中的 **PBIS / eADRS / HATS 时间录入 / ISP 04C02** 是当时制度；p.9 已预告「FSIS will issue instructions related to the **Public Health Inspection System (PHIS)** at a later date」。**引用具体记录系统前须核对现行指令**；但 **9 CFR Part 313 法条层未变**，执法阶梯的**法律锚点（§313.50 / §500.2–500.4）仍有效**。

---

## A2 — 触发场景 / 语言信号

- 「人道屠宰 FSIS 怎么查」「检查员人道处置看什么、记在哪」。
- 「HATS 是什么」「九类是什么」「04C02 是什么」「eADRS 怎么填」。
- 「什么算 egregious inhumane handling」「恶性不人道处置会怎样」「什么情况直接停检」。
- 「NOIE 和 suspension 什么时候用」「稳健系统性方案 robust systematic approach 有什么用、是不是强制」。
- 「二次入口 secondary entrance 能不能用」「宗教屠宰 Kosher/Halal 检查员管不管」。
- 「二十八小时法 28-Hour Law 谁执法」「残废畜 non-ambulatory 怎么处置」「养殖场/卡车上的动物算不算场区」。
- 「HMSA 原文 7 U.S.C. 1901 1902 1906 说了什么」。

与相邻卡区分：
- `humane-slaughter-313`：Part 313 的义务与「不覆盖家禽」的证据链 → **本卡的上位法条层**。
- `inspection-directives-6100`：6100.1/.2/.3/.6 宰前宰后与 PHV 判定 → **另一组操作指令**（本件管「人道处置专项」，6100.x 管「检验作业」）。
- `fsis-verification-5000.1`：一般验证体系与执法阶梯 → 本件第七章是**人道处置专用的执法细化**。

---

## ⭐ 一、附件 1：HMSA 法条本体（本包首次收录）

> 【6900.2】附件 1，p.27–28。这几条正是 `humane-slaughter-313` 卡 §二 标注「未归档、须回原文核对」的缺口——**现已由本件闭合**。

| 条 | 原文要点 |
| --- | --- |
| **7 U.S.C. §1901** | Findings and declaration of policy：人道方法**防止不必要痛苦（prevents needless suffering）**、改善工人工作条件、改善产品与屠宰经济；**国策声明**：`the slaughtering of livestock and the handling of livestock in connection with slaughter shall be carried out only by humane methods`（p.28） |
| **§1902(a)** | **第一种 humane 方法**：`in the case of cattle, calves, horses, mules, sheep, swine, and other livestock, all animals are rendered insensible to pain by a single blow or gunshot or an electrical, chemical or other means that is rapid and effective, **before being shackled, hoisted, thrown, cast, or cut**`（p.28） |
| **§1902(b)** | **第二种 humane 方法**：按犹太教或其他宗教的 ritual requirements——`loss of consciousness by anemia of the brain caused by the simultaneous and instantaneous severance of the carotid arteries with a sharp instrument`（p.28） |
| **§1906** | **宗教豁免**：`in order to protect freedom of religion, ritual slaughter and the handling or other preparation of livestock for ritual slaughter are exempted from the terms of this chapter`（p.28） |

✅ **由此可直接实证 `humane-slaughter-313` 卡的两条旧结论**：
1. **HMSA 的物种列举不含家禽**——§1902(a) 逐字列举「cattle, calves, horses, mules, sheep, swine, and other livestock」，**无 poultry**（p.28）。
2. **致晕须在吊挂/起吊/抛掷/摔倒/切割之前**——这是 ** §1902(a) 的法条原文**，不只是 §313.2(f) 的规章表述。

⚠️ **§1902(a) 是「两种方法中任选其一即为 humane」**（原文 `Either of the following two methods ... are hereby found to be humane`）——不要把 (a) 读成「所有牲畜必须先致晕」而忽略 (b) 宗教通道。

---

## 二、关键定义（第五章 V，p.2–4）

### 2.1 egregious inhumane treatment（恶性不人道处置）——执法升级的门槛

原文定义：**任何造成动物严重伤害（severe harm）的行为或状态**，九种例举（p.2–3）：

| # | 行为 |
| --- | --- |
| 1 | 对**清醒动物**切割或剥皮 |
| 2 | 过度殴打/刺戳可走或不可走的残废畜；**拖拽清醒动物** |
| 3 | 没有适当卸车设施、让动物从拖车**跌落**地面 |
| 4 | 设备**碾压清醒动物** |
| 5 | **致晕后任其恢复意识** |
| 6 | **多次尝试致晕**（尤其无立即纠正措施），而非一次击打/射击即失去意识 |
| 7 | **肢解清醒动物**（切耳、去蹄） |
| 8 | 残废畜**暴露于恶劣气候**等待处置 |
| 9 | 其他造成**不必要痛苦**的情形，**包括在卡车上的情形** |

⭐ **「egregious」可以是单一事件（stand-alone incident），也可以是持续不符合累积的结果**（p.19 I.A.2）。

### 2.2 其余七个定义（p.3–4）

| 术语 | 要点 |
| --- | --- |
| **Ambulatory Disabled** | 能走但有身体损伤（中枢神经症状、跛行等） |
| **Non-Ambulatory Disabled** | 无法从躺卧姿势起身或无法行走（骨折、肌腱断裂、神经麻痹、脊柱骨折、代谢性疾病等） |
| **Falls** | 突然失去直立姿势，**四肢以外的身体部位触地** |
| **Slips** | **脚以外的腿部触地**，或脚以非步行方式失去接触 |
| **Hoisting** | 上镣后从躺卧姿势被吊起、以一条或多条腿悬挂 |
| **Shackling** | 镣具（绳、链）**套上腿即为上镣，即使未拉紧** |
| **Suitable Equipment** | IPP 认为能以最小兴奋/疼痛/损伤移动不可走残废畜的设备——bobcat 类车辆、自走拖拉机牵引的 stone boats（雪橇）、围栏通道、**验证交流电刺棒电压的电压表**等 |
| **Suitable Restraints** | 使 IPP 能安全完成宰前检验（**包括在运输车辆上检验**）的保定设施 |

---

## 三、系统性方案（Systematic Approach）——非强制，但改变执法后果（第七章 VII，p.4–6）

⭐⭐ **核心：`There is no regulatory requirement for a written systematic approach to humane handling.`（p.4）** 企业**可以**选择建立，但不是义务。

### 3.1 2004 FR Notice 的四步（p.4–5）

1. **Initial assessment**：评估何处/何情况下动物可能兴奋、不适、意外受伤，以及何处可能致晕失败；
2. **Design facilities / implement practices**：设计与做法使兴奋、不适、损伤最小化；
3. **Periodic evaluation**：定期评价处置方法与致晕方法，确保**每头动物 single blow 即失去痛觉**；
4. **Respond to evaluations**：立即处理问题、必要时改进做法与修改设施。

⚠️ 指令正文称该 Notice 为 `54 Fed. Reg. 54625`（p.1）——[待核实：2004-09-09 的该 Notice 卷号应为 **69 FR 54625**，原文卷号疑为笔误，引用前核对]。

### 3.2 稳健（robust）的判定后果

- 指令发布后 **IPP 须与企业开会**告知：若有稳健系统性方案，FSIS 在 **egregious 事件**时会考虑如何处置（p.5）。
- 企业**主张**有方案 → IPP 要求查阅方案与实施记录；⭐ **企业不提供书面方案不等于不符合**，但 IPP **无法验证**其稳健性（p.5 NOTE）。
- ⭐⭐ **「方案没落实」本身不是不符合**——除非该失败**导致可识别的、未满足具体法规要求的结果**（p.5 NOTE）。
- **附件 3（p.32–37）给稳健方案的审查清单**：① 初始评估有文档；② 设施设计与处置程序（SOP、专人供水供料、悬挂栏杆存量标识、残废/幼畜识别、新员工培训、定期复训、合同司机人道认证核查、致晕设备维护记录）；③ 持续评估（维修工单、设备维护日志、内部监控点与间隔、内审/第三方审计、视频监控、年度再评估、SPC 趋势图）；④ 响应（自然灾害预案、变更追踪、**意外不人道事件应对方法**、年度复评）。

⭐ **最重要的制度设计**：符合以下**四条**的 egregious 事件，IIC 可在 MOI 中建议 **enforcement discretion → 发 NOIE 而非 suspension**（p.22–23 IV.C）：
(a) 无近期人道处置执法记录；(b) 一贯符合法规；(c) 在书面方案下运行且**方案已向 IPP 开放**；(d) 已向 IPP 证明方案被有效、一致执行。
→ 判断还要看三点：方案是否规定**不可预见事件**的响应、该响应是否可能无效、方案是否长期一致有效。

---

## 四、HATS 九类验证（第四章 IV + 第五章 V，p.7–16）

**HATS = Humane Handling Activities Tracking System**，是 **eADRS**（electronic animal disposition reporting system）的一个组件，记录 PHV/IPP 花在人道处置验证上的时间，分**九类**（p.7）。

| 类别 | 名称 | 法条锚点 | 验证要点 |
| --- | --- | --- | --- |
| **I** | Inclement Weather 恶劣天气 | §313.1 / §313.2 | 企业如何调整设施应对雨雪冰热；**残废畜与 U.S. Suspect 须置遮盖栏**；⚠️ **不要求专用遮盖栏**，能证明需要时能提供即可（p.12） |
| **II** | Truck Unloading 卸车 | §313.1 / §313.2 | 坡道/通道/地面/车辆良好维修、正确定位；**不得强迫快于正常步行速度**；残废/疑似须分隔（p.12–13） |
| **III** | Water and Feed Availability 水与饲料 | §313.2(e) | **所有待宰栏随时有水**；**滞留 >24 小时须供料**（p.8、p.14） |
| **IV** | Ante-mortem Inspection 宰前检验 | §313.1 / §313.2 | 宰前检验时同步验证设施与处置；⭐ **每屠宰班次至少记 0.25 小时**（极小厂例外，p.9、p.17） |
| **V** | Suspect and Disabled 疑似与残废畜 | §313.1 / §313.2(d) | 分隔、**禁止拖拽清醒动物**、可用适宜设备移动；残废畜多的厂花更多时间（p.14–15） |
| **VI** | Electric Prod / Alternative Object 电刺棒 | §313.2(b) 等 | 多处直接观察（围栏/通道/单列通道/致晕区）；**过度刺戳致过度兴奋或受伤即不符合**（p.15） |
| **VII** | Slips and Falls 滑倒跌倒 | §313.1(b) | 地面防滑；因地面不当/缺乏防滑导致跌倒即行动（p.12–13） |
| **VIII** | Stunning Effectiveness 致晕有效性 | §313.5/.15/.16/.30 | 单次致晕即失去意识；**CO₂ 无气体浓度记录即不符合**；宗教屠宰不评致晕有效性（除非其协议含致晕且应用不人道）（p.15–16） |
| **IX** | Conscious Animals on the Rail 轨道上清醒动物 | §1902 HMSA + §313.5/.15/.16/.30 | 致晕后**贯穿上镣、起吊、切割、放血**全程保持无意识；**动物复醒或未经致晕即被后续处理即不符合**（p.8、p.16） |

### 4.1 记录与作业纪律（第四、六章，p.9–11、p.17–18）

- 每个有动物屠宰/在场的班次都要验，**时间要变换（vary）**，不可固定同一时刻；
- ⭐ **ISP code 04C02，每屠宰班次只录一次 PBIS**；compliant 选「A」，noncompliant 选「protocol」并写 NR；
- 时间以 **0.25 小时为单位、向上取整**（**20 分钟记 0.5 小时**）；
- 除每日类别 IV 外，**每班还要验至少一个其他类别**；长期要覆盖全部九类；
- 在非选定类别发现不符合 → **两个类别都记时间**，各至少 0.25 小时（p.18 C 例）；
- ⚠️ **极小厂**（每日宰 1 至数头）：可**轮流**在不同屠宰日记不同类别，每记 0.25 小时（p.18 B）；
- **不得放行超过约 4 小时能宰完的动物数**（p.10 IV.B）；
- **下班时间（off-hour）观察**记 FSIS Form 8100-1，时间记在下一常规班次日，加班费为**不可报销加班**（p.11）。

### 4.2 ⭐ 二次入口（secondary entrances，第五章 V，p.16–17）

IPP 要验证动物**不是**通过以下入口进厂：① IPP 不知情、无法判断能否作人食（**不可走残废牛、死畜、未检验动物**从偏门进入）；② 入口本身可能导致不人道（太小致伤）；③ 设备缺乏/不当（无坡道、坡道湿滑）。

- ⚠️ **目的不是禁止替代入口**，而是确保所有进厂动物符合法定要求（p.17 B）。
- 观察时机：做 **04C02** 时顺便看；⭐ **在 HATS VIII（致晕有效性）下观察**，因为致晕区通常靠近二次入口。
- 处置：发现第 ① 类 → **控制判废畜（§309.13）+ 按 §500.2 贴封签封入口**；第 ②③ 类 → 写 NR + regulatory control（**§313.50** 贴设备/通道/围栏）。

---

## 五、执法阶梯（第七章 VII，p.19–25）⭐⭐

法律锚点：**§313.50 + 9 CFR §500.2–500.4**，是**升级式（progression）**响应：

| 档 | 情形 | IPP/IIC 动作 |
| --- | --- | --- |
| **1. 无伤、非 egregious** | 设施状况、员工行为，或快于步行速度但未造成伤害/痛苦 | **告知企业纠正** → 开 **NR**（ISP 04C02 / Protocol）→ 不纠正或再犯则 **regulatory control action**（贴签）→ 持续不符合则 IIC 报 FLS/DVMS 考虑 **NOIE**（p.19–20、p.20–21 II） |
| **2. 有伤有苦、非 egregious** | 如赶太快致少数滑倒 | 按 **§313.50** 告知（原文 `shall inform the establishment operator ... and request that the operator take the necessary steps to prevent a recurrence`）→ 必要时在告知前先贴签止血 → **NR + 04C02 / Protocol** → 纠正验证后才摘签（p.21 III） |
| **3. egregious** | 单一事件或累积 | **IIC 立即 regulatory control 停止** → 口头通知企业 → 与 FLS/DO/DVMS 商议 → **建议按 §500.3(b) 立即 suspension**（p.19 I.A.2、p.22 IV.A） |
| **3-例外** | 满足 §3.2 四条稳健方案条件 | MOI 建议 **enforcement discretion → NOIE 而非 suspension**；**DO 通常在 24 小时内发 NOIE**（p.22–23） |
| **3-延迟** | 无书面方案/未认定稳健，但立即停检会让更多动物受苦（如酷暑下滞留卡车） | IIC 可**延迟 suspension** 至场内/在途动物被人道处置；⭐ **只允许 kill-down 不允许 kill-out**——降线速按 §310.1 人员配置，仅降到满足 §313.2(e) 过夜数量即行停检（p.23–24 IV.D） |

### 5.1 NR 与趋势链接（p.20、p.24–25）

- **NR Block 10 顶部写明发现不符合时正在做的 HATS 类别**；若同时属第二类，**两类都写，发生类在前**。
- **链接 NR 判断趋势的四问**：① 距上一张 NR 多久？② 是否同源或相关原因？③ 企业计划的纠正是否有效实施？④ 是否有额外计划降低再发可能？
- ⚠️ **同一 HATS 类别的 NR 不自动链接**；**不同类别也可能同源**（如缺乏员工培训）。
- **DO 决定是否暂停检验**——§500.3(b) 明文允许**不预先通知即暂停**。
- 结案 NR（含企业回复）抄送 DVMS/DDM，按 **Directive 5100.3（AER）**归档（p.25 VI）。

### 5.2 §313.50 的三个加挂标签落点（附件 2，p.32）

| 原因 | 加挂位置 |
| --- | --- |
| 设施缺陷、失修、设备故障 | 该**设施/设备**挂 `U.S. Rejected` |
| **员工**处置/驱赶行为 | **通往致晕区的通道** |
| **致晕不当** | **致晕区** |

⭐ 三者共同规则：**只有检验员能摘标**；**加挂前已屠宰的动物仍可在检验下加工**。

---

## 六、其他专项（p.6–7、p.25–26）

- **运输车辆**：车辆一旦进入或排队进入官方屠宰厂场所，**即视为该厂场所的一部分**，动物按 §313.2 处置；如无法卸车做宰前检验，IPP 决定从车外安全检验或进车检验（p.6 II）。
- **二十八小时法（49 USC 80502）**：运输者须每 28 小时停车喂食饮水休息；动物显疲惫/脱水 → IPP 问司机过去 28 小时是否停过；**司机/企业不提供信息，或 IPP 认为可能是超 28 小时剥夺所致 → 经 FSIS 指挥链联系 APHIS Area Veterinarian-in-Charge 调查**（⭐ **执法主体是 APHIS，不是 FSIS**）；写 MOI（p.6 II）。
- **宗教屠宰（第三章，p.6–7）**：IPP 询问企业**何种仪式（Kosher/Halal）、何时、谁执行**；验证**宰前**处置符合 §313.1/§313.2（水、围栏坡道、不过度用电刺棒）；⭐ **不得以任何方式干涉**动物定位、宗教切口与为放血所做的附加切口；⭐⭐ **验证在切口及放血切口之后、动物失去意识之前，不得进行任何剥皮/去腿/去耳/去角/开皮等 dressing**；有疑虑逐级报 DO。
- **Custom exempt（第八章，p.25–26）**：FMIA **21 U.S.C. 610(b)** 禁止任何不符合 HMSA 的屠宰或处置，**适用于厂内所有动物，不论联邦检验还是 custom exempt**；IPP 在场执行公务时若见 custom exempt 动物被不人道处置 → ① 立即通知企业 ② MOI 记录 ③ MOI 电邮直属主管 + DVMS/DDM ④ 副本给企业；后续按 **Directive 5930.1 §X.B（DM Responsibilities）**。
- **NSLP**：若企业参加 AMS 国家学校午餐计划，IPP 还要查其是否满足 AMS **TRS-AHW** 动物福利要求（p.9–10）。

---

## 七、六条易错点

1. **把 6900.2 当企业义务**：开头明写 `informs inspection program personnel (IPP)`——**FSIS 内部作业文件**；企业义务在 **9 CFR Part 313** 与 **HMSA**，引用须**指令 + 法条并引**。
2. **以为书面系统性方案是强制**：**明文 not a regulatory requirement**；且**未落实方案条款本身不构成不符合**，除非导致可识别的具体法规违反。它的真正作用是 **egregious 时的 enforcement discretion（NOIE 代 suspension）**。
3. **把 egregious 想成「多次才算」**：**可以是单一事件**。九种例举中「致晕后复醒」「数次致晕」「设备碾压清醒动物」都是单次即可成立。
4. **把 kill-down 做成 kill-out**：延迟停检时**明文 `not ... "kill-out" but only ... "kill-down"`**——只为把场内数量降到能合规过夜（§313.2(e)），**不是把在途动物全部宰完**。
5. **以为 RS/HATS 的每个类别每班都查**：**类别 IV 每班至少 0.25 h**（极小厂例外）+ **至少一个其他类别**；**长期**覆盖全部九类。时间**向上取整到 0.25 h**，04C02 **每班只录一次**。
6. **把 HATS VI 的 50 V 当致晕参数**：**§313.2(b) 的「≤50 V AC」是驱赶用交流电刺棒**的电压上限（附件 2，p.29），**不是**电致晕参数；电致晕看 §313.30 与 HATS VIII。
7. **把本件用到家禽，或照搬 2011 年的记录系统**：⛔ **只管牲畜**；家禽走 **6100.3 + §381.80**。⚠️ PBIS / eADRS / HATS / 04C02 是 2011 年制度，p.9 已预告迁 PHIS，**现行做法须核新指令**。
8. **把 28 小时法说成 FSIS 开罚**：FSIS 只观察与转介，**调查主体是 APHIS**。

---

## 八、缺口（本卡不给、须回源）

| 缺什么 | 现状 |
| --- | --- |
| **HMSA 7 U.S.C. 1901 / 1902 / 1906** | ✅ **本件附件 1 已全文收录**（p.27–28），`humane-slaughter-313` 卡的该缺口由此闭合 |
| **9 CFR Part 313** | ✅ 已归档（`humane-slaughter-313`） |
| **9 CFR 500.2–500.4**（Rules of Practice） | ✅ Part 500 已归档 |
| **FSIS Notice 06-11**（入口与 28 小时法） | 已被本件重发时合并取消，原件未单独归档 |
| **FSIS Directive 6900.1**（残废畜人道处置） | 已被本件取消，原件未归档 |
| **Directive 5930.1 §X.B**（custom exempt DM 职责） | ⚠️ 未归档 |
| **PHIS 下的人道处置记录指令** | ⚠️ 未归档（本件 p.9 预告） |
| **6600.1（NSIS 猪）/ 6500.1（NPIS 禽）** | ✅ **6500.1 已归档（2026-12-03 第四十一批）**，线速 140/55 bpm、零容忍抽样、RTC 验证见 `poultry-npis-6500.1`；⚠️ 6600.1 仍未归档 |

**本卡不提供**：对特定企业是否构成 egregious 的认定、任何 federal establishment 的具体执法决定、家禽人道处置的条款级依据。

---

## 审计信息

- **事实回源**：40 页 PDF 元数据与封面一致（6900.2 Rev.2，8/15/11，注明 9/15/11 执行）；覆盖 9 章 + 5 附件；页界 `<!-- p.N ===== -->` **40 处齐全**。
- **关键句核对**：**43 条关键句回源 40 条精确命中**；3 条 MISS 均为**校核字符串自身的弯引号/跨行断字/措辞差异**（「egregious inhumane handling」为弯引号；「kill-\nout」跨行；「does not involve」vs「not involving」），已逐条回原文确认内容俱在。
- **章节核对**：定义（V.A–J）、HATS 九类（IV.II）、执法四档（VII.I–IV）、附件 1 HMSA 三条、附件 2 §313.2/§313.50 逐款核到原句。
- **⚠️ 明确标注的待核实**：2004 FR Notice 卷号原文作 `54 Fed. Reg. 54625`，疑应为 **69 FR 54625**（见 §3.1）。
- **蒸馏时间**：2026-12-03（第四十批补档）
- **源文档**：`sources/FSIS-Directive-6900.2-Rev2-2011-Humane-Handling.md`（新归档，40 页 / 9 章 + 5 附件）
