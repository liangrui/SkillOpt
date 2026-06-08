# SkillOpt 项目代码深度分析计划

## 概述

本计划将对 SkillOpt 项目进行全面的代码分析，产出一系列详细的分析文档，保存在 `ReadCode/` 文件夹中。重点使用 Mermaid 图表来清晰展示训练流程的每一个细节。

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

| # | 文件名 | 内容 |
|---|--------|------|
| 1 | `01_项目总览.md` | 项目定位、核心创新、论文成果、与 DL 的类比 |
| 2 | `02_代码架构.md` | 目录结构、模块依赖关系、核心类图 |
| 3 | `03_设计理念与原理.md` | 深度学习类比设计哲学、6 阶段管线原理、epoch 边界机制 |
| 4 | `04_训练流程详解.md` | **重点文件**——训练全流程图解，含 Mermaid 流程图 |
| 5 | `05_核心模块实现.md` | 每个核心模块的实现细节分析 |
| 6 | `06_环境适配器.md` | EnvAdapter 抽象与 6 个 benchmark 实现细节 |
| 7 | `07_模型后端.md` | 多后端路由、部署配置、token 追踪 |
| 8 | `08_配置系统.md` | YAML 继承、结构化→扁平化映射、CLI 覆盖 |
| 9 | `09_优化器组件.md` | LR 调度器、梯度裁剪、自主 LR、技能更新模式 |
| 10 | `10_数据流与类型系统.md` | 类型定义、数据流转、BatchSpec |

---

## 各文件详细内容规划

### 01_项目总览.md
- 项目定位与核心创新点
- 论文关键成果（52 个评估单元全部最佳，GPT-5.5 提升 +23.5 分）
- 与传统 prompt 优化方法的区别
- 安装与快速上手
- 项目目录树（完整）

### 02_代码架构.md
- 完整目录结构树
- 模块依赖关系 Mermaid 图
- 核心类图（EnvAdapter、ReflACTTrainer、LRScheduler 等）
- 数据流向图
- 入口点分析（`scripts/train.py` → `ReflACTTrainer.train()`）

### 03_设计理念与原理.md
- **深度学习类比映射表**（完整 32 项对应关系）
- 为什么这个类比有效
- 6 阶段管线原理详解：
  - ① Rollout = 前向传播
  - ② Reflect = 反向传播
  - ③ Aggregate = 梯度聚合
  - ④ Select = 梯度裁剪
  - ⑤ Update = 参数更新
  - ⑥ Evaluate = 验证门控
- Epoch 边界机制：
  - Slow Update = 动量
  - Meta Skill = 元学习
- 验证门控的三种度量（hard/soft/mixed）

### 04_训练流程详解.md（重点文件，图解为主）
- **全局训练流程 Mermaid 图**（从配置加载到最终评估）
- **单 Step 6 阶段流程 Mermaid 图**（Rollout → Reflect → Aggregate → Select → Update → Evaluate）
- **Accumulation 循环详解图**（多 batch 累积）
- **Reflect Minibatch 并行分析图**（失败/成功分组 → minibatch → 并行 optimizer 调用）
- **Aggregate 层级合并图**（failure-first hierarchical merge）
- **Select 梯度裁剪流程图**（LR 调度 → 排名 → 裁剪）
- **Update 三种模式对比图**（patch / rewrite_from_suggestions / full_rewrite_minibatch）
- **Evaluate 验证门控决策树**（accept_new_best / accept / reject）
- **Epoch 边界 Slow Update 流程图**（纵向对比 → 比较对构建 → 优化器调用 → 注入/门控）
- **Epoch 边界 Meta Skill 流程图**
- **完整训练时序图**（多 epoch × 多 step × accumulation）
- **Step Buffer 机制图**（失败模式 + 被拒绝编辑的累积上下文）
- **Resume 断点续训流程图**

### 05_核心模块实现.md
- `ReflACTTrainer` 类详解
  - 初始化与配置解析
  - 训练循环结构
  - 状态持久化（history.json、runtime_state.json）
  - Resume 逻辑
- `EnvAdapter` 抽象基类
  - 生命周期钩子
  - Prompt 两级优先级系统
  - 代表性样本选择
- `run_minibatch_reflect` 反射引擎
  - 轨迹格式化
  - Minibatch 分组与并行
  - 错误/成功分析器
- `merge_patches` 聚合引擎
  - 层级合并算法
  - Failure-first 策略
- `rank_and_select` 梯度裁剪
  - LLM 驱动的编辑排名
  - 截断回退
- `apply_patch_with_report` 技能更新
  - 5 种编辑操作（append/insert_after/replace/delete）
  - Slow Update 保护区域
- `evaluate_gate` 验证门控
  - 三种度量选择
  - 决策逻辑

