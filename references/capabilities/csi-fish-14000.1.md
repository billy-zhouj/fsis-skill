# 能力卡：鲇形目企业的 CSI 检验职责（FSIS Directive 14,000.1 Rev.1 / 2022-10-03）

> 源文件简称：【14000】= `sources/FSIS-Directive-14000.1-Rev1-2022-Fish-Establishment-CSI-Responsibilities.md`（FSIS Directive 14,000.1 Rev.1，2022-10-03）｜【14010】= `sources/FSIS-Directive-14010.1-Rev2-2025-Siluriformes-Sampling.md`｜【531-537】= `sources/9-CFR-Siluriformes-Parts531-537-2026eCFR.md`｜【539】／【540】／【541】／【561】= 对应 9 CFR Part 源
> 说明：每条关键事实后标注 (【源】节/款)。任何标注无法在源中找到的事实一律加 [待核实]。

## 定位

本卡解决「**FSIS 驻在鲇形目企业的检验员到底验什么、不验什么、发现问题怎么处置**」。它与 `sampling-14010.1`（抽样程序）是**主从关系**，两份合起来才是完整的美国境内鲇形目检验作业面：

| 关系 | 本指令（14,000.1） | 抽样指令（14,010.1） |
| --- | --- | --- |
| 角色 | **主干**：CSI 的全部职责清单 | **分支**：其中「抽样」这一项的程序 |
| 指向对方 | IV.J.a、IV.K、IV.M 三处指向抽样指令 | V.G、VII.F、XI 等多处指向本指令 |
| 三个缺口 | 补上「三种鱼是哪三种」「FMIA 哪四节不适用」 | 补上抽样程序与不合格落点 |

⛔ **方向边界（与 14,010.1 完全一致）**：本指令的适用对象是**美国境内官方企业**，执行人是 FSIS 的 CSI。它**不是**中国输美厂的义务来源，也**不是**中国属地海关检验员的作业依据。中国侧走 GACC 2019 年第 230 号公告附件与作业指导书附1。本指令里的 PHIS 任务、NR、inspector-generated 抽样、扣留产品待结果等机制在中国侧制度中**没有对应物**，不得移植。

---

## A2 — 触发场景

### 用户会在什么情境下遇到这类问题？
- 中国输美鲶鱼企业在问：美国驻厂检验员到底会查什么？会不会查我的养殖记录？会不会绕池塘看？
- 已收到美方 NR，看到引的是 §539.1 / §540.1 / §301.2(3) / §541.7，想知道这些条款各自对应什么发现。
- 想搞清楚「catfish 能标给哪几种鱼」——法规只说鮰科，实际指哪三种？
- 疑惑为什么美国鲇形目检验没有「宰前宰后检验」「人道屠宰」这些肉类常规环节。
- 产品是深加工（不接收整鱼），想知道美方怎么核标签。
- 混淆两套制度：把 PHIS 任务当成中国侧检验记录表，或把「扣留产品待结果」当成口岸扣留。

### 语言信号（用户的话里出现这些就应激活）
- 「CSI」「消费者安全检验员」「驻厂检验员查什么」「三种鱼」「沟鲶」「蓝鲶」「channel catfish」「blue catfish」「杂交鲶」「宰前宰后检验」「人道屠宰」「为什么鱼没有宰前检验」「539.1」「540.1」「301.2(3)」「541.7」「扣留产品待结果」「食品防护要不要看池塘」「Part 534 水质记录」。

### 与相邻能力卡的区分
- `sampling-14010.1`：抽样**程序**（项目代码、扣留标志三分法、批次、样品规格、寄样）。本卡讲**职责边界与判定落点**，抽样细节一律转该卡。
- `siluriformes-subchapter-f-530-561`：Subchapter F 全章地图与转致链。本卡把其中 **Part 534** 从纸面条文变成 CSI 的**实际查阅任务**。
- `siluriformes-china`：管辖来路、等效资格、GACC 通道。本卡只管美国境内检验面。
- `gacc-inspection-workbook`：中国侧检验员十环节作业规程。**平行制度，不可互套**。
- `labeling-412-424-317`：标签实体要求（§541.7 转致链）。本卡只讲「标签不符怎么被发现、开哪条 NR」。

---

## 一、FMIA 有四节对鱼不适用（本件最大的增量）

