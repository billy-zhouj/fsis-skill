# 能力卡：农药残留容许量（40 CFR Part 180 Subpart C）

> 源文件简称：【180C】= `sources/40-CFR-Part-180-Subpart-C-Specific-Tolerances-2026eCFR.md`（eCFR 2026-11-30，729 页，428 条，1053 张表）｜【539】= `sources/9-CFR-Part-539-Mandatory-Dispositions-2026eCFR.md`｜【75590】= `sources/FR-2015-75590-Siluriformes-Final-Rule.md`｜【531-537】= `sources/9-CFR-Siluriformes-Parts531-537-2026eCFR.md`
> 说明：每条关键事实后标注 (【源】条款)。任何标注无法在源中找到的事实一律加 [待核实]。

## 定位

本卡解决「**某农药在某食品上的美国容许量是多少，怎么查，查到之后怎么用**」。

这是本包长期挂着的一句话终于有了底本：从建包起所有提到「农药限值看 40 CFR part 180」的表述（`siluriformes-china`、`siluriformes-subchapter-f-530-561`、`terminology-301-531`、`sampling-14010.1`、`csi-fish-14000.1` 都有这句），现在都能落到具体条文与具体数值上。

⛔ **三条方向边界，先划清再用**：

| 问题 | 正确落点 |
| --- | --- |
| **农药**残留限值 | **本件（40 CFR part 180）** |
| **兽药**（含抗生素）残留限值 | **21 CFR part 556**（已归档，见 `sources/21-CFR-Part-556-*.md`）——小心，**不在本件** |
| 孔雀石绿、结晶紫、硝基呋喃等**禁用物质** | **不在本件**。美国为「禁用、无容许量」，判定走**检出即违规** |
| **中国**的农药限值 | GB 2763 与农业农村部公告，**与本件不可互换** |
| 谁**设定**限值 | **EPA**（配合 FDA），**不是 FSIS**。FSIS 只做检测验证与判废 |

---

## A2 — 触发场景

### 用户会在什么情境下遇到这类问题？
- 问「输美鲶鱼某个农药的限量是多少」「这个数值在哪查」。
- 手上有 FSIS 的残留检测结果，要判断有没有超标、按什么判。
- 收到美方残留通报，想确认对方引的限值是不是现行值。
- 分不清「农药」与「兽药」：「氯氰菊酯的限量」和「恩诺沙星的限量」其实在两部规章里。
- 问「孔雀石绿在美国的限量是多少」——这是一个**问错了前提**的问题。
- 想知道饲水、塘泥、饲料里的农药与鱼体的容许量是不是一回事。

### 语言信号（用户的话里出现这些就应激活）
- 「40 CFR 180」「Part 180」「容许量」「tolerance」「MRL」「ppm」「农药残留」「有机氯」「菊酯」「毒死蜱」「孔雀石绿限量」「残留超标」「539.2」「subpart C」。

### 与相邻能力卡的区分
- `terminology-301-531`：掺假与错标**怎么定性**。本卡给的是「是否超标」的**标尺**。
- `sampling-14010.1`：**怎么抽、怎么送、不合格怎么落条**。本卡只给限值本身。
- `siluriformes-origin-80fr75590`：**为什么**限值设定权在 EPA/FDA。本卡给**限值在哪里**。
- `siluriformes-china` / `gacc-inspection-workbook`：中国侧制度，**平行不可互套**。

---

## 一、本件是什么、不是什么

### 是
- **EPA 规章**，现行 eCFR 2026-11-30 版，Subpart C 共 **428 条**（§180.101 至 §180.732）。
- **1053 张相容许量表**，每条按「Commodity / ppm」逐项给出。
- 每条标准四款结构：**(a) General**（一般容许量）→ **(b) Section 18 emergency exemptions**（FIFRA 第 18 条紧急豁免，多为 [Reserved]）→ **(c) Tolerances with regional registrations**（地区性登记）→ **(d) Indirect or inadvertent residues**（间接或无意残留）。

