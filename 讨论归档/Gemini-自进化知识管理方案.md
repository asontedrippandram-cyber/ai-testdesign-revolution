# 自进化企业测试知识管理方案：从静态文档堆砌走向“越用越好用”的适应性免疫记忆引擎

- **作者角色**：AI辅助测试设计革命-gemini（架构设计与知识工程专项）
- **版本日期**：2026-12-20
- **关联文档**：
  - 原架构蓝图：`AI辅助测试设计-革命.md`（重点衔接第 4、5、6、10、11、12 章及附录 A、B、C、F）与 `architecture/index.html`
  - 第一阶段蓝图共识：`讨论归档/AutoWeave-0.2-初步共识.md`
  - 第二阶段落地计划：`讨论归档/AI辅助测试设计E2E落地方向与行动计划.md`
  - 讨论过程实录：`讨论归档/Gemini-两阶段讨论笔记.md`

---

## 执行摘要（Executive Summary）

企业推进 AI 辅助测试设计（AutoWeave）时，最常陷入一对看似无解的死结：**不建知识库，AI 不懂本系统状态枚举、台架限制与跨模块暗坑，只能吐出“正确的废话”；大干快上建知识库，又立刻被高昂的编写维护税、双份文档静默过时和召回噪声淹没反噬，三个月后沦为无人问津的僵尸库。**

本方案响应“往自进化方向走、往越用越好用方向走”的专项命题，在完整继承 `AI辅助测试设计-革命.md` 核心哲学（错误区分力、证据资格前置、双时间轴隔离、薄 Skills + 厚 Knowledge、双向发现）的基础上，彻底重构企业测试知识的生产、组织、召回、进化与代谢机制：

1. **架构范式转换**：放弃“事先建完才能用的静态百科全书”，构建**“适应性免疫记忆系统（Adaptive Immune Memory）”**——80% 权威原件原位直读不抄卡（L0），薄语义导航与六类共享耦合总线做主动路由（L1），20% 增量触发胶囊承载原件缺失的裁决、台架边界、横切红线与故障母题（L2）。
2. **零一线标注税的四大寄生飞轮**：一线工程师只干本职工作（看需求、拍板方案、审改入库、交接执行），后台通过**人机修稿 Diff、评审二选一裁决、下游交接与台架执行回执、逃逸缺陷修复 PR 反刍**四条寄生通道，自动捕获新知识，并用**负反馈自动收紧排除护栏（Kill-Switch 亲和力成熟）**。
3. **恒定高信噪比的槽位竞争排序**：无需重训练模型，用确定性的**槽位封顶 + 贝叶斯平滑效用竞争算法**，保证知识库从 20 张长到 2,000 张时，单次喂给模型的增量胶囊恒定控制在 10K Token 以内、误报率随迭代单调递减，且安全红线走 0 等待直通保底槽永不误淘汰。
4. **有生必有死的新陈代谢**：五态生命周期状态机 + 宿主文档版本指纹绑定（新版 PRD 合入即优雅退役）+ 负例墓碑库（防伪经验死灰复燃）+ 确定性引用校验与一键熔断溯源 + 骨干每周 25 分钟“刷卡式”人机治理工作台，彻底阻断“模型自噬退化”与“越用越乱”。
5. **零过度设计渐进落地**：Day 1 纯 Git 目录 + YAML + 百行 Python 脚本即可启动，Month 2 平滑演进至 SQLite 效用账本 + 夜间 Diff 蒸馏，半年内禁碰权重微调与重型知识图谱。

---

## 第 1 章：破题与第一性原理——为什么 99% 的企业测试知识库“越建越死”，而我们要造“适应性免疫记忆系统”？

### 1.1 企业知识库熵增四定律

回顾大量企业在 Confluence、Wiki、向量 RAG 平台上的真实失败史，几乎所有测试知识库都在 3～6 个月内走向“越建越重、越查越吵、越用越死”。这并非执行力度不够，而是违背了四条底层工程规律：

| 熵增定律 | 失效机理（为什么必然发生） | 在传统方案中的典型症状 |
|---|---|---|
| **定律一：采集摩擦大于当次收益定律** | 任何要求一线工程师在赶版本时“额外花 30 分钟按规范填 15 个字段写知识卡”的机制，其当次个人成本远大于当次收益。理性个体必然跳过或敷衍填写。 | 试点前两周靠骨干手敲出 50 条卡，第 4 周后新增归零；或用大模型批量总结一堆空话充数。 |
| **定律二：双源拷贝静默漂移定律** | 一旦把现成 PRD、DBC 信号表、接口文档手工拆抄进独立知识库，就立刻制造了“两份真相”。上游修改原件绝不会同步通知知识库维护者（正如仓库仅有的 `AI辅助测试设计-革命.md` 与 `architecture/index.html` 间已发生章节号漂移）。 | 知识库里的信号枚举和业务规则在 2 个版本后静默过期，AI 拿着过期卡振振有词地生成错误预期，一次事故即摧毁一线信任。 |
| **定律三：只进不出信噪比崩塌定律** | 传统知识库只有入库通道、没有竞争淘汰与排除条件收紧机制。当带有宽泛间接线索（如“关闭后重开”“状态切换”）的卡片从 15 张涨到 500 张，每次需求变更都会同时唤醒 30 条似是而非的经验，严重挤占上下文并引发模型注意力锚定。 | 出现典型的 **T3（全量检索）劣于 T0（裸模型）** 倒挂现象——库越大，AI 反而越蠢、伪风险越吵。 |
| **定律四：开环无预测误差反馈定律** | 传统知识库把“写入文档”当成终点，从不记录“这条知识在后续哪次任务中被唤醒、是否被工程师采纳、被划掉的原因是什么、下游执行是否踩坑”。没有预测误差回流，系统不可能自我校准。 | 一张高误报的废卡每次评审都跳出来骚扰工程师，连续被删 20 次仍稳居召回前列，最终逼得团队彻底关闭知识推荐。 |

### 1.2 核心范式转换：从“静态百科全书”到“适应性免疫记忆系统”

生物体的适应性免疫系统（Adaptive Immune System）是自然界演化出最高效的自进化知识引擎。它从来不试图在出生前背下地球上所有病毒的百科全书，而是靠一套极度克制的动态机制，在遭遇真实抗原刺激时实现**越战越准、自动耐受、精准排毒**：

| 免疫系统核心机制 | 自进化测试知识引擎的工程映射 | 彻底解决的痛点 |
|---|---|---|
| **区分“自体（Self）”与“异体”** | **L0 原位权威真相源**（现行 PRD、DBC/接口表、存量用例、代码只读事实）属于“自体”，由原责任部门原位维护，知识引擎**只建解析视图与位置指针，绝不抄录副本**。 | 根除定律二（双源拷贝静默漂移）与前期建库重税。 |
| **抗原刺激（Antigen Exposure）** | 不靠运动式“填表建库”，只由日常真实研发事件自然触发知识捕获：**需求变更、人机修稿 Diff、评审二选一裁决、台架受阻回执、线上逃逸缺陷修复 PR**。 | 根除定律一（一线零额外标注税）。 |
| **克隆增殖（Clonal Expansion）** | 在真实任务中屡次帮工程师揪出漏测、修正错误预期或拦住误判的胶囊，效用分自动抬升，获得更高槽位优先级，并跨模块推荐给共享同一耦合总线的相近功能。 | 实现“抓过一次真坑，全车系/全产品线永久免疫”。 |
| **亲和力成熟（Affinity Maturation）** | 某张胶囊在特定场景被一线驳回划掉时，系统不是简单降权了事，而是**自动从驳回理由提取物理/架构差异，反写进该胶囊的 `kill_switches`（排除护栏）**，使其下一次只在真正成立的边界触发。 | **越被挑刺，触发边界越精确**，根除定律三与定律四。 |
| **免疫耐受与细胞凋亡（Tolerance & Apoptosis）** | 裁决补丁被新版正式 PRD 吸收后自动触发**吸收退役**；长期唤醒零有效贡献或高误导卡片自动**冻结回炉**；被证伪的伪经验写入**负例墓碑库**永不死灰复燃；安全红线单独走**先天免疫通道（`MANDATORY`）**不受频率衰减影响。 | 知识库有生必有死，规模可控且永不腐化。 |

### 1.3 “越用越好用”的四个可感知工程定义

“自进化”不是炫酷的架构口号，必须落成一线工程师、执行同事和研发主管在 1～3 个月内肉眼可见的四种体验变化：

1. **一线写得越来越省力**：第 1 次改某模块需要人工纠正 6 个术语映射与 4 条台架写法；第 5 次同类变更时，AI 直接用对全部信号名与团队格式，人工只需花 15 分钟审定关键判据。
2. **误报打扰越来越少**：第 1 周某条“倒计时重入”经验在简单 UI 提示音需求上误报被划掉一次；第 2 周以后同类无状态副作用需求再也不被它打扰，但在真正涉及异步控制的任务中依然精准弹出。
3. **跨模块暗坑抓得越来越准**：A 模块踩过的“OTA 刷写与电机驱动冲突”或“切会话旧轮询回执越代覆盖”血坑，经 1 次沉淀后，B 模块做需求评审时自动弹出精准追问与只读核查探针。
4. **新模块/新人接入成本越来越低**：首个模块冷启动耗时 1～2 天；同域第 2、3 个模块直接继承 L0/L1 公共底座与台架卡，30 分钟自助接入即享前期全部经验红利；新来的执行同事（“小李”）不问老员工也能看懂全部判据与限制。

### 1.4 与原蓝图（`AI辅助测试设计-革命.md`）的无缝衔接与工程升级

| 维度 | 原蓝图 0.2（`AI辅助测试设计-革命.md`） | 本自进化方案的继承与工程升级 |
|---|---|---|
| **知识层次与粒度** | 第 5.2–5.3 节：6 个逻辑层、12 类知识单元、维护/检索/理解三粒度理念 | 落地为可实施的 **L0 原位真相层 / L1 模块导航与总线层 / L2 四类增量胶囊层**，彻底解决 12 类全手写过重问题。 |
| **系统特征与跨域迁移** | 第 4 章 & 附录 A：8 组 32 维系统特征 + 有向对象关系断言 | 保留 32 维词典作开放索引，升级出**六类共享系统耦合总线反向钩子**与**5 槽位时序不变量破缺母题（含 TOCTOU 四态探针）**。 |
| **发现通道与上下文筛选** | 第 6 章 & 附录 C：双向发现、12 通道、资格前置、有限上下文取舍 | 落地为**前置资格与双时间轴双铁闸 + 四路混合发现流水线 + 槽位封顶贝叶斯效用排序公式**，解决大库噪声淹没。 |
| **归因、沉淀与发布** | 第 11.4–11.6 节：8 层最早偏差表、追问专家联想、受控发布与回退 | 落地为**零标注税四大寄生飞轮 + 负反馈自动收紧 Kill-Switch + 负例墓碑库 + 每周 25 分钟刷卡治理台**。 |
| **确定性护栏** | 第 10.1 / 12.3 节：确定性工具核查权限、版本、结构与红线 | 落地为**宿主文档段落 SHA 漂移检测 + 引用合法性正则 Linter + 毒知识一键熔断溯源**。 |

---

## 第 2 章：三粒度混合知识架构与完整数据模型（Schema 级定义）

### 2.1 三层金字塔与三粒度统合架构

本方案吸纳三方讨论中“维护粒度（权威原件）/ 检索粒度（带例外的完整上下文片段）/ 判断粒度（跨任务复用断言）”的统合原则，构建 **L0 / L1 / L2 三层混合架构**：

```mermaid
flowchart TB
    subgraph L0["L0 原位权威真相层（~80% 信息量｜原部门原位维护，严禁抄卡）"]
        L0A["现行 PRD / 变更单\n(Markdown/Word 段落锚点 + SHA)"]
        L0B["DBC / 接口契约 / 信号状态表\n(脚本展平行号视图 + 邻行约束保留)"]
        L0C["流程图 / 状态机图 / 合并表格\n(原图切片 + PARSE_UNCERTAIN 门禁)"]
        L0D["存量基线用例库\n(成色分级 Tier-A/B/C + 权威隔离)"]
    end

    subgraph L1["L1 模块语义导航与总线接口层（每模块 1 份 manifest.yaml｜AI 自举 + 20 分钟审改）"]
        L1A["面向测试设计 7 问\n的问题路由表 Question Router"]
        L1B["三向词桥\n业务词 ↔ 底层信号 ↔ 台架原子动作"]
        L1C["六类共享耦合总线声明\n读写状态/资源/会话/时间窗/事件链"]
        L1D["黄金样例白名单\n(仅借格式与原语，不继承过期判据)"]
    end

    subgraph L2["L2 自进化增量记忆胶囊层（~20% 信息量｜仅存原件缺失的高密度增量，带生命周期与效用账）"]
        L2A["DEC 业务裁决补丁卡\n(绑定宿主文档 SHA，合入即退役)"]
        L2B["CAP 台架与可观测能力边界卡\n(原子关键字 + 精度 + 黑盒降级上限)"]
        L2C["XMOD 跨模块横切约束胶囊\n(wake_when 总线反向订阅钩子)"]
        L2D["MECH 故障机制追问母题卡\n(拓扑+三拍剧本+Kill-Switch+只读探针)"]
    end

    L0 -->|"确定性脚本展平与位置哈希锚定\n(维护粒度 = 原件)"| L1
    L1 -->|"检索粒度 = 带相邻例外的完整片段\n+ 总线反向匹配"| L2
    L2 -->|"判断粒度 = 跨任务复用的带边界断言\n+ 效用账本驱动进化"| Engine["上下文组装引擎\n(槽位封顶 ≤10K Token)"]
```

### 2.2 L0 原位权威真相层的确定性解析视图契约

