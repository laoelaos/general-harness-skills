# General Harness Skills

一组面向 [opencode](https://opencode.ai) 的通用审议式技能集，提供覆盖需求设计、架构设计、技术方案、代码实现、代码审查、问题诊断、lint/warning 治理等全流程的审议式工作框架。

## 技能列表

| 技能 | 框架 | 说明 |
|------|------|------|
| generic-deliberation-prep-harness | — | 审议式流程前置准备，记录时间戳并保存用户指令原文 |
| generic-requirement-design-harness | 澄清-验证 | 需求设计 |
| generic-architecture-design-harness | 设计-验证 | 项目架构级 OOD 设计 |
| generic-technical-design-harness | 设计-验证 | 技术方案设计 |
| generic-deliberative-implementation-harness | 计划-设计-编码-验证 | 将任务逐步实现为可运行代码 |
| generic-deliberative-execution-harness | 执行-审查 | 通用审议式任务执行 |
| generic-code-review-harness | — | 协作式、渐进式代码审查 |
| generic-problem-diagnosis-harness | 诊断-质询 | 问题定位 |
| generic-pdc-harness | Plan-Do-Check | 通用 PDC 循环驱动任务推进 |
| generic-lint-governance-harness | 检查-计划-执行 | 渐进式 lint 治理 |
| generic-warning-governance-harness | 检查-计划-执行 | 渐进式 warning 治理 |
| generic-redeliberation-harness | A-B 迭代 | 对其他审议式技能的产出进行质量诊断与迭代改进 |

## 使用方式

将本仓库目录添加为 opencode 的 skill 源，opencode 会自动发现各子目录下的 `SKILL.md` 并注册为可用技能。在会话中通过技能名称调用即可。

## 许可证

[MIT](LICENSE)
