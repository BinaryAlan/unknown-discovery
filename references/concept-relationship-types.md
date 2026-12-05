# 知识探索图谱规范（Concept Relationship Types & Schema）

本规范定义阶段 4（知识网络扩展）与知识地图模板中使用的统一数据结构，确保知识地图不是一堆零散名词，而是**可推理、可增量扩展的关系网络**。

---

## 一、概念节点 8 大标准属性

知识地图中的每一个概念节点，必须维护以下 8 个字段：

| 属性 | 字段说明 | 取值规范 / 示例 |
| :--- | :--- | :--- |
| **1. 名称** | 中英文专业术语（英文标准词必填） | `代码知识图谱 (Code Knowledge Graph)` |
| **2. 来源** | 由哪个原始问题、发现策略或父节点牵出 | `来自「复杂项目理解」- 策略1(同义) / 阶段3检索牵出` |
| **3. 关系** | 与核心问题或其他节点的连接关系 | `上游: AST Analysis; 替代: 纯向量 RAG; 互补: Codebase Indexing` |
| **4. 价值** | 一句话说明它能解决什么具体问题 | `显式建模函数/模块调用与依赖关系，解决跨文件推理盲区` |
| **5. 证据** | 外部查证的论文、文档、开源项目或案例 | `A级: Sourcegraph SCIP / Tree-sitter / GraphRAG 论文` 或 `[待外部验证]` |
| **6. 成熟度** | 客观技术/商业成熟度 | `成熟` / `发展中` / `实验性` / `个人推测` |
| **7. 适用性** | 结合当前用户约束的适配程度 | `高` / `中` / `低` + 一句话前提条件 |
| **8. 探索状态** | 节点在探索生命周期中的当前状态 | `未检索` / `已检索` / `已验证` / `已检索-搁置` / `已排除` |

---

## 二、6 种标准关系类型（边类型）

在 Mermaid 图和台账表中，统一使用以下 6 种语义关系连接节点：

| 关系类型 | 英文标识 | 方向含义 | 典型示例 |
| :--- | :--- | :--- | :--- |
| **上游** | `upstream` | A 是 B 的前置输入或先决条件 | `AST 解析` --上游--> `代码知识图谱` |
| **下游** | `downstream` | B 承接 A 的输出（评估、消费、维护） | `记忆编码` --下游--> `记忆检索与冲突消解` |
| **依赖** | `depends_on` | A 的运行强依赖 B 的存在 | `Character Consistency` --依赖--> `Asset Management` |
| **包含** | `contains` | A 是更宏观的体系，B 是其子模块 | `Production Pipeline` --包含--> `Storyboarding` |
| **替代** | `replaces` | A 与 B 目标相同但路线互斥/竞争 | `Hybrid Search` --替代--> `纯向量检索` |
| **互补** | `complements` | A 与 B 组合使用可产生 1+1>2 效果 | `Codebase Indexing` --互补--> `Evaluation Framework` |

---

## 三、节点探索状态机

```mermaid
stateDiagram-v2
    [*] --> 未检索: 阶段2/4 挖掘入表
    未检索 --> 已检索: 阶段3 完成外部查询
    已检索 --> 已验证: 阶段5 核验通过 (≥15分或高创新例外)
    已检索 --> 已检索_搁置: 阶段5 中低价值 (10-14分)
    已检索 --> 已排除: 阶段5 淘汰 (<10分或查无实证)
    已检索_搁置 --> 已检索: 后续会话约束变化时重新激活
```

---

## 四、主题簇分组规范（防图谱混乱）

当节点超过 6 个时，禁止把所有节点平铺在同一层，必须按**功能域/问题维度**归入 3～5 个主题簇（Subgraph）。

例如「AI 长期理解复杂项目」可分为 4 个主题簇：
- **信息管理**：`Context Engineering` / `RAG` / `Memory Management` / `Knowledge Graph`
- **代码理解**：`Codebase Indexing` / `AST Analysis` / `Dependency Graph` / `Program Slicing`
- **任务执行**：`Agent Orchestration` / `Task Decomposition` / `Workflow Engine`
- **质量保障**：`Evaluation Framework` / `Regression Testing` / `Self-Reflection`
