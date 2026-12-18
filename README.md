# Agent Home for Mac

给个人 Mac 准备一个单独加密的工作卷。安装后直接使用项目、收集、领域、个人、资料和归档目录，卷根的 `HOME.md` 会告诉你每类文件放在哪里。

**V1.0 试用版 · 免 GitHub 登录**　只需可操作本机文件的 Codex、内置 APFS 启动盘及 macOS 自带工具。无需 Git、开发工具或第三方安装器。适用于新的空白工作卷。

## 复制给本机 Codex

```text
请按下面的公开安装说明，在这台 Mac 上下载、校验并安装 Agent Home，自动配置目录和导航，完成验收。需要本人设密、解锁或授权时再提示我。
https://raw.githubusercontent.com/JaceLee1/agent-home-downloads/main/INSTALL.md
```

[阅读安装步骤](INSTALL.md) · [直接下载试用包](https://raw.githubusercontent.com/JaceLee1/agent-home-downloads/v1.0.0-beta.1/Agent-Home-Mac-1.0.0-beta.1-public.zip) · [查看校验清单](SHA256SUMS)

## 你需要做什么

1. 等 Codex 完成临时演练和磁盘检查。
2. 如果确实需要新卷，在「磁盘工具」中选择内置启动盘已有的 APFS 宗卷，点「添加宗卷」，名称为 `Agent Home`，格式选 `APFS（加密）`。本人在系统窗口设密。不要点「抹掉」或「分区」。
3. 告诉 Codex 新卷已建好。它会配置目录并回读文件。按提示卸载和解锁，再从卷根打开一条新聊天做最后核验。

**已有同名卷或文件时，请先确认来源。** 此版本不会自动升级旧卷。请自行保管密码，不要发送密码、设备码或令牌。工作卷和系统卷共享同一块物理盘，请另做独立备份。

## 手动下载

用上面的试用包链接下载，核对 SHA-256 后完整解压。用 Codex 打开含 `setup.zsh` 的文件夹，按包内 `README.md` 开始。只需下载带版本号的试用包。

`5fc830ef9e2ad4a3d7de4ed7f135ff10af0dc6afc59e5146d5e4fc07edec0d85`
