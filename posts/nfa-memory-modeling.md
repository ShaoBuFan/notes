---
title: NFA：NPC 记忆建模
date: 2026-07-04
status: 已有记录
desc: 把 NPC 的记忆建模为向量空间 → 叙事图 → 信念场，让人格与关系从经历中涌现。
tags: [Agent, 记忆, Python]
---

# NFA：NPC 记忆建模

Narrative-Field-Architecture（NFA）是一个 Python 实验项目：不给 NPC 写死人格脚本，而是让它从经历中长出来。代码在 [github.com/ShaoBuFan/Narrative-Field-Architecture](https://github.com/ShaoBuFan/Narrative-Field-Architecture)。

## 三层建模

1. **向量空间**：经历以 embedding 存入 Chroma（bge-m3），可按语义召回。
2. **叙事图**：事件之间建立因果与时间关系，SQLite 持久化。
3. **信念场**：对他人与世界的信念随经历更新，人格与关系是信念场的涌现结果，而不是预设参数。

## 现状

48 个测试覆盖核心逻辑；推理走 DeepSeek。版本迭代到 v9+，仍是实验性质。
