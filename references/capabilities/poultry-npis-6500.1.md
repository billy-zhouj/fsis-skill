# 能力卡：NPIS 宰后检验与 ready-to-cook 验证（FSIS Directive 6500.1 Rev.1）

> 源文件简称：【6500.1】= `sources/FSIS-Directive-6500.1-Rev1-2023-NPIS-Post-Mortem-RTC.md`（FSIS Directive 6500.1 Rev.1，2023-08-17 签发，**2023-09-18 起执行**，16 页 / 5 章 + 1 附件）｜【381】= `sources/9-CFR-Part-381-Poultry-2026eCFR.md`｜【6100.3】= `sources/FSIS-Directive-6100.3-Rev2-2023-Poultry-Inspection.md`｜【381卡】= `references/capabilities/poultry-381.md`｜【6100卡】= `references/capabilities/inspection-directives-6100.md`
> 说明：每条关键事实后标注条款/页码。任何标注无法在源中找到的事实一律加 [待核实]。

## 定位

**这是什么**：NPIS（New Poultry Inspection System，新禽检验系统）的**宰后操作指令**——教 IPP 在 NPIS 企业怎么做**线上宰后剖检（CI）**、**线下验证（VI）**、**线速验证**、**ready-to-cook（RTC）验证**。

**三层关系**：

| 层 | 文件 | 回答什么 |
| --- | --- | --- |
| 法条 | 9 CFR Part 381（§381.65/.69/.76/.83/.87/.91） | 企业义务与判定标准 |
| 一般禽检操作 | 6100.3 Rev.2 | **非 NPIS 企业**的宰前宰后；⚠️ **其仅第 IV、VI 节适用全部企业含 NPIS** |
| **NPIS 专项操作（本卡）** | **6500.1 Rev.1** | **NPIS 企业**宰后全流程：CI/VI/IIC 分工、10 只抽样、RTC 记录 |

⛔ **物种边界**：本指令只管**家禽**（young chickens + all turkeys + SIP waiver 的其他禽类）；牲畜走 6100.1/6100.2/6100.6。

⚠️ **指令是给 FSIS 员工（IPP/CSI/IIC）的作业文件，不给企业直接设义务**；引用时须与它执行的 9 CFR 条文并引。

---

## A2 — 触发场景 / 语言信号

- 「NPIS 宰后怎么查」「CSI 和 CI 是什么分工」「10 只抽样几次」「每班几个 10-bird check」。
- 「Sep/Tox 要不要判废」「粪污染零容忍」「ingesta 算不算粪污染」。
- 「NPIS 线速 140 还是 55」「零容忍验证任务在 PHIS 哪里」。
- 「RTC 验证查什么、记录六要素」「avian leukosis 2023 年后还判不判废」。
- 「avian leukosis / 禽白血病 / 88 FR 55909 / FPS 与 RTC 的区别 / 6100.3 不涵盖 NPIS 的部分」。

---

## ⭐ 一、NPIS 是什么，本指令从哪来（第一章）

- **立法背景**：2014-08-21 最终规则 **79 FR 49565** 设立 NPIS，适用于**幼鸡与全部火鸡**；NPIS 与 SIS、NELS、NTIS、传统制**并存不是替代**。其他禽类可按 **SIP（76 FR 41186，2011-07-13）waiver** 申请在 NPIS 下运行；生效日 = 企业在 NPIS 下运行之日。
- **本版变化（Rev.1）**：澄清 **IIC 职责**；**删除**幼鸡 avian visceral leukosis 群检程序；**删除** skin leukosis 判废标准。取消 2017-02-01 版。
- ⭐⭐ **88 FR 55909（2023-08-17 终规，2023-09-18 生效）撤销四条 leukosis 判废规则**：
  1. 撤销 **§381.82**（avian leukosis complex 判废整胴）；
  2. 撤销 **§381.36(f)(3)**（NPIS 幼鸡 leukosis 检查区要求）；
  3. 撤销 **§381.76(b)(6)(iv)**（avian visceral leukosis 检查程序）；
  4. 修改 **§381.87**：任何受肿瘤影响的器官/部位**可修切**，未受影响部分可检后放行。
  → **2023-09-18 起 avian leukosis 是可修切（trimmable）条件**，CI 按其他病灶/肿瘤同样处理。

---

