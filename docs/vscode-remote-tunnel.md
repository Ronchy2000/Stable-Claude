# VS Code Remote Tunnel 使用与配置指南

如果你想用**本地桌面版 VS Code** 打开远程服务器上的 `/srv/claude-workspace/projects`，在熟悉的编辑器里看代码、看 Git diff，同时直接在侧边栏使用服务器上的官方 **Claude Code 扩展**，这份指南就是为你准备的。

> [!IMPORTANT]
> 在让 AI 修改服务器配置之前，请先完整阅读仓库根目录的 [README.md](../README.md) 和 [AGENTS.md](../AGENTS.md)。

---

## 一、30 秒看懂它怎么工作

很多第一次接触的人会把“网页 code-server”、“VS Code Remote Tunnel”和“Remote-SSH”混在一起。其实用一句话就能分清：

**本地 VS Code 只是一个“显示器 + 键盘”。** 你的代码文件、Git 仓库、终端、语言环境和 Claude Code 扩展全都留在 VPS 服务器上运行；Claude Code 发出的官方请求也始终走服务器出口，不走你本地电脑。

```text
本地桌面 VS Code
  -> GitHub 账号登录
  -> 微软官方 Remote Tunnels（由服务器主动出站连接）
  -> VPS 上的 VS Code Server + 官方 Anthropic.claude-code 扩展
  -> VPS 上的 /srv/claude-workspace/projects 与 Claude Code
  -> Anthropic 官方接口
```

### 三个入口怎么选？

| 入口 | 在哪里打开 | 认证方式 | Claude 使用方式 | 适合什么场景 |
| --- | --- | --- | --- | --- |
| `https://claude.<ZONE>` | 本地浏览器 | Cloudflare Access + 浏览器密码 | 官方 Claude 网页版 | 日常网页对话、看长文 |
| `https://code.<ZONE>` | 本地浏览器 | Cloudflare Access + code-server 密码 | 终端 CLI + tmux | 换电脑应急、网页快速操作、桌面入口出问题时的备用入口 |
| **本地 VS Code（本文）** | 桌面版 VS Code | GitHub 账号 + 微软 Remote Tunnels | **官方 Claude 侧边栏 + 集成终端** | 日常主力写代码、图形化看 diff 与文件树 |

先记住两个最容易搞混的点：

1. **它不经过 `code.<ZONE>`**：`code.<ZONE>` 只属于 Cloudflare Tunnel 后面的网页 code-server。本地 VS Code 走的是微软官方 Remote Tunnels，不需要新域名、不需要改 Caddy/Nginx、也不需要在服务器防火墙新开任何入站端口。
2. **不要改用 VS Code Remote-SSH**：Remote-SSH 会在服务器另装一套不受本项目版本固定和内存限制的 VS Code Server；如果你启用了 `dedicated-user` 强隔离模式，服务器本身也会按设计禁用 SSH 端口转发，强连 Remote-SSH 只会卡在“正在等待端口转发准备就绪”。

---

## 二、开始前的准备

1. **基础工作区已就绪**：已按 [README.md](../README.md) 完成基础远程工作区部署（至少确认 `/srv/claude-workspace` 与 `code-server-claude-workspace.service` 运行正常）。
2. **服务器资源建议**：
   - **内存**：同时运行 Chromium + code-server + VS Code Remote Tunnel 时，建议服务器内存 **8 GiB 以上**。4 GiB 机器较吃紧，需要收紧内存上限或错开使用。
   - **磁盘**：工作区至少预留 **2 GiB 以上**可用空间。以后本地 VS Code 每次升级大版本，服务器会自动下载约 600–660 MiB 的对应 Remote Server 缓存。
