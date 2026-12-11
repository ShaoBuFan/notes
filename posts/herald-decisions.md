---
title: Herald 决策记录
date: 2026-12-01
status: 已有记录
desc: 从零手写 Agent harness 的取舍：Issue-first 任务流、治理文档、离线测试门禁。
tags: [Agent, Harness, TypeScript]
---

# Herald 决策记录

Herald 是我用 TypeScript 从零手写的个人 Agent harness。完整记录在仓库里：[github.com/ShaoBuFan/Herald](https://github.com/ShaoBuFan/Herald)。

## 已经落地的决策

- **Issue-first 任务流**（2026-11-30）：先开 issue 写清目标与验收，再写代码；配合分支规范文档，AI 协作时也有据可查。
- **GitHub Actions CI**：三套离线测试作为门禁，改动先过测试再合并——监督成本高于写作成本，门禁是把监督自动化。
- **小步提交**：每次改动小到可以人工 review，不接受「AI 写、AI 审」的失控回路。
- **学习目标也进 issue**：如「用 Python 从零调大模型 API」拆成 7 个可勾选任务，进度可见。

## 待补

- 工具调用与权限模型的取舍
- 记忆与上下文组装的方案对比