原文 III.A 节在说明「鲇形目因属 FMIA 可检物种（21 U.S.C. 601(w)(2)）故纳入肉类检验体系」之后，紧接着列出**四节不适用**：

| FMIA 条款 | 内容 | 对鱼不适用意味着 |
| --- | --- | --- |
| **21 U.S.C. 603、604** | 宰前检验与宰后检验 | 美国鲇形目**没有宰前宰后检验环节**；§604 的宰后检验义务不适用 |
| **21 U.S.C. 603(b)、610(b)** | 人道屠宰 | **没有人道屠宰要求**（不适用《人道屠宰法》式的击晕/致昏义务） |
| **21 U.S.C. 605** | 胴体与部件进入企业或深加工车间**之前**的检验 | 没有「进车间前的胴体检验」这一道 |
| **21 U.S.C. 623** | 个人自用、custom、农场内屠宰加工的**检验豁免** | 肉类的三类豁免条款**对鱼不适用**——即不能靠 623 主张「我是 custom 所以免检」 |

(【14000】III. A)

**为什么这条重要**：它回答了「鲇形目明明属肉类检验体系，为什么没有屠宰检验那一套」。答案不是「简化了」，而是**国会立法时就把这四节排除了**。水产的生物学与作业方式（整鱼、去头去皮、无胴体概念、养殖场不在厂内）使得肉类式的宰前宰后检验无从落地——风险控制改由 **Part 534 收获前标准 + 接收环节化学危害控制 + HACCP** 承担，而不是靠宰前宰后。

⚠️ **不得反推**：这四节不适用 ≠ 鲇形目检验「比肉类松」。适用的部分（416 卫生与 SSOP、417 HACCP、500 执法、539 判废、540 死鱼、541 标签、555 运输、561 程序）一条不少，且多了 Part 534 这类肉类没有的**收获前**义务。

---

## 二、「三种鱼」的答案（补上 14,010.1 未给的部分）

14,010.1 只说「IPP Help 上的三种鱼」，**没说哪三种**。本指令 IV.J 明确给出：

| 中文 | 英文 | 学名 |
| --- | --- | --- |
| **沟鲶** | channel catfish | **Ictalurus punctatus** |
| **蓝鲶** | blue catfish | **Ictalurus furcatus** |
| — | **a hybrid of the two**（二者杂交种） | 沟鲶 × 蓝鲶杂交 |

依据页：**IPP Help → Catfish Basics → Catfish Speciation**。(【14000】IV. J)

原文表述：「the most common species in this family are **channel catfish, blue catfish, or a hybrid of the two**」，并说明「only Siluriformes fish of the family **Ictaluridae** may be labeled as catfish」。(【14000】IV. J)

**关键理解**：
- 「三种」是**商业上最常见**的三类，不是鮰科的**全部**物种。法定的边界仍是**科**（Ictaluridae），不是这三个名字。所以「只有这三种能标 catfish」是**错的**说法；正确的说法是「只有鮰科能标 catfish，而市场上最常见的是这三种」。
- 杂交种被明确纳入，说明不能按「纯种」排除。
- 巴沙鱼（Pangasius）、塘鲺（Clarias）都在鲇形目内但**不在鮰科**，所以**不能标 catfish**——但它们**仍是鲇形目**，仍受 FSIS 管辖（这是两个不同的问题，别混）。

### 鲇形目形态七特征（CSI 目视识别用）
原文 IV.J 给出整目的外部特征，用于判断「是不是鲇形目」：

1. 有骨、鳍为**鳍条**（bony, ray-finned）；
2. **无鳞**（lack scales）；
3. **无肌间刺**（lack intermuscular bones）；
4. 多数有**长须**，形似猫须（long barbels which resemble cat's whiskers），**可达四对**；
5. 头多**重而骨化**，体**圆柱形**，腹面**扁平**（便于池底摄食）；
6. 口一般**大且可扩张**，**多数无齿**；
7. 眼一般**小**；几乎全部在**背鳍与胸鳍**有强、中空、骨化的**前缘棘条**（防御用）。

(【14000】IV. J)

> ⚠️ **形态检索表与图示本身未归档**（Figure 1–3 为图片占位）。这七条是**整目**特征，用于判断「是不是鲇形目」；判断「是不是鮰科 / 是不是沟鲶或蓝鲶」需要 IPP Help 的检索表与图，本包没有。**不要用这七条去定到种**。