### 06_环境适配器.md
- EnvAdapter 抽象接口
- SearchQA 适配器（最简参考实现）
- ALFWorld 适配器（具身 Agent，需 Ray）
- SpreadsheetBench 适配器（代码生成 + ReAct Agent）
- DocVQA / LiveMath / OfficeQA 适配器
- 环境特定 Prompt 文件
- 初始技能文件（`initial.md`）
- 新增 Benchmark 指南

### 07_模型后端.md
- Router 路由机制
- Azure OpenAI 后端（optimizer/target 独立配置）
- Claude 后端
- Qwen 本地 vLLM 后端
- MiniMax 后端
- Codex Exec / Claude Code Exec 执行后端
- Token 追踪系统
- Reasoning Effort 控制

### 08_配置系统.md
- YAML `_base_` 继承机制
- 结构化配置 vs 扁平配置
- `_FLATTEN_MAP` 完整映射表
- CLI 参数覆盖（`--cfg-options` + legacy flat keys）
- 环境特定配置覆盖
- 运行时派生字段（train_size、steps_per_epoch 等）

### 09_优化器组件.md
- LR 调度器（Constant / Linear / Cosine / Autonomous）
- 自主学习率决策（`decide_autonomous_learning_rate`）
- 技能更新模式（patch / rewrite / full_rewrite_minibatch）
- Slow Update 机制
  - 比较对构建（improved/regressed/persistent_fail/stable_success）
  - 纵向对比策略（mixed/changed/unchanged）
  - 保护区域注入
  - 两种接受模式（force-accept vs gated）
- Meta Skill 机制
  - 优化器侧记忆
  - 上下文注入

### 10_数据流与类型系统.md
- 核心类型定义（Edit / Patch / RolloutResult / RawPatch / SlowUpdateResult）
- BatchSpec 数据流
- 训练数据加载（SplitDataLoader）
- 评分系统（hard / soft / compute_score）
- JSON 工具函数

---

## 图表规划（Mermaid）

以下图表将贯穿各文档，重点在 `04_训练流程详解.md`：

1. **项目模块依赖图**（graph TD）
2. **核心类图**（classDiagram）
3. **全局训练流程图**（flowchart TD）—— 从 `main()` 到最终 summary
4. **单 Step 6 阶段流程图**（flowchart LR）
5. **Accumulation 循环图**（flowchart TD）
6. **Reflect Minibatch 并行图**（flowchart TD）
7. **Aggregate 层级合并图**（flowchart TD）
8. **Select 裁剪流程图**（flowchart TD）
9. **Update 三模式对比图**（flowchart TD）
10. **Evaluate 门控决策树**（flowchart TD）
11. **Slow Update 流程图**（flowchart TD）
12. **Meta Skill 流程图**（flowchart TD）
13. **完整训练时序图**（sequenceDiagram）
14. **Step Buffer 机制图**（flowchart LR）
15. **Resume 断点续训图**（flowchart TD）
16. **配置加载流程图**（flowchart TD）
17. **数据加载流程图**（flowchart TD）
18. **模型后端路由图**（flowchart TD）

---

## 实施步骤

### Step 1: 创建 ReadCode 目录
```bash
mkdir -p /workspace/ReadCode
```

### Step 2: 编写 01_项目总览.md
- 基于 README.md 和论文信息
- 包含完整目录树

### Step 3: 编写 02_代码架构.md
- 基于 LS 和代码阅读结果
- 包含模块依赖 Mermaid 图和核心类图

### Step 4: 编写 03_设计理念与原理.md
- 基于 `docs/guide/dl-analogy.md` 和 `docs/guide/training-loop.md`
- 深度展开每个类比

### Step 5: 编写 04_训练流程详解.md（重点）
- 基于 `trainer.py` 的完整分析
- 大量 Mermaid 图表
- 逐行解读关键逻辑

### Step 6: 编写 05_核心模块实现.md
- 逐一分析每个核心模块

### Step 7: 编写 06-10 其余文档
- 并行编写环境适配器、模型后端、配置系统、优化器组件、数据流文档

---

## 假设与决策

1. **图表格式**：使用 Mermaid 语法，GitHub 和大多数 Markdown 渲染器原生支持
2. **语言**：全部使用中文
3. **代码引用**：使用 `file:///` 链接指向源文件具体行号
4. **深度**：每个模块都从"是什么→为什么→怎么实现"三个层面分析
5. **重点**：训练流程图解是核心产出，`04_训练流程详解.md` 将是最详细的文件

---

## 验证步骤

1. 检查所有 Mermaid 图表语法正确性
2. 确认所有文件路径引用准确
3. 确认训练流程图与 `trainer.py` 源码一致
4. 确认类型系统描述与 `types.py` 一致
5. 确认配置映射与 `config.py` 的 `_FLATTEN_MAP` 一致
