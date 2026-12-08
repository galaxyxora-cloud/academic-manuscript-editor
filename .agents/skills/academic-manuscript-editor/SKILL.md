---
name: academic-manuscript-editor
description: Diagnose, restructure, polish, and independently review CV, ML, VLM, VLA, Embodied AI, and robotics manuscripts. Use for 完整学术质量优化, 论文逻辑诊断, Introduction 或 Related Work 重构, 方法与实验对齐, 学术去 AI 味, 英文学术润色, 模拟审稿, or 全文一致性检查. Use the requested scope for section edits and review-only tasks.
---

# Academic Manuscript Editor

读当前稿件与可访问的相关材料，优先核对研究问题、设计和证据。保留论文的科学含义和可核验的主张范围。中文请求默认用中文交付诊断和审稿，改稿沿用原稿语言。以作者稿件、已提供结果、代码与原始文献为依据，标注各材料实际核验的范围。

## 按请求选择工作范围

| 请求 | 执行方式 |
| --- | --- |
| 完整学术质量优化、系统重构并润色 | 按[六步工作流](references/full-workflow.zh-CN.md)依次完成全文分析、结构诊断、方法与实验核对、重构方案、逐节改稿和独立审稿。 |
| 全文诊断、结构方案、只审稿或一致性核查 | 选用[六步工作流](references/full-workflow.zh-CN.md)中的相应步骤，交付对应的诊断、方案或审稿意见。仅诊断或审稿时保留稿件文件。审稿时结合[证据审稿指引](references/review-rubric.md)。 |
| Introduction、Related Work、Method 或其他指定章节 | 阅读该节、相关上下文和直接支撑材料。用[六步工作流](references/full-workflow.zh-CN.md)的相关检查项，诊断并修改授权的章节，指出跨章节影响。 |
| 英文润色、去 AI 味、改善作者语感 | 先确认段落功能、术语和主张，再应用[学术自然化检查](references/academic-humanization.md)。 |

只收到部分稿件时，先完成可核验的局部工作，并列出缺少的材料及受影响的判断。已授权的表达与结构调整可直接继续。需要新增研究解释、确认互相冲突的源材料或改变实验结论时，保留可核验的文本并标注 `[待作者确认]`。

## 编辑与审稿

- 进入语言编辑时应用[学术自然化检查](references/academic-humanization.md)。按原稿或作者提供的同领域样稿控制表达风格，保留数学语义、定量结果、引文键、交叉引用和术语。公式、数据或引用有不一致时，指出冲突及其来源。
- 进入独立审稿时应用[证据审稿指引](references/review-rubric.md)。基于读者能在稿件中找到的材料重新判断主张及支撑。完整流程审改后稿，在授权范围内修复审稿发现的写作与一致性问题，复核受影响处，再交付最终稿与仍然成立的意见。研究性问题可附上所需证据或作者决定。
- 找准主入口和实际源文件，保留文件格式与构建结构。用户明确要求项目改稿时编辑授权范围内的源文件。LaTeX 稿优先编辑源文件，保留宏、标签、引用键和编译方式。可以用项目已有命令编译时，检查这次编辑是否引入引用、公式或构建问题。只有 PDF 或粘贴稿时，交付按位置组织的可替换正文。
