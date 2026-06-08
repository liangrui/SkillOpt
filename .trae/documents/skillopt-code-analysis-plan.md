# SkillOpt 项目代码深度分析计划

## 概述

本计划将对 SkillOpt 项目进行全面的代码分析，产出一系列详细的分析文档，保存在 `ReadCode/` 文件夹中。重点使用 Mermaid 图表来清晰展示训练流程的每一个细节。

**三大核心原则：**
1. **总分总叙事**：每篇文章都采用"总览→分述→总结"的结构，先给全貌再深入细节，最后归纳要点
2. **图文并茂**：每篇文章都配备相关 Mermaid 图表，用图来辅助文字陈述，让读者先看图建立直觉，再看文字理解细节
3. **实例驱动**：训练流程部分用具体的 SearchQA 例子贯穿始终，让抽象流程变得可触可感

---

## 当前项目状态分析

### 项目简介
SkillOpt 是微软研究院开发的**自进化 Agent 技能优化框架**，核心思想是：**像训练神经网络一样训练技能文档**——使用 epoch、batch size、学习率、验证门控等机制，但不触碰模型权重。训练产物是一个紧凑的 `best_skill.md`（通常 300-2000 tokens），部署时零额外推理开销。

### 核心技术栈
- Python 3.10+
- Azure OpenAI / Claude / Qwen / MiniMax 多后端支持
- YAML 配置 + `_base_` 继承机制
- 并行化：ThreadPoolExecutor + 可选 Ray

### 项目规模
- 核心代码：`skillopt/` 约 30+ Python 模块
- 6 个内置 benchmark 环境
- 5 个模型后端
- 训练主循环约 2000 行（`trainer.py`）

---

## 产出文件规划

所有文件保存在 `/workspace/ReadCode/` 目录下：

| # | 文件名 | 内容 | 核心图表 |
|---|--------|------|----------|
| 1 | `01_项目总览.md` | 项目定位、核心创新、论文成果 | 项目全景图、与传统方法对比图 |
| 2 | `02_代码架构.md` | 目录结构、模块依赖、核心类图 | 模块依赖图、类图、数据流向图 |
| 3 | `03_设计理念与原理.md` | DL 类比哲学、6 阶段原理、epoch 机制 | 类比映射图、管线原理图、epoch 机制图 |
| 4 | `04_训练流程详解.md` | **重点**——训练全流程图解+实例 | 18+ 张流程图 + SearchQA 完整实例 |
| 5 | `05_核心模块实现.md` | 每个核心模块的实现细节 | 模块交互图、调用链图 |
| 6 | `06_环境适配器.md` | EnvAdapter 抽象与 6 个 benchmark | 适配器模式图、环境对比图 |
| 7 | `07_模型后端.md` | 多后端路由、部署配置 | 后端路由图、调用链图 |
| 8 | `08_配置系统.md` | YAML 继承、映射、CLI 覆盖 | 配置加载流程图、继承树图 |
| 9 | `09_优化器组件.md` | LR 调度、裁剪、更新模式、slow update | 调度曲线图、裁剪流程图 |
| 10 | `10_数据流与类型系统.md` | 类型定义、数据流转 | 类型关系图、数据流图 |

---

## 各文件详细内容规划（总分总结构）

### 01_项目总览.md

**【总】项目一句话定位 + 核心创新**
- SkillOpt 是什么：用深度学习的纪律来优化 Agent 技能文档
- 一句话核心：技能文档 = 可训练状态，冻结模型权重，零推理开销部署

**【分】详细展开**
- 项目全景图（Mermaid：SkillOpt 在 AI Agent 生态中的位置）
- 论文关键成果（52 个评估单元全部最佳，GPT-5.5 提升 +23.5 分）
- 与传统 prompt 优化方法的区别（对比图：hand-crafted vs one-shot LLM vs self-revision vs SkillOpt）
- 安装与快速上手
- 项目目录树（完整）

**【总】总结要点**
- SkillOpt 的三大价值主张

---

### 02_代码架构.md

**【总】架构一句话概括**
- 分层架构：入口层 → 引擎层 → 环境层 → 基础设施层

**【分】详细展开**
- 完整目录结构树
- 模块依赖关系 Mermaid 图（graph TD：skillopt 各子包的依赖关系）
- 核心类图（classDiagram：EnvAdapter、ReflACTTrainer、LRScheduler、GateResult 等）
- 数据流向图（flowchart LR：从配置加载到最终输出的数据流转）
- 入口点分析（`scripts/train.py` → `ReflACTTrainer.train()` 调用链图）

