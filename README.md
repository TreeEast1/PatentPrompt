# PatentPrompt

> 面向国内知识产权创造与申请写作的结构化 Prompt 仓库。

[![License: MIT](https://img.shields.io/badge/License-MIT-black.svg)](./LICENSE)
[![Language: 中文优先](https://img.shields.io/badge/Language-中文优先-blue.svg)](./README.md)
[![Status: Building](https://img.shields.io/badge/Status-Initial%20Release-green.svg)](./docs/roadmap.md)

**PatentPrompt** 是一个面向“知识产权文档初稿生成、结构化写作、技术方案抽取、附图 Prompt 设计”的开源 Prompt 仓库。  
它不替代律师、专利代理师或正式法律服务，而是帮助创作者、工程师、创业者、科研人员更高效地完成知识产权相关材料的初稿整理、结构搭建与表达优化。

## 项目解决什么问题

知识产权写作有三个常见痛点：

1. 技术方案很多，但难以快速整理成可写的结构。
2. 申请文档格式复杂，不知道该如何组织描述层次。
3. 通用 AI 能写字，但不一定能稳定输出适合专利/软著场景的结构化结果。

PatentPrompt 试图解决的问题不是“自动代写正式申请”，而是提供一组**高质量、可复用、可维护的 Prompt 模板**，帮助用户更快得到：

- 发明点提炼框架
- 技术方案拆解框架
- 权利要求与说明书的初稿结构
- 专利交底书整理模板
- 软件著作权材料撰写辅助模板
- 专利附图、结构图、流程图的生图 prompt
- 审查意见答复思路整理 prompt

## 这个仓库里有什么

当前每个类目只保留一个主 Prompt，避免版本过多、用户不知道该用哪个：

- [发明专利 Prompt](/Users/cjl/PycharmProjects/PatentPrompt/prompts/invention-patent/prompt.md)
- [实用新型专利 Prompt](/Users/cjl/PycharmProjects/PatentPrompt/prompts/utility-model/prompt.md)
- [外观设计专利 Prompt](/Users/cjl/PycharmProjects/PatentPrompt/prompts/design-patent/prompt.md)
- [软件著作权 Prompt](/Users/cjl/PycharmProjects/PatentPrompt/prompts/software-copyright/prompt.md)
- [专利交底书 Prompt](/Users/cjl/PycharmProjects/PatentPrompt/prompts/disclosure/prompt.md)
- [专利附图生成 Prompt](/Users/cjl/PycharmProjects/PatentPrompt/prompts/image-prompts/prompt.md)
- [审查意见答复 Prompt](/Users/cjl/PycharmProjects/PatentPrompt/prompts/office-action/prompt.md)

## 首页示例

### 发明专利 Prompt 会输出什么

以“基于多模态分析的实验室安全预警方法及系统”为例，Prompt 会引导模型输出：

- 发明信息抽取
- 发明技术要点重构
- 保护客体建议
- 独立权利要求策略
- 技术领域、背景技术、发明内容、有益效果
- 附图建议、具体实施方式、摘要
- 潜在撰写风险与待补充信息

### 专利附图 Prompt 会输出什么

以“多阶段检索与答案生成方法”的流程图为例，Prompt 会引导模型输出：

- 图示目标分析
- 建议图类型
- 附图元素清单
- 图面布局建议
- 可直接用于生图模型的 Prompt
- 负面 Prompt
- 标号与附图说明建议

## 适合谁使用

- 工程师 / 发明人
- 创业团队 / 产品团队
- 科研人员 / 实验室成员
- 技术写作者 / AI Prompt 设计者
- 需要整理知识产权申请初稿的人

## 当前支持范围

首批收录方向：

- 发明专利 `invention-patent`
- 实用新型 `utility-model`
- 外观设计专利 `design-patent`
- 软件著作权 `software-copyright`
- 专利交底书 `disclosure`
- 专利附图与流程图生图 prompt `image-prompts`
- 审查意见答复辅助 `office-action`

## 仓库目录结构

```text
PatentPrompt/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   └── pull_request_template.md
├── assets/
├── docs/
│   ├── project-positioning.md
│   ├── prompt-writing-guide.md
│   └── roadmap.md
├── examples/
│   └── invention-patent-example.md
├── prompts/
│   ├── invention-patent/prompt.md
│   ├── utility-model/prompt.md
│   ├── design-patent/prompt.md
│   ├── software-copyright/prompt.md
│   ├── disclosure/prompt.md
│   ├── image-prompts/prompt.md
│   └── office-action/prompt.md
├── templates/
│   ├── invention-intake-template.md
│   └── software-copyright-intake-template.md
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

## 如何使用

推荐使用方式：

1. 先选择你的目标类目，对应打开该目录下唯一的 `prompt.md`。
2. 根据 Prompt 中的“用户需要提供的信息”整理输入。
3. 如有需要，先填写 `templates/` 下的输入模板，再把内容喂给模型。
4. 根据输出结果继续补充技术细节、替代方案和附图思路。
5. 最终结果请务必由专业人员或申请主体自行复核。

## 推荐使用流程

**第一步：整理事实信息**  
先整理技术背景、创新点、实施方式、对比现有方案等基础信息。

**第二步：生成初稿**  
使用 `prompts/` 中的 Prompt 生成结构化初稿。

**第三步：修订结构**  
对权利要求边界、摘要长度、附图说明、术语一致性进行修订。

**第四步：人工复核**  
交由发明人、研发负责人、代理师或法律顾问复核。

## Prompt 编写规范

本仓库中的每个 Prompt 文件原则上都采用统一结构：

- 适用对象
- 使用场景
- 用户需要提供的信息
- 模型角色设定
- 输出目标
- 输出格式要求
- Prompt 正文
- 示例输入
- 示例输出结构
- 风险提醒
- 可扩展建议

详细规范见：[docs/prompt-writing-guide.md](/Users/cjl/PycharmProjects/PatentPrompt/docs/prompt-writing-guide.md)

## 注意事项与免责声明

- 本项目用于**初稿生成、结构整理、表达优化与研究交流**。
- 本项目**不是法律服务**，也**不替代专利代理、律师意见或官方申请规范**。
- AI 输出可能存在术语不准确、保护范围不当、事实遗漏、格式偏差等风险。
- 涉及正式申请、侵权判断、授权稳定性等问题时，请结合最新法规和专业人士意见。

## 欢迎贡献

欢迎贡献新的 Prompt、案例、模板和改进建议。  
提交前请先阅读：[CONTRIBUTING.md](/Users/cjl/PycharmProjects/PatentPrompt/CONTRIBUTING.md)

我们尤其欢迎以下贡献：

- 新的知识产权场景 Prompt
- 更稳定的输出结构设计
- 面向国内申请场景的优化
- 示例输入输出对
- 审查意见答复与附图 prompt 优化

## 后续规划

当前优先级：

- 发明专利 Prompt 持续完善
- 软件著作权与附图 Prompt 深化
- 示例库与填写模板完善
- 审查意见答复 Prompt 完善
- 在必要范围内保留国际化空间

详见：[docs/roadmap.md](/Users/cjl/PycharmProjects/PatentPrompt/docs/roadmap.md)

## 项目口号

**把技术思路整理成可写、可改、可复核的知识产权初稿。**
