# 能力卡：兽药残留耐受量（21 CFR Part 556）

> 源文件简称：【556】= `sources/21-CFR-Part-556-New-Animal-Drug-Tolerances-2026eCFR.md`（eCFR 2026-11-30，37 页，106 条）｜【180C】= `sources/40-CFR-Part-180-Subpart-C-Specific-Tolerances-2026eCFR.md`（农药，第二十批）｜【539】= `sources/9-CFR-Part-539-Mandatory-Dispositions-2026eCFR.md`｜【531-537】= `sources/9-CFR-Siluriformes-Parts531-537-2026eCFR.md`
> 说明：每条关键事实后标注 (【源】条款)。任何标注无法在源中找到的事实一律加 [待核实]。

## 定位

本卡解决「**某兽药在美国的残留限量是多少、鲶鱼能用哪些药、检出多少算超标**」。

上一批补完 **40 CFR Part 180**（农药）之后，**9 CFR 539.2 的两条限值转引现在全部落地**：

| §539.2 款 | 查什么 | 落到哪 | 本包状态 |
| --- | --- | --- | --- |
| **(b)** | **兽药 / 抗生素** | **21 CFR part 556** | ✅ **本批（本卡）** |
| **(c)** | **农药** | **40 CFR part 180** | ✅ 第二十批（`pesticide-tolerances-180C`） |

⛔ **方向边界，先看清再用**：

| 想查什么 | 去哪查 |
| --- | --- |
| **兽药 / 抗生素**耐受量 | **本件（21 CFR part 556）** |
| **农药**耐受量 | **40 CFR part 180**（另一份） |
| **孔雀石绿、结晶紫、氯霉素、硝基呋喃** | **两处都没有**。美国禁用，**无耐受量**，判定走**检出即违规** |
| **某药是否批准用于鲶鱼** | **不是本件能答的** → 查 **21 CFR part 529**（水产养殖用药，本包未归档） |
| **中国**的兽药残留限值 | GB 31650 与农业农村部公告，**不可互换** |
| 谁**设定**限值 | **FDA**（配合 EPA），**不是 FSIS** |

---

## A2 — 触发场景

### 用户会在什么情境下遇到这类问题？
- 问「氟苯尼考在鲶鱼上的美国限量是多少」「土霉素能检到多少」。
- 手上有 FSIS 的残留检测结果，要判断是否超标、按什么判。
- 想知道「鲶鱼养殖能用哪些药」。
- 收到美方残留通报，想核实对方引的耐受量是不是现行值、是不是适用于该物种。
- 分不清 ppm / ppb / ppt，或把「Not required」当成「没规定」。
- 看到某药写着「Zero」，不确定是「不得检出」还是「检出即违规」。
- 问「孔雀石绿在 Part 556 里怎么查」——这是一个**问错了地方**的问题。

### 语言信号（用户的话里出现这些就应激活）
- 「21 CFR 556」「耐受量」「tolerance」「ADI」「MRL」「µg/kg」「ppb」「ppt」「氟苯尼考」「土霉素」「磺胺」「奥美普林」「氯胺-T」「Not required」「Zero」「标记残留」「靶组织」「休药期」「539.2(b)」。

### 与相邻能力卡的区分
- `pesticide-tolerances-180C`：**农药**那一半（40 CFR 180）。本卡是**兽药**这一半。
- `terminology-301-531`：掺假与错标**怎么定性**（§531.1 Adulterated (2)(i) 管兽药残留）。本卡给**是否超标**的标尺。
- `sampling-14010.1`：**怎么抽、怎么送、不合格怎么落条**。本卡只给限值。
- `siluriformes-origin-80fr75590`：**为什么**限值设定权在 FDA/EPA。本卡给**限值在哪里**。

---

## ⭐ 一、鲶鱼直接相关的 6 条耐受量（本卡最有用的部分）

这是本包此前**完全没有**的内容。以下数值已与原件逐条核对：

