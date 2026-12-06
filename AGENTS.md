# AGENTS.md — BuildingStaff 操作契约

> 本文件是 AI 编程助手与本仓库开发者的操作契约。所有改动（代码、构建、文档）均须遵守本文约定；
> 当本文与代码冲突时，以代码为准并更新本文。

## TL;DR

1. 本仓库是 **Minecraft Paper + Slimefun4 附属插件**（Java 21 / Gradle Kotlin DSL / Shadow），改动必须通过 `gradle clean build` 验收后才能提交。
2. 日志走 `Debug` 工具类，**禁止** `System.out.println`；**禁止**改 Slimefun 物品 ID；**禁止** `git push -f`。
3. 直接在 `master` 开发；提交信息遵循 Conventional Commits；推送由开发者本人执行。

---

## 1. 项目身份与边界

| 维度 | 事实 |
| --- | --- |
| 定位 | Slimefun4 附属插件，提供建筑魔杖 / 破坏魔杖：按玩家瞄准平面批量放置或破坏方块，并用全息投影预览范围 |
| 入口类 | `com.balugaq.buildingstaff.implementation.BuildingStaffPlugin`（`extends JavaPlugin implements SlimefunAddon`） |
| 版本目标 | Java 21 编译、`paper-api 1.20.1`、`Slimefun4 2024.3`、`api-version: 1.20` |
| 版本来源 | `gradle.properties` 的 `version`，经 `processResources` 注入 `plugin.yml` 的 `${version}` |
| AI 职责 | 功能代码、Bug 修复、构建/CI、文档 |
| AI 不负责 | 发布版本、推送远端 |

### 1.1 包地图

| 包 | 职责 |
| --- | --- |
| `implementation` | `BuildingStaffPlugin`（主类/生命周期）、`items.*`（10 个魔杖具体类 + 实体清除器） |
| `api.items` | `Staff` 接口、`BuildingStaff` / `BreakingStaff` 抽象基类（右键逻辑、`isDisabledMaterial`） |
| `api.objects.events` | `PrepareBuildingEvent` / `PrepareBreakingEvent`（投影预览触发） |
| `core.managers` | `ConfigManager`、`DisplayManager`（投影任务）、`ListenerManager`、`CommandManager`、`StaffSetup`（物品注册入口） |
| `core.listeners` | 交互与投影监听器；`PlayerInteractListener` 阻止副手持方块时重复触发放置 |
| `core.commands` | `SubCommand` 与 `/buildingstaff`（别名 `bs`）子命令 |
| `utils` | `StaffUtil`（范围计算）、`WorldUtils`（BlockState 复制）、`SlimefunItemUtil`（注册/注销、容器判定）、`Debug` 等 |

---

## 2. 技术栈与项目结构

- **构建**：Gradle Kotlin DSL + Shadow；`defaultTasks("clean", "build")`；产物 `build/libs/BuildingStaff-<version>.jar`。
- **依赖仓库**：Maven Central、Paper、JitPack；`lib/DisplayModelLib-35-patched.jar` 本地解析（官方 `repo.metamechanists.org` 已下线）。
- **核心框架**：Paper API + Slimefun4（硬依赖）+ GuizhanLibPlugin（可选，自动更新 / bStats）+ SefiLib（打包进产物，提供 `DisplayGroup`）+ Lombok。
- **配置**：`src/main/resources/config.yml`（`auto-update` / `debug` / `display-projection`），由 `ConfigManager` 合并默认值到服务端配置，已有键不覆盖。
- **日志**：`Debug.log(...)` / `Debug.debug(...)` / `Debug.sendMessage(player, ...)`；`debug` 受 `config.yml` 控制。
- **启动顺序**（`BuildingStaffPlugin.onEnable()`）：`instance = this` → `ConfigManager` → `DisplayManager` → `ListenerManager` → `CommandManager` → `tryUpdate()` → `StaffSetup`。`onDisable()` 按相反顺序关闭。
- **CI**：`.github/workflows/build.yml` JDK 21、push/PR 到 `master`；`release.yml` 在 `gradle.properties` 版本变更时打 `v<version>` tag；`test-compatibility.yml` 测 `1.20.1,26.2`。

---

## 3. 决策树

### 3.1 魔杖与方块逻辑

