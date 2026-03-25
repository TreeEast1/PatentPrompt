# Contributing to PatentPrompt

感谢你为 `PatentPrompt` 做贡献。

本项目欢迎以下类型的贡献：

- 新增 Prompt 模板
- 优化现有 Prompt 结构
- 补充案例、输入模板、示例输出
- 修正文案、术语、目录组织
- 提出适合国际化的双语改造方案

## Contribution Principles

请尽量遵循以下原则：

1. 以“帮助用户生成初稿、结构和思路”为核心，不把项目写成法律服务产品。
2. Prompt 结构尽量统一，优先复用 [docs/prompt-writing-guide.md](/Users/cjl/PycharmProjects/PatentPrompt/docs/prompt-writing-guide.md)。
3. 内容应具体、可执行、可复用，避免空泛描述。
4. 示例中避免包含敏感、未公开或真实商业机密信息。
5. 如涉及法规、审查规则、官方格式要求，请说明适用范围与时效性。

## Recommended File Pattern

每类 Prompt 目录建议包含：

- `overview.md`：分类介绍与使用边界
- `basic.md`：适合快速生成初稿的基础版 Prompt
- `advanced.md`：适合复杂输入和更高输出约束的进阶版 Prompt
- `example.md`：示例输入、示例输出结构和使用说明

## Prompt Checklist

提交 Prompt 前，请确认至少包含：

- 适用对象
- 使用场景
- 用户输入要求
- 模型角色设定
- 输出目标
- 输出格式要求
- Prompt 正文
- 风险提醒

## Pull Request Process

1. Fork 仓库并创建功能分支。
2. 保持目录命名和 Markdown 风格一致。
3. 在 PR 描述中说明：
   - 你新增或修改了什么
   - 适用于什么场景
   - 是否附带示例
   - 是否有边界或限制
4. 若修改了 Prompt 规范或公共结构，请同步更新文档。

## Naming Suggestions

- 目录名使用英文 kebab-case。
- 文件名优先使用固定模式：`overview.md`、`basic.md`、`advanced.md`、`example.md`。
- 文案正文可优先中文，关键标题可保留简短英文副标题。

## Community Style

项目文风建议：

- 专业
- 清晰
- 工程化
- 不夸张承诺
- 强调“初稿辅助”而非“结果担保”

## Questions

如你不确定某个 Prompt 是否适合收录，欢迎先提 Issue 讨论。