| 条号 | 药物（中/英） | 对鱼的耐受量 | 靶组织 | 标记残留（marker residue） | ADI |
| --- | --- | --- | --- | --- | --- |
| **§ 556.283** | **氟苯尼考** Florfenicol | **鲶鱼（Catfish）肌肉靶组织 1 ppm**<br>另有：淡水养殖温水性**非**鲶鱼类与鲑科 肌肉/皮 1 ppm | 肌肉（鲶鱼） | **florfenicol amine** | 10 µg/kg 体重/日 |
| **§ 556.500** | **土霉素** Oxytetracycline | **鱼类（Finfish）肌肉连带可食时的皮 2 ppm** | 肌肉（带皮） | — | — |
| **§ 556.640** | **磺胺间二甲氧嘧啶** Sulfadimethoxine | **鲶鱼与鲑科 可食组织 0.1 ppm** | 可食组织 | — | — |
| **§ 556.490** | **奥美普林** Ormetoprim | **鲑科与鲶鱼 可食组织 0.1 ppm** | 可食组织 | — | — |
| **§ 556.118** | **氯胺-T** Chloramine-T | **鱼 肌肉/皮靶组织 0.9 ppm** | 肌肉/皮 | **对甲苯磺酰胺**（para-toluenesulfonamide） | 5 µg/kg 体重/日 |
| **§ 556.304** | 促性腺激素 Gonadotropin | **鱼 可食组织 Not required** | 可食组织 | — | — |

(【556】各条款)

### ⚠️ 这张表不能当「鲶鱼允许用药清单」用

三条限制必须同时记住：

1. **有耐受量 ≠ 已批准用于该物种**。本件只列**已设定耐受量**的药物；某药能否用于鲶鱼，要看 **21 CFR part 529**（水产养殖用兽药）与 **part 558**（饲料用兽药）。**本包未归档这两部。**
2. **耐受量只对已批准（或条件批准）的物种与生产类别有效**（§556.5(a)）。跨物种套用是错的——即使同一个药。例如 §556.283 里牛肝 3.7 ppm 与鲶鱼肌肉 1 ppm 是**两套不同对象**。
3. **全部耐受量指未烹制组织**（§556.5(b)）。比对时不能拿熟制品数据。

### §556.490 与 §556.640 常被配对使用
奥美普林 0.1 ppm 与磺胺间二甲氧嘧啶 0.1 ppm 是水产常用的**增效磺胺组合**（两者常同时投用）。本件两条并列给出、数值相同，正是这个用法。(【556】§556.490、§556.640)

---

## 二、必须懂的四个法定定义（§556.3）

### 2.1 三档单位的明文换算
| 单位 | 原文定义 | 等价 |
| --- | --- | --- |
| **ppm** | parts per million | **µg/g = mg/kg** |
| **ppb** | parts per billion | **ng/g = µg/kg** |
| **ppt** | parts per trillion | **pg/g = ng/kg** |

**换算**：1 ppm = 1000 ppb = 1 000 000 ppt。(【556】§556.3)

⚠️ 这份比 40 CFR 180 写得细——那边只说「重量比」，本件把三档换算直接写进定义。**引用时用哪档就跟原文哪档**，别自己换成中国常用的 µg/kg。

### 2.2 `Not required` 是法定状态，不是「没规定」
> 「**Not required**, in reference to tolerances in this part, means that at the time of approval:
> (1) **No withdrawal period was necessary** for residues of the drug to deplete to or below the concentrations considered to be safe, or an adequate withdrawal period was inherent in the proposed drug use, and there was a rapid depletion of residues, so there was no concern about residues resulting from misuse or overdosing; or
> (2) No withdrawal period was necessary because **the drug was poorly absorbed or metabolized rapidly** so as to make selection of an analyte impractical or impossible.」

(【556】§556.3)

**含义**：`Not required` 是**批准时的一个确定结论**——要么残留会安全快速消退，要么根本选不出分析物。**它不是「法律上不限量」，也不是「可以不查」**；它意味着该药在该物种上**不设数值门槛**。

