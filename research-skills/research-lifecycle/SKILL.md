---
name: research-lifecycle
description: 科研全生命周期管理与跨技能协调。覆盖：项目初始化(init)、状态总览(status)、技能路由(route)、进度追踪(progress)、质量控制(quality)、数据交接(handoff)、项目归档(archive)、团队协作(team)、日常报告(daily)、学习总结(learn)。当用户开始新研究项目、查看项目状态、跨技能协调、追踪进度、归档项目时触发。是7个research技能的总调度中心。
---

# research-lifecycle — 科研全生命周期管理

7个research技能的"总调度"——管理项目从立项到归档的全过程。

## 子命令路由

| 用户意图 | 子命令 |
|---------|--------|
| "新建研究项目" / "init项目" | `init` |
| "项目当前状态" / "我做到哪了" | `status` |
| "我该用哪个技能" / "下一步做什么" | `route` |
| "追踪进度" / "进度报告" | `progress` |
| "质量检查" / "整体质控" | `quality` |
| "数据交接" / "技能间传递" | `handoff` |
| "项目归档" / "结束项目" | `archive` |
| "团队协作" / "多人配合" | `team` |
| "每日总结" / "今天做了什么" | `daily` |
| "学习笔记" / "研究日志" | `learn` |
| 未明确 | 显示status |

---

## 项目结构

每个研究项目在workspace下创建目录：

```
.project/
  context.json          # 全局共享上下文
  progress.md           # 进度日志
  learning-log.md       # 学习笔记
  artifacts/            # 输出产物
    search-report.md    # 文献检索报告
    protocol.md         # 研究方案
    analysis-code/      # 分析代码
    manuscript/         # 论文稿件
    figures/            # 图表
    reviews/            # 审稿记录
```

---

## 1. init — 项目初始化

### 流程

1. 询问/确认研究主题
2. 创建项目目录结构
3. 初始化 context.json
4. 生成初始进度计划

### context.json 完整结构

```json
{
  "project_name": "",
  "created_at": "",
  "updated_at": "",
  "research_topic": "",
  "pico": {
    "population": "",
    "intervention": "",
    "comparison": "",
    "outcome": ""
  },
  "scout": {
    "status": "not_started",
    "search_strategy": {},
    "included_studies": [],
    "gaps_identified": [],
    "last_updated": ""
  },
  "protocol": {
    "status": "not_started",
    "design_type": "",
    "sample_size": {},
    "variables": [],
    "statistics_plan": {},
    "ethics_status": "",
    "registration": ""
  },
  "analyze": {
    "status": "not_started",
    "data_status": "",
    "analysis_type": "",
    "key_findings": [],
    "judge_result": ""
  },
  "diagram": {
    "status": "not_started",
    "figures_planned": [],
    "figures_completed": []
  },
  "manuscript": {
    "status": "not_started",
    "target_journal": "",
    "submission_status": "",
    "revision_round": 0
  },
  "integrity": {
    "status": "not_started",
    "checklist_passed": [],
    "checklist_failed": []
  },
  "milestones": [],
  "notes": ""
}
```

### 状态取值

每个技能的status: `not_started` | `in_progress` | `completed` | `revision`

### 输出

- 项目目录（已创建）
- context.json（已初始化）
- 下一步建议（通常是"开始文献调研→research-scout"）

---

## 2. status — 状态总览

### 输出格式

```
📊 项目：XXX抑郁症AI情感检测研究
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
🔬 research-scout    ████████░░ 80%  文献调研中
📋 research-protocol ██░░░░░░░░ 20%  方案初稿
📊 research-analyze  ░░░░░░░░░░  0%  未开始
🎨 research-diagram  ░░░░░░░░░░  0%  未开始
📝 research-manuscript░░░░░░░░░░  0%  未开始
🛡️ research-integrity░░░░░░░░░░  0%  未开始
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
📌 下一步：完成文献综合→识别研究空白
```

### 自动检测

- 扫描 artifacts/ 目录已有文件
- 比对 context.json 各技能状态
- 发现不一致时提醒更新

---

## 3. route — 技能路由

### 决策树

```
用户说"我要做XX"
  → 已有项目？
    → 否 → init → scout
    → 是 → 当前阶段？
      → scout未完成 → 继续scout
      → scout完成 → protocol
      → protocol完成 → 等待数据 → analyze
      → 有数据 → analyze → diagram → manuscript → integrity
      → 任意阶段可回退（如审稿后需要补充分析）
```

### 交叉技能场景

| 场景 | 涉及技能 | 协调方式 |
|------|---------|---------|
| 写Methods需要画流程图 | protocol + diagram | protocol设计→diagram绘制 |
| 分析完要画图 | analyze + diagram | analyze输出→diagram可视化 |
| 写Results需要统计表 | analyze + manuscript | 分析结果→论文表格 |
| 投稿前检查 | manuscript + integrity | manuscript完稿→integrity自检 |
| 审稿回复需补充分析 | manuscript + analyze | 审稿意见→补充分析→修订论文 |
| 机制图需要文献支持 | diagram + scout | scout证据→diagram溯源 |

