# 能力卡：鲇形目境内抽样（FSIS Directive 14,010.1 Rev.2 / 2025-01-17）

> 源文件简称：【14010】= `sources/FSIS-Directive-14010.1-Rev2-2025-Siluriformes-Sampling.md`（FSIS Directive 14,010.1 Rev.2，2025-01-17）｜【531-537】= `sources/9-CFR-Siluriformes-Parts531-537-2026eCFR.md`｜【539】= `sources/9-CFR-Part-539-Mandatory-Dispositions-2026eCFR.md`｜【541】= `sources/9-CFR-Part-541-Marks-Labeling-2026eCFR.md`
> 说明：每条关键事实后标注 (【源】节/款)。任何标注无法在源中找到的事实一律加 [待核实]。

## 定位

本卡解决「**FSIS 到底怎么抽鲇形目生鱼的样、抽出来不合格会怎样**」这一执行层问题。本包此前鲇形目的层次是：管辖与等效（`siluriformes-china`）→ 全章地图与转致（`siluriformes-subchapter-f-530-561`）→ 标签实体（`labeling-412-424-317`）→ 判废（§539，在 `siluriformes-subchapter-f-530-561` 内）→ **抽样的执行程序（本卡）**。

⛔ **本卡的第一条不是抽样技术，是方向边界**：本指令的适用对象是**美国境内的官方鲇形目企业**，执行人是 FSIS 的 IPP。它**不是**中国输美厂的义务来源，也**不是**中国属地海关抽检的依据。

---

## A2 — 触发场景

### 用户会在什么情境下遇到这类问题？
- 中国输美鲶鱼企业在问：美国那边会不会抽我的样？抽到了会怎样？扣不扣标志？
- 已收到美方通报「残留违规」或「物种不符」，要判断 FSIS 接下来按什么条款走、波及范围多大。
- 企业在设计批次（lot）划分，想知道什么样的分批在美方眼里站得住。
- 混淆了两套制度：把「FSIS 扣留检验标志」当成中国侧的口岸扣留，或把 GACC 抽检频率当成美方频率。
- 产品标签上写了 `catfish`，但实际鱼种不是鮰科，想评估被抽到物种鉴定的后果。

### 语言信号（用户的话里出现这些就应激活）
- 「抽样」「抽检」「残留」「species / speciation / 物种鉴定」「扣留标志 / withhold the mark」「RES_FI」「CG_FISH」「批次 / lot / lotting」「catfish 能不能标」「美国那边怎么抽」「整批算掺杂吗」。

### 与相邻能力卡的区分
- `siluriformes-china`：管辖来路、等效资格、GACC 230 号公告与认证企业编号；本卡只管**美国境内**抽样这一个环节。
- `siluriformes-subchapter-f-530-561`：Subchapter F 全章地图与转致链、§539 判废；本卡引用 §539.2 但不重复其判废清单。
- `labeling-412-424-317`：标签的实体要求（§541.7(d)(2) 只有鮰科可用 catfish）；本卡只讲「错标怎么被发现、被抽到后开哪条 NR」。
- `gacc-inspection-workbook`：中国侧检验员作业规程与附1 抽检表；**与本卡是两套平行制度**，见下节边界表。

---

## 一、方向边界：这张表必须先看

| 事项 | 美国境内（本指令） | 中国输美侧（GACC） |
| --- | --- | --- |
| 谁执行 | FSIS 的 IPP | 属地海关检验员（CCA） |
| 依据 | Directive 14,010.1 Rev.2 + 9 CFR 531/537/539/541 | 海关总署 2019 年第 230 号公告 + 附件 + 作业指导书附1 |
| 抽样目的 | 化学残留 + 物种鉴定 | 官方监控、出口前检验、口岸查验 |
| 扣留机制 | **扣留 FSIS 检验标志**（withhold the mark of inspection） | 出口货物查封/不准出口、口岸扣留 |
| 信息系统 | **PHIS** 任务表（RES_FI / CG_FISH） | 海关相关系统与纸质/电子记录表 |
| 样品保管 | 企业提供带 **USDA 锁**的冷冻处 | 出口企业自有设施与铅封 |
| 结果不合格归口 | **District Office**（地区办公室）+ NR | 属地海关按公告与协议处置 |