## 二、CI 线上宰后剖检（第二章 II）⭐ 核心

### 2.1 站位与分工

- 每条 evisceration line 配 **一名 CSI 做线上 CI** + **一名 CSI 做线下 VI**，两者**轮换相等**；NPIS 企业的检验员受双训。
- ⚠️ **CSI 无权降线速**，但可为自身安全、接报紧急危险、或需即时阻止掺假/不卫生产品时**停线**；线速问题报 IIC（第三章 II）。
- CI = **chiller 前固定站位**、企业完成全部分拣/修切/再加工**之后**（§381.76(b)(6)(ii)(A)）对**每只**连续目视，聚焦**食品安全**。

### 2.2 五种必须停线、hang back 的胴体（p.3）

1. 粪或 Sep/Tox 污染；
2. 有值得**整胴判废**的非食品安全疾病条件；
3. 到 CI 站时**未开膛未去内脏**（uneviscerated）；
4. CI 无法判定是否整胴判废（→ hang back 待 IIC 判定）；
5. **DOA**（§381.71(a)）征象——Condemn，重启线后通知 IIC 按 **6100.3** 核验企业防 DOA 控制。

### 2.3 食品安全缺陷的处置与 NR 规则（p.3–4）⭐⭐ 易错

- **粪污染 / Sep/Tox**：停线 → hang back 判废或再加工 → 移出后重启线 → **转 VI 岗后开 NR，当且仅当企业的 CCP 或其他监控位于 CI 站之前**。
  - NR 引用：Sep/Tox 引 **§381.76(b)(6)(ii)(C) + §381.83**；粪污染引 **§381.65(f) + §381.65(g)**。
  - 用 **PHIS Poultry NPIS Zero Tolerance Food Safety Verification task** 记录。
- ⚠️ **CCP 在 CI 站之后 → CI 不开 NR**：改由 IIC 或其指定人通知企业并按 HACCP 写入位置做 PHIS 任务，核验 §381.65(f)(g)(h) 与分拣程序（另见 **Directive 6420.5**）。
- ⭐ 对比记忆：**VI 的 10 只零容忍抽样**——**不论 CCP 在哪都写 NR**（见 §3.2）。同样发现，CI/VI 的 NR 规则相反。

### 2.4 11 类整胴判废条件（p.4–5）

| # | 条件 | 条款 |
| --- | --- | --- |
| 1 | 结核 | §381.81 |
| 2 | 广泛性气囊炎 | §381.84 |
| 3 | 广泛性 IP（炎性过程） | §381.86 |
| 4 | 寄生虫侵染（或病灶示侵染） | §381.88 |
| 5 | **转移性肿瘤或因大小/位置/性质波及胴体**；角化棘皮瘤**融合成片** | §381.87 |
| 6 | 广泛性挫伤 | §381.89 |
| 7 | 尸体（cadavers） | §381.90 |
| 8 | 过度损毁 | §381.91(a) |
| 9 | 过度烫伤 | §381.92 |
| 10 | 火鸡骨髓炎复合症（TOC）伴全身性紊乱证据 | §381.86 |
| 11 | 其他广泛到无法修切/挽救的条件 | — |

### 2.5 呈现（presentation）四要求（p.5，§381.76(b)(6)(iii)）

1. 每只胴体（除 §381.170(b)(22) 的 major portions）**单挂一镣**；
2. **双跗关节（hocks）均在镣内**（有的话）；
3. **背侧面朝向检验员**；
4. **摆动最小**。
→ 达不到即为「无法逐只充分检验」信号，CI 报 IIC。

### 2.6 其他

- 判废数记 **FSIS Form 6000-36**（只记数不记原因）；eAuthentication 账号登录。
- CI 发现 persistent unattended 非食品安全修切/加工缺陷 → 报 IIC（判定见第六章）。

---

## 三、VI 线下验证（第二章 III）⭐⭐

### 3.1 范围

HACCP 体系验证（按 Directive 5000.1）：书面程序（防粪污染入冷器、防 Sep/Tox 入冷器）写入 HACCP 并执行；SSOP、SPS、GCP；另按 **§381.76(b)(6)(ii)(B)**  offline 检查**全部 parts**、OFLR/OLR 效果（§381.91(b)）、报废胴体对应 viscera/feet/necks 处置（§381.76(b)(6)(iii)(E)）。