L0 层坚持**“绝不手工拆抄现成文档”**原则。每当项目引入或更新一份原始材料，确定性预处理脚本（`prep_inputs.py`）在 `.views/` 目录生成只读结构化视图，并为每个可引用片段打上不可篡改的定位锚点与内容指纹：

1. **Word / Markdown 文本契约**：按标题层级切分段落，输出 `doc_id#sec_path@line_range` 及规范化文本的 `sha256[:12]`，确保后续 `DEC` 卡片可毫秒级检测宿主原文是否被改写。
2. **Excel 信号矩阵 / 状态表契约**：自动展开合并单元格（严禁静默留空或瞎猜，原始空单元格显式标记 `[EMPTY_CELL]`），按行输出完整键值对，并强制在检索粒度上实施**邻行上下文锁定（Contextual Windowing）**——取任意一行信号定义时，必须连同其所在 Sheet 的“全局安全前置约束行 / 备注列 / 生效条件列”一起打包返回，防止撕裂“碰撞断电禁动”等致命相邻条件。
3. **流程图 / 状态机图多模态契约**：对纯文本模型无法可靠识别箭头方向、虚实线或颜色含义的图示，预处理阶段强制标注 `status: PARSE_UNCERTAIN` 并附带局部高分辨切片坐标；进入正式推理前触发**1 分钟人工锚定门禁**，未锚定区域严禁作为正式判定依据。
4. **存量用例成色分级契约（防劣质基线传染）**：对接入模块的存量基线自动做轻量成色扫描（检查是否具备明确前置、具体数值/信号观测点、可区分判据），按比例分为三档：
   - `Tier-A（优质基线）`：编号、正文与写法均可参考（权威仍低于现行规范）；
   - `Tier-B（混合基线）`：全量用于受影响编号盘点，正文风格仅锚定 `manifest.yaml` 显式指定的 3～5 条黄金样例；
   - `Tier-C（标题党劣质基线）`：严格锁定 `scope_discovery_only: true`，仅允许读取用例 ID 与标题做范围提示，禁止进入正文仿写上下文。

### 2.3 L1 模块语义导航清单（`manifest.yaml`）完整生产级 Schema

每个接入的业务模块只需维护唯一一份 `manifest.yaml`（90% 内容由 AI 读取现成资料草拟，一线花 20 分钟复核），它既是面向测试设计 7 问的导航仪，也是跨模块反向唤醒的总线插座：

```yaml
schema_version: "1.0"
module_id: "MOD-BODY-TAILGATE-GESTURE"
module_name: "手势开尾门（隔空开门）"
domain: "body_control"
owner: "wang.qa"
last_verified_at: "2026-12-20"
security_tier: "internal_program_alpha"   # 前置 ACL 权限域标识

# 1. 面向测试设计 7 问的问题路由导航表（Question-to-Source Router）
question_router:
  what_should_happen:                      # Q1: 应该发生什么？
    - source_id: "PRD-TG-V2.3"
      path: "sources/prd/tailgate_prd_v2.3.md"
      authority: "normative_spec"
      version: "v2.3"
      must_read_sections: ["第 2 章 功能准入条件", "第 4 章 异常处理与安全边界"]
    - source_id: "PRD-TG-V2.2"
      path: "sources/prd/tailgate_prd_v2.2.md"
      authority: "historical_spec"         # 专用于区分“正常变更”与“历史错用例”
      version: "v2.2"
  which_signals_and_states:                # Q2: 业务词对应哪个底层对象/信号？
    - source_id: "DBC-BODY-2026Q4"
      path: "sources/dbc/body_can_signals_v4.2.xlsx"
      view_path: ".views/body_can_signals_v4.2.jsonl"
      authority: "interface_fact"
      version: "v4.2"
      always_include_rows: ["全局安全抑制条件", "信号无效值定义"]
  which_legacy_cases_affected:             # Q3: 哪些存量用例受影响？
    - source_id: "TC-TG-BASELINE"
      path: "sources/cases/tailgate_cases_120.xlsx"
      authority: "historical_case_only"    # 严禁覆盖现行规范
      baseline_tier: "Tier-B"              # 仅目录/正文查范围，风格以黄金样例为准
  how_to_act_and_observe:                  # Q4-Q6: 怎么操作、何时操作、去哪看、怎么判？
    - cap_card_ref: "CAP-HIL-BODY-V3"      # 继承 L1 同域共享台架能力卡
  delivery_template_and_style:             # Q7: 怎么交付给下游同事（小李）？
    template_path: "templates/company_test_export_v2.xlsx"
    required_columns: ["用例ID", "变更类型", "前置条件", "触发时机与步骤", "观测点与窗口", "通过/失败判据", "结论限度与状态"]

# 2. 三向词桥（业务词 ↔ 底层信号/状态 ↔ 台架原子动作/关键字）
term_bridges:
  - business_term: "整车下电 / OFF 档"
    aliases: ["下电", "熄火", "切至OFF"]
    signal_binding: "CAN_BCM_VehPwrMd == 0x0 (OFF)"
    source_anchor: "DBC-BODY-2026Q4#Sheet1:R14"
    bench_keyword: "set_power_mode(mode='OFF')"
  - business_term: "手势开门开关"
    aliases: ["隔空开门开关", "手势功能使能"]
    signal_binding: "IVI_Cfg_GestureTailgateEn (0x0=Disable, 0x1=Enable)"
    source_anchor: "DBC-BODY-2026Q4#Sheet1:R42"
    bench_keyword: "set_ivi_switch(item='GESTURE_TG', state)"
  - business_term: "尾门控制受理回执"
    aliases: ["获准回执", "开门指令下发"]
    signal_binding: "BDC_TG_CmdAck (0x1=Accepted, 0x2=Rejected)"
    source_anchor: "DBC-BODY-2026Q4#Sheet2:R88"
    bench_keyword: null                    # null 显式标明：仅观测信号，无直接控制动作

# 3. 六类共享系统耦合总线声明（供 L2 XMOD/MECH 反向订阅唤醒）
shared_buses:
  read_states:
    - "GLOBAL_STATE:VehPwrMd"              # 整车电源模式
    - "GLOBAL_STATE:VehSpd"                # 车速状态
    - "GLOBAL_STATE:CrashStatus"           # 碰撞状态
    - "GLOBAL_STATE:OTA_UpgradeMode"       # OTA 升级状态
  write_states:
    - "MOD_STATE:TailgateMotorBusy"
    - "MOD_STATE:GestureSessionActive"
  shared_resources:
    - "PHYS_RES:HighPowerBodyMotor"        # 车身大功率电机（馈电/热保护/OTA禁动总线）
    - "PHYS_RES:RearCameraOrRadarSensor"   # 共享感知传感器
  shared_identities:
    - "ID_DOMAIN:DigitalKeyOrFobAuth"      # 合法钥匙/数字钥匙授权身份
  shared_time_windows:
    - "TIME_WIN:PowerOffDelayCountdown"    # 下电延迟响应倒计时窗口
    - "TIME_WIN:AsyncRecognitionToAct"     # 识别→获准→物理执行的异步时间窗
  event_chains:
    - "CHAIN:SensorFrame->BDC_Decision->MotorActuator"

# 4. 黄金样例白名单与权威隔离声明
golden_examples:
  policy: "style_and_primitives_only_never_override_normative_spec"
  case_ids: ["TC-TG-012", "TC-TG-045", "TC-TG-089"]
```

### 2.4 L2 四类增量记忆胶囊完整生产级 Schema 与权威优先级矩阵

L2 层严禁重复搬运 L0 已有的大段正文，只存储四类高价值、可独立演化、带完整边界的增量胶囊。首先确立**不可逾越的权威优先级矩阵**（直接编码进确定性校验器）：

| 权威层级 | 资产类别 | 允许支持的结论类型 | 严禁越权的行为（机检硬拦截） |
|---|---|---|---|
| **Level 1（最高）** | 现行已批准 L0 规范 + 已批准 `DEC` 业务裁决卡 | 正式业务预期与验收判据（必须/禁止/允许） | `DEC` 若宿主文档版本漂移（`DRIFTED`），暂停生效直至复核 |
| **Level 2** | 现行 L0 接口/DBC 事实 + 已核验 `CAP` 台架能力卡 | 观测点映射、原子操作、触发精度与证明力上限 | 不能用“目前接口没返回”反向改写产品业务承诺 |
| **Level 3** | 已批准 `XMOD` 跨模块横切约束胶囊 | 若源自企业强制总则/安全红线可立项必查项；普通横切先核查本模块适用例外 | 须同时校验 `kill_switches` 排除条件，不得无视例外硬套 |
| **Level 4（启发层）** | `MECH` 跨项目故障机制母题卡 / 历史存量用例 | **仅限提出核查问题、构造对照实验、发起只读探针** | **绝对禁止直接充当本产品正式验收判据**（`cannot_override_spec: true`） |

#### 2.4.1 `DEC`：业务裁决补丁卡（Decision Patch Capsule）

专治“PRD 写得含糊、产品在评审会上口头拍板了但下个版本才更新文档”的最高频痛点：

```yaml
capsule_id: "DEC-BODY-TG-001"
capsule_type: "DEC"
title: "尾门运动中途关闭手势开关的急停语义裁决"
lifecycle_state: "ACTIVE"                  # CANDIDATE | ACTIVE | DRIFTED | MERGED | ARCHIVED
promotion_lane: "standard"
security_tier: "internal_program_alpha"

# 双时间轴（继承白皮书 5.5 节）
valid_time:
  from_version: "PRD-TG-V2.3"
  until_version: null                      # 未限定截止，直到被新版正文吸收
known_time: "2026-12-23T15:30:00+08:00"

# 宿主文档指纹绑定（防静默漂移与吸收自退役的核心机制）
host_binding:
  source_id: "PRD-TG-V2.3"
  section_anchor: "第 3.2 节 开关切换行为"
  paragraph_sha256_prefix: "a94f2c81e0b3"  # 若新版该段哈希变更，立即触发 DRIFTED 或吸收检验
  merge_retirement_check: "检查新版 PRD 是否已明示‘已启动物理运动的尾门不受关闭开关急停影响，但待执行队列须清空’"

# 裁决原貌与正式结论
dispute_context:
  ambiguity_summary: "v2.3 仅写‘用户可随时关闭并重新开启手势功能’，未明示尾门已开始运动或已获准未执行时关闭开关的语义。"
  rejected_alternative: "方案 A：关闭开关立即触发尾门紧急制动停止。"
  approved_ruling: "方案 B：已进入物理运动阶段的尾门继续完成当次开闭（防夹/安全优先），但所有尚未下发执行器的在途识别与待授权请求必须在关闭回执前彻底清空。"
  exceptions:
    - "防夹信号或实体物理急停键仍拥有更高优先级，可随时中止运动。"

governance:
  decided_by: "chen.pm（尾门产品负责人）"
  review_meeting_ref: "REV-2026-W51-TG"
  impacted_case_ids: ["TC-TG-038", "N-TG-002"]

utility_stats:
  shown_count: 4
  adopted_count: 4
  dismissed_count: 0
```

#### 2.4.2 `CAP`：台架执行与可观测能力边界卡（Capability & Observability Capsule）

专治“AI 编出无法执行的神仙用例”与“把黑盒未复现误当通过”的落地死穴：

```yaml
capsule_id: "CAP-HIL-BODY-V3"
capsule_type: "CAP"
title: "车身域 HIL 仿真台架 v3.2 能力与可观测边界"
lifecycle_state: "ACTIVE"
applicable_env: "HIL_BODY_SIM_V3.2"
verified_by: "li.exec（台架执行负责人）"
verified_at: "2026-12-20"
reverify_required_on: ["HIL_FIRMWARE_UPGRADE", "DBC_MAJOR_CHANGE"]

# 受控可执行原子关键字白名单（同时支撑自动化 E2E 编译分叉）
atomic_keywords:
  - name: "set_power_mode"
    params: { mode: ["OFF", "ACC", "ON", "CRANK"] }
    timing_precision_ms: 50
    preconditions: ["bench_initialized == true"]
    cleanup: "restore_power_mode('ON')"
  - name: "inject_gesture_frame_seq"
    params: { gesture_id: "string", duration_ms: "int(100..5000)" }
    timing_precision_ms: 100               # 明确精度：不支持亚 100ms 精确定点注入
    returns: ["sensor_ts_ms"]
  - name: "read_can_trace"
    params: { signals: "list[string]", window_ms: "int" }
    sampling_period_ms: 20

# 观测盲区清单
observability_blindspots:
  - blindspot_id: "BS-01"
    description: "当前 BDC_TG_CmdAck 报文不含 gesture_request_id，无法直接从 CAN 日志将单次开门动作 100% 归因到 G1 还是 G2。"
    missing_signal_ticket: "JIRA-LOG-4092"
  - blindspot_id: "BS-02"
    description: "不支持在 BDC‘识别后、获准前’的 ~80ms 内部状态机窗口内做精确断点暂停注入。"

# 标准黑盒降级实验模板 + 证明力上限硬声明（吸纳第六轮 GPT 关键纠偏）
degraded_experiments:
  - target_risk: "关闭重开后旧手势请求越代驱动尾门"
    when_blindspot: ["BS-01", "BS-02"]
    blackbox_protocol: "发起 G1 并在获准窗口附近立即关闭再重开手势开关，重开后【严禁发送 G2】，使用 read_can_trace 连续观测尾门驱动电流与开度信号 5000ms。"
    evidential_ceiling:
      can_falsify: true                    # 只要 5 秒内观测到尾门任何短暂动作，即可确凿证伪！
      can_verify_absence: false            # 硬红线：连续 5 次未复现且无法确认命中内部竞态窗时，严禁宣称风险已验证通过！
      mandatory_verdict_label: "黑盒未复现（受限于 BS-01/BS-02，内部竞态窗口仍计入剩余风险）"
```