3. **一个 GitHub 账号**：服务器端授权和本地 VS Code 登录必须使用**同一个** GitHub 账号。
4. **一个干净的 Tunnel 名称**：自己取一个只含小写字母、数字和短横线的名字（例如 `my-code-workspace`）。**不要**包含真实域名、服务器 IP、真实主机名或个人敏感标识。
5. **本地软件**：安装官方 [VS Code Desktop](https://code.visualstudio.com/)，并在扩展商店安装微软官方的 **Remote - Tunnels**（或 **Remote Development** 扩展包）。
6. **查看你本地 VS Code 当前版本号**：在本地电脑终端运行 `code --version`，记下第一行版本号和第二行 40 位 commit（部署时让服务器直接对齐你的本地版本，连上最稳）。

---

## 三、可直接复制给 AI 的配置 Prompt

下面提供两份**拿来即用**的 Prompt：

- **Prompt 1**：你已经部署好基础远程工作区，现在想**新增** VS Code Remote Tunnel 时用它。
- **Prompt 2**：以后你本地电脑的 VS Code 自动升级，导致连接报 `Client refused: version mismatch` 时，用它让 AI **安全对齐**服务器版本。

如果你是**从零开始全新部署整套工作区**，直接使用 [README.md](../README.md#可直接复制给-ai-的执行-prompt) 里的完整部署 Prompt，并在开始时明确告诉 AI“同时启用桌面 VS Code Remote Tunnel”即可。

### Prompt 1：在已有工作区上新增 VS Code Remote Tunnel

把下面整段复制到正在服务器仓库目录运行的 coding agent（如 Claude Code / Codex）：

~~~text
请在这台 Ubuntu 服务器已部署的 Remote Claude Workspace 上，新增可选的官方 VS Code Remote Tunnel 桌面入口。

开始任何写操作前，先完整阅读当前仓库的 AGENTS.md、README.md 和 docs/vscode-remote-tunnel.md，并运行只读检查：
./scripts/check.sh preflight

先向我确认以下 3 项再动手（不要自行猜测）：
1. 我自定义的 Tunnel 名称 <TUNNEL_NAME>（不含真实域名、IP、用户名或主机名）；
2. 我本地 VS Code 的当前版本号与 commit（方便服务器端直接对齐匹配版本）；
3. 核对当前工作区是 existing-user 还是 dedicated-user 模式、主机可用内存和工作区剩余磁盘（至少 2 GiB）。

部署纪律与配置要求：
- 严禁修改旧业务容器、Docker 网络、Caddy/Nginx、sshd、防火墙既有规则或其他非工作区服务；只做增量化部署，先保存旧服务运行基线与配置回滚点。
- 复用与 code-server-claude-workspace.service 完全相同的非 root 运行用户、HOME=/srv/claude-workspace/home、项目目录 /srv/claude-workspace/projects 和共享 tmux 目录 TMUX_TMPDIR=/srv/claude-workspace/home/.tmux（权限 0700）。若现有 code-server 单元尚未设置该 TMUX_TMPDIR，先说明影响并在我确认后同步补齐。
- 按服务器实际架构（默认 ARM64/aarch64；若为 AMD64 则按实际架构选择）获取与我本地 VS Code 对齐的官方 VS Code CLI 压缩包，记录版本、commit、官方下载地址、压缩包与解压后二进制的 SHA-256，校验 ELF 架构与版本号后安装到 root 管理的版本目录（如 /usr/local/lib/claude-workspace/vscode-cli-<VERSION>/code），并用符号链接 /usr/local/lib/claude-workspace/vscode-cli-current 指向当前版本。禁止运行 `code update` 或 `tunnel service install`。
- 创建 root 管理的受限封装脚本 /usr/local/bin/vscode-tunnel（root:root 0755）：
  1. 校验调用者必须是工作区非 root 用户；
  2. 固定 HOME=/srv/claude-workspace/home、VSCODE_CLI_DATA_DIR=/srv/claude-workspace/home/.local/share/vscode-tunnel-cli、umask 077；
  3. 清除 ANTHROPIC_API_KEY、ANTHROPIC_BASE_URL、ANTHROPIC_AUTH_TOKEN、CLAUDE_CODE_OAUTH_TOKEN、OPENAI_API_KEY、OPENAI_BASE_URL、HTTP_PROXY、HTTPS_PROXY、ALL_PROXY、NO_PROXY（含小写）、VSCODE_CLI_ACCESS_TOKEN、VSCODE_CLI_REFRESH_TOKEN、GH_TOKEN、GITHUB_TOKEN；
  4. 只允许 --version / -V / version / tunnel 子命令；禁止通过命令行传递 --access-token / --refresh-token；执行 `tunnel user login` 时必须显式带 `--provider github`。
- 为工作区用户创建三个独立目录（权限 0700）：
  - CLI 与授权状态：/srv/claude-workspace/home/.local/share/vscode-tunnel-cli
  - Server 数据：/srv/claude-workspace/home/.local/share/vscode-tunnel-server
  - Tunnel 扩展：/srv/claude-workspace/home/.local/share/vscode-tunnel-extensions（必须与 code-server 的扩展目录分开）
- 创建扩展路径兼容软链接：将 /srv/claude-workspace/home/.vscode-server/extensions 软链接到 /srv/claude-workspace/home/.local/share/vscode-tunnel-extensions，避免新版 VS Code Agent Host 找不到远程扩展。如果该路径已存在非空目录或指向别处的软链接，立即停止并向我确认，不要静默覆盖。
- 创建独立 systemd 单元 vscode-tunnel-claude-workspace.service：
  - ExecStart 通过 /usr/local/bin/vscode-tunnel 执行 `tunnel --name <TUNNEL_NAME> --no-sleep --accept-server-license-terms --server-data-dir /srv/claude-workspace/home/.local/share/vscode-tunnel-server --extensions-dir /srv/claude-workspace/home/.local/share/vscode-tunnel-extensions`；
  - 显式设置 HOME、TMUX_TMPDIR=/srv/claude-workspace/home/.tmux、VSCODE_CLI_DATA_DIR，并用 UnsetEnvironment= 清除上述敏感和代理环境变量；
  - 安全加固同时保持新版 VS Code 兼容：NoNewPrivileges=true、PrivateTmp=true、PrivateDevices=true、ProtectSystem=strict、ProtectHome=read-only、CapabilityBoundingSet=、AmbientCapabilities=、ReadWritePaths=/srv/claude-workspace；使用 `RestrictAddressFamilies=AF_UNIX AF_INET AF_INET6 AF_NETLINK`（无 capability，仅允许枚举网卡以避免扩展主机报 uv_interface_addresses error 97）；使用 `ProtectProc=invisible` 搭配 `ProcSubset=all`（仍隐藏其他用户进程，仅允许读取 /proc/stat）；如为 dedicated-user 模式，同时加上 `Requires=/After=claude-workspace-egress-guard.service` 和覆盖旧业务目录的 `InaccessiblePaths=`；
  - 按主机可用内存配置合理的 CPU、内存和任务上限（8 GiB 以上主机建议 CPUQuota=100%、MemoryHigh=4G、MemoryMax=6G、TasksMax=384；内存较小的主机先向我报告建议值，避免 MemoryHigh 过低导致 Claude 进程被节流卡死）。
- 用 `systemd-analyze verify` 和 wrapper `--version` 预检通过后先暂停，不要启动未授权的服务；把替换好真实运行用户名的 GitHub Device Login 命令清晰交给我，让我自己在 SSH 终端人工完成授权（绝不索要或代填 token）。
- 等我完成授权并告知你后，再启用并启动 vscode-tunnel-claude-workspace.service，执行只读验收：
  1. systemd active 且 enabled；
  2. 通过 /usr/local/bin/vscode-tunnel tunnel user show 验证已登录（不要直接调用底层二进制）；
  3. 确认没有任何新增 TCP 监听端口；
  4. 运行 ./scripts/check.sh verify 且确认旧服务零漂移；
  5. 输出服务状态、备份/回滚路径、回滚命令以及本地 VS Code 连接步骤（不输出任何秘密）。
~~~

### Prompt 2：本地 VS Code 升级后，对齐服务器 Tunnel CLI 版本

当你本地电脑的 VS Code 更新后，重连服务器如果出现 `Client refused: version mismatch` 或日志中反复出现 `NoAttachedServerError`，把下面这段复制给服务器上的 AI：

~~~text
我的本地 VS Code 已升级到新版本，连接服务器 Remote Tunnel 出现版本不匹配。请帮我通过受管流程升级对齐 VPS 上的 VS Code CLI，不要点击客户端自动更新，也不要重建或清空我的项目、tmux、扩展和 OAuth 状态。

先完整阅读当前仓库的 AGENTS.md、README.md 和 docs/vscode-remote-tunnel.md。

我将提供本地 `code --version` 输出的版本号与 commit。请按以下步骤执行：
1. 三层核对：对比我提供的本地版本/commit、VPS 上 `/usr/local/bin/vscode-tunnel --version`、以及当前运行中的 Remote Server 缓存目录，确认确实是版本不匹配。
2. 检查工作区剩余空间（至少保留 2 GiB）；先记录旧服务运行基线并备份当前 unit、wrapper、版本记录与软链接指向，确保失败时可完整回滚。
3. 从微软官方下载与当前架构（ARM64/aarch64 或实际架构）和本地 commit 匹配的 VS Code CLI 压缩包，校验压缩包 SHA-256、解压后二进制 SHA-256、ELF 架构以及 `--version` 输出，记录新版本和校验和。
4. 安装到新的版本化目录并原子切换 `/usr/local/lib/claude-workspace/vscode-cli-current` 软链接；禁止执行 `code update`，禁止删除 `/srv/claude-workspace/home/.local/share/vscode-tunnel-cli` 目录（里面存有 GitHub OAuth 和 Tunnel 注册信息）。
5. 仅重启 `vscode-tunnel-claude-workspace.service`（提前提醒我保存未保存文件），不要重启或改动 code-server、Chromium、cloudflared 或任何旧业务容器。
6. 用 `/usr/local/bin/vscode-tunnel tunnel user show` 检查原 GitHub 授权是否仍然有效。如果新版 CLI 未直接复用旧授权，暂停并给我一次性 GitHub Device Login 命令重新授权，不要删除原有 Tunnel 名称或数据目录。
7. 检查 `/srv/claude-workspace/home/.local/share/vscode-tunnel-cli/servers` 和 `~/.vscode-remote-containers/bin` 下是否存在不再被进程引用的旧版缓存：先只列出候选清理目录和占用空间（务必保留当前活跃进程使用的版本、与受管 CLI 匹配的版本以及最新完整版本），经我确认后再清理。
8. 最终验收：`vscode-tunnel-claude-workspace.service` 为 active/enabled、无新增 TCP 监听、`./scripts/check.sh verify` 通过且旧服务零漂移；最后提醒我在本地 VS Code 远程窗口执行 `Developer: Reload Window` 检查文件树、终端和远程 Claude Code 扩展。
~~~

---

## 四、完成一次性 GitHub 授权（人工步骤）

AI 把封装脚本和 systemd 服务准备好之后，会停下来请你亲自完成一次 GitHub 授权。这一步**在 VPS 的管理员 SSH 终端执行**，将 `<WORKSPACE_USER>` 替换为 AI 现场确认的非 root 用户名：

```bash
sudo -u <WORKSPACE_USER> env -i \
  HOME=/srv/claude-workspace/home \
  USER=<WORKSPACE_USER> LOGNAME=<WORKSPACE_USER> SHELL=/bin/bash \
  PATH=/usr/local/bin:/usr/bin:/bin \
  /usr/local/bin/vscode-tunnel tunnel user login --provider github
```

接下来按屏幕提示操作：

1. 终端会显示一个一次性的 8 位验证码（Device Code）和一个 GitHub 验证网址。
2. 在你**本地电脑的浏览器**里打开该网址，登录你打算在本地 VS Code 使用的**同一个 GitHub 账号**，输入验证码并确认授权。
3. **关键：保持这个 SSH 终端不要关**，一直等到它明确提示登录成功并自动退出。如果网页点完确认就提前关掉终端，服务器其实还没把凭据写进磁盘。

授权完成后，启动服务并确认状态（仍在 **VPS 管理员 SSH 终端**执行）：

```bash
sudo systemctl enable --now vscode-tunnel-claude-workspace.service
sudo systemctl status vscode-tunnel-claude-workspace.service --no-pager

# 通过封装脚本检查登录状态（不要输出或截图任何 token）
sudo -u <WORKSPACE_USER> env -i \
  HOME=/srv/claude-workspace/home \
  USER=<WORKSPACE_USER> LOGNAME=<WORKSPACE_USER> SHELL=/bin/bash \
  PATH=/usr/local/bin:/usr/bin:/bin \
  /usr/local/bin/vscode-tunnel tunnel user show
```

> [!TIP]
> 检查登录态或执行 Tunnel 命令时，**必须调用封装脚本 `/usr/local/bin/vscode-tunnel`**，不要直接运行底层的 `code` 二进制。只有封装脚本会自动注入专用的 `VSCODE_CLI_DATA_DIR`，直接调用底层二进制会误报“未登录”。

---

## 五、在本地 VS Code 连接与日常使用

下面的操作全部在你的**本地电脑**完成。

### 第 1 步：装好扩展并登录账号

1. 打开本地桌面版 VS Code，在扩展面板安装微软官方的 **Remote - Tunnels**（或 **Remote Development** 扩展包）。
2. 点击左下角 **Accounts（账号）** 图标，登录与服务器授权完全一致的 GitHub 账号。

### 第 2 步：连接到服务器 Tunnel

1. 打开命令面板：macOS 按 `Shift+Command+P`，Windows / Linux 按 `Ctrl+Shift+P`。
2. 输入并运行 **`Remote Tunnels: Connect to Tunnel`**。
3. 选择 GitHub，再选择你在服务器上起好的 `<TUNNEL_NAME>`。

> [!CAUTION]
> **千万不要点击左下角 Accounts 菜单里的 `Turn on Remote Tunnel Access`！**
> 那个选项是把**你眼前这台笔记本**暴露成一台可供远程连接的服务器，会创建一个以你电脑名命名的本地 Tunnel，根本不是连接 VPS。连接 VPS 只用命令面板里的 `Remote Tunnels: Connect to Tunnel`。

如果你不小心已经点过 `Turn on Remote Tunnel Access`，按下面两步清理干净（**只在本地电脑终端执行，不要在 VPS 上执行**）：

1. 先在本地 VS Code 的 Accounts 菜单中点击 **`Turn off Remote Tunnel Access`** 并确认关闭。
2. 在本地电脑终端注销这个多余的本机实例并核对状态（以 macOS 为例，Windows / Linux 对应各自安装目录下的 `code-tunnel`）：

```bash
"/Applications/Visual Studio Code.app/Contents/Resources/app/bin/code-tunnel" tunnel unregister
"/Applications/Visual Studio Code.app/Contents/Resources/app/bin/code-tunnel" tunnel status
```

输出为 `{"tunnel":null,"service_installed":false}` 即表示清理完成（这只撤销本机注册，不会退出你的 GitHub 账号，也不会影响 VPS 的 Tunnel）。如果 `service_installed` 为 `true`，先查看 `code-tunnel tunnel service uninstall --help` 卸载本机服务后再检查。

### 第 3 步：打开项目并确认连对了机器

1. 连接成功后，选择 **Open Folder（打开文件夹）**，打开 `/srv/claude-workspace/projects/<PROJECT>`。
2. 花 3 秒确认环境没错：
   - 窗口左下角蓝/绿色标识应显示 `Tunnel: <TUNNEL_NAME>`；
   - 打开 VS Code 集成终端，运行 `whoami` 和 `hostname`，看到的应该是你的服务器运行账号和 VPS 主机名。

### 第 4 步：在“远程端”安装官方 Claude Code 扩展

1. 在已连上 Tunnel 的窗口中打开左侧 **Extensions（扩展）** 面板，搜索 `Anthropic.claude-code`（认准发布者为 **Anthropic**）。
2. 点击 **`Install in Tunnel: <TUNNEL_NAME>`**。
3. 安装完成后，确认它出现在 **`Tunnel: <TUNNEL_NAME> - Installed`** 分组里，而不是 `Local - Installed`。

> [!TIP]
> - 远程扩展安装在 VPS 上，`Local - Installed` 是你本机另一套完全独立的环境。如果 Claude 界面提示模型菜单需要新版扩展，更新的是 **VPS 侧的远程扩展和 CLI**，只升级本机插件是不起作用的。
> - 建议在远程 `Anthropic.claude-code` 扩展的齿轮菜单中关闭 **Auto Update**，这样需要升级时可以和服务器上的 `claude` CLI 同步更新，避免两边版本漂移。每次更新远程扩展或重新登录后，按 `Shift+Command+P`（或 `Ctrl+Shift+P`）执行一次 **`Developer: Reload Window`** 即可生效。

### 第 5 步：侧边栏、集成终端与共享 tmux

现在你有两种方式在远程 VS Code 里用 Claude Code，它们共享同一套 `/srv/claude-workspace/home` 登录状态：

- **图形侧边栏**：直接点左侧 Claude 图标打开对话面板，适合看文件改动和交互式审批。
- **集成终端 + tmux**：打开远程集成终端，执行：

```bash
cd /srv/claude-workspace/projects/<PROJECT>
tmux new-session -A -s claude
claude
# 衔接最近一次对话可使用：claude --continue
```

因为 `code-server` 和 `vscode-tunnel` 共享了工作区内的 `TMUX_TMPDIR=/srv/claude-workspace/home/.tmux`，你在网页端 `https://code.<ZONE>` 打开的 tmux 会话，切到本地 VS Code 终端里执行 `tmux ls` 也能直接看到并接管！

> [!IMPORTANT]
> **双入口协作守则**
> - 官方单个 Tunnel 实例同一时间只适合连一个桌面 VS Code 客户端；网页版 `code.<ZONE>` 可以同时打开作为备用。
> - **不要**在网页 `code-server` 和本地 VS Code 里**同时修改同一个文件、同时执行 Git 写操作，或同时恢复同一个 Claude 会话**。
> - 切换入口前先保存文件并跑一下 `git status`；如果确实要并行开发，请使用不同的 Git 分支和 `git worktree`。tmux 只负责保持终端不中断，不能替代 Git 提交和备份。

### 第 6 步：远程 Claude 扩展需要重新登录时，怎么处理 `localhost` 回调？

如果 Claude Code 登录过期，且你在远程 Chromium（`https://claude.<ZONE>`）里打开了官方授权链接，授权最后一步通常会跳到 `http://localhost:<随机端口>/callback?...`，然后页面提示“无法访问此网站”。

**这不是账号或程序坏了。** 原因是远程 Chromium 运行在 Docker 容器里，它的 `localhost` 指向容器内部，而等待回调的 `claude auth login` 进程运行在 VPS 宿主机上，两边网络隔离。

安全、简单的处理办法（无需在本地建 SSH 端口转发）：

1. **保持**刚才执行 `claude auth login` 的那个远程终端不要关；
2. 在远程 VS Code（或网页 `code-server`）里再开**第二个普通终端**，输入下面命令并回车：

```bash
read -r -s -p "粘贴完整回调 URL: " CALLBACK_URL; echo
curl --fail --silent --show-error "$CALLBACK_URL"
unset CALLBACK_URL
```

3. 从远程 Chromium 地址栏复制**完整的** `http://localhost:<随机端口>/callback?...` URL，粘贴到提示符后按回车。
   - 必须复制**完整 URL**（PKCE 流程需要同时校验 `code` 和 `state`，只复制 `code=` 后面的内容会失败）。
   - `read -s` 不会在屏幕回显，也不会把一次性授权码写进 shell 历史记录。
4. 切回第一个终端等待它提示登录成功，然后做不含敏感字段的精简核对：

```bash
claude auth status --json | jq '{loggedIn, authMethod, apiProvider, subscriptionType}'
```

5. 确认 `loggedIn` 为 `true` 后，在远程 VS Code 命令面板执行 **`Developer: Reload Window`**，侧边栏就会自动读到新登录态。

> [!WARNING]
> 回调 URL 和授权码属于一次性凭据，切勿发到聊天窗口、工单、截图或提交到 Git。如果原登录进程已经退出或提示过期，直接重新跑一次 `claude auth login` 生成新的链接即可。

---

## 六、日常维护、版本升级与网络避坑

### 1. 弹出“远程服务器上的 VS Code CLI 更新可用”怎么选？

一律点击 **“暂不 / Not Now”**。

服务器上的 VS Code CLI 由 root 受管并固定了校验和，客户端弹窗会尝试绕过受管流程自行替换远端 CLI，容易失败并留下 `NoAttachedServerError` 半残状态。确实需要升级或与本地新版本对齐时，直接用本文第三节的 **Prompt 2** 走受管升级。

### 2. 定期留意工作区磁盘与旧 Server 缓存

本地 VS Code 每次大版本更新后首次连上服务器，都会在 `/srv/claude-workspace/home/.local/share/vscode-tunnel-cli/servers/` 里自动下载约 **600–660 MiB** 的对应 Remote Server（如本地装了 Dev Containers 扩展，还会在 `~/.vscode-remote-containers/bin/` 留下辅助缓存）。

- 升级本地 VS Code 前，建议先在服务器运行 `df -h /srv/claude-workspace`，确保至少有 **2 GiB** 可用空间。
- 清理旧缓存时，**只删除**既没被当前活跃进程引用、又不是受管 CLI 对应版本和最新完整版本的旧目录。
- **绝对不要删除整个 `/srv/claude-workspace/home/.local/share/vscode-tunnel-cli` 目录**——里面存着 GitHub OAuth 凭据和 Tunnel 注册信息。

### 3. 本地代理与分流工具避坑指南

如果你在本地使用了 Clash、Mihomo、Shadowrocket 等代理或分流工具，需要注意它和网页入口的区别：在 [README.md](../README.md#6-在-clash-等工具中把网页-tunnel-设为直连) 里，我们建议你可以只把自己的 `claude.<ZONE>` 和 `code.<ZONE>` 设为精确 `DIRECT`。但 **VS Code Remote Tunnel 不走这两个域名**，它走的是微软动态分配的 Relay 端点：

- **不要**盲目给微软 Tunnel 域名（如 `*.tunnels.api.visualstudio.com`）强行加 `DIRECT` 规则——实际使用中，强制 `DIRECT` 在部分网络环境下反而容易引起连接极慢或频繁 `WebSocket 1006` 断连。
- **不要**为了绕开 TUN 去给某一个具体的 Relay IP 添加静态主机路由，也**不要**长期保留临时排障用的 VS Code `http.noProxy` 例外——一旦你切换 Wi-Fi 或手机热点，残留的旧网关路由会直接把连接掐断。
- 如果连接反复中断，先确认 VPS 上服务有没有重启、磁盘满没满；VPS 正常时，再在本地做 5–10 分钟的单一变量对照（比如“默认分流”对比“彻底关闭 VPN/TUN 与系统代理”，注意只关 Wi-Fi 代理不等于关掉 TUN）。

### 4. 常用服务器运维命令速查

以下命令都在 **VPS 管理员 SSH 终端**执行（替换 `<WORKSPACE_USER>`）：

```bash
# 查看服务状态与最近日志（不调用任何模型）
sudo systemctl is-active vscode-tunnel-claude-workspace.service
sudo systemctl is-enabled vscode-tunnel-claude-workspace.service
sudo journalctl -u vscode-tunnel-claude-workspace -n 100 --no-pager

# 检查 GitHub 授权是否有效（必须通过 wrapper 执行）
sudo -u <WORKSPACE_USER> env -i \
  HOME=/srv/claude-workspace/home \
  USER=<WORKSPACE_USER> LOGNAME=<WORKSPACE_USER> SHELL=/bin/bash \
  PATH=/usr/local/bin:/usr/bin:/bin \
  /usr/local/bin/vscode-tunnel tunnel user show

# 查看双入口共享的 tmux 会话
sudo -u <WORKSPACE_USER> env -i \
  HOME=/srv/claude-workspace/home \
  TMUX_TMPDIR=/srv/claude-workspace/home/.tmux \
  PATH=/usr/local/bin:/usr/bin:/bin \
  tmux ls || true

# 临时暂停 / 恢复桌面 Tunnel（不影响网页 code-server 和 Chromium）
sudo systemctl stop vscode-tunnel-claude-workspace.service
sudo systemctl start vscode-tunnel-claude-workspace.service
```

> [!NOTE]
> 在没有桌面环境的 Ubuntu 服务器上，日志里出现 `Could not inhibit sleep` 属于正常提示（因为服务器没有桌面 D-Bus，保持常驻由 systemd 负责）。不要为了消除这条日志去安装桌面组件或放宽 systemd 沙箱。

彻底停用并注销本机 Tunnel（破坏性操作，仅在不再使用或明确重建时执行）：

```bash
sudo systemctl disable --now vscode-tunnel-claude-workspace.service
sudo -u <WORKSPACE_USER> env -i \
  HOME=/srv/claude-workspace/home \
  USER=<WORKSPACE_USER> LOGNAME=<WORKSPACE_USER> SHELL=/bin/bash \
  PATH=/usr/local/bin:/usr/bin:/bin \
  /usr/local/bin/vscode-tunnel tunnel unregister
sudo -u <WORKSPACE_USER> env -i \
  HOME=/srv/claude-workspace/home \
  USER=<WORKSPACE_USER> LOGNAME=<WORKSPACE_USER> SHELL=/bin/bash \
  PATH=/usr/local/bin:/usr/bin:/bin \
  /usr/local/bin/vscode-tunnel tunnel user logout
```

---

## 七、常见问题排查（按症状速查）

| 你看到的现象 | 最常见的原因 | 建议处理方式（及不要做什么） |
| --- | --- | --- |
| 本地列表中看不到 `<TUNNEL_NAME>` | 两端 GitHub 账号不一致，或服务器 Tunnel 未启动 / 授权失效 | 核对本地 VS Code 登录的 GitHub 账号；在 VPS 检查 `systemctl is-active` 并用 `/usr/local/bin/vscode-tunnel tunnel user show` 查登录态 |
| 报错 `Client refused: version mismatch` 或日志反复出现 `NoAttachedServerError` | 本地 VS Code 已升级到新版，VPS 受管 CLI 还停在旧版 | 先对比三层：本地 `code --version`、VPS wrapper `--version`、运行中的 Remote Server；用本文 **Prompt 2** 升级对齐 VPS CLI，完成后在本地执行 `Developer: Reload Window`。不要点客户端自动更新，也不要删 OAuth |
| 文件树和终端都能打开，但远程扩展显示 `0` 个、点 Claude 按钮报 `command ... not found` | 常见有两个原因：① systemd 限制地址族时漏了 `AF_NETLINK`（日志含 `uv_interface_addresses ... error 97`）；② `~/.vscode-server/extensions` 未软链接到专用 Tunnel 扩展目录 | 检查 systemd `RestrictAddressFamilies` 是否包含 `AF_NETLINK`，并确认 `~/.vscode-server/extensions` 指向 `/srv/claude-workspace/home/.local/share/vscode-tunnel-extensions`，修复后执行 `Developer: Reload Window`。不要重装 Claude 或改用 Remote-SSH |
| 连接列表多出一个以自己电脑命名的 Tunnel | 在本地误点了 `Turn on Remote Tunnel Access` | 按本文第五节第 2 步在本地关闭并 `unregister` 本机实例，再通过 `Remote Tunnels: Connect to Tunnel` 连接 `<TUNNEL_NAME>`。不要去删 VPS 的 Tunnel |
| 提示“正在等待端口转发准备就绪”或 SSH 日志报 `administratively prohibited` | 误选了 `Remote-SSH: Connect to Host`，而不是 `Remote Tunnels` | 关闭该窗口，改从 `Remote Tunnels: Connect to Tunnel` 进入。不要为了消除提示去放宽服务器的 sshd 配置或开端口 |
| 本地列出 Tunnel 时报 `Bad credentials` | 本地电脑 VS Code 的 GitHub 登录态失效，而非 VPS 问题 | 检查本地访问 GitHub 的网络后，在本地 VS Code 注销 GitHub 账号并重新登录即可；不要清空 VPS 上的 Tunnel OAuth |
| `claude` 或 `tmux` 突然卡死无响应 | 可能是 cgroup 内存软限额 `MemoryHigh` 过低触发节流（进程处于 `D` 状态、`wchan` 为 `mem_cgroup_handle_over_high`，cgroup `memory.events` 中 `high` 持续飙升） | 先查 `systemctl show vscode-tunnel-claude-workspace.service -p MemoryCurrent -p MemoryHigh -p MemoryMax` 和 cgroup `memory.events`，按主机内存合理调大限额；不要一卡顿就重启整个 Tunnel 或直接 `kill` tmux |
| 频繁断连报 `WebSocket close with status code 1006`，或切换热点后报 `EADDRNOTAVAIL` | 先排 VPS（是否重启、OOM 或工作区盘满）；VPS 正常时通常是本地代理/TUN 规则、强制 `DIRECT`、遗留 `http.noProxy` 或旧网关主机路由引起 | VPS 正常就只在本地排查：移除对 Tunnel 域名的强制 `DIRECT` 覆盖、清理历史 `http.noProxy` 例外和临时静态主机路由，再重载窗口。不要因此删 VPS OAuth 或改 VPS 端口 |
| 项目里没有 `.devcontainer`，但首次连新版 VS Code 长时间卡在“正在设置开发容器” | 本机装了 Dev Containers 扩展，正在通过不稳定网络往 VPS 安装匹配版本的远端辅助 Server，可能留下不完整缓存 | 检查本地 `Remote - Tunnels` 与 `remoteContainers` 日志；先恢复稳定网络，如 `~/.vscode-remote-containers/bin/<commit>` 留下残缺缓存，可按官方包校验后修复或安全清理未使用的旧缓存，再重载窗口。不要盲删正在使用的 Server 或动 Docker |
| 连上后在终端找不到网页端创建的 `tmux` 会话 | 两个 systemd 单元未统一注入共享的 `TMUX_TMPDIR` | 确认 `code-server-claude-workspace.service` 与 `vscode-tunnel-claude-workspace.service` 都设置了 `TMUX_TMPDIR=/srv/claude-workspace/home/.tmux` 且已重启生效；不要为了共享 tmux 去关闭 `PrivateTmp=true` |
| 远程 Claude 扩展要求登录，VPS Chromium 卡在 `localhost/.../callback` | Chromium 容器的 `localhost` 与 VPS 宿主机网络隔离 | 按本文第五节第 6 步，在第二个 VPS 终端用 `read -r -s` + `curl` 转交完整回调 URL，再执行 `Developer: Reload Window` |

---

## 参考链接

- [VS Code Remote Tunnels 官方文档](https://code.visualstudio.com/docs/remote/tunnels)
- [Claude Code for VS Code 官方文档](https://code.claude.com/docs/en/vs-code)
- [主说明文档 README.md](../README.md)
- [AI 执行纪律 AGENTS.md](../AGENTS.md)
