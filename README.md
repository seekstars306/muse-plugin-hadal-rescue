# 海沟 3800 · 铁肺盲航 (`hadal-rescue`)

[Muse Launcher](https://github.com/seekstars306/muse-launcher) 官方扩展插件的独立源码仓库。

纯正《Iron Lung》式 7 分钟深海盲航 × Muse AI 领航求生：驾驶舵台 / 船尾相机与无标纸图 / 舱壁机电箱三工位割裂切换、真实惯性推杆、会被噪音吸引的游荡深海未知实体，以及由 Muse 母船动态下发坐标、指导多步排障与解锁上浮的强耦合体验。

## 安装方式
- **在线安装（推荐）**：打开 Muse Launcher → **扩展插件** → **在线插件库**，搜索「海沟 3800 · 铁肺盲航」一键安装。
- **离线安装**：从本仓库 [Releases](https://github.com/seekstars306/muse-plugin-hadal-rescue/releases) 下载 `hadal-rescue-v*.zip`，在 Muse Launcher 中选择「导入本地插件包」。

## 开发与发版流程
1. 修改 `index.html` 与 `manifest.json`（更新 `version`）。
2. 本地校验与打包：
   ```bash
   python3 scripts/pack_release.py
   ```
3. 打标签并推送触发自动发版（自动校验、打包并发布 GitHub Release）：
   ```bash
   git tag v0.3.5 && git push origin v0.3.5
   ```
4. 将 Release 说明（或 `dist/registry-entry.json`）中的 JSON 更新到 [muse-launcher-plugins](https://github.com/seekstars306/muse-launcher-plugins) 的 `registry/hadal-rescue.json` 并提交 PR 审核合入。