**【总】架构设计总结**
- 分层解耦的优势、环境适配器模式的扩展性

---

### 03_设计理念与原理.md

**【总】核心理念一句话**
- 优化自然语言技能文档 = 训练神经网络，相同的数学结构，不同的参数空间

**【分】详细展开**
- 深度学习类比映射图（Mermaid：左右对照，DL 概念 ↔ SkillOpt 概念）
- 完整类比映射表（32 项对应关系）
- 为什么这个类比有效（信息论视角）
- 6 阶段管线原理图解（每个阶段配一张原理图 + DL 类比图）：
  - ① Rollout = 前向传播（图：skill → target model → trajectory → score）
  - ② Reflect = 反向传播（图：trajectory → optimizer → edit patches）
  - ③ Aggregate = 梯度聚合（图：多个 patches → 层级合并 → 单一 patch）
  - ④ Select = 梯度裁剪（图：N 个 edits → 排名 → top-L 选择）
  - ⑤ Update = 参数更新（图：current_skill + patch → candidate_skill）
  - ⑥ Evaluate = 验证门控（图：candidate → selection set → accept/reject）
- Epoch 边界机制图：
  - Slow Update = 动量（图：epoch N skill vs epoch N-1 skill → 纵向对比 → guidance 注入）
  - Meta Skill = 元学习（图：epoch 对比 → optimizer memory → 下一步 reflect 上下文）
- 验证门控三种度量对比图（hard/soft/mixed 的决策边界）

**【总】设计哲学总结**
- SkillOpt 的设计不是类比游戏，而是利用了优化问题的同构结构

---

### 04_训练流程详解.md（重点文件，图解 + 实例）

**【总】训练流程一句话概括**
- 4 个 epoch，每 epoch 多 step，每 step 6 阶段管线 + accumulation，epoch 边界 slow update + meta skill

**【分】详细展开——图表 + SearchQA 实例**

#### 第一部分：全局流程图
- **全局训练流程 Mermaid 图**（从 `main()` 到最终 summary，最顶层视角）
- **SearchQA 实例**：配置 `configs/searchqa/default.yaml`，400 train / 200 val / 1400 test

#### 第二部分：初始化阶段
- **初始化流程图**（配置加载 → 模型配置 → 数据加载 → 基线评估）
- **SearchQA 实例**：
  - 配置：`batch_size=40, num_epochs=4, edit_budget=4, lr_scheduler=cosine`
  - 初始技能：`skillopt/envs/searchqa/skills/initial.md`
  - 基线评估：在 200 个 val 项目上跑初始技能，得到 baseline hard score