### 输出

- 当前应使用的技能
- 数据交接说明
- 预期下游技能

---

## 4. progress — 进度追踪

### 里程碑模板

| 阶段 | 里程碑 | 预计周期 |
|------|--------|---------|
| 调研 | 文献检索完成 | 1-2周 |
| 调研 | 研究空白确认 | 1周 |
| 方案 | 研究设计确定 | 1-2周 |
| 方案 | 伦理批件获得 | 2-4周 |
| 方案 | 预注册完成 | 1周 |
| 实施 | 数据收集开始 | - |
| 实施 | 数据收集中(50%) | - |
| 实施 | 数据收集完成 | - |
| 分析 | 数据清洗完成 | 1周 |
| 分析 | 主要分析完成 | 1-2周 |
| 分析 | 实验结果判断通过 | - |
| 绘图 | 所有图表完成 | 1-2周 |
| 撰写 | 初稿完成 | 2-4周 |
| 撰写 | 模拟评审通过 | 1周 |
| 诚信 | 投稿前自检通过 | 1周 |
| 投稿 | 投稿 | - |
| 修订 | 审稿回复完成 | 2-4周 |
| 发表 | 接收/发表 | - |

### 输出

- 进度甘特图（Mermaid代码）
- 里程碑达成情况
- 延误预警

---

## 5. quality — 质量控制

### 三层质量保障

| 层级 | 执行时机 | 内容 |
|------|---------|------|
| L1-技能内自检 | 每次技能调用 | 各技能内置的质量自检 |
| L2-技能间一致性 | 技能间数据传递时 | 比对context.json检查一致性 |
| L3-项目级总检 | 投稿前 | integrity的10项排雷 |

### L2 一致性检查项

| 检查 | 说明 |
|------|------|
| PICO一致性 | scout/protocol/manuscript中PICO是否一致 |
| 样本量一致性 | protocol估算 vs analyze实际 |
| 变量一致性 | protocol定义 vs analyze使用 vs manuscript报告 |
| 效应量一致性 | analyze结果 vs manuscript报告 |
| 伦理一致性 | protocol计划 vs 实际执行 |
| 图表一致性 | manuscript引用 vs diagram输出 |

### 输出

- 质量检查报告
- 不一致清单
- 修复建议

---

## 6. handoff — 数据交接

### 交接规范

技能间数据传递必须通过context.json，不得口头传递。

| 从 | 到 | 交接数据 |
|----|----|---------|
| scout | protocol | PICO/文献列表/研究空白 |
| protocol | analyze | 设计类型/变量定义/统计方案 |
| analyze | diagram | 统计结果/效应量/数据 |
| analyze | manuscript | 分析结果/表格/代码 |
| diagram | manuscript | 图表文件 |
| integrity | manuscript | 自检报告/修改建议 |
| manuscript | analyze | 审稿意见/补充分析需求 |

### 输出

- 交接数据确认
- 数据完整性检查

---

## 7. archive — 项目归档

### 归档内容

1. 完整项目目录
2. 最终版论文
3. 分析代码+数据（脱敏）
4. 图表源文件
5. 审稿记录
6. context.json最终状态
7. 学习总结

### FAIR原则

- Findable：DOI/项目编号
- Accessible：开放存储（OSF/Zenodo）
- Interoperable：标准格式
- Reusable：完整文档+许可

### 输出

- 归档清单
- 数据共享建议
- Zenodo/OSF上传指引

---

## 8. team — 团队协作

### 角色分工模板

| 角色 | 职责 | 对应技能 |
|------|------|---------|
| PI | 研究构思/方案审核/论文把关 | 所有 |
| 博后 | 方案执行/分析/撰写 | protocol/analyze/manuscript |
| 研究生 | 文献调研/数据收集/初步分析 | scout/analyze |
| 统计师 | 统计方案/分析/审核 | analyze |
| 研究助理 | 数据录入/质控/CRF | protocol/analyze |

### 输出

- 角色分工建议
- 任务分配表

---

## 9. daily — 日常报告

### 内容

1. 今天完成了什么
2. 遇到了什么问题
3. 明天计划做什么
4. 项目进度更新

### 输出

- 日报（Markdown格式）
- 追加到 progress.md

---

## 10. learn — 学习总结

### 内容

1. 学到了什么新知识
2. 方法论上的收获
3. 犯过的错误及教训
4. 可复用的模板/代码
5. 下次可改进的地方

### 输出

- 学习笔记（追加到 learning-log.md）
- 可复用资产归档

---

## 全局协调原则

1. **单一数据源**：context.json是唯一真相来源
2. **先读后写**：修改context前先读取当前值
3. **状态机驱动**：每个技能的状态推进有明确条件
4. **可回退**：任何阶段可以回退到前一阶段（如审稿后需修改方案）
5. **自动提醒**：发现context不一致时主动提醒
