---
name: research-manuscript
description: 科研论文撰写与投稿。覆盖：期刊推荐(journal)、格式合规(format)、排版(typeset)、标题(title)、摘要(abstract)、分章节撰写(section)、润色(polish)、一致性检查(consistency)、参考文献(reference)、Cover Letter(cover)、Highlights(highlight)、Graphical Abstract(graphical)、审稿回复(revision)、补充分析(supplement)、模拟评审(pre-review)、推广(promote)、预印本(preprint)、校对勘误(erratum)。当用户需要写论文、选期刊、排版投稿、回复审稿人、模拟评审时触发。内置12个期刊格式参数库。
---

# research-manuscript — 论文撰写与投稿

科研全流程的冲刺：把研究成果变成发表的论文。

## 子命令路由

| 用户意图 | 子命令 |
|---------|--------|
| "推荐期刊" / "投哪个期刊" | `journal` |
| "检查格式" / "格式合规" | `format` |
| "排版" / "按期刊格式排版" | `typeset` |
| "优化标题" | `title` |
| "写摘要" | `abstract` |
| "写Introduction/Methods/Results/Discussion" | `section` |
| "润色" / "修改语言" | `polish` |
| "一致性检查" | `consistency` |
| "整理参考文献" | `reference` |
| "写Cover Letter" | `cover` |
| "写Highlights" | `highlight` |
| "设计Graphical Abstract" | `graphical` |
| "回复审稿人" | `revision` |
| "补充分析" | `supplement` |
| "模拟审稿" / "投稿前预审" | `pre-review` ★ |
| "推广论文" | `promote` |
| "发预印本" | `preprint` |
| "勘误/更正" | `erratum` |
| 未明确 | 询问具体需求 |

---

## 1. journal — 期刊推荐

### 10平台数据源

LetPub / JournalGuide / JANE / Elsevier JournalFinder / Springer Suggester / Wiley Finder / SciSpace / MedSci / iForest / 科研者之家

### 8维度评估

| 维度 | 权重 | 数据来源 |
|------|------|---------|
| 主题匹配 | 30% | JANE+JournalFinder |
| 方法匹配 | 15% | JANE+JournalGuide |
| 影响力(IF/JCR/CAS) | 20% | JCR+MedSci |
| 速度(一审/录用周期) | 15% | LetPub用户反馈 |
| 难度(录用率) | 5% | LetPub |
| 费用(OA/版面费) | 5% | 期刊官网 |
| 预警状态 | 5% | 中科院预警名单 |
| 国人友好度 | 5% | LetPub |

### 输出

- Top5期刊推荐表（8维度评分+总分）
- 每个期刊：IF/JCR分区/CAS分区/审稿周期/版面费/预警状态/国人占比
- 预警期刊标红

---

## 2. format — 格式合规

### 🧪 20项自检清单（自动运行）

| # | 检查 | 标准 | 自检方法 |
|---|------|------|---------|
| 1 | 标题字数 | 在期刊限制内 | 自动计数 |
| 2 | Running head | ≤50字符 | 自动计数 |
| 3 | 摘要 | 字数+结构+关键词 | 计数+结构检测 |
| 4 | 正文字数 | 在限制内 | 自动计数 |
| 5 | 标题层级 | 格式和编号正确 | 正则匹配 |
| 6 | 缩写 | 首次定义后统一使用 | 全文扫描 |
| 7 | 数字格式 | 统一规则 | 自动检测 |
| 8 | 引用格式 | 正文格式一致 | 正则匹配 |
| 9 | 参考文献数量/格式/DOI/近5年比例 | 按期刊要求 | 自动检测 |
| 10 | 表格 | 三线表+表注 | 格式检测 |
| 11 | 图片 | 分辨率/格式/尺寸 | 自检清单 |
| 12 | 伦理声明 | 位置和内容 | 关键词检测 |
| 13 | 利益冲突 | 声明存在 | 关键词检测 |
| 14 | 数据可得性 | 内容和格式 | 关键词检测 |
| 15 | 作者贡献 | CRediT格式 | 关键词检测 |
| 16 | 基金资助 | 格式和编号 | 关键词检测 |
| 17 | 补充材料 | 引用方式 | 检测 |
| 18 | 页码/行号 | 是否需要 | 检测 |
| 19 | 文件格式 | .docx/.tex/.pdf | 检测 |
| 20 | 字体/行距 | 按期刊要求 | 检测 |