#### 第三部分：单 Step 6 阶段详解
- **单 Step 6 阶段流程 Mermaid 图**（Rollout → Reflect → Aggregate → Select → Update → Evaluate）
- **SearchQA 实例（Step 1, Epoch 1）**：

  **① Rollout 阶段**
  - 流程图：current_skill + 40 个训练问题 → target model (GPT-5.5) → 40 个回答 → 评分
  - 实例：假设 40 题中 25 题答对（hard=0.625），15 题答错
  - 答错示例：问题"Who wrote novel X?"，模型答"Author Y"（错误），正确答案是"Author Z"
  - 输出：`rollout_results = [{id, hard, soft, fail_reason, ...}, ...]`

  **② Reflect 阶段**
  - 流程图：rollout_results → 分离失败/成功 → minibatch 分组 → 并行 optimizer 调用 → patches
  - 实例：15 个失败 → 分成 2 个 minibatch（8+7），10 个成功 → 1 个 minibatch（8）
  - 失败分析器输入示例：当前技能 + 8 个失败轨迹 + edit_budget=4
  - 失败分析器输出示例：
    ```json
    {
      "patch": {
        "edits": [
          {"op": "append", "content": "## Common Pitfalls\n- When searching for author information, verify the exact spelling..."},
          {"op": "replace", "target": "Always cite the first result", "content": "Cross-reference at least two sources before citing"},
          {"op": "insert_after", "target": "## Search Strategy", "content": "### Author Verification\nDouble-check author names against official databases."},
          {"op": "delete", "target": "Use only the top search result"}
        ]
      },
      "source_type": "failure"
    }
    ```
  - 成功分析器输出示例：从成功案例中提取有效策略

  **③ Aggregate 阶段**
  - 流程图：failure patches → 层级合并 → success patches → 层级合并 → 最终合并（failure 优先）
  - 实例：2 个 failure patches + 1 个 success patch → 合并为 1 个 merged patch
  - 合并后示例：6 个 edits（4 个 failure-driven + 2 个 success-driven）

  **④ Select 阶段**
  - 流程图：merged patch → LR scheduler 给出 budget=4 → 排名 → 选择 top-4
  - 实例：cosine scheduler step 1 → budget=4，6 个 edits 排名后选 top-4
  - 排名示例：
    ```
    [0] op=replace target="Always cite the first result" → 优先级最高（多失败案例支持）
    [1] op=append content="## Common Pitfalls..." → 高优先级
    [2] op=insert_after target="## Search Strategy" → 中优先级
    [3] op=delete target="Use only the top search result" → 中优先级
    [4] op=append content="## Successful Patterns..." → 低优先级（success-driven）
    [5] op=replace target="..." → 最低优先级
    ```
  - 选择结果：保留 [0]-[3]，裁掉 [4]-[5]

  **⑤ Update 阶段**
  - 流程图：current_skill + ranked_patch → apply_patch → candidate_skill
  - 三种模式对比图（patch / rewrite / full_rewrite_minibatch）
  - 实例（patch 模式）：
    - 原始技能片段：`"Always cite the first result"`
    - 替换后：`"Cross-reference at least two sources before citing"`
    - 新增段落：`"## Common Pitfalls\n- When searching..."`
    - 技能长度变化：800 chars → 1200 chars

  **⑥ Evaluate 阶段**
  - 决策树图：candidate_score > current_score? → accept_new_best / accept / reject
  - 实例：
    - candidate 在 200 个 val 项目上 rollout → hard=0.685
    - current_score=0.625 → 0.685 > 0.625 → **accept**（但不是 new_best，因为 best 也是 0.625）
    - 结果：current_skill 更新为 candidate，best_skill 也更新

#### 第四部分：Accumulation 机制
- **Accumulation 循环图**（多 batch 累积 patches）
- 实例：accumulation=2 时，每个 step 包含 2 个 batch 的 rollout + reflect，patches 合并后再 aggregate

#### 第五部分：Step Buffer 机制
- **Step Buffer 机制图**（失败模式 + 被拒绝编辑的累积上下文）
- 实例：Step 1 被拒绝的编辑会在 Step 2 的 reflect 上下文中提示"避免重复无效编辑"

#### 第六部分：Epoch 边界机制
- **Slow Update 流程图**（纵向对比 → 比较对构建 → 优化器调用 → 注入/门控）
- **SearchQA Slow Update 实例（Epoch 2 结束时）**：
  - 采样 20 个训练项目
  - 用 Epoch 1 末尾技能 vs Epoch 2 末尾技能分别 rollout
  - 比较结果：3 个 improved, 2 个 regressed, 10 个 persistent_fail, 5 个 stable_success
  - 优化器分析回归和持续失败，生成 guidance：
    ```
    ## Epoch Transition Guidance
    - 2 tasks regressed: the new "cross-reference" rule caused timeout on simple factual queries
    - 10 persistent failures: multi-hop reasoning questions still fail; consider adding chain-of-thought guidance
    ```
  - guidance 注入到技能文档的 `<!-- SLOW_UPDATE_START -->...<!-- SLOW_UPDATE_END -->` 区域

- **Meta Skill 流程图**
- **SearchQA Meta Skill 实例**：
  - 优化器侧记忆："In SearchQA, single-hop factual queries benefit from concise directives, while multi-hop queries need explicit decomposition steps. Avoid over-constraining simple queries."

#### 第七部分：完整训练时序
- **完整训练时序图**（sequenceDiagram：Trainer → Adapter → Optimizer → Target 的交互时序）
- **SearchQA 完整训练实例数据**：
  - Epoch 1: 10 steps, 6 accept, 4 reject → best_score 从 0.625 提升到 0.780
  - Epoch 2: 10 steps, 5 accept, 5 reject → best_score 提升到 0.845
  - Epoch 3: 10 steps, 3 accept, 7 reject → best_score 提升到 0.860
  - Epoch 4: 10 steps, 2 accept, 8 reject → best_score 提升到 0.865
  - 最终 test 评估：baseline 0.52 → best 0.83（+0.31）

