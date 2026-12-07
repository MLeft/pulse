# pulse 本地开发日志（DEVLOG）

个人开发分支 `local` 的开发记录，用于 Agent 会话上下文被压缩或丢失后快速恢复现场。

约定：

- 新记录追加在文件顶部（最新在前），不覆盖历史。
- 上游同步必须写明合并区间（`<old>..<new>`）与提交数。
- 只记录事实与结论，不搬运大段代码；文件用仓库相对路径。
- 每条至少覆盖：做了什么、上游新增了什么、冲突如何解决、经验教训、待办。
- **本文件对外可见**（随 `local` 推到个人 fork），写法遵守 `.qoder/rules/privacy-redaction.md`：不写绝对路径、具体应用名与可执行文件路径、进程标识/PID、硬件型号、精确 OS 构建号与账号信息；但错误码、状态位、时序与耗时照旧保留。

---

## 2026-12-07 · 初始化 fork 二开环境

- 远端：`origin` = MLeft/pulse（个人 fork），`upstream` = jimmgreen/pulse（原作）。初始化时 `main` 与 `upstream/main` 完全同步（`28d0d92a`，领先 0 / 落后 0）。
- 分支：`main` 只镜像 `upstream/main`（只快进）；新建 `local` = 唯一开发分支（`git switch --no-track -c local`），已 `git push -u origin local` 并建立同名跟踪。
- 本地约定：`.qoder/rules/branch-strategy.md`、`.qoder/rules/privacy-redaction.md`、`.qoder/scripts/promote-install.ps1`、`.qoder/skills/pulse-local-build-install/SKILL.md`；`.qoder/` 已写入 `.git/info/exclude`。
- 构建与安装：产物目录 `build/`，本机运行副本 `.qoder/run/pulse/`；构建命令 `build_release.bat`（Release + `pulse_package`），迭代命令 `cmake --build build --target pulse`，提升命令 `.qoder/scripts/promote-install.ps1`。
- 环境事实：本机此前没有安装版 Pulse，也没有 `build/`；`third_party/lumatext/bin/lumatext.dll` 与 `third_party/pdfium/bin/pdfium.dll` 为预置二进制，因此无需外部 LumaText 源码树即可离线构建；`cmake`/`ninja` 不在 PATH，需经 `scripts/vcvars.bat` 初始化。
- 验证：`build_release.bat` 首次全量构建通过（1279/1279，exit 0，含 Rust native 组件与 x64 对话框桥）；`promote-install.ps1` 提升 29 个载荷文件后从运行副本启动成功，窗口标题正常，运行日志 severity 0 无 crash，未生成 `pulse_crash.log`。首启时 index-helper 记录一条 `filename_map_open_failed`（error=2 FILE_NOT_FOUND，first occurrence），属于本机首次运行尚无索引映射表的预期现象，仅记录一次 first occurrence（未做二次启动复验）。
- 经验教训：构建机 `cmake`/`ninja` 不在 PATH，必须经 `scripts/vcvars.bat`；构建脚本输出的中文告警在 PowerShell 管道下按 UTF-8 显示为乱码，不影响判定（exit code 与 Ninja 进度是可靠信号）。
- 待办：`upstream` 存在未合并的历史分支 `perf/file-ops-opt-20261120`（仅远端跟踪，暂不处理）。

---
