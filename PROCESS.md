# 流程

> 主文档语言：中文 · [English](./PROCESS.en.md)

这份文档定义一个改动从想法到发布的完整路径。模型必须按顺序执行，任何一步的红色状态都会阻断下一步。

## 角色

- 人：决定做什么、审阅并批准 PR、决定版本号，默认亲自加标签、合并和打 tag；下文规定何时可逐次委托执行。
- 模型：读文档、开分支、写实现与测试、跑 gate、开 PR、修红项、维护双语文档与 CHANGELOG。

## 一次改动的完整流程

1. 读 [AGENTS.md](./AGENTS.md) 与 [docs/gates.md](./docs/gates.md)，确认改动类型与影响范围。
2. 从最新 main 开分支，分支名带类型前缀。
3. 同一提交内改完代码、测试、双语文档或 CHANGELOG。
4. 本地跑 gate，必须全绿再 push；插件仓用中心仓发布的命令，不复制脚本。
5. 开 PR，按模板逐项勾选，写清动机与验证方式。
6. CI 的 `ci / ci-ok` 与 `pr-guard / guard` 全绿且标签齐全后默认由维护者合并，或按下文的单次合并授权执行；合并后按仓库规则处理分支。

标签由 gate 在运行时通过 GitHub API 读取（`DSH_CI_PR_LABELS` 仅供测试覆盖），所以重跑也能看到刚加的标签；PR 描述同样实时读取，作者补勾清单后重跑即可通过。CI 中读取失败时 gate 直接失败，不会退回旧事件快照放行。`--pr` 检查跑在独立的 `.github/workflows/pr-guard.yml`（check 名 `pr-guard / guard`），与 verify 的六格矩阵解耦：改标签或 PR 描述只重跑这一条轻量 job，矩阵不再跟着白跑。加完 `ci-change` / `human-approved`，或编辑 PR 描述（`edited`）后，caller 的 `.github/workflows/ci-rerun.yml` 会重跑同一 commit 上已有的 `pr-guard` run，而不是新建一次 run：重跑只是原 run 的新 attempt，check run 原位替换，同一 SHA 上始终只有一套状态，ruleset 不会因为两套 suite 判 BLOCKED。因此 caller 的 `ci.yml` 与 `pr-guard.yml` 都不监听 `labeled` / `unlabeled`，也不需要为重跑补空提交；`opened` / `synchronize` 之外的事件不会再启动 verify。`ci-rerun.yml` 用 `pull_request_target` 运行：fork PR 的 `pull_request` token 只读、拿不到 `actions: write`；该工作流不检出 PR 代码，只在可信上下文里调 API 重跑。拆分是渐进式 opt-in：`ci.yml` 传 `with: separate-guard: true` 并由 `pr-guard.yml` 单独跑 guard；未迁移的旧 caller 不传该开关时 guard 仍随 `reusable-ci.yml` 运行，行为不变，gate 只提示迁移。迁移时 `pr-guard.yml`、`separate-guard: true` 与 `ci-rerun.yml` 的 `pr-guard` 目标要一次改全。

```bash
git switch main
git pull --ff-only
git switch -c feat/my-change
```

## 分支与提交

- 允许的前缀：`feat/`、`fix/`、`chore/`、`docs/`、`refactor/`、`test/`、`release/`。
- 提交信息用祈使句，一句话说明改动；一个 PR 只做一件事。
- 版本号、tag 与 npm 发布只能走 release 流程，模型不得自行发布。

## CI 失败时

- 先读失败行的 `fix:` 提示，按提示修根因，不要改 gate 绕过。
- 不允许新增 `.only`、`.skip`、`@ts-ignore`、`eslint-disable`。
- 改动 caller workflow、`ci.config.json`、schema 或中心仓策略需要维护者批准并带 `ci-change` 标签；代理只有逐次授权才可代为写入。
- 反复失败时在 PR 里写清已尝试的方案，交给人判断，不要静默重试。

## 版本与发布