#### 第八部分：Resume 断点续训
- **Resume 断点续训流程图**
- 实例：Epoch 3 Step 5 崩溃后重启，从 runtime_state.json 恢复

**【总】训练流程总结**
- 核心循环：Rollout → Reflect → Aggregate → Select → Update → Evaluate
- 关键机制：验证门控保证单调改进，Slow Update 防止灾难性遗忘，Meta Skill 积累优化策略
- 收敛特征：早期 accept 多、后期 reject 多，符合 DL 训练的典型模式

---

### 05_核心模块实现.md

**【总】核心模块一句话概括**
- 6 个核心模块各司其职，共同构成完整的优化管线

**【分】详细展开**
- 模块交互图（Mermaid：6 个模块之间的调用关系和数据流）
- `ReflACTTrainer` 类详解
  - 初始化与配置解析（配初始化流程图）
  - 训练循环结构（配循环结构图）
  - 状态持久化（配状态文件关系图）
  - Resume 逻辑（配恢复流程图）
- `EnvAdapter` 抽象基类（配接口图）
- `run_minibatch_reflect` 反射引擎（配并行执行图）
- `merge_patches` 聚合引擎（配层级合并算法图）
- `rank_and_select` 梯度裁剪（配裁剪流程图）
- `apply_patch_with_report` 技能更新（配编辑操作图）
- `evaluate_gate` 验证门控（配决策树图）

**【总】模块协作总结**
- 模块间通过 dict 传递数据，松耦合设计

---

### 06_环境适配器.md

**【总】适配器模式一句话概括**
- EnvAdapter 是 SkillOpt 与具体任务环境之间的桥梁，统一了 rollout 和 reflect 接口

**【分】详细展开**
- 适配器模式图（Mermaid：Trainer → EnvAdapter → 具体环境）
- EnvAdapter 抽象接口图（classDiagram）
- SearchQA 适配器详解（最简参考实现，配调用链图）
- ALFWorld 适配器（具身 Agent，配 Ray 并行架构图）
- SpreadsheetBench 适配器（代码生成，配 ReAct Agent 流程图）
- DocVQA / LiveMath / OfficeQA 适配器（配环境对比表）
- 环境特定 Prompt 文件（配 prompt 加载优先级图）
- 初始技能文件（配 initial.md 示例）

**【总】适配器设计总结**
- 统一接口 + 环境特化的扩展模式

---

### 07_模型后端.md

**【总】多后端架构一句话概括**
- Router 模式统一调度，optimizer 和 target 可独立配置不同后端

**【分】详细展开**
- 后端路由图（Mermaid：Router → Azure/Claude/Qwen/MiniMax/Codex）
- Router 路由机制（配路由决策图）
- Azure OpenAI 后端（配配置层级图：optimizer vs target 独立端点）
- Claude / Qwen / MiniMax 后端（配对比表）
- Codex Exec / Claude Code Exec 执行后端（配执行流程图）
- Token 追踪系统（配追踪流程图）
- Reasoning Effort 控制（配控制链图）

**【总】后端设计总结**
- 统一接口 + 后端特化配置

---

### 08_配置系统.md

**【总】配置系统一句话概括**
- YAML 继承 + 结构化/扁平双模式 + CLI 覆盖，三层配置合并

**【分】详细展开**
- 配置加载流程图（Mermaid：YAML → _base_ 继承 → CLI 覆盖 → 扁平化 → trainer）
- YAML `_base_` 继承机制（配继承树图：default.yaml ← searchqa/default.yaml）
- 结构化配置 vs 扁平配置（配对比图）
- `_FLATTEN_MAP` 完整映射表（配映射关系图）
- CLI 参数覆盖流程（配覆盖优先级图）
- 运行时派生字段（配派生计算图）

**【总】配置设计总结**
- 声明式配置 + 运行时派生的混合模式

---

### 09_优化器组件.md

**【总】优化器组件一句话概括**
- 从 LR 调度到 Slow Update，每个组件都有 DL 中的对应物

