---
name: release-checklist
description: Verify that the current project is ready for release by checking repository cleanliness, reproducible dependency installation, lint, type checking, tests, production build, README and environment-variable documentation, version and changelog accuracy, secrets and debug artifacts, then drafting release notes. Use before preparing a release candidate, tag, package publication, deployment, or GitHub release; never tag, push, or publish without explicit authorization.
---

# Release Checklist

按固定顺序执行发布前检查，记录每一步的命令、证据和结论。默认只验证并生成发布说明，不创建 tag、不 push、不部署或发布制品。

## 执行原则

- 先阅读仓库说明、项目配置、锁文件、CI 工作流和发布约定，使用项目原生命令。
- 严格按 1–12 的顺序检查，不把未运行的项目标记为通过。
- 每项使用 `PASS`、`FAIL`、`BLOCKED` 或 `N/A`。只有项目确实不适用时使用 `N/A`，并说明依据。
- 遇到失败时记录证据。可以继续执行不依赖该步骤且安全的后续检查，以提供完整报告，但最终结论必须保持未就绪。
- 不为了通过检查而降低规则、跳过测试、删除失败用例、隐藏错误或改写发布历史。
- 未经用户明确要求修复，只做检查和报告，不修改项目文件。

## 1. 检查工作区是否干净

运行 `git status --short`，并按需检查 `git diff` 与 `git diff --staged`。未提交、已暂存或未跟踪的项目变更均使本项失败；只读工具产生且确认可安全删除的临时产物也要先报告，不擅自清理用户文件。

记录当前分支、HEAD 短 SHA，以及相对发布基线是否包含预期提交。不要仅凭 `git status` 的退出码判断干净。

## 2. 检查依赖是否可正常安装

从锁文件和项目配置识别包管理器，使用锁定、可复现且不会更新锁文件的安装方式，例如对应生态的 frozen、locked 或 clean-install 模式。不要删除或重写锁文件来让安装通过。

安装后再次检查工作区状态；锁文件或受跟踪文件发生变化时本项失败。若网络、私有注册表、凭据或平台限制导致无法安装，标记 `BLOCKED` 并记录错误类别，不暴露凭据。

## 3. 检查 lint

运行仓库配置或 CI 使用的完整 lint 命令。不得使用自动修复模式，不得减少检查路径。未配置 lint 时标记 `N/A` 并说明证据。

## 4. 检查类型

运行完整 typecheck 或编译器的只检查模式。确保命令不会用生成文件掩盖错误。未使用静态类型检查时标记 `N/A`。

## 5. 检查测试

运行发布要求的完整测试套件，包含项目配置要求的覆盖率门槛。不得更新快照、过滤失败用例或降低覆盖率。需要外部服务但不可用时标记 `BLOCKED`，不要假报通过。

## 6. 检查 production build

使用明确的 production 配置运行正式构建命令，不以开发构建代替。确认退出状态，并检查警告中是否有会影响发布的缺失变量、资源、优化或兼容性问题。区分预期构建产物与意外变更。

## 7. 检查 README

根据本次发布变更核对安装、配置、使用方式、命令、兼容性和迁移说明。README 与当前行为一致才通过；不是仅检查文件是否存在。没有用户可见或操作流程变化时，也要记录核对依据。

## 8. 检查 `.env.example`

扫描代码、配置和部署文件引用的环境变量，与 `.env.example` 对照。确认必需变量、可选变量、安全占位值和必要注释完整，且示例中不含真实密钥。

不得读取或输出真实 `.env` 值。项目不使用环境变量时可标记 `N/A`；使用变量但缺少示例文件时标记 `FAIL`。

## 9. 检查版本号

确定目标版本及项目的版本权威来源。核对 manifest、锁文件、运行时常量、制品元数据和文档中的版本是否一致，并验证版本递增符合仓库策略和语义化版本影响。

目标版本不明确时标记 `BLOCKED` 并请求用户确认，不自行猜测或修改版本。

## 10. 检查 CHANGELOG

确认目标版本存在对应条目，覆盖自上次发布以来的用户可见变更、修复、破坏性变化、迁移步骤和必要致谢，且日期与版本正确。将 Git 提交或 diff 与条目交叉检查，而不是只确认文件存在。

仓库明确采用自动生成且不维护 CHANGELOG 时可标记 `N/A`，并引用配置或约定作为依据。

## 11. 检查密钥和调试代码

检查待发布 diff、受跟踪文件和构建配置中是否存在：

- API key、token、密码、私钥、证书或高熵凭据
- 真实环境变量文件、连接串或内部端点
- `debugger`、临时日志、调试开关、测试后门、模拟凭据或绕过逻辑
- source map、详细错误页或生产环境不应暴露的诊断配置

优先使用仓库已有的 secret scanner 和静态检查。发现疑似密钥时只报告文件位置和类型，不回显秘密；立即将本项标记 `FAIL`。

## 12. 生成发布说明

基于目标版本、CHANGELOG、提交范围和实际 diff 生成发布说明，不虚构功能或验证结果。使用以下结构：

```markdown
# <project> <version>

## Highlights
- 主要用户价值

## Changes
- 新功能、修复和重要内部变化

## Breaking Changes / Migration
- 破坏性变化与迁移步骤，或 `None`

## Verification
- 实际通过的发布检查

## Known Issues
- 已知问题、阻塞项或 `None`
```

发布说明可以生成草稿；检查未全部通过时必须醒目标注“Not ready for release”。

## 输出格式

最终输出包含：

1. **发布结论**：`READY` 或 `NOT READY`，附目标版本、分支和 HEAD。
2. **检查结果**：按 1–12 原顺序列出状态、实际命令、关键证据和必要行动。
3. **阻塞项**：汇总所有 `FAIL` 与 `BLOCKED`；没有时写“无”。
4. **发布说明草稿**：使用第 12 步模板。

只要第 1–11 项存在 `FAIL` 或 `BLOCKED`，结论就必须为 `NOT READY`。

## 授权边界

未经用户针对当前发布明确授权，禁止：

- 创建或移动 Git tag
- 执行 `git push`，包括推送 tag
- 创建 GitHub Release、发布包、上传制品、部署或触发正式发布流程

生成发布说明或判定 `READY` 不构成上述操作的授权。即使获得授权，也要在操作前再次确认目标版本、tag、remote、分支、制品和发布渠道。