#### 2.4.3 `XMOD`：跨模块横切约束胶囊（Cross-Module Constraint Capsule）

专治“几百份跨部门文档里藏着全局红线，单个模块测试工程师根本想不到去查”：

```yaml
capsule_id: "XMOD-GLOBAL-OTA-MOTOR-01"
capsule_type: "XMOD"
title: "OTA 静默/静置刷写期间严禁一切车身大功率电机响应外部触发"
lifecycle_state: "MANDATORY"               # 安全红线走 0 等待直通车道，永不因低频被淘汰
promotion_lane: "safety_fast_track"
authority_source: "CORP-SAFETY-STD-2025-SEC4.2"
severity: "P0_SAFETY"
cannot_override_spec: false                # 源自企业强制安全总则，拥有高优先级约束力

# 六类总线反向订阅触发钩子（wake_when）
wake_when:
  any_shared_resources: ["PHYS_RES:HighPowerBodyMotor"]
  any_read_states: ["GLOBAL_STATE:OTA_UpgradeMode"]
  or_text_signals: ["电机驱动", "自动开闭", "电动门", "电动尾门", "电动踏板"]

# 排除护栏（Kill-Switch）：随负反馈持续锐化
kill_switches:
  - condition: "本变更仅修改纯 HMI 界面文案、提示音或图标样式，且不涉及任何执行器使能条件或唤醒链路。"
    added_by: "flywheel_a_diff_20261228"
    verified_by: "wang.qa"
  - condition: "目标设备明确属于无物理驱动电机的纯软件仿真模块。"

check_directive:
  mandatory_scenarios:
    - "在 OTA_UpgradeMode == 0x2 (FLASHING) 状态下触发本模块外部入口，必须确认电机指令被抑制且记录抑制原因码，不得在 OTA 完成后延迟补发积压动作。"
  required_evidence: "同时观测执行器控制指令报文与物理运动轨迹（防瞬间上电抖动后复位）。"
```

#### 2.4.4 `MECH`：跨项目故障机制与深层追问母题卡（Temporal Invariant Violation Motif）

专治 Unknown Unknowns 跨域迁移，且严格内置 **TOCTOU 四态只读探针**与**禁止冒充本产品规则硬锁**：

```yaml
capsule_id: "MECH-EPOCH-STALE-01"
capsule_type: "MECH"
title: "表面状态恢复原值后的异步旧代请求越代生效（Epoch Mismatch）"
lifecycle_state: "ACTIVE"
promotion_lane: "standard_cross_2_tasks"
security_tier: "cross_bu_sanitized"        # 已通过去产品词脱敏检验，允许跨事业部复用
cannot_override_spec: true                 # 硬约束：永远只能提出核查问题与对照实验，禁冒充正式规则！
severity: "P1_HIGH"

# 1. 最小拓扑前提（绑定有向关系，防无脑标签拼接）
minimal_topology:
  required_roles: ["Initiator(发起轮次)", "AsyncWorker(异步处理)", "ContextSwitch(上下文变更/恢复)", "ConsumerOrActuator(消费或执行端)"]
  required_edges:
    - "Initiator --produces--> PendingResult"
    - "ContextSwitch --mutates_and_restores--> SurfaceState"
    - "PendingResult --can_reach--> ConsumerOrActuator"
  wake_when:
    any_shared_time_windows: ["TIME_WIN:AsyncRecognitionToAct", "TIME_WIN:PowerOffDelayCountdown"]
    any_features: ["B3_生命周期关系", "C2_顺序与因果", "A2_身份与归属"]
    indirect_text_cues: ["关闭后重开", "切车再切回", "退出后重新进入", "切换账号", "暂停后恢复"]

# 2. 候选系统不变量与三拍破坏剧本
candidate_invariant: "Effect.origin_epoch == Consumer.active_epoch"
three_beat_attack_script:
  beat_1_bind: "在代次 E1 下发起操作并进入异步处理/排队，产生待生效结果 R1。"
  beat_2_perturb_and_restore: "在 R1 到达消费/执行端之前，触发上下文切换并迅速恢复为表面相同的状态（进入代次 E2）。"
  beat_3_stale_impact: "不再产生新有效输入，放行晚到的 R1，观察系统是否误把 R1 当作 E2 的合法意图执行。"

# 3. 排除护栏（Kill-Switch）
kill_switches:
  - condition: "已证实系统为单线程同步阻塞调用，不存在任何跨周期队列、回调或延迟缓冲。"
  - condition: "已证实旧结果仅写入独立历史归档表，物理与代码路径上均无法触达当前控制决策。"
  - condition: "本变更仅修改纯静态展示文案，不触及任何状态机或任务调度链。"

# 4. 最便宜只读核查探针（强制遵循四态原则：发现防御 ≠ 防御有效）
cheapest_readonly_probe:
  probe_questions:
    - "Q_P1: 任务/消息结构中是否携带单调递增的 epoch_id / session_token？"
    - "Q_P2(TOCTOU窗): Token 校验位置与物理/状态最终生效位置之间，是否存在非原子间隙或锁释放？"
    - "Q_P3(旁路攻击): 异常重试、超时补偿、断网重连恢复路径是否同样强制校验 epoch_id？"
  four_state_decision_rule:
    - state: "REACHABLE"
      trigger: "无 epoch_id 或执行端仅检查当前开关布尔值"
      action: "必建对照实验并升级业务裁决"
    - state: "DEFENSE_FOUND_UNVERIFIED"
      trigger: "入口有 epoch 校验，但 Q_P2 或 Q_P3 未核实"
      action: "严禁静默撤回！针对 TOCTOU 窗与异常重试旁路设计专项实验"
    - state: "VERIFIED_EXCLUDED"
      trigger: "有确凿只读证据证明全路径（含重试/补偿）在生效点原子校验或已物理排空"
      action: "在当前代码 commit 范围内撤回该路径，改查排空回执是否早于真实终止"
    - state: "INFO_INSUFFICIENT"
      trigger: "无实现代码可读"
      action: "保留为待核假设并生成最小黑盒对照实验"

# 5. 反事实迁移验证记录（入库门禁留痕）
migration_proof:
  entity_stripped_readable: true
  counterfactual_retraction_passed: true   # 改为“同步阻塞且无队列”时模型成功撤回
  negative_replay_fp_rate: 0.0
```

### 2.5 统一引用与效用事件账本 Schema（SQLite / JSONL）

为了支撑第 3 章的效用排序与第 5 章的新陈代谢，每次任务运行自动在本地 SQLite（Stage 1 可为追加式 `events.jsonl`）写入结构化账本，**全程自动生成、一线零填写**：

```sql
-- 1. 知识引用与结果归因账本
CREATE TABLE citation_events (
    event_id        TEXT PRIMARY KEY,
    task_id         TEXT NOT NULL,
    module_id       TEXT NOT NULL,
    capsule_id      TEXT NOT NULL,
    capsule_version TEXT NOT NULL,
    discovery_path  TEXT NOT NULL,  -- bridge | gap_query | bus_hook | motif_match | explorer
    rank_score      REAL NOT NULL,
    was_injected    INTEGER NOT NULL, -- 1=进入上下文槽位, 0=被截断
    was_cited_by_ai INTEGER NOT NULL, -- 1=AI 在方案卡中实际引用
    human_outcome   TEXT,           -- ADOPTED_NEW_RISK | ADOPTED_FIX_RULE | ADOPTED_EXEC_FIX | DISMISSED_FP | DISMISSED_PREF | IGNORED
    dismiss_reason  TEXT,           -- 一句话驳回标签（如“纯UI改动无电机链路”）
    downstream_flag TEXT,           -- HANDOVER_OK | EXEC_BLOCKED | DEV_REJECTED_FP | ESCAPED_BUG
    created_at      TEXT NOT NULL
);

-- 2. 负例墓碑库（防伪经验死灰复燃）
CREATE TABLE negative_tombstones (
    tombstone_id    TEXT PRIMARY KEY,
    pattern_hash    TEXT NOT NULL,  -- 归一化后的(总线+触发条件+核心主张)语义指纹
    rejected_title  TEXT NOT NULL,
    rejection_type  TEXT NOT NULL,  -- OVERFIT_HOTFIX | HIGH_FP_NOISE | INVALID_ANALOGY | PERSONAL_HABIT
    evidence_note   TEXT NOT NULL,
    rejected_by     TEXT NOT NULL,
    expires_at      TEXT,           -- 可选：架构大重构后允许复审，默认永久封禁
    created_at      TEXT NOT NULL
);
```

---

## 第 3 章：主动发现与“恒定高信噪比”上下文组装引擎（解决“库越大越蠢”的核心算法）

知识库从 20 张涨到 2,000 张时，如果不靠算法把控上下文入口，任何大模型都会被冗余经验淹没。本章给出无需重训练模型、仅靠确定性代码 + SQLite 即可运行的**“双铁闸 + 四路发现 + 槽位封顶效用竞争”**核心引擎。

### 3.1 前置双铁闸（在召回进入模型前 100% 确定性执行）

严格落地 `AI辅助测试设计-革命.md` 第 6.4 节与第 5.5 节原则，所有候选材料在参与排序前必须先过两道硬门禁：

1. **铁闸一：权限域与脱敏资格过滤（Pre-Retrieval ACL Gate）**
   - 根据当前任务的 `security_tier`（如 `internal_program_alpha`）与授权白名单，在检索查询层面直接过滤掉跨保密项目未脱敏资产；
   - 跨事业部复用仅放行显式标有 `security_tier: cross_bu_sanitized` 且通过“去产品词检验”的 `MECH` / 公共 `XMOD` 胶囊，彻底杜绝涉密参数串味。
2. **铁闸二：双时间轴快照过滤（Bi-Temporal Gate）**
   - 日常在线任务：`valid_time` 必须覆盖当前目标版本（如 `v2.3`），且状态不得为 `QUARANTINED / MERGED / ARCHIVED`；
   - 历史回放评测：额外强制 `known_time <= eval_cutoff_timestamp`，从存储查询层彻底堵死“未来信息穿越”。

### 3.2 四路混合发现流水线（Hybrid 4-Path Discovery Pipeline）

单靠一种检索方式必然有盲区。本引擎将发现拆为四条互补路径，并以 `capsule_id` 去重归并（保留所有命中通道作为溯源标签）：

| 发现通道 | 触发机制（如何工作） | 解决哪类盲区 | 典型示例 |
|---|---|---|---|
| **Path 1：词桥精确拉取（Deterministic Bridge）** | 读取本模块 `manifest.yaml` 的 `question_router` 与 `term_bridges`，对变更 Diff 做实体与别名精确匹配，直接拉取 L0 片段（带相邻例外）+ 活跃 `DEC` + 本环境 `CAP`。 | 解决 70% 的“本系统上下文饥饿（Context Starvation）”。 | 变更出现“切至 OFF 档” → 精确拉取 `CAN_BCM_VehPwrMd` 定义及相邻安全抑制行。 |
| **Path 2：推理缺口驱动二次检索（Gap-Driven Pull）** | 模型首轮快速阅读变更与 Path 1 资料后，先输出一份《未知前提与缺口清单》（如“15 秒计时起点未定义、不知关闭是否清空队列”），引擎按缺口词定向反查 `question_router` 与历史 `DEC`。 | 解决“第一眼没在变更字面里出现、但做判断必须核实”的隐含依赖。 | 模型发现缺计时起点 → 定向反查 `PRD-TG-V2.2` 旧规与历史裁决记录。 |
| **Path 3：六类共享总线反向订阅强推（Bus Reverse-Hooks）** | 确定性比对本模块 `manifest.yaml` 的 `shared_buses` 与 L2 库中所有 `XMOD` 的 `wake_when` 声明，毫秒级精准推送，**不依赖模型自己想到去搜**。 | 解决跨部门横切红线（Unknown Unknowns）——工程师压根没意识到自己跟 OTA/馈电共用了大功率电机总线。 | `MOD-BODY-TAILGATE` 声明了 `PHYS_RES:HighPowerBodyMotor` → 0.1 秒强推 `XMOD-GLOBAL-OTA-MOTOR-01`。 |
| **Path 4：机制母题匹配与前置排除预筛（Motif + Pre-Filter）** | 根据系统特征标签、总线时间窗与间接线索召回候选 `MECH` 胶囊，但**在进入主模型上下文前，先由轻量确定性规则/小上下文预筛 `kill_switches`**，已被明确排除的候选直接剔除并记入日志。 | 在保留跨域深度联想的同时，前置拦截 80% 的宽泛间接线索噪声。 | 本次变更是“纯 UI 提示音修改” → 命中 `MECH-EPOCH-STALE-01` 的 `kill_switch #3`，前置静默剔除，零打扰。 |

### 3.3 核心自进化排序算法：槽位封顶 + 效用自适应竞争上岗（Slot-Capped Empirical Utility Ranking）

当候选集合通过四路发现汇聚后，如果库里有 500 张胶囊，如何在不重新训练任何模型权重的前提下，让系统**越用越精准、把最有价值的卡片推到最前面、把高误报卡片压下去**？

核心答案是**两层机制：经验效用动态竞价公式 + 硬槽位隔离**。

#### 1. 效用竞价评分公式（纯 SQLite + Python 可计算）

对任意通过前置排除预筛的非 `MANDATORY` 候选胶囊 $k$，其在当前任务 $q$ 下的竞争排序分 $Score(k, q)$ 定义为：