- **新增/修改魔杖**：在 `StaffSetup` 定义 `SlimefunItemStack` 并注册；具体行为继承 `BuildingStaff` / `BreakingStaff`。
- **判断方块能否放置/破坏**：用 `isDisabledMaterial(Material)`；新增例外时按现有分组归类，不要散落魔法判断。
- **判断方块是否为容器**：统一用 `SlimefunItemUtil.isContainer(Block)`——原版容器走 `block.getState() instanceof InventoryHolder`，Slimefun 容器走 `StorageCacheUtils.getMenu(block.getLocation()) != null`。
- **容器与右键 GUI 冲突**：破坏魔杖瞄准容器时，普通右键让 GUI 打开，仅潜行（Shift）时破坏；实际破坏在 `BreakingStaff`，预览在 `PrepareBreakingListener`，两处必须同步。
- **批量范围计算**：统一走 `StaffUtil.getRawLocations(...)` / `getBuildingLocations(...)`，不要另起炉灶。

### 3.2 投影 / 显示

- **新增预览形状**：用 `ModelCuboid` 构建，通过 `DisplayGroup.addDisplay(...)` 加入；`DisplayManager.registerDisplayGroup(uuid, group)` 注册，`killDisplays(uuid)` 清理。
- **DisplayGroup 来源**：`dev.sefiraat.sefilib.entity.display.DisplayGroup`（老版 `org.metamechanists.displaymodellib.sefilib.*` 已不存在，见 `lib/` 补丁 jar 说明）。

### 3.3 配置与文案

- **新增配置项**：在 `src/main/resources/config.yml` 加默认值，并在 `ConfigManager` 加带默认值的 getter，禁止业务代码散落 `getConfig().getXxx(...)`。
- **物品展示名/描述**：本项目目前直接写在 `StaffSetup` 的 `SlimefunItemStack` lore 中，暂无语言文件；新增文案沿用该方式，保持风格一致。

### 3.4 依赖与构建

- **本地 JAR**：`lib/*.jar` 由 `compileOnly` + `implementation` 双声明解析；不要删除 `lib/` 下的文件。
- **新增 Maven 依赖**：写入 `gradle/libs.versions.toml` 并在 `build.gradle.kts` 用 `libs.xxx` 引用，服务端提供的用 `compileOnly`，需要打包的用 `implementation`。
- **版本变更**：只改 `gradle.properties` 的 `version`；`plugin.yml` 必须保持 `${version}`，不要写死。
- **构建失败**：先读报错定位，修复后重跑；禁止 `--offline` / `-x test` 绕过。

---

## 4. 红线

1. **禁止改动物品 ID / Slimefun ID**（如 `BUILDING_STAFF_9`）：改了会破坏玩家存档。
2. **禁止 `git push -f` 或改写共享历史**。
3. **禁止未构建验证就提交**。
4. **禁止在生产路径使用 `System.out.println()`**，日志走 `Debug` / `getLogger()`。
5. **禁止绕过 Slimefun 注册流程**：新物品必须走 `StaffSetup` 注册并纳入 `unregisterAll`。
6. **禁止把 `${version}` 写死进 `plugin.yml`**，否则 CI 取版本号失效且 Bukkit 加载失败。

---

## 5. 质量规范

- 跟随现有代码风格（4 空格、`@NotNull` / `@Nullable`、`@SuppressWarnings` 写明理由）。
- 每个改动必须是"能编译、能运行"的完整状态；不留死代码与未使用 import。
- 注释只写"为什么"，不复述"做了什么"。

---

## 6. 常用命令

| 场景 | 命令 |
| --- | --- |
| 标准验收 | `gradle clean build`（本地优先 `D:/gradle/gradle-9.9.3/bin/gradle`） |
| 增量编译 | `gradle compileJava` |
| 打 fat jar | `gradle shadowJar`（`build` 已依赖） |
| 产物 | `build/libs/BuildingStaff-<version>.jar` |

---

## 7. Git 工作流

- 分支：`master`；提交信息用 Conventional Commits（`feat:` / `fix:` / `docs:` / `refactor:` / `chore:`）。
- 提交前自检：`gradle clean build` 通过；未触碰第 4 节红线；只提交相关文件（不提交 `build/`、`.gradle/`）。
- 推送由开发者本人执行，AI 不代为推送。
