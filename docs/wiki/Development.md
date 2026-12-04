# 开发与验收

## 固定环境

| 项目 | 版本 |
| --- | --- |
| Java | 25，取 Framework 版本目录 `scripts/libs.versions.toml` 的 `java` |
| Gradle wrapper | 9.8.0，与其他 Kizuna 仓一致，保留官方 SHA-256 校验 |
| JUnit | 4，取版本目录的 `junit4` |
| 许可 | PolyForm Noncommercial 1.0.0 |

`settings.gradle` 应用相邻 Framework 仓的 `scripts/workspace.gradle`，只为取版本目录，不组合别的仓。
所以本仓目录旁边要有 `Kizuna-Meridian-Mod-Framework`。

## 构建与测试

外部贡献者：装好 JDK 25，把 Framework 和本仓克隆到同一个目录，在本仓目录运行
`python3 ../Kizuna-Meridian-Mod-Framework/scripts/siblings.py`，再运行 `./gradlew test`。
维护者在工作区里用 `kz test <本仓或其 worktree>`，跑的是装配清单里登记的 `:core:test :core:assemble`。

core 报告：`core/build/reports/tests/test/index.html`。
产物：`core/build/libs/kizuna-pathfinding-framework-core-<版本>.jar`，Humanoid-Threatening 按文件读取并嵌入它的 Fabric JAR。

## 下游

core 的公开类只有 Humanoid-Threatening 的 `HumanoidPlayerPath` 在用。改 core 的公开 API 时，同时改它，
并跑 Humanoid-Threatening 整仓和 Brewing 的魅惑 GameTest（`BrewingCharmGameTest`，覆盖被魅惑的玩家走路）。

下游解析 `dev.kizuna.navigation:kizuna-pathfinding-framework-core` 时用 `exclusiveContent` 限定到本地 JAR 目录，
不先查 Maven Central：Central 回 429 时解析会直接失败，走不到本地。

## 覆盖范围

`AStarPlannerTest`：一格台阶、两格跳高与头顶阻挡、三格空隙及能力不足、安全下落边界、全部危险类型绕行、
下落途中危险、重复输入完全一致、节点预算和范围、实体宽度、自定义能力和被否决边、非法代价、
不可变快照、门/水/攀爬权限、全部声明高度的弹道，以及下表中的多格跳跃、斜向和按需读取用例。
已达成的半径、区域、远离目标返回空路径；自定义目标的高代价下界不会被误用为几何距离剪枝。
自定义能力或代价层在单个节点里反复查已缓存的格子，会在查询上限处停下并返回 `BUDGET_EXHAUSTED`。

## 多格跳跃检查清单

| 用例 | 断言 |
| --- | --- |
| 平沟宽度 `1..maxGap` | 每种宽度成功，`maxGap + 1` 无路 |
| 跨沟到高 1 格和高 `JUMP_HEIGHT=2` 的平台 | 成功并生成单个 `LEAP`；再高一格无路 |
| 跨沟到低 `safeDrop=3` 的平台 | 成功；再低一格无路 |
| 八方向跨沟 | 正交与斜向均测试平、高、低落点，代价不小于欧氏距离 |
| 顶棚和中途障碍 | 覆盖整个弹道的顶棚及中途障碍分别拒绝 |
| 土径起跳、半砖落点 | 保存实际脚底高度；低净空拒绝 |
| 矮方块造成的额外高差 | 整数节点差合规、实际跳高或落差超限时仍拒绝 |

另有八方向走、台阶、跳高和下落、空旷对角线连续斜走、穿角拒绝、两端可站但途中宽身体受阻、
低顶棚下半格台阶可行性用例。

## 计算量实测（2026-12-04）

玩家参数（宽 0.6、高 1.8，台阶 1、跳高 1、安全下落 2、不跨沟），预算 400、水平范围 20，主线程外单独跑：

| 场景 | 结果 | 扩展节点 | 网格查询 | 耗时 |
| --- | --- | --- | --- | --- |
| 直线 15 格 | 成功 | 14 | 1.6 万 | 约 5 ms |
| 11 格长墙挡在中间 | 预算用完 | 301 | 37 万 | 60–110 ms |
| 目标被围住 | 预算用完 | 310 | 39 万 | 60–110 ms |

耗时随机器负载浮动。查询上限按每单位 16384 次，上面三个场景都碰不到；它只截停单个节点里的失控计算。
