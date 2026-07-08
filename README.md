# Todo-app

## 项目 Skills

项目级 Skills 位于 `.agents/skills/`。在 Codex 中输入 Skill 名称（例如 `$feature-planner`）并附上具体任务即可调用。

### `$feature-planner`

在实现新功能前检查仓库结构并生成开发计划。计划固定包含需求目标、假设与限制、涉及文件、数据结构或接口变化、实现步骤、测试方案和 Definition of Done。

计划得到明确确认前，该 Skill 不会修改代码。

```text
使用 $feature-planner，为 Todo 添加优先级和截止日期功能。
```

查看计划后，可以要求调整，或明确批准实施：

```text
确认这个计划，请按计划实现。
```

### `$test-and-fix`

用于修复缺陷、失败测试、lint、类型检查或构建问题。它会先识别项目命令并复现问题，再分析根本原因、实施最小修复，最后运行相关测试和完整检查。

```text
使用 $test-and-fix，修复刷新页面后已完成 Todo 状态丢失的问题。
```

最终结果会列出修改文件、问题原因，以及 lint、typecheck、test 和 build 的实际验证结果。该 Skill 不会通过删除测试或降低校验标准来让检查通过。

### `$code-review`

用于审查本地改动、提交、分支、补丁或 Pull Request。审查重点依次包括功能错误、数据丢失、安全、并发与异步、边界条件、异常处理、性能、可维护性和测试覆盖。

```text
使用 $code-review，审查当前工作区相对于 HEAD 的改动。
```

也可以指定审查范围：

```text
使用 $code-review，审查提交 abc1234。
```

发现会按 `Critical`、`High`、`Medium`、`Low` 排序。每项都会包含文件位置、问题原因、触发条件、影响和修改建议。默认只审查，不修改代码。

### `$release-checklist`

用于发布前检查。它会依次检查工作区、依赖安装、lint、类型、测试、production build、README、`.env.example`、版本号、CHANGELOG、密钥与调试代码，并生成发布说明草稿。

```text
使用 $release-checklist，检查 1.0.0 版本是否可以发布。
```

结果使用 `PASS`、`FAIL`、`BLOCKED` 或 `N/A` 标记每一项，并给出 `READY` 或 `NOT READY` 结论。未经明确授权，该 Skill 不会创建 tag、push、创建 GitHub Release 或正式发布。

## 推荐工作流

一次完整的功能开发可以按以下顺序使用：

1. 使用 `$feature-planner` 制定并确认计划。
2. 实现功能；出现问题时使用 `$test-and-fix`。
3. 使用 `$code-review` 审查最终改动。
4. 准备发布时使用 `$release-checklist` 完成发布检查并生成发布说明。
