# 翱翔助手鸿蒙工程约定

项目目标、安卓对照基线、移植进度和改动记录见 [SPEC.md](SPEC.md)。

## ArkTS 开发与验证

1. 新增或修改 `.ets` 前，读取 DevEco 的 `hmos-arkui-develop-skill`。从当前工作区的 `.agents/skills/` 加载项目副本，或从本机 DevEco 已安装的技能加载，并查阅本次涉及的 API 签名和编码约束。
2. 改完先用 DevEco MCP 的 `check` 静态检查本次新增和修改的 `.ets`，传入相对于鸿蒙工程根目录的文件路径。如果需要启动 MCP，在工程根以 stdio 运行 `devecocli serve mcp`，并将 `PROJECT_PATH` 设为工程根的绝对路径。
3. 修复本次改动引入的错误后，在工程根运行 `devecocli build --product default --modules entry --build-mode debug`。分别记录静态检查和构建结果，以及未完成验证的具体原因。

## 提交与推送

1. 每次完成鸿蒙改动后，在 `SPEC.md` 更新对应进度和改动记录，写明改动范围、验证结果及遗留事项。
2. 提交范围限于本次改动涉及的鸿蒙源码、工程资源、构建配置和项目文档。暂存时逐项核对文件列表。
3. 按现有远程结构在 `main` 提交，工程文件位于仓库根目录。使用正常快进推送，将同一个提交推送到 GitHub `origin/main` 和 AtomGit `atomgit/main`，并核对两个远端的提交 SHA 一致。