### 2.3 `Zero` 是「检出即不安全」
> 「**Zero**, in reference to tolerances in this part, means **any residues detected in the edible tissue renders it unsafe**.」

(【556】§556.3)

**含义**：`Zero` 是**美国版的零容忍法定表述**，**不需要再找限值数值**——只要检出，即不安全。

⚠️ **`Zero` 与 `Not required` 是两个极端，最容易混**：
- **`Zero`** = 检出即不安全（**最严**）。
- **`Not required`** = 无需设定耐受量（残留会安全消退，或选不出分析物）。

⚠️ **`Zero` 与「禁用物质」也不是同一类**：`Zero` 的药物**在本件里有条有款**（如 §556.110 Carbomycin 的鸡、§556.500 的某些条目等）；而孔雀石绿、氯霉素这类**连条都没有**，它们不在 Part 556 里。

### 2.4 `Target tissue` 与 `Edible tissues` 是两个概念
- **`Edible tissues`** = 「**muscle, liver, kidney, fat, skin with fat in natural proportions, whole eggs, whole milk, and honey**」——**七类可食组织**的封闭清单。
- **`Target tissue`** = 「the edible tissue selected to **monitor** for residues」——**选定用于监测**的那一类。

(【556】§556.3)

**为什么这个区分重要**：§556.5(c) 规定——**靶组织残留 at or below tolerance，即表明该受检动物的全部可食组织（除乳与蛋另有说明）安全**；**但若某耐受量未明确绑定靶组织，则该耐受量只对指明组织有效，不得外推**。(【556】§556.5(c))

**对鲶鱼的实际影响**：§556.283 的鲶鱼条目明确写「**Muscle (target tissue)**」——**肌肉是靶组织**，所以肌肉达标即可外推其他可食组织。而 §556.640 / §556.490 写的是「**Edible tissues**」而非某单一靶组织，属于**对整个可食组织设限**的表述，读法与前者不同。

---

## 三、§556.5 四款通则

| 款 | 内容 | 实务含义 |
| --- | --- | --- |
| **(a)** | 耐受量**只对已批准（或条件批准）的物种与生产类别**有效；批准用法见 21 CFR part 516/520/522/524/526/529/558 | **跨物种套用是错的** |
| **(b)** | 全部耐受量指**未烹制组织** | 不能拿熟制品数据比对 |
| **(c)** | 靶组织达标 → 全部可食组织安全；**未绑定靶组织者不得外推** | 见 2.4 |
| **(d)** | FDA 要求申办方提交 **practicable method**，用于确定耐受量、休药期与其他使用限制 | 方法学是限值的前提 |

(【556】§556.5)

---

## 四、条目结构与怎么查

### 每条的固定结构
```
§ 556.xxx 药物名.
(a) Acceptable daily intake (ADI).   ← 部分条另有 Acute reference dose (ARfD)
(b) Tolerances.                       ← 按物种 → 组织 → 数值，含 [Reserved] 占位
(c) Related conditions of use.        ← 指向 21 CFR part 516/520/522/524/526/529/558
```

(【556】各条款)

### 五步查法
1. **确认物质是「兽药」还是「农药」还是「禁用物」** —— 兽药查本件，农药查 40 CFR 180，禁用物两处都没有。
2. **把药名翻成英文** —— 本件按**英文药物名**字母序排列（Albendazole → Zoalene）。中国通用名与英文名对照不在法定条文里，本包不代拟。
3. **在目录（106 条）里定位条号** —— 条号不连续（§556.34 之后是 556.36、556.38…），空号不代表没设限值。
4. **在 (b) 款里找对物种那一行** —— 注意 `[Reserved]` 是占位（该物种未设或已撤销），不是数值。
5. **看 (c) 款确认批准状态** —— (c) 指向的 Part 决定该药在该物种上是否被批准使用。**这一步不能省**（见第一节的三条限制）。

---

## 五、查到之后怎么用：三条判定链

