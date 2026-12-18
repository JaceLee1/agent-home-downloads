# Agent Home · Mac 免登录安装

当前试用版本 **v1.0.0-beta.2**。将[这个固定入口](https://raw.githubusercontent.com/JaceLee1/agent-home-downloads/main/INSTALL.md)和「请按此页在本机安装并验收 Agent Home」发给 Codex 即可。固定入口随试用版本更新，本次下载固定到上述版本。无需 GitHub 账号、连接器或 GitHub CLI。

**个人免费，允许正常办公和收费交付自己的成果。未经书面授权，禁止将 Agent Home 本身商业化。** 安装前请阅读[使用许可](https://github.com/JaceLee1/agent-home-downloads/blob/v1.0.0-beta.2/LICENSE.md)和[风险提示与免责声明](https://github.com/JaceLee1/agent-home-downloads/blob/v1.0.0-beta.2/DISCLAIMER.md)。请先备份重要数据并确认能恢复。本人只在 macOS 系统窗口输入密码。

Beta 2 更新分发说明与条款。安装程序及卷内标记沿用 Beta 1，已安装的工作卷无需重装。

## 给执行安装的 Codex

只有用户明确要求安装时才执行。使用 Mac 本机工具。仅处理本次临时文件夹与经本人确认的新建空白加密宗卷。不要访问其他项目、修改全局设置或收集口令。如果用户只要求演练，完成第 2 步后停止。

### 1. 匿名下载与校验

使用系统工具在工作卷外创建一个独立临时目录。按下列命令下载[本版安装包](https://raw.githubusercontent.com/JaceLee1/agent-home-downloads/v1.0.0-beta.2/Agent-Home-Mac-1.0.0-beta.2-public.zip)，比较预期 SHA-256 后才解压。下载不需要凭据，请勿请求登录、发送身份令牌或将网络响应直接交给 shell 执行。

```sh
set -eu
umask 077
work=$(/usr/bin/mktemp -d /private/tmp/agent-home-kit.XXXXXXXX)
cd "$work"
file='Agent-Home-Mac-1.0.0-beta.2-public.zip'
expected='d04c162a60570ee342da552d76e0c8dff959a8898695fdfb34bade98f0df595f'
/usr/bin/curl -q --proto '=https' --proto-redir '=https' -fsSL --connect-timeout 15 --max-time 90 --retry 2 'https://raw.githubusercontent.com/JaceLee1/agent-home-downloads/v1.0.0-beta.2/Agent-Home-Mac-1.0.0-beta.2-public.zip' -o "$file"
printf '%s  %s\n' "$expected" "$file" | /usr/bin/shasum -a 256 -c -
/usr/bin/ditto -x -k "$file" "$work"
cd "$work/Agent-Home-Mac-1.0.0-beta.2"
pwd -P
```

若下载域名不可达，可以改用同一版本的 [GitHub Release 附件](https://github.com/JaceLee1/agent-home-downloads/releases/download/v1.0.0-beta.2/Agent-Home-Mac-1.0.0-beta.2-public.zip)。必须使用相同的预期摘要。发生校验不符时停止，勿更改摘要或继续执行。网络受限时按宿主提示申请本次所需的访问权限。

### 2. 检查与演练

在上一步输出的目录中工作。核对解压结果只含 `README.md`、`LICENSE.md`、`DISCLAIMER.md`、`SHA256SUMS`、`setup.zsh` 和 `templates/` 内的 `rules.txt`、`home.txt`、`user.txt`，没有链接。清单应只覆盖脚本和这三个模板。先检查文件内容和脚本行为，再逐条执行，错误时停止。

```sh
set -eu
/usr/bin/shasum -a 256 -c SHA256SUMS
/bin/zsh -fn setup.zsh
/bin/zsh -f setup.zsh demo
/bin/zsh -f setup.zsh doctor
```

演练会实际创建 14 个目录、三个模板文件和一个安装标记，复核重复运行没有覆盖，再移除演练样本。`doctor` 是针对内置启动容器和目标挂载点的只读预检。

### 3. 本人在系统窗口设密

请继续按照包内 `README.md` 的第 2 至 4 节完成以下工作。保持安装目录在卷外。

- 仅在 `NEED_VOLUME` 时指导本人在磁盘工具选择内置启动盘现有 APFS 宗卷，点「添加宗卷」，创建 `Agent Home`，格式选 `APFS（加密）`。大小选项留空，密码只由本人在系统窗口输入并妥善保管。不得抹盘、分区或建普通目录替代挂载点。
- 如果首次预检已有 `LOCKED` 或 `MOUNTED`，先核对来源。未经本人确认、不是本次空白新卷或身份不明时禁止安装。已安装的工作卷仅按授权只读核对，保留所有已有内容。
- 本人完成建卷后重跑 `doctor`。确认 `/Volumes/Agent Home` 的目标身份，固定本次核实的 UUID。以下命令中的 `UUID` 只能换成这个值。

### 4. 自动配置与验收

1. 在安装目录依次执行 `/bin/zsh -f setup.zsh install UUID` 和 `/bin/zsh -f setup.zsh verify UUID`。回读工作卷的 `HOME.md`，确认目录链接可达。不安装额外程序，不自动处理冲突。
2. 请本人关闭使用该卷的窗口，卸载新卷。运行 `/bin/zsh -f setup.zsh locked UUID` 验证。确认锁定后再请本人装载和解锁，重跑 `doctor` 和 `verify UUID`，确认卷身份与内容一致。不要强制卸载。
3. 引导本人用 Codex 打开卷根，在新聊天按包内的提问核实工作约定和项目位置。当前聊天不能代替独立会话。
4. 分别报告下载校验、演练、目标身份、目录与文件读回、复解锁、新聊天的结果，未执行的项目标为待验。不得把临时演练当成正式装机成功。不要对外发送用户资料、卷标识或登录信息。