**用法**：中国企业的正确用法是**预判**——理解 FSIS 在美国境内怎么抽自己的美国同行，从而知道输美产品到了美国境内被抽到残留或物种鉴定时会发生什么；**不是**拿这张表去对标中国侧的抽检频次或记录表。(【14010】全篇；两套制度的对应关系见 `siluriformes-china` 与 `gacc-inspection-workbook`)

---

## 二、抽什么：两个项目、两个目的

原文第 III 节把抽样目的写得极清楚，只有两项：

1. **化学残留**——「conduct periodic sampling for chemical residues in raw fish … to ensure that the product is not adulterated」。(【14010】III. A)
2. **物种鉴定**——确保不错标（not misbranded），且**只在 IPP 目视无法确认鱼种时才做**（"This sampling will be performed when IPP are not able to confirm the species based on visual inspection"）。(【14010】III. B)

对应两个项目代码：

| 代码 | 全称 | 触发方式 | Analysis name |
| --- | --- | --- | --- |
| **`RES_FI`** | Siluriformes residue testing | 以 **directed task** 出现在 PHIS 任务表，按 Directive 13,000.2 排定 | 残留（具体项按 NRP） |
| **`CG_FISH`** | Collector-generated speciation testing | IPP **自己指派**（collector-generated） | 选 **"Speciation"** |

(【14010】V. D-1、V. G)

**RTE 鱼产品不在这条指令的抽法里**：RTE 鱼产品检沙门氏菌与单增李斯特菌，按 **Directive 10,240.3** 的 **RTEPROD** 程序执行。(【14010】III. C) ⚠️ Rev.2 相对 Rev.1 的**唯一实质变更**就是这里：`RTEPROD RAND` → `RTEPROD`。(【14010】IV)

---

## 三、扣不扣检验标志：三分法（最易记错的一条）

这一条是本指令实务后果最大的部分，原文写成「IPP are to」两个动词短语，极易读串：

| 鱼 | 残留抽样 | 物种鉴定抽样 |
| --- | --- | --- |
| **野生捕捞（wild-caught）**生鱼 | **扣留检验标志**，待结果可接受 | **不扣留** |
| **养殖（farm-raised）**生鱼 | **不扣留** | **不扣留** |

原文依据：
- 「**Withhold** the mark of inspection on raw, wild-caught fish pending acceptable FSIS residue results.」理由同样写明：「FSIS data indicate that violative residues, in particular environmental contaminants, are more likely in wild-caught fish versus farm raised fish.」
- 「IPP are **not** to withhold the mark of inspection pending FSIS speciation results.」——**物种鉴定一律不扣留**，不分野生养殖。
- 「**Not withhold** the mark of inspection for raw, farm-raised fish pending acceptable FSIS residue or speciation results.」
- 养殖鱼保留后手：「If, in the future, FSIS finds widespread noncompliance for residues or speciation in farm-raised fish, the Agency will issue additional instructions.」

(以上四句均见【14010】V. B)

**为什么这么设计**：扣留标志的正当性来自「现实风险」。野生鱼洄游、摄食环境不可控，环境污染物（重金属、多氯联苯、农药）残留概率显著高于养殖鱼，所以残留结果未出前不放行；养殖鱼在受控环境下生长，风险低，故不扣。**物种鉴定扣不扣与风险无关**——它不涉及食品安全，只涉及标签真实性，所以无论野生养殖都不扣。

⚠️ **不要把「扣留标志」理解成「产品被没收」**：扣留标志是「在结果出来前这批不能带检验标志出厂的」的临时状态，产品仍在企业控制下。这一点中国侧没有对应机制，不要类比成口岸扣留。

---

## 四、批次（lotting）怎么划：三种情形，一件警告

原文第 V. C 节给了三种情形，写得非常具体，直接决定了「一批违规会牵连多大范围」：

### 情形一：企业分批复——FSIS 的**建议**，不是要求
「FSIS **recommends** establishments define lots so that if a violative result is found for one lot, the product from another lot would not be implicated (multiple lots processed at the same time and in the same space).」
→ 建议的目的很直白：**同一时间、同一空间**加工的多批，要让一批违规**不牵连**另一批。注意措辞是 recommend，不是 require。(【14010】V. C 第 1 段)

### 情形二：同一池塘同时捕获的养殖鱼 → **几乎不可能**分成不同批次
「it would be **nearly impossible** to support a lotting system in which farm-raised fish collected at the same time from the same pond are identified as separate lots.」
理由：「if one fish sampled from a pond contains a violative residue, **most of the fish collected at the same time from the same pond** would likely contain the same violative residue.」
→ 也就是说：**同池塘、同时捕获 = 实质上一批**。企业若硬把它拆成多批，站不住。(【14010】V. C 第 2 段)