---

## 三、标签核验的时点、部位与两步处置

### 时点与部位（决定能不能定种）
- **每季度至少 1 次**目视整鱼核验鱼种（"at least once per quarter"）。(【14000】IV. J)
- 位置：**接收区或暂养区、网箱、水池**（receiving or holding areas, cages, or pools）。
- 时点：**去头与去皮之前**（prior to head and skin removal）——原文明确「The location to perform this part of the task is where the CSI can **safely examine whole fish prior to head and skin removal**」。(【14000】IV. J)

**为什么必须在去头去皮前**：鲇形目的鉴定依赖头部形态（头骨、须、眼位）与皮肤（无鳞、体色）。去头去皮后这些特征消失，只剩鱼片，目视无法定种。这正是 14,010.1 要把「非整鱼」情形转 `CG_FISH` 实验室抽样的原因。(【14010】V. G)

### 要抓的两种情形
| 情形 | 描述 |
| --- | --- |
| **a** | 鱼**看起来不是鲇形目**，而企业计划用该类鱼的常用名标注 |
| **b** | 鱼的特征**不符合上述 catfish 描述**，而企业计划标为 catfish（含 channel catfish / blue catfish） |

(【14000】IV. J)

### 两步处置（顺序不能颠倒）
1. **抽样 + 扣留**：按 14,010.1 采物种鉴定样，并**扣留受影响产品待结果**（retain affected products pending test results）；
2. **结果确认后才开 NR**：用 PHIS Labeling – Product Standards 任务，引 **9 CFR 541.7**。

(【14000】IV. J)

⚠️ **落点差异，别当矛盾**：

| 指令 | 落点条款 | 该条款管什么 |
| --- | --- | --- |
| 本指令 IV.J.b | **9 CFR 541.7** | 标签的**实体要求**（§541.7(d)(2)：只有 Ictaluridae 可用 catfish） |
| 14,010.1 XI.C | **9 CFR 531.1** | 错标的**法律定义**（Misbranded (1) 款：标签虚假或误导） |

二者是「实体条款 + 定义条款」的分工，**实操中可并引**。答「物种不符开哪条」时，若问的是**企业违反了哪条实体要求**→ 541.7；若问的是**产品在法上被定性为什么**→ 531.1。

### 不接收整鱼、只做深加工的企业
- 走 **directed** PHIS Labeling – Product Standards 任务（不是常规任务）；
- 有理由怀疑错标时，**创建并执行 inspector-generated 抽样任务**，同样**扣留产品待结果**；
- 触发理由原文举例：企业标 catfish，但**接收时鱼上的标签或其它证据**令人怀疑是否真是 catfish。(【14000】IV. K)

**注意这是本指令最实用的一条**：深加工厂不接收整鱼 → 无法目视定种 → 只能靠**上游标签与证据链**判断。所以输美深加工企业的**原料验收标签记录**在这一环节是第一道证据。

---

## 四、除了 HACCP / SSOP / SPS，还要多查一块：Part 534

### 通用原则：与肉类同法
「in the same manner for fish, the same inspection verification tasks that apply to meat」——HACCP、Sanitation SOPs、SPS、Hazard Analysis Verification、Economic/Wholesomeness 一律照肉类的方式执行。具体按 **5000.1**（食品安全体系验证）与 **7000.1**（非食品安全消费者保护要求）。(【14000】IV. B)

### 只验转致到的，不验没转致的，也不验禽类
原文用了 **ONLY** 大写强调：「The CSI is to verify **ONLY** whether the establishment meets those meat inspection regulations cross-referenced in **9 CFR parts 530 through 555**. The CSI is not to verify whether the establishment meets regulations that are not referenced in the fish regulations. The CSI is **not** to verify whether the establishment meets any **poultry** regulations.」(【14000】IV. E)

⚠️ **区间是 530–555，不是 530–561**。557（进口）、559（行政扣留）、560（州联邦）、561（程序规则）不在「转致适用的肉类检验法规」范围内——它们不是**给企业设义务**的条款。答「鱼适用哪些 Part」时要分清「Subchapter F 全章 18 个 Part」与「CSI 据以验证企业合规的 530–555」两个不同口径。