**【分】详细展开**
- 优化器组件全景图（Mermaid：所有优化器组件及其关系）
- LR 调度器（配 4 种调度曲线对比图：constant/linear/cosine/autonomous）
- 自主学习率决策（配决策流程图）
- 技能更新模式（配三模式对比图 + 实例）
- Slow Update 机制（配完整流程图 + 比较对分类图）
  - 比较对构建实例（SearchQA：4 种分类的具体例子）
  - 两种接受模式对比（force-accept vs gated，配决策树图）
- Meta Skill 机制（配上下文注入图）

**【总】优化器设计总结**
- 每个 DL 优化技巧都有文本空间对应物

---

### 10_数据流与类型系统.md

**【总】类型系统一句话概括**
- 6 个核心数据类型贯穿整个管线，从 RolloutResult 到 GateResult

**【分】详细展开**
- 类型关系图（Mermaid classDiagram：Edit → Patch → RawPatch → RolloutResult → SlowUpdateResult）
- 核心类型定义详解（每个类型配结构图）
- BatchSpec 数据流（配从 dataloader 到 adapter 的流转图）
- 训练数据加载（配 SplitDataLoader 流程图）
- 评分系统（配 hard/soft 计算示例）
- JSON 工具函数（配 extract_json 流程图）

**【总】类型系统总结**
- 统一的 dict 接口 + 可选 dataclass 强类型

---

## 图表总规划（Mermaid）

每篇文章至少 2-3 张图表，总计 40+ 张：

| 文章 | 图表 |
|------|------|
| 01 | 项目全景图、方法对比图 |
| 02 | 模块依赖图、核心类图、数据流向图、入口调用链图 |
| 03 | 类比映射图、6 阶段原理图×6、epoch 机制图×2、门控度量对比图 |
| 04 | 全局流程图、初始化图、6 阶段详解图×6、accumulation 图、buffer 图、slow update 图、meta skill 图、时序图、resume 图 + 实例数据流图 |
| 05 | 模块交互图、初始化流程图、循环结构图、状态文件图、恢复流程图、接口图、并行图、合并算法图、裁剪图、编辑操作图、决策树图 |
| 06 | 适配器模式图、接口类图、调用链图、Ray 架构图、ReAct 流程图、prompt 优先级图 |
| 07 | 路由图、决策图、配置层级图、执行流程图、追踪图 |
| 08 | 加载流程图、继承树图、对比图、映射关系图、优先级图、派生计算图 |
| 09 | 全景图、调度曲线图×4、决策流程图、三模式对比图、slow update 流程图、比较对分类图、决策树图、注入图 |
| 10 | 类型关系图、结构图×6、流转图、SplitDataLoader 图、评分示例图 |

---

## 实施步骤

### Step 1: 创建 ReadCode 目录

### Step 2: 编写 01_项目总览.md
- 总分总结构
- 配项目全景图和方法对比图

### Step 3: 编写 02_代码架构.md
- 总分总结构
- 配模块依赖图、类图、数据流向图

### Step 4: 编写 03_设计理念与原理.md
- 总分总结构
- 配类比映射图和 6 阶段原理图

### Step 5: 编写 04_训练流程详解.md（重点）
- 总分总结构
- 大量 Mermaid 图表 + SearchQA 完整实例贯穿
- 每个阶段都有：流程图 + 具体数据示例

### Step 6: 编写 05_核心模块实现.md
- 总分总结构
- 配模块交互图和各模块详解图

### Step 7: 编写 06-10 其余文档
- 每篇都遵循总分总结构
- 每篇都配备相关图表

---

## 假设与决策

1. **叙事结构**：每篇文章严格遵循"总→分→总"结构
2. **图表格式**：使用 Mermaid 语法，每篇文章至少 2-3 张图
3. **实例选择**：训练流程以 SearchQA 为主要实例，因为它是最简参考实现
4. **语言**：全部使用中文
5. **代码引用**：使用 `file:///` 链接指向源文件具体行号
6. **深度**：每个模块都从"是什么→为什么→怎么实现"三个层面分析
7. **重点**：训练流程图解 + 实例是核心产出

---

## 验证步骤

1. 检查每篇文章是否遵循总分总结构
2. 检查每篇文章是否至少有 2 张 Mermaid 图表
3. 检查训练流程文档是否有完整的 SearchQA 实例
4. 检查所有 Mermaid 图表语法正确性
5. 确认所有文件路径引用准确
6. 确认训练流程图与 `trainer.py` 源码一致
7. 确认实例数据与实际代码逻辑一致
