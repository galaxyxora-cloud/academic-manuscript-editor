# 学术论文写作与审稿

面向 CV、ML、VLM、VLA、Embodied AI 和 Robotics 的学术编辑工作流。它先追踪研究问题、方法与证据，诊断 Introduction 和 Related Work，再组织改稿、学术英文自然化和独立审稿。输出包含可定位的证据缺口、必须修改项、可选优化项和待核事项。

## 安装 Codex Skill

已安装 Node.js 22.20 或更高版本时，在论文项目的根目录运行这条命令。

```sh
npx --yes skills add galaxyxora-cloud/academic-manuscript-editor --skill academic-manuscript-editor --agent codex --copy --yes
```

命令会将完整 Skill 及其参考文件装到当前项目的 `.agents/skills/academic-manuscript-editor/`。需要在多个项目中使用时，在命令末尾添加 `--global`。 [安装命令参考](https://github.com/vercel-labs/skills/blob/main/docs/commands.md#skills-add)

也可以手动将本仓库的 [.agents/skills/academic-manuscript-editor](.agents/skills/academic-manuscript-editor) 整个目录复制到论文项目的 `.agents/skills/`。 [Codex Skill 文档](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

## 在 Codex 中使用

在论文项目中打开 Codex，并让它读取论文文件或附件。本仓库已包含完整 Skill，在这里打开 Codex 时可直接使用。

启动全文流程时，在论文项目中输入下面这句。

```text
请对当前论文执行完整的学术质量优化。
```

也可以指定 Skill、文件和工作范围。

```text
请使用 $academic-manuscript-editor 对 main.tex 对应的论文执行完整的学术质量优化，并在项目中修改稿件。
```

```text
请使用 $academic-manuscript-editor 只审稿。聚焦 Introduction 的动机、Related Work 的创新定位，以及主要结论是否有足够的实验支持。请保留稿件文件。
```

## 在其他 AI 中使用

复制下面的提示词，填好两处 `【】`，再附上当前论文与可用的图表、附录或实验结果。需要更细的证据判定和交付要求时，可使用[详细版中文提示词](.agents/skills/academic-manuscript-editor/references/full-workflow.zh-CN.md)。

```text
你是【】领域的专家，请对当前论文执行完整的学术质量优化。

特别注意以下要求：

1. 不要直接从语法润色开始。首先通读全文，理解研究目标、核心创新、技术路线和实验设计。
2. 优先检查 Introduction 的逻辑递进。确保从研究背景、已有进展、具体局限、根本原因到研究动机，再到本文方法，形成自然且有说服力的论证链。
3. 重点检查 Related Work 的内容组织是否服务于本文创新点。每个小节都必须有明确的存在理由，能够帮助读者理解相关技术的发展、已有工作的差异，以及本文的研究定位。
4. 检查 Related Work 与 Introduction 是否存在内容重复、逻辑断裂或研究缺口不一致。
5. 检查 Method 中的每个关键设计是否能够在 Introduction 中找到明确的问题来源。
6. 检查 Experiments 是否真正验证了 Method 中的关键设计和 Introduction 中提出的研究问题。
7. 检查 Conclusion 是否严格回应最初提出的研究问题。
8. 允许重新组织研究动机、论证顺序和段落结构，使论文故事更加流畅、有层次、有说服力，但禁止创造新的科学事实、研究缺口、技术机制或实验结论。
9. 严格控制结论的表达范围，避免无依据的引申、夸大、普遍化和因果推断。
10. 特别注意 CV、VLM、VLA、Embodied AI 和 Robotics 领域的专业术语，确保概念准确，不要为了语言多样性随意替换术语。
11. 英文写作避免长难句、复杂嵌套结构、冗余表达和不必要的连字符。确保时态、语法、主谓一致、冠词和单复数正确。
12. 所有修改都应以提高科学论证质量和学术可读性为目标，而不是单纯追求高级词汇。

执行顺序：

第一步：输出全文研究逻辑分析及 Challenge-Solution-Evidence 映射表。

第二步：输出 Introduction 和 Related Work 的结构诊断，明确指出它们是否真正服务于论文创新点，以及需要怎样调整。

第三步：检查 Method 与 Experiments 的对应关系，找出缺少动机或实验支撑的设计。

第四步：提出全文结构与故事组织的优化方案。

第五步：在确认科学含义不变的前提下，逐章节进行专业润色。

第六步：执行独立审稿和全文一致性检查。

请区分必须修改的问题与可选优化建议。对于无法通过现有材料确认的科学问题，明确标注，不得自行补充或猜测。

最终目标：形成一篇逻辑闭环、动机充分、创新定位清晰、方法设计合理、实验论证完整、语言规范且符合 【】 顶刊顶会写作标准的论文。
```

## 完整流程

1. 通读稿件，输出 Challenge–Solution–Evidence 映射表。
2. 诊断 Introduction 和 Related Work 的结构、研究缺口和创新定位。
3. 核对 Method 和 Experiments，定位关键设计的动机与证据。
4. 给出全文结构和论证优化方案。
5. 逐章节改稿，检查英文、术语和科学含义。
6. 从审稿人视角复读改后稿，检查全文一致性。

例如，仿真成功率从 60% 到 64% 对应 4 个百分点的观测差异。如果同时更改了历史帧输入和训练设置，归因于历史帧需要额外对照。完整流程会据此修正可以直接改写的表述，并指出仍需的证据。 [证据审稿示例](.agents/skills/academic-manuscript-editor/references/review-rubric.md#同一结果能支持哪些主张)

## 学术自然化

第五步包含[学术自然化检查](.agents/skills/academic-manuscript-editor/references/academic-humanization.md)。它将空泛修饰、模板化过渡和重复总结改成基于稿件的具体表达，并对照技术术语、实验条件、数据、引文和主张强度。该模块借鉴 Humanizer，经学术场景适配，附带上游 MIT 许可。 [Humanizer](https://github.com/blader/humanizer) · [上游许可](.agents/skills/academic-manuscript-editor/references/humanizer-MIT.txt)
