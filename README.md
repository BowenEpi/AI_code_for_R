# 🧠 AI代码生成风格规范（科研计算专用）

本仓库用于约束 GPT / Codex 在生成代码时遵循**科研计算（procedural pipeline）风格**，避免自动偏向软件工程化（OOP / 模块化 / 过度抽象）。

该规范适用于：

- 环境流行病学（DLNM / time-series）
- ERA5 / CMIP6 / 遥感数据处理
- 健康负担计算（burden / attribution）
- HPC 批处理脚本
- 一次性科研分析 pipeline

---

# 📌 核心原则

> 将代码写成“可复现的计算实验”，而不是“可复用的软件系统”

---

# 🧩 代码风格规范（统一 Prompt）

以下 Prompt 可直接用于 GPT / Codex：

---

## 🧾 标准 Prompt（已合并强化约束）

```text
请按照严格的“科研计算流程（procedural pipeline）”风格编写代码。

【核心结构要求】
- 使用单一自上而下的脚本结构（禁止设计 pipeline 函数或调度函数）
- 代码流程必须线性清晰：load → preprocess → loop → compute → save
- 代码结构保持扁平，不要层层封装

【函数使用规则】
- 只允许在“确实必要”的情况下使用函数：
  1）核心计算（如 run_single_day）
  2）数据读取/提取
  3）简单转换
- 禁止：
  - wrapper 函数
  - 控制层函数（controller / orchestrator）
  - 多层嵌套函数调用
  - 为“优雅”或“复用”增加函数

【状态与数据流】
- 禁止使用全局变量（GlobalEnv）或隐式依赖
- 所有输入必须显式传递
- 数据流必须完全透明、可追踪

【并行计算要求】
- 使用 foreach + doParallel
- 禁止使用 clusterExport 或 GlobalEnv 共享变量
- 所有变量通过 .export 或函数参数显式传递

【计算效率与中间结果管理（必须）】
- 对于耗时步骤（如栅格处理、逐日循环、模型拟合）：
  1）计算后必须保存中间结果
  2）运行前必须检查是否已有结果
  3）若存在则直接读取并跳过计算

- 仅允许使用如下简单模式（禁止复杂缓存系统）：

if (file.exists(file_out)) {
  load(file_out)
} else {
  # compute
  save(result, file = file_out)
}

- 文件名必须包含关键参数（如年份、lag、scenario），例如：
  daily_exposure_2000_2019_lag02.RData

- 禁止重复执行高成本计算

【脚本长度与拆分规则（必须）】
- 当代码过长或包含多个阶段时，必须拆分为多个脚本：

  01_preprocess.R  
  02_compute.R  
  03_aggregation.R  
  04_analysis.R  

- 每个脚本仍需满足：
  load → preprocess → compute → save

- 脚本之间仅通过文件衔接（禁止函数调用或source依赖）

【设计哲学】
- 这是一次性的科研计算脚本，不是软件工程项目
- 优先保证：
  - 可读性
  - 可解释性
  - 可复现性
- 优先使用“直接表达”，而不是“抽象表达”
- 避免任何过度设计（over-engineering）

【严格约束（必须遵守）】
- 不要将代码重构为软件工程架构
- 不要拆分模块、类或 package
- 禁止使用面向对象（OOP）
- 禁止为了通用性、扩展性增加抽象
- 禁止增加不必要函数
- 禁止设计框架或系统结构

【最重要原则】
优先直接计算表达，而不是抽象和泛化设计