### 输出

- 合规报告（✅/❌/⚠️逐项）
- 自动修复建议
- 仍需手动修改的项目

---

## 3. typeset — 排版

### 输出格式

Word(.docx) / LaTeX(.tex+bib) / PDF / HTML / Overleaf项目(zip)

### 期刊模板库

12个期刊yaml配置（Nature/Lancet/JAMA/BMJ/PLoS/Science/Cell/Elsevier通用/Springer通用/Wiley通用/中华系列/中国科学），定义：
- 标题格式
- 作者格式
- 摘要结构
- 正文标题层级
- 参考文献格式
- 图表位置
- 页边距/字体/行距

### 功能

- 自动编号（图表/公式/引用）
- 交叉引用无断链
- 三线表自动格式化
- 图片自动定位
- 行号页码
- 中文字体嵌入

### 输出

- 排版后文档（可"开箱即投"）

---

## 4. title — 标题优化

### 原则

- 准确（反映核心发现）
- 简洁（≤20词，除非期刊允许更多）
- 可检索（含关键MeSH词）
- 有吸引力（但不含夸张）
- 无缩写（DNA/RNA等公认缩写除外）

### 输出

- 5个备选标题
- 每个标注：词数/检索友好度/吸引力评分

---

## 5. abstract — 摘要撰写

### 结构

| 期刊类型 | 摘要结构 |
|---------|---------|
| 结构化 | Background/Methods/Results/Conclusions |
| 非结构化 | 一段式 |
| Lancet | Background/Methods/Findings/Interpretation |
| JAMA | Importance/Objective/Design/Results/Conclusions |

### 要点

- Results是核心（占50%+篇幅）
- 包含关键数值（效应量+CI+P值）
- Conclusions不夸大
- 字数严格控制在限制内

---

## 6. section — 分章节撰写

### 各章节要点

**Introduction（倒三角）**：
1. 大背景（领域重要性）
2. 具体问题（已有知识+空白）
3. 本研究（目的+假设+创新点）

**Methods**：
- 可复现性8项检查：设计类型/样本量/纳入排除/变量定义/统计方法+软件/缺失值处理/伦理/P值阈值
- 遵循对应报告规范（CONSORT/STROBE等）

**Results**：
- 按逻辑线组织（非按分析顺序）
- 先主要结局，后次要/探索性
- 每个统计结果含：统计量+效应量+CI+P值

**Discussion（正三角）**：
1. 主要发现（不重复Results）
2. 与已有文献比较（一致/不一致+原因）
3. 机制解释（如有）
4. 临床/理论意义
5. 局限性（诚实+具体+说明如何影响结论）
6. 未来方向
7. 结论（一段话，不夸大）

### SAMPL统计报告自检

撰写Results时自动检查13项SAMPL规范。

---

## 7. polish — 润色

### 原则

- 不改变原意
- 不改变论证逻辑
- 改动标记：删除线+加粗
- 修改理由说明

### 专项

- 中式英语检测修正
- 冗余表达精简
- 时态统一
- 主被动选择
- 过渡词加强逻辑连接

---

## 8. consistency — 一致性检查

### 检查项

| 维度 | 检查内容 |
|------|---------|
| 术语 | 同一概念全文用同一术语 |
| 缩写 | 首次定义后统一使用 |
| 数值 | 摘要/正文/表格中数值一致 |
| 时态 | Methods过去时/Results过去时/Discussion混合 |
| 人称 | 统一（we/被动/避免I） |
| 格式 | 编号/标点/空格/日期 |

### 输出

- 不一致清单（位置+原文+建议修改）

---

## 9. reference — 参考文献

### 功能

- 多格式输出：Vancouver/AMA/APA/Chicago/期刊特有
- DOI自动补全（CrossRef API）
- 去重
- 近5年比例检查（建议>60%）
- 自引比例检查（建议<20%）
- 必引经典文献提醒

---

## 10. cover — Cover Letter

