# AGENTS.md · Cue AI 二次开发契约

把本仓库拖进你的 AI 编程工具（Antigravity / Cursor / Codex）时，AI 可通过本文件快速定位核心模块并安全扩展功能。

## 本 fork 的工作约定

- 后续 Cue 的开发、文档、测试和提交以 [alexyutao/Cue](https://github.com/alexyutao/Cue) 为工作仓库。
- `origin` 指向 `alexyutao/Cue`；`upstream` 指向原作者仓库 `Mukicheung/Cue`，用于跟进上游更新。
- 当前实施依据为 [Windows 安装、首次配置与夸克／Jellyfin 入库方案](docs/cue-quark-local-jellyfin-adaptation-plan.zh-CN.md)。
- 开发顺序、阶段交付、接口约定和验收执行 [详细执行计划](plans/cue-windows-quark-jellyfin-execution-plan.zh-CN.md)，阶段状态依据实际代码和测试证据更新。
- 交付 EXE 安装程序；首次打开进入配置，提供 115／夸克／纯磁力、网盘扫码、本地客户端自动发现、可修改路径和 Jellyfin 自动检测。
- 按已确认流程复用原有入口、搜索、选源和磁力去重，云端完成后由所选本地网盘客户端下载到临时目录，再按 Jellyfin 规范整理归档并通知扫描。
- 客户端发现、云端登录和下载控制分别验证；全流程配置完成前不自动启用新入库任务。Jellyfin 默认在服务器端检测 `http://127.0.0.1:8096`，扫描能力需验证有效授权。

## 一、设计约束

1. **零前端构建链**：Web 界面位于 `cinebridge/static/`（原生 `index.html` + `style.css` + `app.js`），修改后刷新浏览器即刻生效，不引入 Node/Webpack/Vite 打包步骤。
2. **全本地加密存储**：所有连接配置、Cookie 与任务队列均由 `cinebridge/core.py` 中的 `Store` 存入本地 SQLite，敏感字段自动经本地密钥加密；新增任何第三方连接器时严禁明文打印或外传用户凭据，并同步在脱敏诊断接口屏蔽新凭据键名。
3. **测试先行**：修改检索优选、去重或下载器逻辑后，运行 `.venv/bin/pytest -q` 确保全套单元测试通过。

## 二、核心目录与扩展切入点

- `cinebridge/engine.py`：核心调度引擎（检索缓存、豆瓣基线与增量同步、自动优选 4K 候选源、后台定时轮询线程）。
  - 想改「豆瓣多用户 Follow」或「历史高分电影自动归档」：从 `Engine` 的同步循环与 `DoubanSource` 切入。
- `cinebridge/connectors.py`：片单源与检索源协议层（`DoubanSource`、`GatewaySource`、`AlistSource`、`JsonSource` 以及画质打分优选函数 `choose_candidate`）。
  - 想自定义画质优先级（例如优先 `1080P` 小体积、或强制要求带 `中文字幕` / `杜比视界`）：直接调整 `choose_candidate`。
- `cinebridge/p115.py` / `cinebridge/cd2.py`：下载器实现层。
  - 想接入 `qBittorrent`、`Transmission`、`Aria2`、`PikPak` 或 `夸克/阿里云盘`：实现同构的 `add_magnet(magnet, save_path)` 接口，并在 `engine.py` 的 `DRIVE_KINDS` 与 `_default_downloader` 注册即可。
- `cinebridge/app.py`：FastAPI 本地 HTTP 接口与鉴权中间件（含 `/api/shortcut/*` 手机侧键识屏接口与脱敏诊断导出）。
- `cinebridge/static/`：120Hz 弹簧物理 3D Cover Flow 海报舞台、搜索抽屉与设置弹窗前端实现。
- `scripts/`：macOS / Linux (`install.sh`, `Cue-Mac.command`) 与 Windows (`install.ps1`, `Cue-Windows.bat`) 免环境一键启动脚本。