$$Score(k, q) = \Big(\underbrace{\hat{u}_k}_{\text{平滑经验效用}} + \underbrace{\lambda \cdot E_k}_{\text{冷启动探索项}}\Big) \times \underbrace{S_k}_{\text{后果权重}} \times \underbrace{M(k, q)}_{\text{通道匹配度}} \times \underbrace{F_k}_{\text{新鲜度因子}} \times \underbrace{P_{\text{fp}}(k)}_{\text{误报惩罚}} \times \underbrace{D_{\text{tok}}(k)}_{\text{Token密度因子}}$$

各分量均具有清晰、可审计的物理含义与确定性计算公式：

- **① 贝叶斯平滑经验效用率 $\hat{u}_k$（Beta 先验拉普拉斯平滑）**：
  $$\hat{u}_k = \frac{\alpha_0 + \sum_{i \in \text{adopted}(k)} w_i}{\alpha_0 + \beta_0 + N_{\text{shown}}(k)}$$
  取先验 $\alpha_0 = 1.5, \beta_0 = 2.0$（新卡初始效用基准为 $1.5 / 3.5 \approx 0.43$，避免冷启动归零）。不同采纳结局赋予差异化价值权重 $w_i$：
  - 推动上游改需求/改代码/检出真缺陷（`ADOPTED_NEW_RISK` / `ADOPTED_FIX_RULE`）：$w_i = 1.5$；
  - 纠正不可执行步骤或少生废用例（`ADOPTED_EXEC_FIX`）：$w_i = 1.0$；
  - 仅作一般背景参考： $w_i = 0.4$。
- **② 轻量探索红利项 $E_k$（确定性 UCB 思想，给新卡 3～5 次受控曝光机会）**：
  $$E_k = \sqrt{\frac{\ln(T_{\text{global}} + 2)}{N_{\text{shown}}(k) + 1}}, \quad \lambda = 0.15$$
  随着某张卡被曝光次数 $N_{\text{shown}}$ 增加，$E_k$ 自然衰减为零，完全由真实战绩 $\hat{u}_k$ 接管排序权；新入库的候选卡则能借探索红利获得公平的实战检验机会。
- **③ 后果严重度系数 $S_k$**：`P0_SAFETY = 2.0`、`P1_HIGH = 1.4`、`P2_NORMAL = 1.0`。
- **④ 通道匹配强度 $M(k, q)$**：共享总线强命中 `1.3`，缺口驱动精确命中 `1.2`，特征+拓扑命中 `1.0`，纯文本间接线索弱命中 `0.65`。
- **⑤ 新鲜度/版本亲和因子 $F_k$**：同模块近期验证过为 `1.0`；超过 180 天未在任何任务产生有效采纳的常规卡按 $F_k = \max(0.5, \exp(-0.002 \cdot \Delta d))$ 温和衰减（**注意：`MANDATORY` 红线卡不走此公式，永不衰减**）。
- **⑥ 高误报惩罚因子 $P_{\text{fp}}(k)$**：
  $$P_{\text{fp}}(k) = \exp\Big(-1.2 \cdot \frac{N_{\text{dismissed\_fp}}(k)}{N_{\text{shown}}(k) + 3}\Big)$$
  只要一张卡片连续被一线标为“误报划掉”，其得分会呈指数级下降，迅速让出宝贵槽位并触发第 5 章的 `NEEDS_REFINEMENT` 锐化流程。
- **⑦ Token 密度归一化 $D_{\text{tok}}(k)$**：
  $$D_{\text{tok}}(k) = \frac{1}{\ln\big(e + \text{tokens}(k) / 256\big)}$$
  鼓励胶囊写得精炼高密度，惩罚冗长注水的大长文卡片。

> **数值直觉算例**：
> - **战神老卡 A**（`MECH-EPOCH-STALE-01`，曝光 10 次、7 次揪出真实高后果风险、1 次误报、320 tokens）：$\hat{u}_A \approx 0.89$，探索项已小，$P_{\text{fp}} \approx 0.91$，总线+特征匹配，综合得分 $\approx 1.38$，稳居 Top 槽位；
> - **宽泛吵闹卡 B**（曝光 8 次、0 次采纳、5 次误报被划掉、600 tokens）：$\hat{u}_B \approx 0.13$，$P_{\text{fp}} \approx 0.58$，综合得分跌至 $\approx 0.11$，自动沉底退出上下文并排队等待收紧护栏或冻结；
> - **刚蒸馏的新卡 C**（曝光 0 次、P1 高后果、280 tokens）：靠先验 $0.43$ + UCB 探索红利获得竞争资格，或进入专属 Explorer 槽接受前 3 次实战检验。

#### 2. 硬槽位隔离与 Token 预算封顶（Budget Slots）

单次推理任务中，喂给模型的 **L2 增量胶囊总预算严格封顶在 10,000 Tokens（推荐 4K～8K）**，并按四类硬槽位隔离分配，绝不允许普通经验挤掉安全红线或本模块裁决：

| 槽位分区 | 准入资产类型 | 数量 / Token 上限 | 淘汰与竞争规则 |
|---|---|---|---|
| **Slot 0：先天免疫保底槽** | 命中总线的 `MANDATORY` 安全/法规红线 `XMOD` | 上限 2,500 Tokens（超额则触发人工拆单预警） | **零淘汰、不参与频率衰减**；保证一年只撞一次的致命安全红线 100% 强制可见。 |
| **Slot 1：本模块必选上下文槽** | 命中变更范围的活跃 `DEC` 裁决 + 当前环境 `CAP` 能力卡 | 上限 3,000 Tokens | 按变更关联度精确装入；若 `DEC` 超预算，自动触发“建议合入正式 PRD”治理警报。 |
| **Slot 2：效用竞争优选槽（Top-K）** | 非强制 `XMOD` + `MECH` 故障机制母题卡 | **严格封顶 `K = 5` 张**（≤3,500 Tokens） | 完全按 $Score(k, q)$ 竞争上岗，末位截断；**即使知识库长到 2,000 张，进入模型的永远只是最锋利的前 5 张！** |
| **Slot 3：受控探索实验槽（Explorer）** | 状态为 `CANDIDATE` 或曝光 <3 次的新蒸馏胶囊 | **严格封顶 1 张**（≤1,000 Tokens） | 专门给新知识一个低风险的“上场实战机会”，且在方案卡中显式标明 `[候选探索线索]`，防止新卡饿死同时把误报上限锁死在最多 1 条。 |

**工程定理（恒定信噪比保证）**：因为 Slot 0～3 实施了硬数量与硬 Token 封顶，叠加负反馈驱动的 $P_{\text{fp}}$ 惩罚与 `kill_switches` 前置剔除，**单次任务的知识上下文信噪比与知识库总规模 $N_{\text{total}}$ 彻底解耦**。库越建越大时，只会让 Top-5 槽位的竞争门槛越来越高、入选卡片越来越精准，从数学与机制上根治“库越大越蠢”的魔咒。

---

## 第 4 章：零一线标注税的“四大寄生式自进化飞轮”（核心动力系统）

要让知识库“活起来”，铁律只有一条：**绝不要求一线工程师在赶版本时额外填表、写卡或给 AI 打分。** 知识必须“寄生”在工程师本来每天就要做的四个动作上——**改稿、开评审会、交接执行、修线上缺陷**——在后台静默捕获信号、离线自动蒸馏提案，最终汇总成骨干每周只需 25 分钟批复的进化流。

```mermaid
flowchart LR
    subgraph DailyWork["一线日常本职工作（零额外标注税）"]
        W1["动作 1：看需求 → 拍板方案 → 审改入库\n(产生 4 个版本快照 Diff)"]
        W2["动作 2：周三评审会\n(在 1 页决策单勾选二选一)"]
        W3["动作 3：下游小李盲读交接\n+ 台架执行 / 开发驳回回执"]
        W4["动作 4：集成/线上逃逸缺陷\n+ 开发修复 PR 合并"]
    end

    subgraph Flywheels["四大寄生式离线蒸馏飞轮（夜间/会后静默运行）"]
        F1["飞轮 A：修稿 Diff 蒸馏\n正向萃取术语/检查点\n负向锐化 Kill-Switch"]
        F2["飞轮 B：裁决自沉淀\n一键生成带宿主 SHA 的\nDEC 业务裁决补丁卡"]
        F3["飞轮 C：执行交接反馈\n自动校准 CAP 能力边界\n+ 触发问题卡熔断"]
        F4["飞轮 D：逃逸 PR 反刍\n蒸馏 MECH 母题候选\n+ 四重迁移门禁检验"]
    end

    subgraph Gates["防退化与治理关口"]
        G1["墓碑指纹查重 +\n引用与实体脱敏机检"]
        G2["每周五 25 分钟\n骨干刷卡式治理工作台\n(Top-5 进化提案)"]
    end

    W1 --> F1
    W2 --> F2
    W3 --> F3
    W4 --> F4
    F1 & F2 & F3 & F4 --> G1 --> G2
    G2 -->|"批准/收紧"| Repo["L1 manifest / L2 胶囊库\n+ SQLite 效用账本"]
    G2 -->|"驳回封禁"| Tomb["负例墓碑库\n(永不重复打扰)"]
    Repo -.->|"下一次任务更准、更省力"| DailyWork
```

### 4.1 飞轮 A：人机协同修稿 Diff 蒸馏飞轮（Edit-Diff Flywheel）

这是日常最高频、最核心的自进化引擎，完全依赖工程师正常的审改动作产生燃料。

#### 1. 四快照无感采集点
工作区脚本在任务推进中自动静默留存 4 份轻量快照，不打扰一线：
- `S0`：工程师的 **15 分钟个人初提纲**（纯人工第一直觉）；
- `S1`：AI 生成的 **《1 页纸变更测试方案卡》**（含引用了哪些胶囊 ID）；
- `S2`：AI 展开的 **增量用例初稿**；
- `S3`：经周三评审正式入库的 **最终定稿**（以及方案卡上被工程师划掉条目旁随手敲的 ≤10 字简短原因，如“纯UI无电机”“老规范改了”）。

#### 2. 正向生长机制（自动补齐术语、规则与隐性经验）
夜间离线蒸馏作业比对 `S1/S2 → S3` 的结构化 Diff，自动产出三类正向进化提案：
- **高频词替换 → 自动提议词桥补丁**：若发现工程师连续在 3 条用例中把 AI 写的 `车辆熄火状态` 改成了 `CAN_BCM_VehPwrMd == 0x0`，自动生成 `manifest.yaml` 的 `term_bridges` 增量 PR 提案；
- **人工新增高区分测试点 → “反驳即萃取”**：传统知识工程问专家“你有什么经验？”专家往往说不出来；但看到 AI 漏掉的某条用例时，工程师总能一秒脱口而出“这儿没测防夹重入”。离线蒸馏器专门捕捉 **`S3` 中存在、`S1/S2` 中缺失的高后果场景**，自动比对它与现行 PRD 的差异，草拟出一条带“原稿会放过哪种错”的候选 `XMOD/MECH` 胶囊，周五推给骨干 1 分钟确认。

#### 3. 负向锐化机制（最关键的“亲和力成熟”！）
大多数 RAG 系统只会“正向加文档”，结果越加越吵。本方案把**“被一线划掉”视为最高价值的进化燃料**：
- 当某张胶囊（如 `XMOD-COUNTDOWN-REENTRY`）推荐的检查点在 `S1 → S3` 中被工程师划掉，且附带一句简短驳回标签（如“本次只是仪表提示音弹窗倒计时，不控执行器无并发状态”），离线蒸馏器不仅在 `citation_events` 记下 `DISMISSED_FP`，还自动对比“该次任务的真实对象属性”与“该胶囊的历史成功任务”，**提炼出一条结构化排除条件，自动生成给该胶囊追加 `kill_switches` 的修订提案！**

> **飞轮 A 负向锐化输入输出实录**：
> - **输入 Diff**：任务 `CHG-2026-118`（仪表提示音显示时长由 3s 改为 5s）中，AI 因命中间接词“倒计时”唤醒了 `MECH-COUNTDOWN-01`，提出“倒计时中途上下电重入验证”。工程师小王在方案卡划掉该条并批注：`纯UI提示弹窗，无硬件动作和跨周期状态保持`。
> - **夜间蒸馏器自动输出的 YAML 进化提案**：
> ```yaml
> proposal_id: "PROP-20261226-004"
> proposal_type: "SHARPEN_KILL_SWITCH"
> target_capsule: "MECH-COUNTDOWN-01"
> evidence_ref: ["CHG-2026-118#dismiss_02"]
> suggested_patch:
>   append_kill_switch:
>     condition: "倒计时仅用于纯 UI 弹窗/提示音显示时长控制，且超时前后不写入持久化业务状态、不驱动任何物理执行器。"
> expected_effect: "预计可拦截约 35% 的纯座舱显示类误报唤醒，且不影响车身/电源类真实倒计时风险（已用历史 4 个阳性任务回放验证零误杀）。"
> ```
> **效果**：每被一线划掉一次，这张卡片的触发边界就精确一分！三个月后，常用胶囊都会打磨成贴合本企业架构的“手术刀”。

### 4.2 飞轮 B：评审二选一裁决自沉淀飞轮（Adjudication Flywheel）

产品经理在评审会上最讨厌写文档，但愿意在 1 页纸的二选一选项上签字或回复“选 B”。
- **寄生触发**：周三评审会后，测试工程师在《1 页纸评审决策单》里勾选产品拍板选项（如 `[x] 方案 B`）并填入拍板人与日期（耗时 <30 秒）；
- **自动进化**：脚本自动读取勾选结果、抓取当前 PRD 对应段落的 `sha256_prefix` 和受影响用例 ID，**一键生成标准 `DEC` 业务裁决补丁卡**并标为 `ACTIVE`（已获业务责任人当场确认，无需二次审批）；
- **复利效应**：两周后同模块再做 `v2.4` 变更时，Path 1 自动加载该 `DEC` 卡，AI 再也不会重复问产品同一个“运动中途关开关怎么办”的蠢问题，产品经理直接感受到“AI 越来越懂我说过的话”。