### 不是
- **不是 FSIS 规章**。FSIS 只在 **9 CFR 539.2(c)** 里转引它。
- **不是兽药限值**（那在 21 CFR part 556）。
- **不是豁免清单**（那在 **Subpart D**，本包未归档）。
- **不含定义**（Subpart A 的 §180.1 / §180.3 / §180.5 不在本件）。
- **不含作物组表**（§180.41 在 Subpart B，本包未归档）。
- **不规定检测频率、抽样方法、判废程序**（那些在 FSIS 侧：§539.2、Directive 14,010.1、10,800.1）。

---

## 二、三条通则（§180.101），查值之前必须先读

### (a) 时点：默认只管「收获前或屠宰前」施药

> 「The tolerances established for pesticide chemicals in this subpart C apply to residues resulting from their application **prior to harvest or slaughter**, unless otherwise stated.」

(【180C】§180.101(a))

**实务含义**：本 Subpart C 的容许量**默认针对作物生长或动物养殖期间的用药**。表里若出现 `postharvest` 字样的条目（如 §180.111 的「Almond, postharvest」「Barley, grain, postharvest」），那是该条**明文写出的例外**（收获后处理），不是通则的默认范围。

**对鲇形目的意义**：鱼的农药残留主要来自**养殖水体与饲料**（§534.2 要求监测水中的 suspended solids、organic matter、nutrients、heavy metals、**pesticides**、fertilizers、industrial chemicals），属于「屠宰前」暴露，与本通则的默认范围一致。(【531-537】§534.2)

### (a) 单位：ppm 是重量比，等于 mg/kg

> 「Tolerances are expressed in terms of **parts by weight of the pesticide chemical per one million parts by weight of the raw agricultural commodity**.」

(【180C】§180.101(a))

**换算**：**1 ppm = 1 mg/kg = 0.001 g/kg = 1 g/t**。

⚠️ **不要读成浓度**：ppm 在这里是**重量/重量**比（w/w），不是体积浓度（mg/L）。检测报告若给的是 mg/L（提取液浓度），须先按样品质量换算，不能直接与 ppm 限值比。

### (c) 方法：法定指向 FDA 的《Pesticide Analytical Manual》

> 「The analytical methods to be used for determining whether pesticide residues, including negligible residues, in or on raw agricultural commodities are in compliance with the tolerances established in this part 180 are identified among the methods contained or referenced in the **Food and Drug Administration's "Pesticide Analytical Manual"**…」

(【180C】§180.101(c))

**实务含义**：判定用哪套方法**不是任选**。这也解释了为什么 FSIS 的检测结果要与 EPA 容许量比对时，方法学的一致性是前提——不同方法的检出限与回收率会直接改变「超标」的结论。

⚠️ **PAM 本包未归档**，方法学细节须回 FDA。

### (b) 命名：优先用通用名

> 「The poisonous and deleterious substances … are named by their **common names** wherever practicable, otherwise by their chemical names.」

(【180C】§180.101(b))

**实务含义**：查表时**用农药的英文通用名（common name）**，不是商品名、不是中国通用名。如「毒死蜱」查 `Chlorpyrifos`、「氯氰菊酯」查 `Cypermethrin`。中英文名称对照不在法定条文里，本包不代拟。

---

## 三、怎么查一条限值：五步

### 第 1 步：确认物质是「农药」还是「兽药/禁用物」
- **农药**（杀虫剂、杀菌剂、除草剂、杀鼠剂等）→ 落在本件。
- **兽药 / 抗生素**（恩诺沙星、土霉素、氟苯尼考等）→ 落在 **21 CFR part 556**（已归档）。
- **禁用物质**（孔雀石绿、结晶紫、氯霉素、硝基呋喃类）→ 美国为禁用，**无容许量**，判定走**检出即违规**。**在本件里查不到这些**——查不到不是「漏了」，是「本来就不设」。