### 情形三：多池塘混鱼 → **当日全部**可能被牵连
「if establishments **comingle fish from several ponds**, then the fish from **all ponds processed on that day** could be implicated in the event of a violative residue.」
→ 混池是放大器：今天混了几个池的鱼，今天就整片暴露。(【14010】V. C 第 2 段)

### 情形四：**单尾野生鱼可以作为一批**
「an establishment **may identify a single wild-caught fish as a lot**. Wild fish are migratory. Fish may encounter residues in a river or stream other than where it was caught. Thus, fish collected from the same river at the same location may not necessarily have been exposed to the same residues.」
→ 野生鱼反而**允许极细分批**（一尾一批），因为洄游意味着「同河同点」也不代表同一暴露史。(【14010】V. C 第 3 段)

**实务含义（本卡提炼）**：养殖鱼的分批能力受**池塘**限制，野生鱼的分批能力受**个体**限制。企业想缩小违规波及面，养殖侧的杠杆在**池塘管理（不混池）**，不在纸面分批；野生侧的杠杆在**逐尾标识**。这是原文数据支撑的结论，不是本卡推断。

---

## 五、谁能被抽、抽什么产品

| 条件 | 结论 | 依据 |
| --- | --- | --- |
| 只重新包装 / 重新分装（repackages or reportions），不加工鱼 | **不合格被抽** | 【14010】VII. D |
| **二级加工者**（secondary processor） | **不适用残留抽样**；只从接收活鱼的**一级加工者**（primary processor）采 | 【14010】VII. E |
| 产品是**多配料**（裹粉 breaded、挂糊 battered 等） | **不采**；`RES_FI` 与 `CG_FISH` 都**只采单配料**（single-ingredient）产品 | 【14010】VII. C |
| 企业生产多种产品类型（steaks / fillets / nuggets 等） | 每次抽样任务**轮换**产品类型，保证整个抽样项目覆盖全部产品 | 【14010】VII. B |
| 抽样时企业在加工**整鱼** | 须**提前 3 个工作日**联系实验室（VI. B 的邮箱）索取额外指导与耗材 | 【14010】VII. F |
| 企业不适用该项目 | 取消理由选 **"Requested sample/product never slaughtered/produced"** | 【14010】V. F |

⚠️ **取消任务的陷阱**：原文明确「canceling a task and providing this justification **does not ensure** that IPP will not receive additional sampling tasks」——任务派发依据是 PHIS 里的**企业档案**，档案不准就会反复派不该派的活。所以正确做法是按 **Directive 5300.1** 维护企业档案（产量、产品类型等）。(【14010】V. A、V. F)

---

## 六、抽样执行：随机性、通知、样品规格

### 随机性（防「挑好日子」）
- 随机选**日、班次、时段**，且「**There needs to be an equal chance that sampling will occur during any shift**」——每个班次机会均等。(【14010】VII. A)
- 可用随机数表，也可用 FSIS 电脑上的 **Random Number Generator**（Start Menu → FSIS Applications → Tools → Random Number Generator）。(【14010】VII. A)
- 产品类型也随机选，并跨任务轮换。(【14010】VII. B)
- `RES_FI` 由 FSIS **随机指派**，「not all establishments will receive a sampling task each month」——**不是每家每月都有**。(【14010】V. E)

### 通知
- 提前**不超过 1 天**通知企业管理层（"no more than 1 day before"）。(【14010】VIII. A)
- 这是「临检」属性：不能提前很多天打招呼，否则失去随机性。

### 样品规格（1 磅是硬指标）
- 尽量采**终包装**的单配料生鱼产品，把「产品连同终包装」放进耗材里的**非无菌袋**，采够份数直到**1 磅**（约 0.45 kg）。(【14010】VIII. B)
- 终包装**大于 1 磅**时，要求企业 **slack fill** 出一个 1 磅装（即故意少装至 1 磅净重）。(【14010】VIII. C)
- 无终包装时用**无菌 Whirl-Pak®**：
  - 在**全部干预措施之后**、**尽可能接近成品阶段**采样；
  - 装到袋上**刻度线**，明确「**不得少装也不得多装**」（are not to underfill or overfill）；
  - 挤出空气，**至少折 4 次**，折**侧翼（side tabs）**固定，**不得打结**（and not tie the ends）——理由：残留空气与松脱封口会导致渗漏。(【14010】VIII. D)