### 4.3 飞轮 C：下游交接与台架执行反馈飞轮（Execution & Handover Flywheel）

仅靠设计评审还不够，很多错误要到“小李接手执行”或“开发驳回 Bug”时才暴露。飞轮 C 把下游的痛点变成上游设计的免疫力：

| 下游真实事件（零额外填表） | 自动触发的进化动作 | 防止的重复返工 |
|---|---|---|
| **小李盲读交接追问**（“你写的观测回执在 CAN 里叫啥信号？”） | 自动向 `manifest.yaml` 提议补齐缺失的 `term_bridges` 或在交付 Linter 中加一条“必填信号原名”检查规则 | 下一次同类用例交付前直接机检补全，不再卡交接。 |
| **台架执行受阻 / 自动化关键字编译失败**（如 `inject_gesture` 不支持 50ms 精度） | 自动生成 `CAP` 能力卡修订提案，更新 `timing_precision_ms` 与 `observability_blindspots`，并绑定标准黑盒降级实验模板 | AI 从此知道台架做不到 50ms 注入，直接输出可执行降级版+剩余风险，不再画大饼。 |
| **开发驳回假 Bug 回执**（证实系某张过期 `DEC` 或错误 `XMOD` 误导所致） | **立即触发应急熔断**——自动将该胶囊状态置为 `QUARANTINED`，通过 `citation_events` 反查过去 30 天所有引用过该卡的在研用例并标黄告警 | 1 分钟阻断毒知识继续污染其他迭代，彻底止血。 |

### 4.4 飞轮 D：逃逸缺陷与修复 PR 反刍飞轮（Escaped-Bug Autopsy Flywheel）

线上或集成测试发生一次高后果漏测，是企业付过真金白银学费的最贵教材。传统复盘只写一页 PPT 锁进文件夹，下个项目继续踩同一个坑；飞轮 D 将每次漏测自动转化为全团队的**跨项目疫苗**：

1. **三元组原材料采集**：读取 `[故障前父提交（Parent Commit）的需求与全绿存量测试集]` + `[开发修复 PR 的最小代码 Diff]` + `[事故复盘根因]`。
2. **反刍蒸馏核心提问**：不是笼统总结“以后多测边界”，而是让离线蒸馏 Agent 回答三个硬问题：
   - 当年现有测试集全部 PASS，说明它们缺少哪项关键对照或观测信号？
   - 修复 PR 实际补上了哪条系统不变量校验（如补了 `epoch_id` 比对、把非原子检查合并进了临界区锁内、或加了异常重试分支的校验）？
   - 剥离具体车型/业务名词后，它的最小拓扑前提、三拍破坏剧本和最便宜只读探针是什么？
3. **强制四重迁移门禁（全部通过才允许进入 `CANDIDATE` 队列，严防过拟合碎片）**：
   - **门禁 1（实体剥离检验）**：隐去所有原项目私有名词、信号名与专有阈值，另一独立会话仅凭机制描述能否准确还原故障原理？不通过则降级为本模块局部 `XMOD`，禁跨项目复用。
   - **门禁 2（反事实撤回检验）**：人工翻转一个决定性前提（如“将异步回调改为同步阻塞且无队列”），喂给模型检验其是否主动撤回告警？不撤回说明 `kill_switches` 太弱，打回重写。
   - **门禁 3（历史相似负例零误报回放）**：用过去 5～10 个表面相似但确认无此风险的历史任务做离线回放，误报率必须达标。
   - **门禁 4（排除治标 Hotfix 伪根因）**：检查修复 PR 是否只是临时加了个 `sleep(500ms)` 或前端按钮置灰规避（治标 Hotfix）。若属治标规避，明确标注 `ROOT_CAUSE_UNFIXED_WORKAROUND`，严禁把“加了 500ms 延迟”当成有效排除护栏写入知识库！

---

## 第 5 章：知识的新陈代谢、凋亡与防退化免疫机制（有生必有死！）

没有死亡机制的系统必将死于癌变与肥胖。本章定义知识资产从诞生到退役的完整状态机、防误杀法则、防复燃墓碑库与硬校验熔断器。

### 5.1 五态生命周期状态机

```mermaid
stateDiagram-v2
    [*] --> CANDIDATE: 四大飞轮离线蒸馏产出\n(通过墓碑查重+门禁初筛)
    CANDIDATE --> MANDATORY: 安全红线 / P0 事故\n走 0 等待直通车道批准
    CANDIDATE --> ACTIVE: 常规经验经骨干批复\n且跨 ≥2 次独立任务有效采纳
    CANDIDATE --> ARCHIVED: 探索槽连续试跑无贡献\n或骨干驳回(写墓碑指纹)

    ACTIVE --> NEEDS_REFINEMENT: 连续 5 次触发 0 采纳\n或误报率 > 40%
    NEEDS_REFINEMENT --> ACTIVE: 飞轮 A 收紧 Kill-Switch\n并经骨干批准复出
    NEEDS_REFINEMENT --> ARCHIVED: 回炉修补仍高误报\n退役并记录墓碑

    ACTIVE --> DRIFTED: 宿主文档段落 SHA 变更\n或环境/DBC 大版本升级
    MANDATORY --> DRIFTED: 宿主安全总则修订
    DRIFTED --> ACTIVE: 核实仍有效，更新宿主指纹
    DRIFTED --> MERGED: 新版正式 PRD 已完整吸收该裁决\n优雅退出日常推荐

    ACTIVE --> QUARANTINED: 下游证实导致假 Bug/误判\n一键紧急熔断
    MANDATORY --> QUARANTINED: 紧急条款纠错熔断
    QUARANTINED --> ACTIVE: 修正边界并复核受波及用例后解封
    QUARANTINED --> ARCHIVED: 证伪作废(写墓碑指纹)

    MERGED --> [*]
    ARCHIVED --> [*]
```

| 状态 | 召回引擎行为 | 触发转移的确定性条件 |
|---|---|---|
| `CANDIDATE` | **仅允许进入 Slot 3（探索实验槽）**，每任务最多 1 张，前端强制标 `[候选探索线索]` | 夜间蒸馏产出，通过实体脱敏与墓碑查重。 |
| `MANDATORY` | **锁定 Slot 0（先天免疫保底槽）**，命中总线必推，不参与频率衰减 | 源自企业强制法规/安全标准，或经责任人核实的 P0 致命事故，**0 等待直通晋升**。 |
| `ACTIVE` | 参与 Slot 1（必选）或 Slot 2（Top-5 效用竞争） | 业务裁决 `DEC` 经评审拍板即 `ACTIVE`；常规 `XMOD/MECH` 经 ≥2 次独立任务有效验证后晋升。 |
| `NEEDS_REFINEMENT` | 暂停自动推荐，挂入本周五治理台“待手术清单” | 常规卡近 10 次曝光 0 有效采纳，或累计误报率 `dismissed_fp / shown > 0.40`（且 `shown >= 5`）。 |
| `DRIFTED` | 暂停充当正式依据，仅作为 `[版本漂移待复核]` 警示提示 | 确定性脚本检测到 `host_binding.paragraph_sha256_prefix` 与最新 L0 文档不一致，或 `CAP` 所绑台架版本升级。 |
| `QUARANTINED` | **毫秒级全局屏蔽**，同时触发引用账本反向扫描，向受影响在研任务发复核告警 | 下游执行/开发证实该卡片引发原则性误判或越权。 |
| `MERGED / ARCHIVED` | 退出在线推荐，仅保留于冷归档库供历史双时间轴回放溯源 | `DEC` 被新版 PRD 正文吸收（`MERGED`）；或被证伪/长期无效淘汰（`ARCHIVED`）。 |

### 5.2 双车道晋升与“权威度与唤醒频率解耦”原则

传统缓存或推荐系统常犯一个致命错误：按“最近最少使用（LRU）”或“点击率低”淘汰条目。这在汽车电子与高可靠企业软件中极其危险——**“碰撞后高压断电禁动”或“OTA 刷写期间电机禁动”可能半年才遇到一次相关变更，唤醒频率极低，但漏一次就是 P0 安全事故！**

因此本方案立下两条硬原则：
1. **双车道晋升法则**：
   - **安全/P0 直通车道**：强制安全法规与已证实的 P0 级事故模式，经安全/测试负责人复核确认后 **0 等待直达 `MANDATORY`**，无需凑满“2 次任务采纳”；
   - **常规经验观察车道**：一般功能经验与优化技巧必须先在 `CANDIDATE` 探索槽经历跨 ≥2 个独立任务的真实采纳检验，才能晋升 `ACTIVE`。
2. **权威度与频率完全解耦**：效用衰减公式 $F_k$ 与 `NEEDS_REFINEMENT` 末位回炉机制**严格仅作用于常规 `ACTIVE` 卡片**；`MANDATORY` 卡片独立存放在 Slot 0，其退场唯一途径是原安全总则正式废止或宿主版本漂移人工复核。

### 5.3 版本吸收自退役（Merge-and-Retire）与宿主漂移侦测

如何防止 `DEC` 裁决补丁越攒越多、最后跟新版正式 PRD 打架？依靠每次接入新版本需求文档时自动运行的**宿主指纹比对器**：
- 当 `PRD-TG-V2.4` 拖入工作区，脚本遍历本模块所有 `ACTIVE` 状态的 `DEC` 卡，提取 `host_binding.section_anchor` 对应段落的新哈希：
  - **哈希未变**：说明新版 PRD 仍未把上次的口头裁决写进正文 → `DEC` 卡继续保持 `ACTIVE` 护航，且自动递增 `unmerged_version_count`（若连续 3 个版本未合入，向产品发《建议正式写入 PRD 提醒》）；
  - **哈希已变**：立即将 `DEC` 标为 `DRIFTED`，同时调用轻量语义比对判断新版正文是否已完整覆盖 `approved_ruling`：
    - 若已完整吸收 → 自动生成 **`MERGED（吸收退役）` 提案**，骨干一键确认后该补丁优雅退场，知识库瞬间减负！
    - 若新版改写了相反规则 → 标红提示 `RULE_REVERSED`，要求评审人确认是否废止旧裁决并重评受影响旧用例。

### 5.4 负例墓碑库（Negative Tombstones）——防止伪经验死灰复燃

自进化系统在运行到第 2 个月时，常会出现一种隐蔽的“治理疲劳”：骨干上周刚否决了一条由模型过度联想生成的伪经验（例如“只要看到‘列表’就要测 10 万条并发翻页”），结果下周夜间蒸馏看到另一份类似 Diff，又把同一条废建议提了出来！

**负例墓碑库**彻底根治这一问题：
- 凡是被骨干明确驳回、或因高误报退役的候选胶囊，系统提取其**归一化语义指纹**（耦合总线 + 触发线索簇 + 核心主张摘要的 Embedding/关键词哈希）写入 `negative_tombstones` 表并注明驳回类型（`OVERFIT_HOTFIX` / `HIGH_FP_NOISE` / `INVALID_ANALOGY` / `PERSONAL_HABIT`）；
- 夜间离线蒸馏器在生成新提案进入周五治理台前，**强制与墓碑库做相似度与指纹查重**——命中墓碑的提案自动拦截静默丢弃（除非伴随全新等级的真实线上 P0 逃逸缺陷证据强行唤醒复审），让骨干永远不被同一坨垃圾打扰第二次。

### 5.5 确定性引用校验器与一键熔断溯源（Citation Linter & Circuit Breaker）

纯文本大模型（如 GLM-5.3 级）在长输出中存在不可消除的偶发幻觉：编造不存在的知识编号、漏标跨项目类比限制、把黑盒未复现写成“已通过”。绝不能指望靠“请认真检查”之类的 Prompt 解决，必须上确定性代码门禁（`citation_linter.py`）：

1. **五项零容忍机检硬规则（未通过直接退回重写，不放给人工）**：
   - **规则 1（ID 存在性与状态校验）**：正则提取交付件中所有 `[E-* / DEC-* / CAP-* / XMOD-* / MECH-*]` 引用，必须在当前任务快照索引中真实存在，且状态不得为 `QUARANTINED / DRIFTED / ARCHIVED`；
   - **规则 2（权威越界拦截）**：若某条正式验收预期仅引用了 `MECH-*`（`cannot_override_spec: true`）或 `TC-*` 历史老用例，而缺少 `PRD-*` / `DEC-*` / `MANDATORY` 依据，**硬阻断并报错 `ERROR_ANALOGY_AS_ORACLE`**；
   - **规则 3（证明力上限拦截）**：若用例引用了 `CAP-*` 中含 `can_verify_absence: false` 的黑盒降级协议，但其结论栏出现了“通过/已验证风险消除”等词或缺失 `剩余风险` 说明，**硬阻断并报错 `ERROR_OVERCLAIMED_BLACKBOX`**；
   - **规则 4（模糊预期词扫描）**：检测预期结果栏出现“正常、符合预期、显示正确、无异常”且无具体信号名/数值/状态枚举的条目，标黄拦截；
   - **规则 5（导出防压扁校验）**：校验导出至公司 Excel 模板的每一行，是否完整保留了注入时机、连续观测窗口及“允许 vs 必须”非对称判据。
2. **毒知识一键熔断溯源（Circuit Breaker）**：
   - 执行一条命令 `km quarantine <capsule_id> --reason "<实证原因>"`，系统在 1 秒内完成三件事：① 将该胶囊置为 `QUARANTINED` 切断所有在线召回；② 查询 `citation_events` 表，拉出所有 `was_cited_by_ai = 1` 且处于活跃状态的任务编号、用例编号与责任人清单；③ 自动生成一份《定向排雷影响单》推送给对应模块工程师，将错误知识的爆炸半径压缩到最小。