### 链一：兽药超标 → §539.2(b)(d) 判废
**9 CFR 539.2(b)** 规定抗生素或其他药物残留须在 **21 CFR part 556** 耐受量（或 21 U.S.C. 360b(a)(6) 进口耐受量）之内；**(d)** 规定含超标残留的鱼及鱼制品**判废**。(【539】§539.2(b)(d))

完整走法：
1. 检测结果 → 换算到原文单位（ppm / ppb / ppt）；
2. 与【556】该条 (b) 款、该**物种**、该**组织**的数值比对；
3. 超 → §539.2(b)(d) → 判废；
4. 已进入流通 → Directive 14,010.1 XI.A：**该批全部视为掺杂**，经主管渠道报 **District Office**。

### 链二：掺假定性 → §531.1 Adulterated (2)(i)
**§531.1 Adulterated (2)(i)**：「If it bears or contains (by reason of administration of any substance to the live animal or otherwise) **any added poisonous or added deleterious substance**（other than one which is: (A) A pesticide chemical…; (B) A food additive; or (C) A color additive…）」。(【531-537】§531.1)

**注意这个结构**：兽药残留属「**added** substance」→ 落 (2)(i)；**农药**被 (2)(i) 的 (A) 项排除，改落 (2)(ii)。所以**兽药与农药在 §531.1 里走的是不同款**——(2)(i) 与 (2)(ii)。这与 §539.2 的 (b)/(c) 分流是**同一套逻辑的两个层面**。

### 链三：`Zero` 与「禁用物」怎么判
- **某药在本件里被标为 `Zero`** → 该药在该物种的法定耐受量就是「检出即不安全」→ 检出即违规，按 §539.2(b)(d) 判废。
- **孔雀石绿、结晶紫、氯霉素、硝基呋喃** → **本件与 40 CFR 180 都没有条目** → 无耐受量 → 按 FFDCA 属不安全 → **检出即违规**。

⚠️ 两者**结论相同但路径不同**：`Zero` 有法定条文支撑；禁用物是「**没有条文**」本身构成不安全。答「为什么不能有残留」时，前者引 §556.xxx，后者引 FFDCA 512 / 禁用规定——**不能都说成「Part 556 规定为零」**。

---

## 六、九条易错点

1. **把本件当农药限值出处，或去本件查孔雀石绿**。**兽药 → 本件**；**农药 → 40 CFR part 180**。这是 §539.2 的 (b) 与 (c) 两款之别。而孔雀石绿、结晶紫、氯霉素、硝基呋喃**两处都没有条目**——禁用无耐受量，查出即违规。
2. **把「有耐受量」当成「已批准用于鲶鱼」**。本件只列**已设耐受量**的药；某药能否用于鲶鱼要看 **21 CFR part 529**（外加 part 558），本包未归档。**这两个问题必须分开答**。
3. **跨物种套用耐受量**。§556.5(a) 明确只对已批准的**物种与生产类别**有效。§556.283 里牛肝 3.7 ppm 与鲶鱼肌肉 1 ppm 是两套对象，不能混。
4. **拿熟制品数据比对**。§556.5(b)：全部耐受量指**未烹制组织**。
5. **把 `Not required` 当成「不限量」「没规定」**。它是法定状态：残留会安全快速消退，或药物吸收差/代谢快以致选不出分析物。**它与 `Zero` 是两个极端。**
6. **把 `Zero` 与禁用物说成同一类**。`Zero` 的药物**在 Part 556 里有条有款**，只是限值为「检出即不安全」；禁用物**连条都没有**。两者的法条路径不同。
7. **把 ppm / ppb / ppt 混算**。§556.3 给的是法定换算：**1 ppm = 1000 ppb = 1 000 000 ppt**；ppm = mg/kg、ppb = µg/kg、ppt = ng/kg。别自己按中国习惯换算后再引。
8. **忽略 `Target tissue` 与 `Edible tissues` 的区别**。§556.283 鲶鱼写的是「Muscle (**target tissue**)」→ 肌肉达标可外推其他可食组织；而 §556.500 写「muscle（with adhering skin when edible）」，§556.640 / §556.490 写「Edible tissues」——读法不同。§556.5(c) 规定**未绑定靶组织者不得外推**。
9. **把 (b) 款里的 `[Reserved]` 当成数值**。`[Reserved]` 是占位——该物种该组织**未设**或**已撤销**耐受量，不是「零」。

