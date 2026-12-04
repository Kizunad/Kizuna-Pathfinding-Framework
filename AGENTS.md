# 仓库协作约定

- 简体中文沟通、文档和函数内意图注释；公开标识符使用英文。
- `core/` 是纯 Java 25 寻路核心，保存网格、移动能力、代价和搜索规则，不得依赖 Minecraft、Fabric 或 Meridian。
- Minecraft 26.2 侧的适配在 Humanoid-Threatening 的 `HumanoidPlayerPath`；改 core 的公开 API 要同时改它并跑该仓整仓。
- 原 `fabric/` 模块（1.20.1 通用生物导航）没有调用方，已删除；要用时从 git 历史找回，按 26.2 重写。
- 本库独立于 Meridian；不加入 Humanoid、功法或其他附属的接入代码。
- 当前只有近距离同步规划；分层远距离规划、群体导航和调试渲染不在当前交付范围。
- 文档唯一编辑源为 `docs/wiki/`；根目录 README 仅作入口。公开 API 契约写入 wiki。
- 修改前阅读同文件及相邻代码，使用 patch 修改源码；保持 KISS、DRY、YAGNI 和单一职责。
- Java 一行一件事；换行 builder 每行一个 setter，不嵌套 builder；复杂三元改为 if/else。
- 重复表达式先存局部变量；直线加工不要写 `x = f(x)`，循环累加和迭代状态照常使用 `+=` 或赋值。
- 自有方法不用布尔参数；第三方布尔实参注明含义，避免 `setOnGround(false)` 这类 setter 的重复注释。
- 除 0、1 和明显计数外，数字应有名字；校验入口须有明确名称；一行不超过 120 列。
- 方法约 40 行以上应按完整职责拆分；参数超过 5 个使用 record；注释只解释代码的行为与约束。
- 交付运行 core 单元测试和 `git diff --check`，并汇报代码形状自查。
- 未获明确授权不提交、不推送、不建远端仓库。保留其他工作目录的未提交改动。
- 许可为 PolyForm Noncommercial 1.0.0；保留 Gradle wrapper 等第三方组件的许可说明。

## 构建和测试

构建、测试一律走工作区的 `kz`（`~/Code/Kizuna-remote-session/scripts/kz`），不直接运行 `./gradlew`。细则以 `~/Code/Kizuna-remote-session/handoff/codex-worker-rules.md` 为准，动手前先读。

- 单测、构建和服务端 GameTest：`kz test ~/Code/<本仓的 worktree>`
- 要带上别的仓的 worktree 一起测：每个加一次 `--with ~/Code/<那个仓的 worktree>`
- 客户端测试：`kz client ~/Code/<本仓的 worktree>` 列出有哪些项，`kz client ~/Code/<本仓的 worktree> <项>` 跑其中一项
- 要自己写 Gradle 参数时：`kz gradle ~/Code/<本仓的 worktree> -- <参数>`
- 不提交、不推送；在自己的 worktree（`~/Code/wt-*`）里改，不改主目录。