### 3.2 ⭐ 零容忍食品安全抽样（10 只制）

- **频次**：**每日每 evisceration 线每班 8 次 10 只检查**（约每小时一次）；多线大厂可由 IIC 排随机时刻。
- **抽样**：CI 站前**随机抽 10 只**，在 **prechill VI 站**离线检查。
- **四步检法**（p.6）：① 外侧背部（hocks、腿背、尾区、背、翅上侧）→ ② 外侧前部（翅下、胸、腿前）→ ③ 内侧（内表面、腹脂肪瓣）→ ④ 颈瓣与胸前入口区。
- **判定**：粪按**附件 1** 三要素识别；Sep/Tox 按 **§381.83** 判废标准。
- **符合**：PHIS 任务标「Inspection Completed」，引 §381.76(b)(6)(ii)(C) + §381.83 + §381.65(f)。
- **不符合**：通知 + **写 NR**（粪引 §381.65(f)；Sep/Tox 引 §381.83 + §381.76(b)(6)(ii)(C)；两者同现三引齐引）——**无论 CCP 位置**。
- **纠正核验**：按企业程序落点选任务——HACCP plan → PHIS Slaughter HACCP Verification（§417.3(a)）；Sanitation SOP → Operational Sanitation SOP Review and Observation（§416.15）；其他前提程序 → §417.5(a)(1)。
- **Sep/Tox 胴体由 VI 判废**并记 6000-36。
- ⭐ **10 只组内 >2 只整胴判废级疾病 → 写 NR**，描述 + 引疾病条款 + 引 **§381.76(b)(6)(ii)(A)** 指分拣无效。

### 3.3 major portions 与 OLR/OFLR

- **major portions（§381.170(b)(22)）**：缺部件的胴体，或横切后**前段至少一翅+胸、后段至少一腿+背**者；OFLR/挽救后须**回到 CI 站前的 evisceration 线**（§381.76(b)(6)(ii)(B)）。
- **其他全部 parts**（腿、翅、大腿、胸、背、quarter…）须以 HACCP 内书面流程保证**可供离线 inspection**，VI/IIC **单层摆放、基本免手**目视；做不到 → NR + 声明「该产品不得获得检验之利益」。

---

## 四、IIC 职责（第三章）⭐

### 4.1 线速验证（III.II）⭐⭐

- 上限：**幼鸡 140 只/分钟（§381.69(a)）**、**火鸡 55 只/分钟（§381.69(b)）**。
- ⭐ **物理方法实测**；上限为整数，**测出分数向上取整**；超速 → PHIS Other Inspection Requirements 任务开 NR 引 §381.69 并降速。
- 无法逐只计数的厂 → 企业建程序证明不超速（如数镣具校准电子计数器）。
- **§381.69(c) 兜底**：呈现方式、禽群健康、persistent unattended 缺陷影响逐只剖检 → **IIC 降线速**；涉禽群健康且 IIC 非 VMO 时**须咨询 VMO**；NR 引 §381.69(c) + §381.76(b)(6)(iii)。
- CCP 在 CI 站后、书面程序失控（如靠再加工而非预防污染）→ **IIC 降速至持续受控**（§381.69(c)）并开 NR。

### 4.2 判定与趋势

- **判定终责在 IIC**；hang back 的胴体由 IIC 宰后复检；非 VMO 时 Veterinary disposition 咨询 frontline supervisor / 寻求 pathology lab；判定相关性可用 **IPP Help 的 Multi-Species Disposition Guide（Poultry Post-Mortem）**。
- IIC **审 NR 找趋势**：重复出现「未按判废条件先分拣处置」→ 分拣程序失控（§381.76(b)(6)(ii)），有 linkage 按 Directive 5000.1 处理。
- **TOC**：火鸡企业须有受训员工识别 TOC 病灶并判群阳性；阳性群的火鸡**挽救性修切去灶**后放行。
- 按管理层请求（§381.103）提供 **9061-2 Poultry Condemnation Certificate**（PHIS ADR 生成）。
- NPIS **设施专项要求**（§381.36(f)、§381.76(b)(6)(i)）按需核验，不合 → PHIS Other Inspection Requirements 任务开 NR。

---

## 五、表单与 PHIS 任务（第三章 IV）