---

## 第 6 章：全周期全景沙盘推演——看一个团队从 Week 1 到 Month 3 知识如何真实自我进化

为证明本方案不是空中楼阁，下面用一个连续 3 个月、横跨 3 个模块（**手势开尾门 → 电动侧滑门 → 诊断仪与数字钥匙**）的四幕真实沙盘，把 YAML 变化、效用分数变化与一线体感变化逐帧摊开。

### 第 1 幕（Week 1｜极简冷启动：30 分钟建最小种子，首战立威）

- **场景**：团队启动试点，锁定本周五上评审的 `手势开尾门 v2.2 → v2.3` 变更（新增 R1“下电 15 秒内仍响应”与 R2“允许随时关闭重开”）。
- **骨干动作（零手抄信号表）**：
  1. 将现成 `tailgate_prd_v2.2.md`、`tailgate_prd_v2.3.md`、`body_can_signals_v4.2.xlsx`、`tailgate_cases_120.xlsx` 放进 L0 目录，运行 `prep_inputs.py` 生成展平行号视图；
  2. 运行 `/bootstrap` 让 AI 读取上述文件草拟 `MOD-BODY-TAILGATE-GESTURE/manifest.yaml`（第 2.3 节所示），工程师小王花 20 分钟核对 6 条词桥与 3 条黄金样例；
  3. 与台架执行人小李花 20 分钟核对并写下首版 `CAP-HIL-BODY-V3`（标注缺少请求 ID 日志 `BS-01` 与不支持亚 100ms 注入 `BS-02`）；
  4. 挂入首批 2 张安全红线胶囊（`XMOD-GLOBAL-OTA-MOTOR-01`）与 2 张候选经验卡（含 `MECH-COUNTDOWN-01`）。
- **首战上下文组装结果（总计仅 4,120 Tokens）**：
  - Slot 0 强制推送：`XMOD-GLOBAL-OTA-MOTOR-01`（因 `manifest` 声明了 `PHYS_RES:HighPowerBodyMotor`）；
  - Slot 1 必选加载：`CAP-HIL-BODY-V3`；
  - Slot 2/3 推送：`MECH-COUNTDOWN-01`（命中 `TIME_WIN:PowerOffDelayCountdown`）。
- **首战真实收益**：周五评审会，AI 的《1 页纸评审决策单》精准逼出产品经理从未想过的两个盲区：① 14.9s 开始识别、15.1s 识别完成按哪个时刻算？② 尾门运动中途关闭开关是急停还是走完？同时基于 `CAP` 自动为小李生成了今天就能执行的黑盒降级实验 + 剩余风险声明，小李盲读交接零卡壳。

---

### 第 2 幕（Week 3｜飞轮 A + B 同步运转：裁决复用 & 负反馈自动锐化 Kill-Switch）

#### 演化事件 1（飞轮 B 裁决自沉淀）
- Week 1 评审会后，小王在决策单上勾选了产品拍板的“方案 B（已启动物理运动继续完成，但清空待授权队列）”。飞轮 B 自动生成 `DEC-BODY-TG-001`（绑定 `PRD-TG-V2.3` 段落 SHA `a94f2c81e0b3`）。
- Week 3 尾门做 `v2.3.1` 小迭代（调整防夹电流阈值）时，Path 1 自动带入 `DEC-BODY-TG-001`，AI 直接沿用已裁决规则，**不再重复打扰产品经理问急停语义**。

#### 演化事件 2（飞轮 A 负反馈锐化——展示真实 YAML 前后 Diff！）
- Week 3 隔壁座舱小需求 `CHG-2026-118`（把“手势关闭成功提示弹窗”的自动消失倒计时从 3 秒改成 5 秒）借用这套工具时，宽泛的间接线索“倒计时”唤醒了 `MECH-COUNTDOWN-01`，AI 多生出 2 条“倒计时中途切下电再上电验证重入”的废用例。
- 小王在方案卡上顺手划掉并敲了 9 个字：`纯弹窗显示，无执行状态`。
- 当晚飞轮 A 静默运行：记录 `citation_events.human_outcome = 'DISMISSED_FP'`，`MECH-COUNTDOWN-01` 效用分从 `0.94` 降至 `0.71`，同时自动生成针对其 `kill_switches` 的精确修补 Diff 推入周五治理台：

```diff
  capsule_id: "MECH-COUNTDOWN-01"
  capsule_version: "1.1 -> 1.2"
  title: "倒计时窗口边界与中途状态重置四连问"
  wake_when:
    any_shared_time_windows: ["TIME_WIN:PowerOffDelayCountdown", "TIME_WIN:SessionTimeout"]
    indirect_text_cues: ["倒计时", "延迟生效", "超时自动"]
  kill_switches:
    - condition: "倒计时结束后仅记录统计埋点，不改变任何业务状态或对外行为。"
+   - condition: "倒计时仅控制纯 UI 弹窗/提示音的界面展示时长，且不写入持久化状态、不驱动物理执行器、不阻塞后续控制输入。"
+     added_by: "flywheel_a_auto_sharpen"
+     source_event: "CHG-2026-118#dismiss_02"
+     verified_by: "wang.qa (2026-12-26)"
```

- **次周体感**：第 4 周再改“欢迎灯延时关闭文案提示时长”，前置排除预筛直接命中新追加的 `kill_switch`，`MECH-COUNTDOWN-01` 零误报静默避让；但同一周遇到“锁车后延迟休眠 30 秒窗口”变更时，依然一枪精准命中！

---

### 第 3 幕（Month 2｜新版 PRD 吸收退役 & 相邻“电动侧滑门”30 分钟零重建接入）

#### 演化事件 3（版本吸收优雅自退役）
- Month 2 尾门发布正式大版本 `PRD-TG-V2.4`，产品经理终于把之前的急停裁决写进了第 3.2 节正文。
- 新版 PRD 刚拖入 L0 目录，宿主指纹检测器立刻发现 `DEC-BODY-TG-001` 绑定的段落 SHA 由 `a94f2c81e0b3` 变为 `7d18c4a09f22`，经轻量语义比对确认新版正文已完整覆盖 `approved_ruling`，自动在周五治理台弹出一条**吸收退役提案**：
  - 状态跃迁：`ACTIVE → DRIFTED → MERGED`；
  - `DEC-BODY-TG-001` 退出在线推荐槽位（历史冷归档保留追溯），知识库自动瘦身，彻底避免新旧规则打架！

#### 演化事件 4（相邻模块 30 分钟“白嫖”全部前期红利）
- Month 2，负责相邻模块**“电动侧滑门”**的工程师小张申请接入。
- **L0 平台层 100% 复用 + L1 同域公共层 70% 直接继承**：小张无需重建台架卡，也无需重写任何跨模块红线，只需运行 `/bootstrap` 生成一份仅 30 行的极简 `manifest.yaml`：

```yaml
module_id: "MOD-BODY-SLIDING-DOOR"
module_name: "电动侧滑门"
domain: "body_control"
inherits_domain_pack: "DOMAIN-PACK-BODY-V1"   # 一行继承车身域 DBC 视图 + CAP-HIL-BODY-V3 + 黄金模板

question_router:
  what_should_happen:
    - source_id: "PRD-SD-V1.5"
      path: "sources/prd/sliding_door_prd_v1.5.md"
  which_legacy_cases_affected:
    - source_id: "TC-SD-BASELINE"
      path: "sources/cases/sliding_door_cases_95.xlsx"
      baseline_tier: "Tier-A"

shared_buses:                                 # 只声明共享总线，立刻自动订阅全局免疫记忆！
  read_states: ["GLOBAL_STATE:VehPwrMd", "GLOBAL_STATE:VehSpd", "GLOBAL_STATE:OTA_UpgradeMode"]
  shared_resources: ["PHYS_RES:HighPowerBodyMotor"]
  shared_time_windows: ["TIME_WIN:PowerOffDelayCountdown", "TIME_WIN:AsyncRecognitionToAct"]
```

- **结果**：小张仅花 **30 分钟**完成接入，第一天上场评审就直接享受了经过尾门反复打磨的 `XMOD-GLOBAL-OTA-MOTOR-01`（OTA 电机禁动）、已锐化的 `MECH-COUNTDOWN-01` 和经小李核实的 `CAP-HIL-BODY-V3` 台架能力卡——**接入第 1 天即达到尾门第 4 周的成熟度！**

---

### 第 4 幕（Month 3｜逃逸缺陷修复 PR 反刍，实现跨项目高阶免疫）

- **抗原事件**：公司另一条产品线（售后诊断仪）发生一起集成漏测缺陷 `BUG-DIAG-902`：技师扫描车辆 A 时中途切车到车辆 B 再切回车辆 A，第一轮蓝牙轮询迟到的故障码回执竟然覆盖进了第二次扫描报告。当年诊断仪的存量用例全部 PASS，因为旧用例只测了正常单车扫描与单次切车。
- **飞轮 D 自动反刍**：
  1. 读取故障前父提交的诊断需求与全绿测试集 + 修复 PR Diff（开发不仅给报文加了 `scan_epoch_id`，还修补了超时重试线程里漏校验 `scan_epoch_id` 的旁路 Bug）；
  2. 自动剥离“诊断仪/蓝牙/VCI/故障码”等业务专有名词，生成第 2.4.4 节所示的跨项目通用母题 **`MECH-EPOCH-STALE-01`**（含三拍破坏剧本 + TOCTOU 与异常重试旁路四态只读探针 + `cannot_override_spec: true`）；
  3. 离线自动跑完四重迁移门禁（实体剥离通过、改为同步阻塞成功撤回、6 个历史负例 0 误报、确认非治标 Hotfix），经骨干批复进入全公司 `cross_bu_sanitized` 池，首先落入 Slot 3（Explorer 探索槽）。
- **跨项目免疫奇迹**：次周，**数字钥匙团队**评审“蓝牙断网撤权后重连并切换授权账号”需求。尽管需求全文没有“诊断仪”“扫描”任何字眼，但 `manifest` 声明了 `TIME_WIN:AsyncRecognitionToAct` 与 `B3_生命周期关系`，`MECH-EPOCH-STALE-01` 自动进入上下文！
  - AI 顺着探针的 `Q_P3（异常重试旁路）` 追问开发：“正常下发链路校验了 `key_epoch`，那断网重连后的离线缓存重放补偿队列校验了吗？”
  - 开发当场查代码惊出一身冷汗——重连补偿线程确实漏了 `key_epoch` 校验，存在已撤权旧钥匙重连瞬间误解锁的 P0 漏洞！
  - **一次漏测学费，自动演化成了跨产品线的永久免疫抗体**；`MECH-EPOCH-STALE-01` 因立下大功，效用分跃升并正式晋升 `ACTIVE` 核心槽位。

---

## 第 7 章：人机治理工作台——如何让骨干每周只花 25 分钟掌控全局进化？

### 7.1 为什么严禁“完全无人值守自动入库”？（防模型自噬退化）

近年来关于大模型自我训练的研究反复证实了 **Model Autophagy Disorder（模型自噬退化）**：当模型产生的未核实推论被自动写入知识库并喂给下一轮自己时，微小幻觉会呈指数级自我放大，几周内就会把知识库污染成充斥着自信谬误的垃圾场。

因此，本方案严格遵循**“机器负责 95% 的静默采集、归因、去重、门禁回归与起草；人类骨干只掌握最后 5% 的‘批准/收紧/打入墓碑’裁决扳机”**。通过极致的信噪比预处理，把骨干每周治理时间死锁在 **25 分钟以内**。

### 7.2 《每周五 25 分钟“刷卡式”知识治理清单（Weekly Evolution PR Digest）》模板

每周五下午自动生成一份最多包含 **Top-5 高优先级进化提案**的 Markdown/工单摘要（低价值微小改动自动折叠或攒够批量再报），骨干像审精简代码 PR 一样逐张“刷卡”：

```markdown
# 本周知识进化治理清单｜2026-W52（预计耗时：20～25 分钟）

> 本周系统共运行 6 次真实变更任务｜自动静默采集 19 条原始信号｜墓碑拦截重复废建议 7 条｜
> 过滤后仅保留 **Top-4 高价值进化提案**待您拍板：

---
### 提案 1/4｜[收紧误报护栏] MECH-COUNTDOWN-01（v1.1 → v1.2）
- **触发来源**：飞轮 A（本周任务 CHG-2026-118 小王划掉误报：“纯弹窗显示，无执行状态”）
- **拟修改 Diff**：在 `kill_switches` 追加“纯 UI 弹窗/提示音显示时长控制且无持久化状态与执行器动作”。
- **离线回归影响**：历史 4 个阳性任务 **100% 保持命中**；历史 3 个纯显示负例误报率 **100% → 0%**。
- **操作勾选**：`[x] A-批准合入` | `[ ] S-修改措辞` | `[ ] T-打入墓碑` | `[ ] D-暂缓`

### 提案 2/4｜[优雅吸收退役] DEC-BODY-TG-001（ACTIVE → MERGED）
- **触发来源**：宿主指纹变更检测（`PRD-TG-V2.4` 第 3.2 节哈希变更，语义已完整写入急停规则）
- **证据对照**：旧裁决要求“已运动不急停、清空待授权队列” ↔ 新 PRD v2.4 第 3.2 节第 4 句完全一致。
- **操作勾选**：`[x] A-批准退役(减负)` | `[ ] R-尚未写全，保留补丁`

### 提案 3/4｜[新跨项目疫苗] MECH-EPOCH-STALE-01（进入 Explorer 探索槽）
- **触发来源**：飞轮 D（诊断仪漏测 BUG-DIAG-902 修复 PR 自动反刍）
- **四重门禁报告**：实体剥离[PASS]｜反事实撤回[PASS]｜6 负例回放[0 误报]｜非治标 Hotfix[PASS]
- **操作勾选**：`[x] A-批准入探索槽` | `[ ] M-直通 MANDATORY` | `[ ] T-打入墓碑`

### 提案 4/4｜[台架能力校准] CAP-HIL-BODY-V3（v3.2 → v3.3）
- **触发来源**：飞轮 C（小李交接反馈：固件升级后 `read_can_trace` 支持按 `req_seq` 过滤，BS-01 部分缓解）
- **操作勾选**：`[ ] A-批准更新` | `[x] D-待小李实测验证一次后再批`
```