---

## 七、缺口（本卡不给、须回源）

| 缺什么 | 在哪 | 影响 |
| --- | --- | --- |
| **21 CFR part 529**（水产养殖用兽药批准用法） | 本包未归档 | ⚠️ **「某药是否批准用于鲶鱼」答不了**——这是第一节三条限制里的第 1 条 |
| **21 CFR part 516 / 520 / 522 / 524 / 526 / 558**（各类剂型与饲料用批准用法） | 未归档 | 每条的 (c) 款指向这些 |
| **21 CFR part 500 subpart E**（致癌化合物） | 未归档 | §556.3(b) 指向 |
| **21 CFR part 530**（超标签使用） | 未归档 | §534.3 引用 |
| **21 U.S.C. 360b**（FFDCA 512 条） | 未归档 | 新兽药申请与进口耐受量的法源 |
| **禁用物质清单**（孔雀石绿等） | **不在本件** | 判定走「检出即违规」，须回 FDA 禁用规定 |
| **FSIS 残留检测方法与判定程序** | Directive 10,800.1 / 14,010.1 / FSIS 实验室，部分未归档 | 抽样与判废流程 |

**本卡不提供**：任何「中国 vs 美国」限值对照、任何未在条文中列明的数值、任何「某药能否用于鲶鱼」的推定、任何超出条文的判定阈值。

---

## 审计信息

- **事实回源**：§556.3 全部定义逐条对撞（ADI / ARfD / Edible tissues / Marker residue / Not required 两情形 / ppb / ppm / ppt / Residue / Target tissue / Tolerance / Total residue / µg/kg / Zero）；§556.5 四款逐句核；**6 处鱼/鲶鱼条目**逐条与原件对读（§556.118 / 283 / 304 / 490 / 500 / 640），§556.283 氟苯尼考的「Catfish. Muscle (target tissue): 1 ppm」与「Freshwater-reared warmwater finfish (other than catfish) and salmonids. Muscle/skin (target tissue): 1 ppm」已逐字核对。§539.2(b)(c)、§531.1 Adulterated (2)(i)/(2)(ii) 的对应关系逐处核。
- **数值校验**：以 §556.283 氟苯尼考为样本，从原 PDF p.17 提取原文，与归档件逐行比对，**完全一致**。
- **提取难点处理**：`get_text()` 默认顺序会使标题成批提前、正文错位（初次提取 106 条中 46 条标题后不接内容）；改用 `get_text('blocks')` 按坐标（y 再 x）重排后，**106 条全部正确归属、零错位**。页眉页脚清除五类共 25 处。详见源文件《校勘补记》第一节。
- **原件遗留**：§556.3 的定义按字母序排列但被 §556.5 标题切开（`ppb` 及其后各词排在 §556.5 标题之后），本件**保留原相对顺序未强行归位**，查定义时须注意跨过该标题。
- **蒸馏时间**：2026-12-02（第二十一批补档）
- **源文档**：`sources/21-CFR-Part-556-New-Animal-Drug-Tolerances-2026eCFR.md`（新归档，37 页 / 106 条）、`sources/9-CFR-Part-539-Mandatory-Dispositions-2026eCFR.md`、`sources/40-CFR-Part-180-Subpart-C-Specific-Tolerances-2026eCFR.md`、`sources/9-CFR-Siluriformes-Parts531-537-2026eCFR.md`、`sources/FR-2015-75590-Siluriformes-Final-Rule.md`、`sources/FSIS-Directive-14010.1-Rev2-2025-Siluriformes-Sampling.md`