### NR 必须写明具体条款
执行卫生与 HACCP 验证任务时，NR 须写明 **9 CFR part 416、part 417** 的具体条款，并在适用时写明**鱼专属的 9 CFR part 530–555** 条款。(【14000】IV. D)

### Part 534：本指令最容易被忽略的一块
执行 **Review of Establishment Data** 任务时，除 5000.2 要求的 HACCP 记录外，**还须查与收获前标准、运至加工厂相关的记录（9 CFR part 534）**，可能包括：

- **池塘及其他捕捞水体的水质记录**；
- **池塘处理记录**（化学品或药物）。

若记录显示鱼在**可能导致掺杂或不卫生产品**的条件下养殖（重金属、农药、肥料、工业化学品、药物的证据）：
1. 核查企业是否**按其 HACCP 体系**采取了适当行动；
2. 审视企业**在接收环节**如何控制化学危害（HACCP CCP 或前提方案），以及**是否实际执行**；
3. 有疑问或不确定是否构成不符合 → **经主管渠道请示**（原文 "seek guidance through their supervisory chain of command"）。

(【14000】IV. G)

**对应法源**（本包已归档）：

| Part 534 条款 | 内容 | 与 IV.G 的对应 |
| --- | --- | --- |
| **§534.1 General** | 供人食用的鱼须在**不会致其不卫生、不健康或不适宜食用**的条件下生长与生活 | IV.G 的「可能掺杂或不卫生」措辞来源 |
| **§534.2 Water quality** | 养殖者**应当**监测悬浮物、有机物、养分、**重金属、农药、肥料、工业化学品**；FSIS 按 Administrator 定的间隔**采集饲料、鱼、水样**验证 | IV.G 列举的污染物清单**逐项对应** |
| **§534.3 Drugs** | 只可用 NADA / ANADA / 条件批准（21 U.S.C. 360ccc）/ 研究豁免的新兽药；超标签使用须符合 512(a)(4) 与 **21 CFR part 530** | IV.G 的「药物」与「池塘处理记录」 |
| **§534.4 Transportation** | 运输车须有水箱等容器并保持卫生；须供给**充足的水与氧**；**死鱼、濒死鱼、病鱼、被可能掺杂物质污染的鱼在官方厂判废** | 与 §540.1 死鱼红线、§555.11/555.12 商业运输规则闭环 |

(【531-537】Part 534；【14000】IV. G)

> ⚠️ 注意 **§534.2 的主语是「Farmers … should monitor」**——用 should，是**对养殖者的建议性表述**，不是「企业必须保留水质记录」的硬性记录义务。所以 IV.G 让 CSI 查的是「**企业有没有这些记录、记录显示了什么**」，而不是「企业有没有履行保存义务」。这一点在答「美国要求企业保存几年水质记录」时必须说清：**Part 534 没有给记录保存期限**，记录义务要走 Part 320（经 §550 转致）。

> ✅ **来路补注（据 80 FR 75590）**：Part 534 的**宪法级依据**是 **21 U.S.C. 606(a)(b)**——2008 农场法案修订该条，要求「对鱼制品的检查与检验须**考虑鱼被养殖与运至加工厂的条件**」。这就是为什么 534.2 用「farmers **should** monitor」的柔性措辞来实现一个法定要求。另 80 FR 75590 序言 XI.J 明确 FSIS 采样的定位是「**case-by-case, for cause**」，即**在宰后发现组织残留或疾病时**才采（而 §534.2 正文写「at intervals to be determined by the Administrator」）。见 `siluriformes-origin-80fr75590` §二。

---

## 五、判废失控：三条款并引，且须「多次反复」

### 五种要核查的情形
| 序 | 情形 |
| --- | --- |
| a | 脓肿、溃烂、溃疡、囊肿、结节、或**包裹虫**（Abscesses, sores, ulcers, cysts, nodules, or encapsulated worms） |
| b | **瘀点状出血覆盖组织 50% 以上**（Red spots (petechial hemorrhages) covering more than 50 percent of the tissue） |
| c | 整鱼或加工品的**腐败或分解**证据（异味、组织发黏、褐至黄灰色） |
| d | 因病或**化学污染**导致的**异常严重畸形** |
| e | **到厂死鱼**呈病态、腐败或分解 |

(【14000】IV. I)

> **50% 是本指令唯一的量化阈值**，且只针对瘀点状出血，**不适用于其他四项**。

