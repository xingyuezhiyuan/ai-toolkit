# 训练整合包以"离线便携"形态分发：不带权重、启动时重写环境绝对路径

对外分发训练器时采用 **离线便携包**（Windows x64 解压即用）而不是"仓库 + 安装脚本 + 联网拉依赖"：包内固化 `.venv`（Python 3.12 + torch cu130）、`.uv/python`、便携 `.node`、`.ffmpeg` 与 `ui/node_modules` 及预构建的 `ui/.next` / `ui/dist`，**不含** `models/`、`output/`、`datasets/`、`aitk_db.db` 与 `.git`；收件人机器上的模型、数据集、训练产物与数据库各自在空目录里从零生成。代价是包体 2.8GB 且无法脚本化升级上游，换来的是目标机不需要 Python/Node/CUDA 工具包、不需要网络、不需要理解 `manager update` 那一套。

## Consequences

- **打包产物是"环境快照"，不是仓库副本**：`.git` 被移除，`run_windows.bat` / `run_linux.sh` / `run_mac.zsh` 一并移除——它们会 `git pull` 并重装依赖，在离线包里是坏路径。分发包的唯一入口是 `启动训练器.bat` → `portable_boot.ps1`。
- **绝对路径必须在启动时重写，不能靠安装时重写**：README 明确允许用户"整个文件夹剪切走"，因此 `portable_boot.ps1` 每次启动都无条件重写 `.venv/pyvenv.cfg` 的 `home` 与 `site-packages/sitecustomize.py` 里的 ffmpeg 路径。任何"只在解压时跑一次"的方案都会在搬目录后失效。
- **驱动门槛前移到启动自检**：包内只有 cu130 一套环境（双环境会让体积翻倍），因此启动时 `torch.cuda.is_available()` 不通过就直接报错并提示升级到驱动 ≥ 580，而不是让用户跑到训练中途才炸。
- **复用预构建的 `.next` / `dist`，而非每次启动重建**：`ui/.next/BUILD_ID` 存在就跳过 `next build`（秒级启动）；仅当产物缺失才回退完整构建。代价是**发版前必须在打包机上重新构建一次**，否则用户会拿到与源码不一致的旧界面——2026-12-15 首次打包即踩中（产物 12/11、源码 12/15）。
- **包里不带 `aitk_db.db`**：数据库由首次启动的 `prisma db push` 在根目录生成，避免把打包者的任务/数据集记录带给收件人。

## Considered Options

- **双环境 cu130 + cu126**（兼容老驱动）：包体翻倍至 ~11GB，构建与验证成本翻倍，收益仅覆盖"驱动低于 580"的人群——改为启动自检阻断。
- **zip 内嵌 `models/` 常用底模**：包体会到十几 GB 且模型版本随上游变动，与"只发训练器"的诉求冲突。
- **改为 Docker 镜像分发**：能彻底消除路径问题，但目标用户是 Windows + 本地 NVIDIA 显卡的个人机器，WSL/Docker 的 GPU 透传反而是新的失败点。
