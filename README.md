# BuildingStaff

Slimefun 附属插件：提供一套「建筑魔杖 / 破坏魔杖」，按玩家瞄准的平面批量放置或破坏方块，并用全息投影预览将要作用的范围。

## 前置

- Java 21+
- Paper / Spigot 1.20.1+
- [Slimefun4](https://github.com/SlimefunGuguProject/Slimefun4)（`plugin.yml` 中声明为硬依赖）
- 可选：[GuizhanLibPlugin](https://github.com/balugaq/GuizhanLibPlugin)（启用自动更新与 bStats 统计）

## 物品

通过 Slimefun 的「建筑魔杖」物品组解锁，全部在 enhanced crafting table / ancient altar 合成（4096 格档为管理员专用，无合成配方）：

| 物品 | 作用 |
| --- | --- |
| 建筑魔杖 9 / 64 / 4096 | 右键批量放置方块，上限对应格数 |
| 方块严格建筑魔杖 9 / 64 / 4096 | 同上，但选中平面只能由一种方块组成 |
| 破坏魔杖 9 / 64 / 4096 | 右键批量破坏方块，选中平面只能由一种方块组成 |
| 实体清除器 | 清除魔杖残留的全息实体 |

**容器行为**：瞄准箱子或 Slimefun 机器时，普通右键会打开其 GUI 而不触发魔杖；按住 Shift + 右键才会强制破坏。

## 命令

| 命令 | 说明 |
| --- | --- |
| `/buildingstaff reload`（别名 `/bs`） | 重载配置、物品注册与监听器 |

## 配置

`plugins/BuildingStaff/config.yml`：

```yaml
auto-update: true        # GuizhanLibPlugin 存在时检查更新
debug: false             # 输出调试日志
display-projection: true # 是否显示范围全息投影
```

## 构建

```bash
./gradlew clean build
```

产物在 `build/libs/BuildingStaff-<version>.jar`。版本由 `gradle.properties` 的 `version` 字段统一管理，并与 `plugin.yml` 的 `${version}` 占位符联动。

依赖坐标集中在 `gradle/libs.versions.toml`。

### 依赖升级适配

DisplayModelLib 官方仓库 `repo.metamechanists.org` 已整站下线，两个原本声明为 Maven 依赖的库做了如下替换：

| 依赖 | 升级前 | 升级后 | 代码适配 |
| --- | --- | --- | --- |
| DisplayModelLib | `org.metamechanists:DisplayModelLib:3` | `lib/DisplayModelLib-35-patched.jar`（v34 补丁版，本地解析） | `ModelCuboid.size(w,h,d)` → `scale(w,h,d)`；数值一致，由绝对尺寸改为等价的矩阵缩放 |
| DisplayGroup 来源 | `org.metamechanists.displaymodellib.sefilib.entity.display.DisplayGroup` | `dev.sefiraat:SefiLib:0.3.0` 的 `dev.sefiraat.sefilib.entity.display.DisplayGroup` | 构造器与 `addDisplay` / `remove` 签名一致，仅改 import |
| SefiLib | 随 DisplayModelLib 传递引入 | 显式 `implementation`，打包进产物 | 无 |
| Lombok | 1.18.34 | 1.18.48 | 无 API 变化；旧版在 JDK 26 上注解处理器初始化失败 |

补丁 jar 来自 `balugaq/construction-wand` 的 `lib/`，其中已移除打包的 `DisplayGroup`，故 SefiLib 需要独立声明。行为上，全息边框的视觉尺寸与升级前一致（0.6 / 0.7 / 0.9 数值未变），差异仅在底层由 BlockDisplay 的直接尺寸改为变换矩阵缩放。

## 兼容性

CI 会按 `1.20.1` 与 `26.2` 两个 Paper 版本做启动兼容性测试，构建使用 JDK 21。

## 反馈

问题与建议：<https://github.com/balugaq/BuildingStaff/issues>

## 许可

见 [LICENSE](LICENSE)。