- **冻品只在无冷藏品可采时才采**。(【14010】VIII. E)

---

## 七、寄样：这一节是「操作失误导致弃样」的高发区

### 硬约束（三条）
1. **当日寄出**。寄不出时，企业须提供带**可接受锁具（USDA 锁）**的安全冷冻存放处，保证样品完整性。(【14010】IX. C)
2. **空运单必须与样品单上的实验室名称地址一致**——原文要求「Select the air bill with the laboratory name and address that **corresponds to** the laboratory name and address on the FSIS sample form」。选错单 = 寄错实验室。(【14010】IX. D)
3. **不得缠胶带、不得用报纸或类似材料填充**：原文 NOTE 明确「Do not tape or wrap the samples or use any newspaper or similar material as packing material. Use of such materials **may result in a sample discard by the laboratory**.」(【14010】IX. D NOTE)

### 耗材清单（一套，原文逐项）
两副手套 / 两个 24 oz（约 710 mL）衬里 Whirl-Pak® / 两个 1 gal（约 3.8 L）非无菌自封袋 / 样品封条 / 吸水垫 / 纸板隔板 / 凝胶冰袋 / 泡沫塞 / 两个 6"×12"（约 15×30 cm）塑封袋 / 两张 FedEx 预印空运单 / M-20 运输箱。(【14010】IX. A)

### 装箱顺序（原文逐步，本卡按序重排便于执行）
1. 取冷冻凝胶冰袋与运输箱；
2. 吸水垫铺箱底；
3. 样品袋装入非无菌自封袋 → 挤出多余空气 → 拉链封口 → 贴**小号条码 FSIS Laboratory Sample Identification Label（FSIS Form **7355-2B**）**（贴法按 Directive 7355.1）；
4. 已封样品袋置于吸水垫上方；
5. 纸板隔板压在样品上，再放冷冻冰袋；**必要时**样品夹在两层纸板与两块冷冻剂之间，确保到达实验室时温度可接受；
6. 核对预印空运单信息，选**与样品单实验室一致**的那张，填回邮地址；
7. 填好的样品单与**未用封条**装入 6"×12" 塑封袋，再放入箱内；
8. 插入泡沫塞并压紧，缩小泡沫塞与冰袋、样品之间的空隙；无泡沫塞则用保温盖；**不得装得过满**；
9. 将 **FSIS Laboratory Sample Container Seal（FSIS Form **7355-2A**）** 贴在运输箱**内翼（inner flap）**（按 7355.1）；合上箱盖使闭合系统牢靠；**无胶带式闭合的箱子不得再缠胶带**；
10. 空运单贴箱外，**清除箱上旧邮戳与旧承运商条码**；
11. 交运前样品**始终保持 FSIS 控制**。

(全部见【14010】IX. D)

> **要点**：`7355-2B` 贴**自封袋**（样品识别标签），`7355-2A` 贴**箱内翼**（容器封条）。两个表单号极易混，原文分处两步骤。封条的完整使用规则不在本指令，转 **Directive 7355.1**（本包未归档）。

---

## 八、不合格结果之后：XI 节的三种落点（本卡最需要记准的部分）

| 不合格类型 | 判定 | NR 依据 | 产品已脱离企业控制时 |
| --- | --- | --- | --- |
| **化学残留违规** | **该批（sampled lot）全部产品视为掺杂（adulterated）** | **Directive 10,800.1 第 4 章第 I 节**；**亦可**按 **9 CFR 539.2** 开 NR | 经主管渠道报 **District Office** |
| **物种鉴定非 Ictaluridae 却标 catfish** | 视为**错标（misbranded）** | **9 CFR 531.1** | 经主管渠道报 **District Office** |
| RTE 产品微生物不合格 | （不在本指令 XI 节）按 Directive 10,240.3 的 RTEPROD 处置 | — | — |

(【14010】XI. A、B、C)

**三个必须讲清的点**：