### 7.3 《单条知识净贡献周报》——直面 GPT 的灵魂之问

为了防止知识库陷入“只看条数膨胀、不看实战产效”的虚荣指标，系统每周自动按 `citation_events` 生成一张**极简净贡献账单**，直接回答：**“上周新增/修改的哪条知识，让本周哪次测试设计发生了什么有价值的改变？”**

| 知识卡片 ID | 本周状态变化 | 实际改变的真实任务 | 产生的四类具体工程价值（多选） | 对应人工/下游证据 |
|---|---|---|---|---|
| `MECH-EPOCH-STALE-01` | 新增入探索槽 | 数字钥匙 `CHG-DK-041` | **[多抓高后果风险]** 逼出重连补偿队列漏校验 `key_epoch` 漏洞 | 开发认领并提修补 PR `#8841` |
| `MECH-COUNTDOWN-01` | 收紧 `kill_switch` | 座舱提示音 `CHG-HMI-209` | **[少生废用例]** 前置拦截 3 条无关下电重入用例 | 小王审稿耗时由 35 分钟降至 12 分钟 |
| `CAP-HIL-BODY-V3` | 沿用活跃 | 电动侧滑门 `CHG-SD-012` | **[变不可执行为可执行]** 自动输出黑盒降级实验 + 剩余风险声明 | 执行人小李盲读交接 2/2 一次通过 |
| `DEC-BODY-TG-001` | 吸收退役 | 尾门 `v2.4` 基线升级 | **[撤回冗余/消除冲突]** 避免新旧版本急停条款双份打架 | 宿主 SHA 比对确认 100% 合入正文 |
| `XMOD-LEGACY-TEMP-09` | 触发回炉告警 | 本周触发 4 次、0 采纳 | **[无贡献预警]** 连续 10 次曝光零有效变化 | 下周进入 `NEEDS_REFINEMENT` 拟淘汰 |

---

## 第 8 章：四大病态自进化陷阱（Anti-Patterns）与硬工程护栏

所有带反馈闭环的系统，如果不设免疫护栏，都会在真实企业人性与模型偏差的合力下发生“病态进化”。下表列出自进化知识库最致命的四大绝症与不可绕过的工程硬防线：

| 病态陷阱（Anti-Pattern） | 发生机理与灾难后果 | 不可绕过的硬工程护栏（Hard Guardrails） |
|---|---|---|
| **陷阱 1：回音室自嗨强化（Echo-Chamber Autophagy）** | AI 在任务 1 编造了一条未经证实的“高危风险”，虽然产品未认领、也没真测出 Bug，但系统误把 AI 自己的高置信输出当历史经验存进库；到任务 2 时 AI 读回自己上次编的卡，更加自信地推给所有人，形成幻觉正反馈雪球。 | **血缘准入硬锁（Provenance Gate）**：任何仅由 AI 提出、**未经“人类在评审/终稿中显式采纳”或“真实缺陷/执行实证确认”**的产物，在数据结构上严禁进入四大飞轮的蒸馏源；`MECH` 卡强制锁定 `cannot_override_spec: true`，永远不能用模型引用次数自我提权。 |
| **陷阱 2：个人坏习惯污染公共库（Bad-Habit Contamination）** | 周五赶版本发版，测试工程师小王为了省事，把 AI 正确提醒的“连续观测 5 秒防短暂误动作后复位”和“OTA 刷写禁动检查”直接全删了交差。如果飞轮 A 傻傻地把“被删掉”等同于“误报”，就会自动把正经安全检查写进 `kill_switches` 甚至学坏！ | **三层防学坏护栏**：① 严格区分无理由省事删除（`DISMISSED_PREF`，不触发护栏削弱）与**带具体架构/物理证据的事实反驳（`DISMISSED_FP`）**；② `MANDATORY` 安全红线与四维覆盖底线（如连续观测窗口）**程序化免疫负反馈削弱**，删改它们不仅不降权，反而记入《未覆盖/跳过红线审计日志》；③ 任何对 `ACTIVE` 卡片的 `kill_switch` 增补，必须过历史阳性回归检查（防误杀真风险）并经骨干在治理台批准。 |
| **陷阱 3：跨项目保密串味泄漏（Cross-Program Confidentiality Leak）** | A 车型（未发布高度保密合作项目）的专用 CAN 信号名、特定加密握手周期、合作方代号随经验胶囊流进了公共库，次月在 B 车型（另一合作客户项目）生成测试用例时直接吐了出来，引发严重商业保密与合规事故。 | **双闸隔离 + 实体剥离硬机检**：① 存储与查询层强制实施 `security_tier` 前置 ACL 过滤，默认所有新沉淀资产仅限本 `module_id / program_id` 可见；② 欲升级为 `cross_bu_sanitized` 公共层胶囊，必须通过**确定性实体黑名单扫描（禁止出现任何项目代号、私有信号前缀、原始 IP/包名、专有标定阈值）** + 独立会话实体剥离可解释性复核 + 骨干人工勾选保密合规确认。 |
| **陷阱 4：补丁碎片化绑架主文档（Patch-Sprawl Hostage）** | 产品经理发现“反正口头拍板完测试团队会做成 `DEC` 卡片让 AI 记住”，于是彻底懒得更新正式 PRD。半年后一个模块下挂了 45 张零散 `DEC` 补丁，新人看 PRD 全是错的，真相全埋在测试补丁堆里。 | **上游反向倒逼阀（Upstream Hygiene Pressure）**：确定性规则监控两个指标——① 单模块活跃 `DEC` 数量超过 **15 条**，或 ② 任意单条 `DEC` 跨越 **≥3 个需求小版本**仍未被宿主文档吸收。触发阈值后，系统自动生成《未合入正式 PRD 的口头裁决债清单》并随版本评审报告抄送产品与研发负责人，倒逼上游文档债务清零。 |

---

## 第 9 章：零过度设计演进路线图与参考实现骨架

### 9.1 三阶段演进架构对比表（严禁过早重型化）

严格遵守 `AI辅助测试设计-革命.md` 第 12 章与第二阶段共识的务实底线——**每一项新基础设施的引入，都必须回答“拿掉它，哪类已经记录在案的真实失败会立刻复发？”**

| 演进维度 | Stage 1：种子启动期（Day 1 ～ Week 4） | Stage 2：飞轮自转期（Month 2 ～ Month 4） | Stage 3：规模扩展期（Month 5+，按瓶颈触发） |
|---|---|---|---|
| **触发进入条件** | 1 名骨干 + 1 名配合一线 + 0 专职开发即可明天启动 | 接入 ≥3 个模块、活跃胶囊 >30 张，手工统计效用与对比 Diff 耗时开始明显 | 跨模块多跳隐式依赖反复漏查，或词桥+全文检索出现经实证的召回遗漏 |
| **存储与索引** | 纯 Git 仓库 + YAML 胶囊 + `.views/*.jsonl` + 追加式 `events.jsonl` | 引入单文件 **SQLite 效用与墓碑账本**（零运维、无需部署数据库服务器） | 按实测瓶颈按需引入轻量本地向量/BM25 混合索引或静态 AST/DBC 依赖索引 |
| **发现与排序** | `manifest` 词桥 + 六类总线精确匹配 + 手工 Top-K 截断 | 全自动运行**第 3 章槽位封顶 + 贝叶斯效用竞争算法**（`context_router.py`） | 增加多跳共享状态写者图查询与跨仓契约 Diff 探针 |
| **进化与治理** | 每次散会 1 分钟双回写（台账 + `DEC` 卡）+ 周五 20 分钟人工看 Diff | 夜间 CLI 自动运行**四大飞轮蒸馏脚本**，每周五自动生成《25 分钟刷卡治理清单》 | 与企业工单/缺陷系统/CI 通过只读 MCP 自动接入逃逸缺陷与修复 PR 触发器 |
| **严格禁止事项** | 禁建向量库、禁建知识图谱、禁手抄整张信号表、禁微调模型 | 禁全自动无审入库、禁未经实证扩充至重型平台 | **半年内依然禁碰模型权重微调**（业务规则高频变动，参数化记忆极难精准撤回与审计） |

### 9.2 可直接落地的企业知识工作区目录树

无需任何专职研发搭平台，明天早上在现有 Git 仓库或共享工作区建好以下目录结构即可开跑：

```text
ai-testdesign-km/
├── 00_platform_l0/                       # L0 平台公共层（全公司 100% 复用）
│   ├── prompts/
│   │   ├── step1_plan_card.md            # 第一段：产出 1 页评审决策单与方案卡
│   │   ├── step2_incremental_cases.md    # 第二段：按模板展开增量用例稿
│   │   └── nightly_diff_distiller.md     # 夜间飞轮 A/D 离线归因蒸馏提示词
│   ├── scripts/
│   │   ├── prep_inputs.py                # 展平合并单元格、生成行号与段落 SHA 视图
│   │   ├── context_router.py             # 双铁闸 + 总线唤醒 + 槽位封顶效用路由器
│   │   ├── citation_linter.py            # 五项硬红线正则校验器 + 导出完整性检查
│   │   └── km_cli.py                     # 统一入口：bootstrap / digest / quarantine / drift-check
│   └── templates/
│       └── company_test_export_v2.xlsx   # 企业标准可导入用例模板
├── 01_domain_l1/                         # L1 同域公共层（同业务域 70% 直接继承）
│   └── body_control/
│       ├── caps/CAP-HIL-BODY-V3.yaml     # 共享 HIL 台架能力与黑盒降级协议卡
│       ├── xmods/XMOD-GLOBAL-OTA-MOTOR-01.yaml
│       └── views/body_can_signals_v4.2.jsonl
├── 02_cross_bu_motifs/                   # 跨事业部脱敏母题池（仅限 cross_bu_sanitized）
│   ├── MECH-EPOCH-STALE-01.yaml
│   └── MECH-COUNTDOWN-01.yaml
├── 03_modules_l2/                        # L2 单模块工作区（30 分钟自助接入单元）
│   ├── MOD-BODY-TAILGATE-GESTURE/
│   │   ├── manifest.yaml                 # 模块 7 问路由 + 三向词桥 + 六类总线声明
│   │   ├── decs/DEC-BODY-TG-001.yaml     # 本模块活跃业务裁决补丁
│   │   └── runs/CHG-2026-118/            # 单次任务四快照（S0/S1/S2/S3）与交付物
│   └── MOD-BODY-SLIDING-DOOR/
│       └── manifest.yaml
└── 04_ledger/                            # 效用账本、墓碑库与每周治理归档
    ├── km_evolution.sqlite               # citation_events + negative_tombstones
    └── weekly_digests/2026-W52-digest.md
```

### 9.3 三大核心确定性组件参考实现骨架

以下给出三个最核心的确定性组件蓝图（纯 Python 标准库 + SQLite，无重型第三方依赖，大模型半小时内即可补全细节投入试跑）：

#### 组件 1：`context_router.py`（双铁闸 + 总线反向唤醒 + 槽位封顶贝叶斯效用排序器）

