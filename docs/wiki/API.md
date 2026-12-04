# 公开 API

## 纯 Java 核心

包名：`dev.kizuna.navigation.core`。Java 25，生产依赖为空，不引用 Minecraft 或 Fabric。

| API | 契约 |
| --- | --- |
| `GridPos`、`GridBounds`、`VoxelGrid`、`VoxelSnapshot` | 有界只读网格；A* 按需缓存；显式 `VoxelSnapshot.capture` 仍复制完整离线网格 |
| `Cell`、`CollisionBox`、`Terrain`、`Hazard` | 单元的局部碰撞箱、介质与危险属性；碰撞箱列表不可变 |
| `NavProfile`、`BodySize`、`MovementLimits`、`MovementPermission` | 不可变的宽高、台阶、跳高、安全下落、跨空格上限和权限 |
| `MoveKind`、`MoveCapability`、`ExpansionContext` | 命名空间移动类型与按固定顺序生成后继的规则 |
| `CostLayer`、`NodeContext`、`SamplingPrecision` | 非负附加代价；正无穷代表禁止；精度声明供后续分层规划使用 |
| `DangerLayer`、`AvoidLayer`、`PreferLayer` | 危险禁止、靠近指定点的惩罚、区域偏好惩罚 |
| `NavGoals.point/within/region/awayFrom` | 到点、进入半径、进入区域、远离某点 |
| `NavRequest`、`SearchBudget` | 起点、目标、参数、代价层和包含读取开销的工作/距离预算 |
| `AStarPlanner.plan` | 搜索；可额外传入当前请求内屏蔽的 `Set<MoveKey>` |
| `NavResult`、`SearchStatus`、`NavPlan`、`MoveEdge` | 明确的成功、无路、预算耗尽、起点无效、目标超范围状态及分段路径 |
| `JumpArc`、`VoxelGeometry` | 内置与自定义能力共用的弹道与净空计算 |
| `MoveEndpoints`、`MoveEdge.endpoints()` | 保存真实脚底坐标，供碰撞、危险层和执行器共同使用 |
| `NavResult.readCells()`、`workUnits()` | 本次规划首次读取的格数，以及扩展与读取合计消耗的额度 |

```java
BodySize body = new BodySize(width, height);
MovementLimits limits = new MovementLimits(stepHeight, jumpHeight, safeDrop, maxGap);
NavProfile profile = new NavProfile(body, limits, Set.of());
SearchBudget budget = new SearchBudget(maxNodes, maxDistance);
NavRequest request = new NavRequest(start, NavGoals.point(target), profile,
        List.of(DangerLayer.INSTANCE), budget);
AStarPlanner planner = new AStarPlanner(BuiltInCapabilities.all());
NavResult result = planner.plan(snapshot, request);
```

能力实现负责移动可行性，必须确定性地返回后继；每条边的基础代价不得小于整数节点与实际脚底端点
两种距离中的较大者。`WALK/STEP_UP/DROP/JUMP_UP/LEAP` 均支持八个水平方向，斜向禁止穿角。
自定义目标的 `lowerBound` 不得高估剩余代价；默认采用几何距离下界。
`distanceLowerBound` 不得高估到最近满足位置的直线距离，默认 0 表示不作范围剪枝。
`anchor` 仅为表示点，不参与范围拒绝。有效起点已达成目标时返回成功空路径。
代价层和自定义能力必须线程安全、只读快照。
同一快照、请求、能力顺序及层返回值产生完全相同的结果；队列用估价、剩余下界、插入序号稳定排序。
`PreferLayer` 打分范围为 `[0, 1]`，1 最偏好，以非负惩罚表达偏好，避免破坏 A* 下界。

地面 `GridPos.y` 标识支撑方块的上一格；`VoxelGeometry.feet(context, position)` 根据碰撞箱返回
实际脚底顶面。土径上脚底可能为 `y - 1/16`，半砖上可能为 `y - 1/2`；`GridPos.center()`
仍返回整数 y，不能用于代替矮方块的实际脚底。自定义能力可用 `VoxelGeometry.canStand/clearLine/clearJump`
检查空间，并给五参数 `MoveEdge` 传入 `MoveEndpoints`。原四参数构造器保留，默认使用格点端点。
`Cell(terrain, hazard)` 也保留，`SOLID` 默认为整格碰撞，其他类型默认为空形状；
精确地形使用 `Cell(terrain, hazard, collisions)` 和 `CollisionBox.floor(height)`。

`SearchBudget.maxNodes` 保留名称，现为合计工作额度：`visitedNodes + ceil(readCells / 32)`。
每个位置仅首次访问源网格，边界外无需读取；缓存同时覆盖内置能力、自定义能力与代价层。
几何计算另有上限：能力和代价层对网格的每次查询（缓存命中也算）都计数，总数不超过
`maxNodes × 16384`。大体积、长跨越或自定义能力在单个节点里反复查网格时，也会在这一个节点内停下。
常规移动参数每个额度实测用 1k 到 8k 次查询，这个上限不改变它们的结果。
达到任一额度后返回 `BUDGET_EXHAUSTED`，`NavResult` 保留已消耗的节点与读取计数。
离线完整快照的复制由调用方显式触发，不属于 `AStarPlanner.plan` 的读取预算。

`plan` 是同步调用，额度只约束一次规划的计算量，不约束调用频率。调用方要自己决定每刻规划几次，
以及没找到路时隔多久再算；在 Minecraft 主线程上，一次跑满 400 额度的规划实测约 60–110 ms。