1. **「整批视为掺杂」是法定后果，不是行政裁量**。原文「all product in the sampled lot **is considered** adulterated」——一旦残留违规，**不需要再逐件检测**，该批全部按掺杂论。这正是第四节「批次怎么划」如此重要的原因：批次划得粗，一次违规就是一大片。
2. **残留 NR 有两条路**：主路是 **Directive 10,800.1 Ch.4 Sec.I**（国家残留计划下的 NR 引用规则），**并行可走 9 CFR 539.2**（判废条文本身）。原文用「may also」，说明两者可并用而非二选一。
3. **错标落 §531.1**：§531.1 的 `Misbranded.` 定义共 12 款，本指令未点名款项，实际对应 **(1) 款**「its labeling is false or misleading in any particular」。(【531-537】§531.1 `Misbranded.` (1)) 另注意 §541.7(d)(2) 是标签的**实体规则**（只有鮰科可用 catfish），§531.1 是**错标的定义与后果**——两者是「实体 + 定性」的配套，不是同一层。

---

## 九、和本包其他部分的接口

| 接口 | 要点 |
| --- | --- |
| **本指令 ↔ §531.1** | 错标的定义在 §531.1 `Misbranded.`(1)；本指令 XI. C 直接落到这里。见 `siluriformes-subchapter-f-530-561`。 |
| **本指令 ↔ §539.2** | 残留与化学/物理/生物污染物的判废条文；本指令 XI. B 允许据此开 NR。§539.2(b)(c) 又把限值指到 **21 CFR 556** 与 **40 CFR 180**——本包未归档这两部。 |
| **本指令 ↔ §541.7(d)(2)** | 「只有鮰科（Ictaluridae）可用 catfish」的实体规则。⚠️ 法规原文把科名拼作 **Icataluridae**（错位），本指令拼作 Ictaluridae（正确）。见 `labeling-412-424-317`。 |
| **本指令 ↔ 80 FR 75590** | 2015-12-02 终版规则，把 catfish 限定为 Ictaluridae 并确立鲇形目检验。立法脉络见 `siluriformes-china`、`pr-haccp-1996-legislative-history`（后者是 1996 肉禽 HACCP，非本规则，勿混）。 |
| **本指令 ↔ GACC 230 号公告 / 附1** | **平行制度，不可互套**。见第一节边界表与 `gacc-inspection-workbook`。 |
| **本指令 ↔ 5000.1 / 5000.6** | 本指令的 NR 开具动作受 5000.1 的 NR 规则约束；残留违规若牵出危害分析缺陷，转 HAV（5000.6）。见 `fsis-verification-5000.1`、`hav-task-5000.6`。 |
| **本指令 ↔ 14,000.1（CSI 职责）** | **主从关系**：14,000.1 是主干（CSI 全部职责），本指令是其中「抽样」这一项的程序。本指令 V.G、VII.F、XI 三处指向 14,000.1；14,000.1 的 IV.J.a、IV.K、IV.M 三处指回本指令。⚠️ **落点差异**：14,000.1 IV.J.b 说标签不符开 **9 CFR 541.7**（实体要求），本指令 XI.C 说物种不符开 **9 CFR 531.1**（错标定义），二者是「实体 + 定义」分工，可并引。见 `csi-fish-14000.1`。 |

---

## 十、十条易错点

1. **把本指令当中国输美厂的义务来源**。它管美国境内的厂；中国侧走 GACC 230 号公告与附1。这是本卡第一条也是最重要的一条。
2. **把「物种鉴定」也当成扣留标志的情形**。原文明确「IPP are **not** to withhold the mark of inspection pending FSIS speciation results」——**物种鉴定一律不扣**，只有野生捕捞的**残留**才扣。
3. **把「养殖不扣」记成「养殖不抽」**。养殖鱼**照抽**残留与物种鉴定，只是**不扣标志**。原文后半句还有保留条款：若日后养殖鱼普遍不合格，FSIS 会另发指示。
4. **以为每家每月都被抽**。`RES_FI` 由 FSIS **随机指派**，「not all establishments will receive a sampling task each month」。
5. **以为取消一次任务就不会再派**。原文明确取消**不保证**不再派；根子在 PHIS 企业档案，须按 5300.1 维护。
6. **把同池塘同时捕获的养殖鱼拆成多批**。原文说这「nearly impossible to support」——一条超标，同池塘同批几乎都超标。
7. **以为野生鱼也必须粗分批**。恰恰相反：野生鱼**允许一尾一批**，因为洄游使「同河同点」不代表同一暴露。
8. **在二级加工者处抽残留样**。原文明确「Secondary processors are not eligible for residue sampling」，只从接收活鱼的**一级加工者**采；只重新包装/分装的更不适用。
9. **采了裹粉/挂糊的多配料产品**。`RES_FI` 与 `CG_FISH` 都**只采单配料**。
10. **寄样缠胶带或用报纸填充**。原文 NOTE 明写可能**导致实验室弃样**；另注意 `7355-2B` 贴自封袋、`7355-2A` 贴箱内翼，两者别混。