| 表单/系统 | 用途 | 关键规则 |
| --- | --- | --- |
| **FSIS Form 6000-36**（NPIS Lot Tally） | 记判废数 | 只在「**No. Condemned by FSIS**」列画记号；**不记原因**；CCP 在 CI 站后的粪污染发现画在表底 **Special Survey codes** |
| **PHIS ADR** | 屠宰总数与判废总数 | 进总屠宰数、FSIS 判废数、企业处置数；**不报判废类别** |
| **FSIS Form 6510-7**（Poultry Lot Information） | 批次数据 | 与 ADR 配套 |
| **FSIS Form 9061-2** | 判废证书 | **PHIS ADR 生成**；企业与 IIC/指定人双签，企业方留存；**当前财年 + 1 财年** |
| **PHIS Poultry NPIS Zero Tolerance Food Safety Verification task** | 零容忍抽样 | ⭐ **NPIS 专用**，替代旧 Poultry Zero Tolerance Verification |
| **PHIS Poultry Ready-to-Cook task** | RTC 验证 | ⭐ **NPIS 专用**，替代 Poultry Finished Product Standards |
| ~~Poultry Finished Product Standards~~ / ~~Poultry Zero Tolerance Verification~~ | — | ⛔ **NPIS 企业停用**；SIS/NELS/NTIS 继续 FPS |

---

## 六、RTC 验证（第四章）⭐⭐

### 6.1 标准四选一（企业自定，记录中明示）

1. HIMP 试点制定的 **OCP 标准**；
2. FPS 法规参数（§381.76(b)(3)(iv)）；
3. SIP waiver 允许的替代 FPS 程序；
4. 其他 OCP 绩效标准/缺陷标准——**出版研究或企业自做的科学/统计研究**（引用研究须简述并留存支持材料）。

NPIS 企业**必须维持记录**证明屠宰作业产品符合 RTC 定义（§381.76(b)(6)(ii)(D)）；SIS/NELS/NTIS 继续 FPS。

### 6.2 记录六要素（routine PHIS Poultry RTC task 核验，p.12–13）

① 支撑 RTC 的数据（SPC 图、HACCP 记录等）；② 监测点位置（如 pre-chill 与 post-chill 两站）；③ **监测频率**（示例：pre-chill 每线每班至少每 2 h 一次、post-chill 每线每班至少 2 次；须写明样本量与频次）；④ 监测的 OCP 不符合项/加工修切缺陷定义；⑤ **评价标准**（上限）；⑥ 超标时的纠正措施。

### 6.3 directed task 与 persistent/unattended

- **Directed PHIS Poultry RTC task 仅由 IIC 或其指定人指派**。
- **persistent** = 缺陷持续重复发生（成排或成簇、明显/严重/众多、影响产品可用性；例：深部组织疹痂、多只嗉囊断裂示停食不当或设备对齐问题）。
- **unattended** = 企业有机会应对但未有效纠正。
- CI/VI 报 persistent unattended 缺陷 → IIC 评估（看 CI 站胴体 / 指派 directed task）；directed task 中发现食品安全缺陷 → 转相应食品安全任务处置。
- **NR 情形**：无记录或记录缺六要素 → NR 引 §381.76(b)(6)(ii)(D) + §381.1；**超评价标准或超标未纠正** → 同引 NR；呈现失控影响逐只剖检 → IIC **降速**，NR 引 **§381.69(c) + §381.1 + §381.76(b)(6)(ii)(A)**。
- **升级**：系统性失效的 NR 关联；管理层不愿/不能重建控制 → 通知 DO；**DO 书面通知**重复不符合可能导致 **§500.2 regulatory control**（经济掺假/错标或生产条件使 FSIS 无法判定）。

---

## 七、附件 1：粪便识别 vs ingesta（p.16）

| | 粪便 feces | 食糜 ingesta |
| --- | --- | --- |
| 颜色 | 黄→绿→棕→白各色阶 | 随饲料而变 |
| 质地 | **半固态到糊状** | **固态或颗粒状**，有时带消化液 |
| 组成 | 可含可不含植物材料 | **可识别的植物材料** |

⭐ **§381.65(f) 不适用于 ingesta**——但零容忍检查中发现 ingesta 仍须**通知企业移除**。

---

## 八、十条易错点