### 任务执行位置
取决于企业在**哪些工序**检查整鱼与鱼品的质量或可接受性，可能包括：**活鱼初筛**、**整鱼去内脏后**、**鱼片/修整/切块后**。(【14000】IV. I)

### 到厂死鱼的例外（极易误判）
「fish that die on the way to the establishment and are received with live fish are **not subject to condemnation**, unless they are in a **diseased or spoiled state**.」举例：渔船上带冰送达的死鱼，**只要未分解、无病态或腐败迹象，不判废**。(【14000】IV. I NOTE)

法源在 **§540.1**：非屠宰死亡的鱼不得进入官方企业厂区，**除非**事先取得 FSIS 前线主管许可；而「运输途中死亡、与活鱼同批送达、在厂内分拣处置」是法定例外。(【540】§540.1)

### 开 NR 的门槛：多次、反复 + 企业未剔除
只有当 CSI 发现**多次、反复**的失控实例，**且**企业的质量程序**未能**剔除呈上述状况的鱼或鱼品时，才开 NR 并引：

| 情形 | 引 |
| --- | --- |
| a–d | **9 CFR 539.1** |
| e（到厂死鱼病态/腐败/分解） | **9 CFR 540.1** |
| 全部 | **9 CFR 301.2(3)**（产品不宜食用） |

(【14000】IV. I)

原文另有一句反向限定：「**Infrequent incidences** of disease, spoilage or decomposition on individual fish or fish products **would not demonstrate noncompliance**.」——**偶发不构成不符合**。(【14000】IV. I)

⚠️ 这与 SPS 的「不完美 ≠ 不符合」是同一个逻辑：**状态瑕疵的偶发出现**不构成体系失效，构成失效的是**失控的反复出现 + 企业未拦截**。答「查到几条病鱼算不算违规」时，不能只看数量，要看**是否反复**与**企业质量程序有没有拦住**。

---

## 六、食品防护：不要求巡查养殖水体

- 按 **Directive 5420.1** 每季度执行 **1 次综合食品防护任务**；
- 「to observe as many food-defense practices as possible, but is **not expected to walk or drive around the waters** where fish are raised (e.g., ponds, raceways, or other bodies of water), **even if such bodies of water are on the establishment premises**」——**即使水体在厂区内，也不要求步行或驾车绕行巡查**；
- 任务第 1 题只考虑：企业是否有程序**防止未经授权进入厂区内的池塘或水道**；
- 不知道答案 → 在**周会**上与企业管理层讨论；
- 鱼类专属食品防护实践见 **Food Defense Guidelines for Siluriformes Fish Production and Processing**（本包未归档）。

(【14000】IV. H)

**这条对中国企业的意义**：如果有中美双方的联合检查或模拟审核，中方不要预设「美方会去看养殖塘」。食品防护的落点是**厂区内**的物理接近控制（门禁、围栏、标识），不是养殖水体本身。养殖水体的风险走 **Part 534 + HACCP 接收环节化学危害**那条线。

---

## 七、职责全景：一门十一项

| 项 | 任务 | 频次 | 依据 |
| --- | --- | --- | --- |
| IV. A | 检验验证任务 | **每班次** | 超时按 12,600.2 |
| IV. B | HACCP / SSOP / SPS / HAV / 经济与卫生性 | 按相关指令 | 5000.1（食品安全）、7000.1（非食品安全消费者保护） |
| IV. C | 企业档案维护 | 常态 | 5300.1 |
| IV. D | NR 写具体条款 | 随发现 | 416 / 417 / 530–555 |
| IV. E | 只验转致条款，不验禽类 | — | 边界规则 |
| IV. F | 开工前 SSOP 复核与观察 | 按 5000.4 | 5000.4 |
| IV. G | Review of Establishment Data **+ Part 534 记录** | 按任务 | 5000.2 + part 534 |
| IV. H | 食品防护综合任务 | **每季度 1 次** | 5420.1 |
| IV. I | Other Inspection Requirements（§539.1 / §540.1 处置） | 按任务 | 539.1 / 540.1 / 301.2(3) |
| IV. J | PHIS Labeling – Product Standards **+ 整鱼目视** | **每季度至少 1 次** | 541.7 + 14,010.1 |
| IV. K | 深加工企业 directed 标签任务 + inspector-generated 抽样 | 有疑虑时 | 14,010.1 |
| IV. L | Rules of Practice | — | 9 CFR part 561 |
| IV. M | 残留抽样 | 按 14,010.1 | 14,010.1 |