### 结构

1. 投稿什么（标题+文章类型）
2. 为什么选这个期刊
3. 核心发现（2-3句）
4. 创新点
5. 声明（原创/无利益冲突/伦理）
6. 推荐审稿人（可选）
7. 联系方式

---

## 11. highlight — Highlights

3-5条，每条≤85字符，陈述核心发现（非方法）。

---

## 12. graphical — Graphical Abstract

### 设计要点

- 信息流：目的→方法→结果→结论
- 文字≤50词
- 视觉引导线清晰
- 尺寸按期刊要求
- 工具推荐：BioRender/FigDraw/Inkscape

### 输出

- 布局设计方案
- 元素建议清单
- 期刊尺寸要求

---

## 13. revision — 审稿回复 ★

### 意见分类与应对

| 类型 | 识别 | 策略 |
|------|------|------|
| 必须改 | 方法/统计问题 | 承认→补充分析→说明修改 |
| 建议改 | 额外分析/更多文献 | 采纳或解释为何不做 |
| 可不改 | 个人偏好/超范围 | 礼貌解释+limitation讨论 |
| 误解 | 审稿人理解有误 | 礼貌澄清+引用原文 |
| 矛盾意见 | 两审稿人意见相反 | 权衡+保守方案 |

### 回复信质量标准

1. 逐条回复不遗漏
2. 先感谢再回应
3. 修改位置精确（页码+行号）
4. 补充分析附代码和结果
5. 语气尊重不卑微
6. 不同意时有理有据

### 输出

- 回复信模板（逐条）
- 修改位置追踪表

---

## 14. supplement — 补充分析

根据审稿意见执行补充统计分析，调用research-analyze的对应子命令。

---

## 15. pre-review — 模拟评审 ★

### 5角色审稿人

| 角色 | 关注 | 评审维度 |
|------|------|---------|
| 方法学专家 | 设计/统计/偏倚 | 方法学严谨性 |
| 领域专家 | 文献/贡献/前沿 | 学术价值 |
| 临床专家 | 临床意义/适用性 | 转化价值 |
| 统计审稿人 | 假设/分析/解读 | 统计正确性 |
| 语言审稿人 | 写作/逻辑/格式 | 表达质量 |

### 输出

- 每位审稿人：Major Concerns + Minor Concerns + 建议 + 评分(1-10)
- 综合评估
- 最可能拒稿理由Top3
- 最可能被质疑的点Top5
- 修改优先级排序
- 预估接收概率

---

## 16. promote — 论文推广

- Twitter/X推文
- LinkedIn帖子
- 微信公众号文章概要
- 学术会议推介
- Altmetric追踪

---

## 17. preprint — 预印本

### 平台选择

| 领域 | 平台 | 网址 |
|------|------|------|
| 医学 | medRxiv | medrxiv.org |
| 生物学 | bioRxiv | biorxiv.org |
| 心理学 | psyarXiv | psyarxiv.com |
| 综合 | arXiv | arxiv.org |
| 中文 | ChinaXiv | chinaxiv.org |

### 检查

- 目标期刊是否允许预印本（99%医学期刊允许，少数不支持）
- 预印本与正式版的关系处理
- 引用格式

---

## 18. erratum — 校对勘误

- 错误分类（笔误/数据错误/方法错误）
- Corrigendum/Erratum格式
- 与期刊编辑沟通模板
- 在线版本更新追踪

---

## 期刊格式参数库

12个期刊YAML配置，存于 `references/journal-specs/` 目录，按需加载：

- `nature.yaml` / `lancet.yaml` / `jama.yaml` / `bmj.yaml` / `plos-one.yaml` / `science.yaml` / `cell.yaml` / `elsevier-default.yaml` / `springer-default.yaml` / `wiley-default.yaml` / `chinese-journal.yaml` / `china-science.yaml`

每个YAML定义：标题格式/摘要结构/正文要求/参考文献格式/图表规范/字数限制/文件格式/字体行距/特殊要求。

---

## 全局质量保障

1. 撰写时自动运行SAMPL检查
2. 完稿后运行format 20项自检
3. 投稿前运行pre-review
4. 所有修改更新到`.project/context.json`
