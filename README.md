# Kizuna Pathfinding Framework

纯 Java 的地面寻路核心（Java 25），不依赖 Minecraft。Minecraft 26.2 侧的适配在 Humanoid-Threatening 的 `HumanoidPlayerPath`。

文档入口：[使用与边界](docs/wiki/Home.md) · [公开 API](docs/wiki/API.md) · [开发与验收](docs/wiki/Development.md)。

## 构建与测试

不需要维护者用的 kz 脚本。装好 JDK 25，把 [Kizuna-Meridian-Mod-Framework](https://github.com/Kizunad/Kizuna-Meridian-Mod-Framework) 和本仓克隆到同一个目录，在本仓目录运行：

```sh
python3 ../Kizuna-Meridian-Mod-Framework/scripts/siblings.py
./gradlew test
```

本仓从 Framework 的版本目录取 Java 和测试库版本，不组合别的仓。提 PR 的约定见[参与开发](https://github.com/Kizunad/Kizuna-Meridian-Mod-Framework/blob/main/CONTRIBUTING.md)。