(【14000】IV. A–M)

**两个「每季度」不要混**：**标签任务每季度至少 1 次**（IV. J）与**食品防护每季度 1 次**（IV. H）是两个不同的任务，频率相同但目的不同。

---

## 八、和本包其他部分的接口

| 接口 | 要点 |
| --- | --- |
| **本指令 ↔ 14,010.1** | 主从关系。本卡讲职责与落点，抽样细节转 `sampling-14010.1`。**落点差异**：本指令 IV.J.b 给 **541.7**，14,010.1 XI.C 给 **531.1**，可并引。 |
| **本指令 ↔ Part 534** | IV.G 把 §534.2 水质、§534.3 用药、§534.4 运输从纸面条文变成 CSI 的实际查阅任务。⚠️ §534.2 是「Farmers … should monitor」的建议式表述，**无记录保存期限**。见 `siluriformes-subchapter-f-530-561`。 |
| **本指令 ↔ §539.1 / §540.1** | IV.I 的判废失控三条款并引。§539.1 是病鱼与掺杂鱼体清单，§540.1 是死鱼红线（非屠宰死亡鱼不得进厂，例外须 FSIS 前线主管许可或「途中死亡 + 同批送达 + 厂内分拣」）。 |
| **本指令 ↔ §541.7** | IV.J.b 的 NR 落点。§541.7(d)(2) 只有 Ictaluridae 可用 catfish。⚠️ 法规原文拼作 **Icataluridae**（错位），本指令拼作 Ictaluridae（正确）。见 `labeling-412-424-317`。 |
| **本指令 ↔ §561 / Part 500** | IV.L 明确 Rules of Practice 适用于鱼检验执法；§561.1 转致 Part 500。见 `fsis-verification-5000.1`、`ssop-416` §执法时间线。 |
| **本指令 ↔ GACC 附1** | **平行制度，不可互套**。中国侧十环节与附1-1～1-8 记录表走 `gacc-inspection-workbook`。 |
| **本指令 ↔ 80 FR 75590** | III.A 的法源。⚠️ **2015 年终版规则本体本包未归档**，只有 84 FR 59678（中国等效）与 2022 鲶鱼模型的转述。见 `siluriformes-china`。 |

---

## 九、十条易错点

1. **把本指令当成中国输美厂的义务来源**。它管美国境内的厂、执行人是 CSI。中国侧走 GACC 230 号公告与附1。
2. **以为美国鲇形目有宰前宰后检验 / 人道屠宰**。FMIA 603、604、603(b)、610(b)、605、623 **四节（六条援引）对鱼不适用**。风险控制改由 Part 534 + 接收环节化学危害控制 + HACCP 承担。
3. **以为「三种鱼」是鮰科的全部，或反过来说「只有这三种能标 catfish」**。法定边界是**科**（Ictaluridae）；这三种是**商业上最常见**的。杂交种明确被纳入。
4. **用「鲇形目形态七特征」去定到种**。那七条是**整目**特征，只能判断「是不是鲇形目」；定到鮰科/沟鲶/蓝鲶要 IPP Help 的检索表与图（本包未归档）。
5. **以为去头去皮后还能目视定种**。原文明确要求在**去头去皮之前**、在接收/暂养区/网箱/水池进行。去头去皮后只能走 `CG_FISH` 实验室抽样。
6. **以为查到的病鱼够多就该开 NR**。门槛是「**多次、反复**的失控 + 企业质量程序**未剔除**」；「Infrequent incidences … would not demonstrate noncompliance」。50% 的阈值只针对瘀点状出血一项。
7. **把到厂死鱼一律判废**。运输途中死亡、与活鱼同批送达的鱼，**只要未分解、无病态或腐败迹象，不判废**（§540.1 的法定例外）。
8. **把「验证范围 530–555」写成「530–561」**。原文用大写 **ONLY** 限定在 530–555；557（进口）、559（行政扣留）、560（州联邦）、561（程序规则）不是给企业设义务的条款。
9. **以为 CSI 会去绕池塘巡查**。食品防护任务明确「not expected to walk or drive around the waters … even if such bodies of water are on the establishment premises」。落点是厂区内物理接近控制。
10. **以为 Part 534 有水质记录保存年限**。§534.2 是「Farmers … should monitor」的建议式表述，**Part 534 无记录保存期限**；记录义务走 Part 320（经 §550 转致）。

