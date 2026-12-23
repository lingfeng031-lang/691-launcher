# 691 轻 RP 登录器

开发者：灵枫

此仓库用于 691 Launcher Windows x64 云端构建。

## 源码目录

请将完整源码放入仓库根目录下的 `691-Admin/`，确保其中包含 `Build/Publish.cmd`、`Core/`、`Launcher/`、`Tests/`、`Tools/` 等项目目录。

## 云端构建

源码上传后，进入 GitHub Actions，运行 **691 Windows x64 Build** 工作流。成功后在运行记录的 Artifacts 下载 `691-Launcher-Windows-x64`。

> 当前仓库初始化阶段尚未包含完整项目源码，因此仅添加工作流不会产生可运行 EXE。请勿将生产密钥、Gate 私钥或玩家个人数据提交到仓库。
