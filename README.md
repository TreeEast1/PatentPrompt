# PatentPrompt

> Structured prompts for IP drafting and invention disclosure.
>
> 面向知识产权创造与申请写作的结构化 Prompt Library。

[![License: MIT](https://img.shields.io/badge/License-MIT-black.svg)](./LICENSE)
[![Language: Chinese First](https://img.shields.io/badge/Language-ZH--First-blue.svg)](./README.md)
[![Status: Building](https://img.shields.io/badge/Status-Initial%20Release-green.svg)](./docs/roadmap.md)

**PatentPrompt** 是一个面向“知识产权文档初稿生成、结构化写作、技术方案抽取、附图 prompt 设计”的开源 Prompt Library。  
它不替代律师、专利代理师或正式法律服务，而是帮助创作者、工程师、创业者、科研人员更高效地完成知识产权相关材料的初稿整理、结构搭建与表达优化。

## Why PatentPrompt

知识产权写作有三个常见痛点：

1. 技术方案很多，但难以快速整理成可写的结构。
2. 申请文档格式复杂，不知道该如何组织描述层次。
3. 通用 AI 能写字，但不一定能稳定输出适合专利/软著场景的结构化结果。

PatentPrompt 试图解决的问题不是“自动代写正式申请”，而是提供一组**高质量、可复用、可维护的 prompts**，帮助用户更快得到：

- 发明点提炼框架
- 技术方案拆解框架
- 权利要求与说明书的初稿结构
- 专利交底书整理模板
- 软件著作权材料撰写辅助模板
- 专利附图、结构图、流程图的生图 prompt
- 审查意见答复思路整理 prompt

## Who Is It For

- 工程师 / 发明人
- 创业团队 / 产品团队
- 科研人员 / 实验室成员
- 技术写作者 / AI Prompt 设计者
- 需要整理知识产权申请初稿的人

## Current Scope

首批收录方向：

- 发明专利 `invention-patent`
- 实用新型 `utility-model`
- 外观设计专利 `design-patent`
- 软件著作权 `software-copyright`
- 专利交底书 `disclosure`
- 专利附图与流程图生图 prompt `image-prompts`
- 审查意见答复辅助 `office-action`

## Repository Structure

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
│   ├── invention-patent/
│   ├── utility-model/
│   ├── design-patent/
│   ├── software-copyright/
│   ├── disclosure/
│   ├── image-prompts/
│   └── office-action/
├── templates/
│   ├── invention-intake-template.md
│   └── software-copyright-intake-template.md
├── CONTRIBUTING.md
├── LICENSE
└── README.md
```

## How To Use

推荐使用方式：

1. 先进入对应分类目录，阅读 `overview.md` 了解适用场景。
2. 根据你的复杂度选择 `basic.md` 或 `advanced.md`。
3. 先填写 `templates/` 下的输入模板，再把内容喂给模型。
4. 结合 `example.md` 和 `examples/` 对输出进行二次修订。
5. 最终结果请务必由专业人员或申请主体自行复核。

## Recommended Workflow

**Phase 1: Collect facts**  
先整理技术背景、创新点、实施方式、对比现有方案等基础信息。

**Phase 2: Generate first draft**  
使用 `prompts/` 中的 Prompt 生成结构化初稿。

**Phase 3: Refine structure**  
对权利要求边界、摘要长度、附图说明、术语一致性进行修订。

**Phase 4: Human review**  
交由发明人、研发负责人、代理师或法律顾问复核。

## Prompt Design Standard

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

## Disclaimer

- 本项目用于**初稿生成、结构整理、表达优化与研究交流**。
- 本项目**不是法律服务**，也**不替代专利代理、律师意见或官方申请规范**。
- AI 输出可能存在术语不准确、保护范围不当、事实遗漏、格式偏差等风险。
- 涉及正式申请、侵权判断、授权稳定性等问题时，请结合最新法规和专业人士意见。

## Contributing

欢迎贡献新的 Prompt、案例、模板和改进建议。  
提交前请先阅读：[CONTRIBUTING.md](/Users/cjl/PycharmProjects/PatentPrompt/CONTRIBUTING.md)

我们尤其欢迎以下贡献：

- 新的知识产权场景 Prompt
- 更稳定的输出结构设计
- 中英文双语版本
- 示例输入输出对
- 审查意见答复与附图 prompt 优化

## Roadmap

当前优先级：

- 发明专利 Prompt 体系完善
- 软件著作权 Prompt 首批可用版本
- 专利附图/流程图 Prompt 首批模板
- 示例库与填写模板完善
- 英文镜像目录设计

详见：[docs/roadmap.md](/Users/cjl/PycharmProjects/PatentPrompt/docs/roadmap.md)

## Slogan

**From invention ideas to structured IP drafts.**  
**把技术思路整理成可写、可改、可复核的知识产权初稿。**