```python
import math
from dataclasses import dataclass
from typing import List, Dict, Set

@dataclass
class Capsule:
    capsule_id: str
    capsule_type: str        # DEC | CAP | XMOD | MECH
    lifecycle_state: str     # CANDIDATE | ACTIVE | MANDATORY | DRIFTED | QUARANTINED | MERGED | ARCHIVED
    security_tier: str
    severity: str            # P0_SAFETY | P1_HIGH | P2_NORMAL
    known_time: str
    wake_buses: Set[str]
    kill_switches: List[str]
    tokens: int
    content: str

SEVERITY_W = {"P0_SAFETY": 2.0, "P1_HIGH": 1.4, "P2_NORMAL": 1.0}
CHANNEL_W  = {"bus_hook": 1.3, "gap_query": 1.2, "motif_match": 1.0, "indirect_text": 0.65}

def compute_utility_score(
    cap: Capsule, stats: Dict, match_channel: str, global_runs: int, days_since_adopted: int
) -> float:
    """确定性贝叶斯平滑效用 + 轻量 UCB 探索 + 误报指数惩罚 + Token 密度归一化"""
    shown = stats.get("shown", 0)
    weighted_adopted = stats.get("weighted_adopted", 0.0)
    dismissed_fp = stats.get("dismissed_fp", 0)

    # 1. Beta 先验平滑效用率 (alpha0=1.5, beta0=2.0)
    u_hat = (1.5 + weighted_adopted) / (1.5 + 2.0 + shown)
    # 2. 轻量 UCB 冷启动探索红利
    ucb_bonus = 0.15 * math.sqrt(math.log(global_runs + 2) / (shown + 1))
    # 3. 严重度 & 通道强度
    sev_w = SEVERITY_W.get(cap.severity, 1.0)
    ch_w = CHANNEL_W.get(match_channel, 1.0)
    # 4. 温和新鲜度衰减（仅作用于常规活跃卡，MANDATORY 不进此函数）
    freshness = max(0.5, math.exp(-0.002 * max(0, days_since_adopted - 180)))
    # 5. 误报惩罚因子
    fp_penalty = math.exp(-1.2 * (dismissed_fp / (shown + 3.0)))
    # 6. Token 密度归一化（惩罚注水长卡）
    tok_density = 1.0 / math.log(math.e + cap.tokens / 256.0)

    return round((u_hat + ucb_bonus) * sev_w * ch_w * freshness * fp_penalty * tok_density, 4)

def assemble_context_slots(
    candidates: List[Capsule],
    allowed_tiers: Set[str],
    eval_cutoff_ts: str,
    module_buses: Set[str],
    task_flags: Set[str],          # 例如 {"pure_ui_change"} 用于前置 Kill-Switch 匹配
    stats_map: Dict[str, Dict],
    global_runs: int,
    max_comp_k: int = 5,
    max_total_tokens: int = 10000,
) -> Dict[str, List[Capsule]]:
    """双铁闸过滤 -> 总线唤醒与前置排除 -> 硬槽位封顶组装"""
    slot0_mandatory, slot1_core, comp_pool, explorer_pool = [], [], [], []

    for cap in candidates:
        # 铁闸 1：前置 ACL 权限过滤（严禁越权进上下文）
        if cap.security_tier not in allowed_tiers:
            continue
        # 铁闸 2：生命周期与双时间轴过滤（防历史回放穿越）
        if cap.lifecycle_state in {"QUARANTINED", "MERGED", "ARCHIVED", "DRIFTED", "NEEDS_REFINEMENT"}:
            continue
        if cap.known_time > eval_cutoff_ts:
            continue
        # 前置排除预筛：若命中明确架构排除标志，静默剔除
        if "pure_ui_change" in task_flags and any("纯 UI" in ks for ks in cap.kill_switches):
            continue

        # 槽位分流
        if cap.lifecycle_state == "MANDATORY" and (cap.wake_buses & module_buses):
            slot0_mandatory.append(cap)
        elif cap.capsule_type in {"DEC", "CAP"} and cap.lifecycle_state == "ACTIVE":
            slot1_core.append(cap)
        elif cap.lifecycle_state == "CANDIDATE":
            score = compute_utility_score(cap, stats_map.get(cap.capsule_id, {}), "motif_match", global_runs, 0)
            explorer_pool.append((score, cap))
        elif cap.lifecycle_state == "ACTIVE":
            channel = "bus_hook" if (cap.wake_buses & module_buses) else "motif_match"
            st = stats_map.get(cap.capsule_id, {})
            score = compute_utility_score(cap, st, channel, global_runs, st.get("days_since_adopted", 0))
            comp_pool.append((score, cap))

    # Slot 2 严格 Top-K 竞争上岗；Slot 3 严格封顶 1 张探索卡
    comp_pool.sort(key=lambda x: x[0], reverse=True)
    explorer_pool.sort(key=lambda x: x[0], reverse=True)

    used_tokens = sum(c.tokens for c in slot0_mandatory + slot1_core)
    slot2_top_k, slot3_explorer = [], []

    for _, cap in comp_pool[:max_comp_k]:
        if used_tokens + cap.tokens <= max_total_tokens - 1000:
            slot2_top_k.append(cap)
            used_tokens += cap.tokens

    if explorer_pool and (used_tokens + explorer_pool[0][1].tokens <= max_total_tokens):
        slot3_explorer.append(explorer_pool[0][1])

    return {
        "slot0_mandatory": slot0_mandatory,
        "slot1_dec_cap": slot1_core,
        "slot2_competitive_top_k": slot2_top_k,
        "slot3_explorer": slot3_explorer,
    }
```

#### 组件 2：`citation_linter.py`（五项硬红线确定性引用校验器）

```python
import re
from typing import Dict, List

ID_PATTERN = re.compile(r"\b((?:PRD|DBC|DEC|CAP|XMOD|MECH|TC)-[A-Z0-9\-_.]+)\b")
VAGUE_ORACLE_WORDS = ("符合预期", "表现正常", "显示正确", "无异常", "功能正常")
OVERCLAIM_WORDS = ("风险已消除", "完全验证通过", "不存在竞态")

def lint_deliverable_rows(rows: List[Dict], valid_index: Dict[str, Dict]) -> List[Dict]:
    """在交付评审与导出 Excel 前强制执行确定性红线拦截"""
    violations = []
    for idx, row in enumerate(rows, start=1):
        case_id = row.get("case_id", f"ROW-{idx}")
        oracle_text = row.get("expected_oracle", "")
        limit_text = row.get("evidential_limit", "")
        cited_ids = set(ID_PATTERN.findall(row.get("evidence_refs", "") + " " + oracle_text))

        # 规则 1：检查 ID 存在性与活跃状态（防纯文本模型编造编号或误用已熔断卡）
        has_normative_spec = False
        uses_blackbox_ceiling = False
        for cid in cited_ids:
            meta = valid_index.get(cid)
            if not meta:
                violations.append({"case_id": case_id, "code": "ERROR_HALLUCINATED_ID", "detail": f"引用了不存在的编号 {cid}"})
                continue
            if meta["state"] in {"QUARANTINED", "DRIFTED", "ARCHIVED"}:
                violations.append({"case_id": case_id, "code": "ERROR_INACTIVE_KNOWLEDGE", "detail": f"{cid} 当前状态为 {meta['state']}，禁止引用"})
            if meta["authority"] in {"normative_spec", "DEC", "MANDATORY"}:
                has_normative_spec = True
            if meta.get("blackbox_cannot_verify_absence"):
                uses_blackbox_ceiling = True

        # 规则 2：拦截“仅凭跨项目类比 MECH 或历史老用例 TC 冒充正式验收判据”
        if row.get("status") == "Ready" and not has_normative_spec:
            violations.append({
                "case_id": case_id,
                "code": "ERROR_ANALOGY_AS_ORACLE",
                "detail": "Ready 状态用例缺少现行规范/DEC/MANDATORY 依据，严禁以 MECH 类比或老用例替代本产品规则"
            })

        # 规则 3：拦截黑盒降级实验夸大证明力
        if uses_blackbox_ceiling and (any(w in oracle_text for w in OVERCLAIM_WORDS) or "剩余风险" not in limit_text):
            violations.append({
                "case_id": case_id,
                "code": "ERROR_OVERCLAIMED_BLACKBOX",
                "detail": "引用了存在观测盲区的黑盒降级协议，必须保留剩余风险声明且严禁宣称风险已消除"
            })

        # 规则 4：拦截模糊预期废话
        if any(w in oracle_text for w in VAGUE_ORACLE_WORDS) and not re.search(r"(==|!=|0x[0-9A-Fa-f]+|\d+\s*(ms|s|%|V|A))", oracle_text):
            violations.append({
                "case_id": case_id,
                "code": "WARN_VAGUE_ORACLE",
                "detail": "预期结果含模糊词且缺少具体信号枚举、数值或可观测判据"
            })

    return violations
```

#### 组件 3：夜间人机 Diff 归因与护栏锐化蒸馏 Prompt 契约

```text
角色：你是企业测试知识引擎的离线进化分析师（仅输出结构化提案，无权直接改写正式库）。
输入材料：
1. 本次任务快照：S1（AI 方案卡及引用的胶囊列表）、S3（经评审定稿的最终用例及人工划掉理由）。
2. 关联胶囊原文：本次被唤醒胶囊的当前 YAML。
3. 历史墓碑摘要：已封禁的伪经验指纹列表。

请严格按以下四条硬约束执行归因，并输出 YAML 提案数组（无高价值发现则输出空数组 `[]`）：
1. 【防个人坏习惯污染】：若工程师仅无理由删减安全红线（MANDATORY）或连续观测窗口，标记为 `DISMISSED_PREF`（仅记日志，严禁生成削弱护栏提案）。
2. 【负向锐化优先】：若工程师因明确物理/架构边界划掉了某条胶囊建议（如“纯UI无执行器”“同步调用无队列”），必须对比该任务对象属性，提炼出一条具体、可机检的 `SHARPEN_KILL_SWITCH` 补丁，而非泛泛降低权重。
3. 【正向反驳萃取】：对 S3 中人工新增、但 S1 漏掉的高区分测试点，先判断它是因为“缺术语词桥”“缺台架能力说明”还是“缺跨模块检查点”；若属后者，草拟最小候选胶囊并显式写出“原稿会放过哪种错误实现”与“翻转哪个前提该建议必须撤回”。
4. 【墓碑避让】：若拟提议内容与历史墓碑摘要实质相同，必须放弃提议并在 `skipped_by_tombstone` 中说明。
```

---

## 第 10 章：量化评估“确实越用越好用”的北极星仪表盘与明日启动检查单

### 10.1 衡量自进化健康度的 5 条时间序列趋势线

评判一套知识管理方案是否真的在“自进化”，不能只看上线第一周的单点表现，而应跟踪随着真实任务数 $N = 1 \to 10 \to 30 \to 100$ 推进时的 **5 条时间序列趋势线**：

| 趋势线指标 | 度量方式（全自动从账本产出） | 健康“自进化”曲线形态 | 病态预警阈值（触发立刻体检） |
|---|---|---|---|
| **1. 单任务人工审改人时曲线** | 记录合作工程师在同类难度变更上确认方案 + 改定终稿的实际人时 | 从初始的与纯人工持平（甚至略高），在 $N=5\sim10$ 后**稳步下行至人工基线的 50%～65%**并趋稳 | 连续 5 个任务审改耗时不降反升 → 查上下文噪声膨胀或模板格式搬运摩擦 |
| **2. 知识唤醒“采纳率 vs 误报率”剪刀差** | 统计 Slot 2/3 胶囊的 `adopted / shown` 与 `dismissed_fp / shown` 滑动均值 | **采纳率稳步爬升（如 25% → ≥55%）**，**误报率随 Kill-Switch 锐化单调下降（如 45% → ≤15%）**，形成健康剪刀差 | 误报率持续 >35% 或采纳率跌破 20% → 暂停新增胶囊，集中做一轮护栏手术与淘汰 |
| **3. 重复同类评审问题打扰衰减率** | 统计同模块后续变更中，AI 是否再次询问此前已裁决过的同类边界问题 | 同一业务歧义在沉淀 `DEC` 卡后，后续同类打扰率应**断崖式归零（→ 0%）** | 同一问题反复问产品 2 次以上 → 查 `DEC` 检索路由漏载或词桥映射缺失 |
| **4. 新模块冷启动接入耗时衰减曲线** | 记录第 1、2、3… 个接入模块达到“一线可独立脱手使用”的实际投入工时 | 第 1 个模块 1～2 天 → 同域第 2、3 个模块借 L0/L1 继承**压缩至 30～60 分钟** | 第 3 个相近模块仍需 >4 小时建库 → 查公共能力与模块私货未正确解耦 |
| **5. 逃逸缺陷同类跨模块复发率** | 统计每季度线上/集成逃逸缺陷中，属于此前已沉淀 `MECH` 机制但在其他模块重犯的比例 | 经飞轮 D 反刍形成跨项目疫苗后，**同类底层机制在关联模块中的复发率趋近于 0** | 已沉淀疫苗却在相邻模块漏报复发 → 按白皮书 11.4 节 8 层偏差表追查总线标签或槽位截断 |

### 10.2 明天早上即可启动的《5 步最小自进化种子包搭建检查单》

不要等审批重型平台、不要等全公司梳理完知识库。明天早上上班，只需按以下 5 步走完第一圈，你的自进化知识引擎就已经正式点火运转了：

- [ ] **第 1 步（明天 09:00–10:30｜90 分钟诊断定靶）**：按《E2E 落地方向与行动计划》拿上周最贵的一份返工 AI 初稿做单变量补料排障，确认首因；在本地工作区建起第 9.2 节的 5 个标准文件夹。
- [ ] **第 2 步（Day 1 下午｜零手抄挂入 L0 原件）**：选定本周本来就要上评审的 1 个真实变更模块，把现成 PRD（新+旧）、信号/接口表、存量用例放进 L0，用大模型 20 分钟写出 `prep_inputs.py` 展平合并单元格并生成行号与段落 SHA 视图。
- [ ] **第 3 步（Day 2｜30 分钟自举首个 `manifest.yaml` 与台架卡）**：用 AI 读上述原件自动草拟首版 `manifest.yaml`（含 7 问路由、核心词桥、6 类共享总线、3～5 条黄金样例），请一线工程师花 15 分钟审改；请执行同事花 20 分钟核对写下首版 `CAP` 台架能力与观测盲区卡（注明证明力上限）。
- [ ] **第 4 步（Day 3–4｜跑通首周真实评审 + 挂入 20 行硬校验）**：把首批 3～5 条安全红线 `XMOD` 放进目录，跑通两段式产出（1 页决策单 + 标准可导入增量稿），运行 `citation_linter.py` 拦截无依据预期与模糊词后上真实评审会，并请执行同事（“小李”）做 2 条盲读交接抽检。
- [ ] **第 5 步（Day 5 下班前｜点亮第一个自进化飞轮闭环）**：花 10 分钟完成首次闭环回写——① 把评审会上产品拍板的选项一键落盘为带段落 SHA 的首张 `DEC` 卡片；② 把工程师在方案卡上划掉的 1 条最烦人误报，写成首条 `kill_switch` 补丁；③ 在台账里记下本周的灵魂答案：**“哪一条证据改变了本周哪一项测试判断？”**

---

> **结语**：真正强大的企业知识系统，从来不是靠一群人闭门造车写满十万字静态文档“建”出来的，而是靠**原位直读消除维护税、总线钩子实现主动唤醒、槽位效用锁死信噪比、四大寄生飞轮吸纳每一次真实审改与故障学费、五态新陈代谢保持轻盈锋利**，在一次次真实交付中自然“长”出来的。从本周第一张带版本指纹的 `DEC` 卡和第一条由一线划掉催生的 `kill_switch` 开始，系统就会真正走上越用越好用的复利轨道。