1. **把 6100.3 的宰后段套到 NPIS 企业**。⚠️ 6100.3 **只有第 IV 节（宰前）与第 VI 节（疾病补充）适用全部企业含 NPIS**；NPIS 宰后全走 **6500.1**。
2. **以为 leukosis（禽白血病）2023 年后仍整胴判废**。88 FR 55909 后（2023-09-18）**可修切**；§381.82/§381.36(f)(3)/§381.76(b)(6)(iv) 已撤销。
3. **把「零容忍」理解成微生物零**。NPIS 零容忍 = **零可见粪污染 + Sep/Tox**，是 §381.65(f)/§381.83 的判定层面，不是 Salmonella/Campylobacter 抽样零。
4. **CI 与 VI 的 NR 规则相反**：CI 写 NR **仅当 CCP 在 CI 站之前**；VI 的 10 只抽样**无论 CCP 在哪都写 NR**。
5. **把 140/55 bpm 当所有禽厂线速**。那只是 **NPIS** 上限；传统在 §381.67、NTI 在 §381.68；且 §381.69(c) IIC 可依呈现/过程控制**降速**。
6. **忽略 fraction rounded up**：线速实测取整向上，140.1 即超。
7. **把 CSI 当能降线速的人**。CSI 只能**停线**（安全/紧急/阻止掺假），**降线速是 IIC 的权力**。
8. **在 NPIS 厂用 FPS 任务**。NPIS 停用 Poultry Finished Product Standards 与 Poultry Zero Tolerance Verification 两个 PHIS 任务，改用 **NPIS Zero Tolerance Food Safety Verification + Poultry RTC**。
9. **把判废原因写进 6000-36 / ADR**。NPIS 下**只记数不记原因、不报类别**——这是 NPIS 与 SIS 表报最大的差别。
10. **把 ingesta 当粪污染开 NR**。§381.65(f) 不适用于 ingesta；正确动作是通知企业移除。

---

## 九、缺口（本卡不给、须回源）

| 缺什么 | 现状 |
| --- | --- |
| **FSIS Directive 6110.1**（GCP 验证，6500.1 正文引用） | ⚠️ 未归档 |
| **FSIS Directive 6420.5**（粪/肠致病菌书面程序验证，6500.1 正文引用） | ⚠️ 未归档（注意 6420.2 粪/内容物/奶控制**是另一份**，勿混） |
| **9 CFR §381.1 RTC / Giblets 定义完整条文** | ✅ 已随 Part 381 归档，条文层查 `poultry-381` |
| **SIP waiver 实务**（76 FR 41186；NPIS 对其他禽类的豁免申请） | 条文规则已见 §381 与本卡 §一，具体样本未归档 |
| **6600.1（NSIS 猪）、6100.4（SRM）、6240.1、6000.1、6420.2** | ⚠️ 均未归档 |

**本卡不提供**：NPIS 下某企业是否合规的认定、具体 PHIS 界面操作截图、HACCP plan 模板、家禽人道处置依据（走 6100.3 第 IV 节 + §381.80）。

---

## 审计信息

- **事实回源**：16 页 PDF 元数据与封面一致（6500.1 Rev.1，8/17/23，注明 9/18/23 起执行）；覆盖 5 章 + 1 附件；页界 `<!-- p.N ===== -->` 16 处齐全；原文封面标题 "NEW POULTRYINSPECTION SYSTEM" 漏空格为原件形态，未改。
- **关键句核对**：**37 条关键句回源 36 条精确命中**；1 条 MISS 为原文 "6000­36" 软连字符跨行，已回原文确认内容在位。
- **条款核对**：§381.65(f)(g)(h)、§381.69(a)(b)(c)、§381.71(a)、§381.76(b)(6)(i)(ii)(iii)、§381.81–92、§381.91(a)(b)、§381.103、§381.170(b)(22)、§417.3(a)/§417.5(a)(1)/§416.15、§500.2 均核到原句。
- **FR 核对**：79 FR 49565（2014 NPIS 终规）、88 FR 55909（2023 leukosis 撤销）、76 FR 41186（SIP）逐字核对。
- **蒸馏时间**：2026-12-03（第四十一批补档）
- **源文档**：`sources/FSIS-Directive-6500.1-Rev1-2023-NPIS-Post-Mortem-RTC.md`（新归档，16 页 / 5 章 + 1 附件）