1. 在 `release/x.y.z` 分支上改版本号，同时在两份 CHANGELOG 写同一个版本小节。
2. 版本 PR 经原有 CI 和人工批准、按上述流程合并进 main 后，默认由维护者打 tag；tag 必须匹配版本号。只有满足下文全部条件时才可委托模型创建该 tag。
3. caller 的 `release.yml` 调用中心仓 reusable release 工作流，完成 npm 发布、GitHub Release 与发布后核对。
4. 如果 npm 版本已存在而 GitHub Release 缺失或资产不全，在 Actions 手动运行 `release.yml` 并输入 tag；恢复只重建 GitHub Release，不会再次 `npm publish`。

```bash
git tag v1.0.0
git push origin v1.0.0
```



### 可选：维护者逐次授权

维护者保留审阅、批准和授权的决定权，默认亲自执行。中心仓作为自托管仓库，适用当前已合并的 main 规则；下游适用实际采用的中心版本及本仓规则，以较严格者为准。中心 main 合并不会自动更新下游的 `@v1`。只在有效规则允许时，由可核验的仓库维护者留下可核验记录，逐次写明准确仓库、动作及目标。授权不覆盖其他动作或变化后的目标。模型不得自行审批、冒用维护者身份、提升权限或绕过保护；审阅模式只发表意见。

- **PR 标签**：授权列出 `owner/repo`、PR 编号、完整 head SHA 和标签名称。对 `ci-change` 和 `human-approved`，维护者须真实审阅并明确放行同一提交；代理只代为写入指定标签，并保存批准者和执行回执。写入前后核对 PR、head 和标签；资料缺失、过时、执行不明或 head 变化即停止、报告并重新取得审批，不把旧标签当作新提交的证据。当前 guard 只检查标签是否存在，不替代理核验授权。
- **PR 合并**：另行批准 `owner/repo`、PR 编号和完整 head SHA。合并前核对同一 head 的真实人工审批、适用标签、全部必需状态检查及正确目标分支；只能用受保护入口、服务端强制的 expected head SHA 及允许的合并方法。无法保证这项检查、状态变化或条件不符即停。回读合并提交，成功后授权消耗；此授权不包含打 tag。
- **发布**：沿用下文单独的合并后版本 tag 授权。由官方工作流发版，不代替正式发布链。可移动的 `v1` 由维护者按中心发布手册另行确认与发布，不能从版本 tag 的授权推定。

### 可选：单次发布 tag 授权

下文仅适用于上文生效范围内的版本 tag。若当前适用的规则要求维护者亲自打 tag，仍由维护者执行。

- 版本 PR 经原有人工批准、必需检查和上述合并流程进入 main 后，由可核验的仓库维护者明确授权一次，并保留可核验记录：仓库 `owner/repo`、精确版本与 tag、当前已合并的完整 main 提交 SHA，以及“允许代理创建一次”的指示。PR 审阅、`human-approved`、泛化许可或以往授权均不能代替本次授权。不得在审阅或无人值守任务中触发发布。
- 创建前核对远端 main 当前 HEAD 仍是授权 SHA、该 SHA 的版本与授权匹配、原有人工批准和必需检查已完成，且远端同名 tag 及 GitHub Release 均不存在；若该仓发布 npm，还须确认同版本包不存在。信息不可核验、有变动或冲突时，停止并交还维护者。不得改绑、覆盖或删除 tag，不得绕过保护或提升权限。
- 仅使用原有获准且能创建 tag 的身份和正式受保护入口，为该 SHA 创建一次指定 tag；无受支持入口则交还维护者。不得直接运行 `npm publish` 或用手工发布替代正式链路。核验远端 tag 指向、正式工作流及发布产物。失败或结果不明先核对远端，不盲目重试；成功创建即消耗授权，不可复用。

## 复用工作流如何生效

插件仓的 `.github/workflows/*.yml` 只是 caller，用 `@v1` 指向中心仓；中心仓修 bug 或加检查后，所有仓库下一次 CI 自动使用新逻辑，不需要同步脚本。

这个 pin 是契约：模型不得改成 `@main`、不得把 gate 复制回本仓、不得删除 caller。`wiring.workflows` 会拒绝这些改动。

## 禁止事项

- 在本机执行 `npm publish`。
- 复制或手改 `ci-gate.mjs`，或把中心仓脚本 vendor 进插件仓。
- 删除或改写 PR 模板中的必勾项。
- 对 main 强推、绕开 `ci / ci-ok` 或 `pr-guard / guard` 合并、或合并自己未通过 CI 的 PR。