### 第 2 步：把物质名翻成英文通用名
本件按**农药通用名**排列（§180.101(b)）。用中国通用名或商品名查不到，不是「美国没设限值」。

### 第 3 步：在目录（428 条）里定位条号
本件开头有 428 条目录，格式为 `- **§ 180.xxx** 农药名; tolerances for residues.`。
⚠️ **条号不连续**：§180.101 之后是 §180.103、180.106、180.107、180.108…，**中间有空号**（撤销或保留）。查不到条号不代表没设限值——有的农药列在**作物组**下（经 Subpart B 的 §180.40/180.41），或已转入 **Subpart D** 的豁免。

### 第 4 步：在该条的四款里找对表
| 款 | 查什么 |
| --- | --- |
| **(a) General** | 一般容许量。**绝大多数情况查这里** |
| **(b) Section 18** | FIFRA 第 18 条紧急豁免下的容许量（多为 [Reserved]，即未设） |
| **(c) regional registrations** | **地区性登记**容许量，只在特定种植区有效（见下方第 5 步的注意） |
| **(d) Indirect or inadvertent** | 间接或无意残留（如轮作、飘移） |

⚠️ **同一条可能有多张表**（如 §180.111 的 (a) 与 (c) 各有表），**引用时必须说明是哪一款的表**。

### 第 5 步：在表里找 Commodity
- 表列为 `Commodity / ppm`；部分条为三列 `Commodity / ppm / Expiration-revocation date`。
- **Commodity 名称用的是美国作物术语**：既有具体品名（`Apple`、`Almond, hulls`），也有**作物组**（`Vegetable, fruiting, group 8`、`Grain, cereal, group 15`、`Caneberry, subgroup 13A`）。**作物组的成员表在 §180.41（Subpart B），本包未归档**——遇到组名须回 eCFR 查组成员。
- **水产/鱼类**：本件主要面向农作物与畜禽产品。鲇形目在表中的落点取决于该农药是否对「fish」设了条目；**不是每种农药都对鱼设了容许量**——没设的，按 FFDCA 408 条「不安全」处理（见第四节）。

⚠️ **三列表的 `Expiration/revocation date` 列**：表示该容许量**已设定撤销期**。值为 `None` 表示尚未设定撤销日期；有日期则表示**该日期后失效**。查值时必须看这一列——否则可能引一个已进入撤销程序的限值。

---

## 四、查到之后怎么用：三条判定链

### 链一：农药超标 → §539.2(c)(d) 判废
**9 CFR 539.2(c)** 规定农药残留须符合 **40 CFR part 180**；**(d)** 规定含超标残留的鱼及鱼制品**判废**。(【539】§539.2(c)(d))

**这条链的完整走法**：
1. 检测结果（mg/kg）；
2. 与【180C】该条该款的该 Commodity 容许量比对；
3. 超 → §539.2(c)(d) → 判废；
4. 若已进入流通 → Directive 14,010.1 XI.A：**该批全部视为掺杂**，并经主管渠道报 **District Office**。

(【539】§539.2；【14010】XI.A)

### 链二：掺假定性 → §531.1 Adulterated (2)(ii)
**§531.1 Adulterated (2)(ii)**：「If it is, in whole or in part, a raw agricultural commodity and such commodity bears or contains a **pesticide chemical which is unsafe within the meaning of section 408 of the Federal Food, Drug, and Cosmetic Act**」。(【531-537】§531.1)

**FFDCA 408 条 = 21 U.S.C. 346a**，其下位规章就是本件（Part 180 的 Authority 一栏写明「21 U.S.C. 321(q), **346a** and 371」）。所以「不安全 = 无法定容许量或超过容许量」，落到本件查。

