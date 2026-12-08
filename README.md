# 学术论文写作与审稿

面向 CV、ML、VLM、VLA、Embodied AI 和 Robotics 的学术编辑工作流。它先追踪研究问题、方法与证据，诊断 Introduction 和 Related Work，再组织改稿、学术英文自然化和独立审稿。输出包含可定位的证据缺口、必须修改项、可选优化项和待核事项。

## 在 Codex 中使用

在本仓库中打开 Codex，并让它读取论文文件或附件。若在另一个论文仓库工作，可将 [.agents/skills/academic-manuscript-editor](.agents/skills/academic-manuscript-editor) 整个目录复制到该项目的 `.agents/skills/`。该目录和其中的参考文件组成完整 Skill。 [Codex Skill 文档](https://learn.chatgpt.com/docs/build-skills#where-codex-loads-local-skills)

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

复制[完整中文提示词](.agents/skills/academic-manuscript-editor/references/full-workflow.zh-CN.md)，再附上当前论文与可用的图表、附录或实验结果。提示词可独立使用。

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
