<div align="center">
  <img src="icon.png" width="150">
  <h1>PTP · 解锁版</h1>
  <p><i>Projectile Trajectory Preview</i> 的个人定制分支：移除服务端检测，客户端始终显示轨迹预览。</p>
</div>

## 这是什么

上游 [Projectile Trajectory Preview](https://github.com/maDU59/ProjectilesTrajectoryPreview) 为了防作弊，
只在服务端也安装了本模组（或单人 / LAN）时才渲染轨迹预览。

本仓库是它的个人分支，去掉了这个判断：**只要客户端装了就能用**，进原版服务器也照常显示轨迹与落点。

> ⚠️ 仅用于自用整合包和私人服务器。在公开服务器上使用可能违反服务器规则，风险自负。

## 版本对应

| 分支 | Minecraft | Fabric Loader | Fabric API |
|---|---|---|---|
| `26.3-unlocked` | 26.3 | ≥ 0.19.4 | 0.163.0+26.3 |
| `26.2-unlocked` | 26.2 | ≥ 0.18.4 | 0.154.2+26.2 |
| `26.1.2-unlocked` | 26.1.2 | ≥ 0.18.4 | 0.155.2+26.1.2 |
| `main` | — | — | 上游镜像，不含任何改动 |

各版本 jar 见 [Releases](https://github.com/aningQwQ/ProjectilesTrajectoryPreview/releases)。

当前分支：**`26.2-unlocked`**（Minecraft 26.2）。

## 安装

把 `ptp+26.2-<version>-unlocked.jar` 放进 `.minecraft/mods/`，**服务端不需要安装**。
需要 Fabric Loader 0.18.4+ 与 Fabric API 0.154.2+26.2；Mod Menu 可选，装了才有游戏内配置界面。

## 构建

```bash
git clone https://github.com/aningQwQ/ProjectilesTrajectoryPreview.git
cd ProjectilesTrajectoryPreview
git checkout 26.2-unlocked
./gradlew build        # 产物：build/libs/ptp+26.2-<version>-unlocked.jar
```

需要 JDK 25。

也可以在 GitHub Actions 里手动触发：Actions → `build (manual)` → 选择本分支 → Run workflow，
产物在运行页底部的 Artifacts 里。本仓库**没有**自动 CI，只有手动触发。

## 相对上游改了什么

- `PtpClient.isEnabled()` 与 `isEnabled(ProjectileData)` 恒返回 `true`（上游是 `hasSingleplayerServer() || serverHasMod`）
- 版本号追加 `-unlocked` 后缀，jar 名与上游原版区分
- 移除上游的 `publishMods` 发布配置，避免误发到原作者的 CurseForge / Modrinth 项目
- 移除 push / PR 自动触发的 CI，只保留手动构建
- 26.2 分支额外把 Loom 升到 1.17-SNAPSHOT（上游用的 1.15.5 在 Gradle 9.5 下解析不到 lwjgl 的 Mojang 变体，构建会直接失败）

## 许可与致谢

原项目由 [maDU59_](https://github.com/maDU59/ProjectilesTrajectoryPreview) 开发，MIT 许可。
本分支只做上述修改，版权归原作者。