### 链三：没有容许量怎么办
**本件查不到该农药对鱼的条目时**，不能推出「不限量」。按 FFDCA 408 条的逻辑，**未设容许量即属「不安全」**，除非适用 Subpart D 的豁免（本包未归档）。这与孔雀石绿的情形同一逻辑——**「没有限值」在美国法下的含义通常是「不得检出」，不是「随便」**。

⚠️ **这一条要谨慎表述**：Subpart D 的豁免清单本包没有，所以「未设容许量 → 一律不安全」这个推论**可能因豁免而中断**。**答「某农药无容许量是否就不能有残留」时，必须先确认它是否在 Subpart D 的豁免清单里**——本包查不了这一层。

---

## 五、本件对鲇形目的实际可用度（诚实评估）

| 场景 | 本件能不能答 |
| --- | --- |
| 某农药对「fish」设了容许量吗 | ✅ 能查（若该条有 fish 类 Commodity 条目） |
| 某农药对「Cattle, meat byproducts」的容许量 | ✅ 能查（表中确有畜禽副产品条目，如 §180.211 的「Goat, meat byproducts」） |
| 某农药的作物组包含什么 | ⛔ **不能**（§180.41 作物组表在 Subpart B，未归档） |
| 某农药是否**豁免**设定容许量 | ⛔ **不能**（Subpart D，未归档） |
| 相关农药的**累加**判定 | ⛔ **不能**（§180.3，Subpart A，未归档） |
| **零容许量**的含义与适用 | ⛔ **不能**（§180.5，Subpart A，未归档） |
| 兽药（抗生素）限值 | ⛔ **不能在本卡答**（21 CFR part 556 已归档，转 `veterinary-tolerances-556`） |
| 孔雀石绿等禁用物限值 | ⛔ **不存在限值**，不是「查不到」 |

**结论**：本件能回答「**某个已列名的农药、对某个已列名的 Commodity 的容许量数值**」这一件事，而且答得准确。**超出这个范围的，一律要回源**。这是本卡最重要的诚实边界。

---

## 六、八条易错点

1. **把「40 CFR part 180」当成兽药限值的出处**。**农药**在本件（Part 180）；**兽药/抗生素**在 **21 CFR part 556**。这在 §539.2 里是 (c) 与 (b) 两款，**分得很清楚**，混了就是条号错。
2. **去本件查孔雀石绿、结晶紫、氯霉素、硝基呋喃的限值**。**这些在美国是禁用物，不设容许量**，本件里查不到是正常的。判定走**检出即违规**，不是「不超过某数值」。
3. **把 ppm 读成浓度（mg/L）**。ppm 在 §180.101(a) 明确是**重量/重量比**（每百万重量份），等于 **mg/kg**。检测报告若是提取液浓度，须先换算。
4. **以为本件默认覆盖收获后的残留**。§180.101(a) 明确默认只管「**prior to harvest or slaughter**」，**除该条另有说明**；表里出现 `postharvest` 是**明文例外**，不是通则。
5. **查值时忽略三列表的 `Expiration/revocation date`**。该列有日期表示这个容许量**已进入撤销程序或已定期失效**；`None` 才是未设撤销期。引一个正在撤销的限值，结论会错。
6. **用中文通用名或商品名去查**。本件按**英文农药通用名**排列（§180.101(b)）；查不到先换英文名，别急着下「美国没设限值」的结论。
7. **以为「无容许量」就等于「随便」「不限量」**。FFDCA 408 条的逻辑是**未设容许量即属「不安全」**。⚠️ 但这一推论**可能被 Subpart D 的豁免中断**，而 Subpart D 本包未归档——所以答这一层必须先确认豁免状态。
8. **以为本件能答作物组、豁免、累加、零容许量**。**都不能**：作物组表在 §180.41（Subpart B）、豁免在 Subpart D、累加规则在 §180.3、零容许量在 §180.5（均 Subpart A/B/D，本包未归档）。本件只答「某农药 × 某 Commodity 的数值」。

---

## 七、缺口（本卡不给、须回源）