---

## 十一、缺口（本卡不给、须回源）

本指令引用的 **7 部下位文件本包均未归档**，凡涉及其中的表格、算法、限值、封条贴法，本卡不代拟：

| 指令 | 管什么 | 本卡替代做法 |
| --- | --- | --- |
| **5300.1** | PHIS 企业档案维护（产量、产品类型） | 只写「须维护档案」，不写字段 |
| **13,000.2** | PHIS 抽样任务排定与耗材订购 | 只写「按 13,000.2 排定」，不写排期算法 |
| **14,000.1** | 鱼类企业 CSI 职责 | 只写「每季度≥1 次 Labeling – Product Standards 任务」 |
| **10,240.3** | RTE 抽样程序（RTEPROD） | 只写「RTE 转 10,240.3」，不写 RTE 抽法 |
| **7355.1** | 样品封条使用 | 只写两个表单号与贴附位置 |
| **10,800.1** | 国家残留计划的 NR 引用规则 | 只写「第 4 章第 I 节」，不写具体引用格式 |
| **5620.1** | askFSIS 使用 | 只写提问渠道 |

其他缺口：
- **残留限值数值**：本指令不给。限值在 **21 CFR part 556**（兽药）与 **40 CFR part 180**（农药），经 §539.2(b)(c) 引入；本包**未归档**这两部。
- **「三种鱼」具体哪三种**：原文指向 **IPP Help → Catfish Basics**（FSIS 内网帮助页），本包未归档该页面。✅ **三种鱼的名称已由 14,000.1 Rev.1（第 IV.J 节）给出**：**沟鲶 channel catfish（Ictalurus punctatus）、蓝鲶 blue catfish（Ictalurus furcatus）、或二者杂交种**——见 `csi-fish-14000.1` §二。⚠️ 但**形态检索表与图示**（含 Figure 1–3）仍未归档，本包只能用 14,000.1 给出的整目七特征判断「是不是鲇形目」，不能定到种。以 §531.1 与 §541.7(d)(2) 的法定边界为准：**只有 Ictaluridae（鮰科）可标 catfish**。
- **`CG_FISH` 的物种鉴定方法与判定阈值**：在 FSIS Eastern / Western Lab，本包未归档。
- **本卡不提供任何「抽样比例」「合格判定线」「允收水平」**——指令与法规都不给，本卡不代拟。

---

## 审计信息

- **事实回源**：全文 14,662 字符逐节对撞【14010】原文。三分法扣留（V. B 四句）、批次四情形（V. C 三段）、两个项目代码（V. D-1）、随机指派与取消不保证（V. E、V. F）、每季度标签任务（V. G）、抽样资格四条边界（VII. C–F）、1 磅与 slack fill（VIII. B、C）、Whirl-Pak 折四次不打结（VIII. D）、当日寄出与 USDA 锁（IX. C）、不得缠胶带塞报纸（IX. D NOTE）、XI 节三种落点（XI. A–C）——均可在原文定位到原句。
- **原件缺陷处理**：V 节两个「D.」原样保留未代改；OCR 错字 `single-ingREDIENT`、`violent result` 未代改，在源文件《校勘补记》中说明，本卡引用时用正确拼写。分页断句「If IPP are unable to / confirm the identity」已按语义接回。
- **版本**：Rev.2（2025-01-17），废止 Rev.1（2022-10-03）。Rev.2 唯一实质变更为 `RTEPROD RAND` → `RTEPROD`。
- **蒸馏时间**：2026-12-02（第十六批补档）
- **源文档**：`sources/FSIS-Directive-14010.1-Rev2-2025-Siluriformes-Sampling.md`（新归档）、`sources/9-CFR-Siluriformes-Parts531-537-2026eCFR.md`、`sources/9-CFR-Part-539-Mandatory-Dispositions-2026eCFR.md`、`sources/9-CFR-Part-541-Marks-Labeling-2026eCFR.md`、`sources/GACC-Inspection-Workbook-Annex1-US-Catfish-Special-Provisions.md`