---

## 十、缺口（本卡不给、须回源）

| 缺什么 | 在哪 | 本卡做法 |
| --- | --- | --- |
| **Part 301 全文**（§301.2(3)「unfit for human food」的措辞） | 9 CFR Part 301，本包未归档 | 只引条号，不引文字 |
| **80 FR 75590 全文**（2015 年终版规则本体） | 联邦公报，本包未归档 | 只引 21 U.S.C. 601(w)(2) 与 80 FR 75590 的转述 |
| **6 部下位指令**：12,600.2 / 5000.2 / 5300.1 / 5420.1 / 7000.1 / 5620.1 | 均未归档 | 只写指令号与用途，不写其表格与算法 |
| **IPP Help → Catfish Basics → Catfish Speciation** | FSIS 内网，未归档 | **三种鱼的名称与学名已给出**；形态检索表与图示没有 |
| **Food Defense Guidelines for Siluriformes Fish Production and Processing** | FSIS 指南，未归档 | 只写「鱼类专属食品防护实践见该指南」 |
| **鱼种鉴定的实验室方法** | FSIS Eastern / Western Lab | 不涉及 |
| **Figure 1–3 图示** | 源文件为图片占位 | 仅保留图题 |
| **§539.1 / §540.1 / §541.7 完整条文** | 本包有对应源，本卡只引条号 | 查源 |

**本卡不提供**：任何「查到几条病鱼算失控」「多少比例算不合格」的量化判定线（除原文唯一的 50% 瘀点出血）、任何残留或微生物限值、任何中国侧对标频次。

---

## 审计信息

- **事实回源**：全文逐节对撞【14000】原文。**FMIA 四节不适用**（III.A 四条援引）、**三种鱼名称与学名**（IV.J）、**鲇形目形态七特征**（IV.J）、**去头去皮前目视**（IV.J）、**两步处置与 541.7 落点**（IV.J）、**深加工企业 directed + inspector-generated**（IV.K）、**530–555 ONLY 边界**（IV.E）、**Part 534 记录查阅**（IV.G）、**五种情形与 50% 阈值**（IV.I）、**死鱼例外**（IV.I NOTE）、**三条款并引与「多次反复」门槛**（IV.I）、**食品防护不巡查水体**（IV.H）、**两个每季度**（IV.H、IV.J）——均可在原文定位到原句。
- **交叉核对**：§534.1–534.4 与 IV.G 逐项对应（【531-537】第 225–240 行）；§540.1 死鱼例外与 IV.I NOTE 一致（【540】）；§541.7(d)(2) 与 III.B / IV.J 一致（【541】）；§561.1 转致 Part 500 与 IV.L 一致（【561】）。**落点差异**（541.7 vs 531.1）经对撞确认为「实体条款 + 定义条款」的分工，非矛盾。
- **原件缺陷**：IV.I 节内部交叉引用「2 above」/「2. a. through d.」与转换件排版不一致，按语义理解为「五种情形 a–d」，**未代改原文**；Figure 1–3 为图片占位未提取；`$\rightarrow$` 已还原为 `→`。
- **版本**：Rev.1（2022-10-03），废止 2017-08-17 版。本版两处变化：删去「初始接管过渡」内容、新增「鱼种标签核验」指示（对应 IV.J、IV.K）。
- **蒸馏时间**：2026-12-02（第十七批补档）
- **源文档**：`sources/FSIS-Directive-14000.1-Rev1-2022-Fish-Establishment-CSI-Responsibilities.md`（新归档）、`sources/FSIS-Directive-14010.1-Rev2-2025-Siluriformes-Sampling.md`、`sources/9-CFR-Siluriformes-Parts531-537-2026eCFR.md`、`sources/9-CFR-Part-539-Mandatory-Dispositions-2026eCFR.md`、`sources/9-CFR-Part-540-Condemned-Inedible-2026eCFR.md`、`sources/9-CFR-Part-541-Marks-Labeling-2026eCFR.md`、`sources/9-CFR-Part-561-Rules-of-Practice-2026eCFR.md`