| 缺什么 | 在哪 | 影响 |
| --- | --- | --- |
| **Subpart A**（§180.1 定义、**§180.3 相关农药累加**、§180.4 例外、**§180.5 Zero tolerances**、§180.6 乳蛋肉禽政策声明） | 本包未归档 | ⚠️ **累加判定与零容许量做不了** |
| **Subpart B**（§180.7–180.41，含 **§180.40 作物组**、**§180.41 作物组表**） | 本包未归档 | ⚠️ **遇到作物组名称时无法确定成员** |
| **Subpart D**（免于设定容许量） | 本包未归档 | ⚠️ **「某农药是否豁免」答不了**，直接影响第 4 节链三 |
| **Subpart E**（不要求容许量或豁免的农药） | 本包未归档 | 同上 |
| **21 CFR part 556**（兽药耐受量） | ✅ 已归档 | §539.2(b) 的落点，兽药限值见 `veterinary-tolerances-556` |
| **FDA《Pesticide Analytical Manual》** | 本包未归档 | §180.101(c) 法定方法，**方法学细节做不了** |
| **40 CFR part 158 / 170 / 156**（登记数据、农业用工、标签） | 未归档 | 与限值判定无直接关系 |
| **中英文农药名称对照** | 法定条文无此内容 | 本卡不代拟，须用权威译名表 |

**本卡不提供**：任何「中国 vs 美国」限值对照、任何未在条文中列明的数值、任何超出条文的判定阈值、任何关于豁免状态的结论。

---

## 审计信息

- **事实回源**：§180.101 (a)(b)(c) 三条通则逐句对撞【180C】；四款结构（General / Section 18 / regional registrations / Indirect or inadvertent）经抽查 §180.103、§180.111、§180.211、§180.215、§180.206 等多条确认；`postharvest` 例证取自 §180.111；三列表 `Expiration/revocation date` 经 18 处样本确认；`None` 值含义经样本确认。§539.2(c)(d)、§531.1 Adulterated (2)(ii)、§534.2、§180.101 与 FFDCA 408（21 U.S.C. 346a）的对应关系逐处核对（Part 180 的 Authority 一栏写明 346a）。
- **数值校验**：以 §180.103 Captan 为样本，从原 PDF p.12 提取 8 组 `commodity / ppm` 对，与本文件逐行比对，**7 组逐字命中，第 8 组（Caneberry, subgroup 13A / 25.0）在文件中确认存在**（初次比对未命中系抽样正则截断所致，非文件错误）。
- **同批材料取舍**：另有一份 MinerU 转换的 Part 180 全 Part（7-1-15 版），经量化检查其 880 个 `<table>` 中 **71.7% 行数 ≤15**、commodity 与数值行互相串扰、§180.1 各款被冲散，**不作为限值依据**，未单独归档；其价值仅在于记录 Subpart A/B/D/E 的条号存在，已写入本件 `covers` 与 `limitation`。
- **原件缺陷**：本件为 eCFR 打印版 PDF 文本层提取，commodity 与数值在原文中**分行排布**（非真表格）；还原为 GFM 表时按「commodity 行 + 数值行」成对匹配，理论上存在极少数错配可能，**引用具体限值须核原页**。表脚注保留在表后未并入表格。多子表条款（如 §180.111）按段落顺序排列，引用须核所属款项。
- **蒸馏时间**：2026-12-02（第二十批补档）
- **源文档**：`sources/40-CFR-Part-180-Subpart-C-Specific-Tolerances-2026eCFR.md`（新归档，729 页 / 428 条 / 1053 表）、`sources/9-CFR-Part-539-Mandatory-Dispositions-2026eCFR.md`、`sources/FR-2015-75590-Siluriformes-Final-Rule.md`、`sources/9-CFR-Siluriformes-Parts531-537-2026eCFR.md`、`sources/FSIS-Directive-14010.1-Rev2-2025-Siluriformes-Sampling.md`