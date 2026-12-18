# Codex Usage Dashboard

![Windows](https://img.shields.io/badge/Windows-10%20%7C%2011-0078D4)
![Node.js](https://img.shields.io/badge/Node.js-22%2B-43853d)
![License](https://img.shields.io/badge/License-MIT-525252)

**在 Windows 版 Codex Desktop 左侧菜单中增加「用量统计」，一个页面看清 Token 消耗、账号额度和项目活动。**

基于 [Codex Usage Monitor for Windows v3.4.0](https://github.com/JiaYang-BUAA/Codex-Desktop-Usage-Monitor-Windows/tree/v3.4.0) 二次开发，将用量统计集中到内嵌仪表盘和会话标签页，原监视器设置从统计页进入。使用 ChatGPT 订阅账户即可查看官方额度，无需额外 API Key。本项目是非官方项目。

![用量统计仪表盘（演示数据）](docs/images/usage-dashboard.png)

*截图使用演示数据，实际页面读取当前计算机上可用的 Codex 日志和账户用量。*

## 会话标签页

在任意本机会话顶部点击「对话」返回聊天，点击「上下文」查看该会话的详细用量。切换时保留当前会话，输入框不再显示旧用量条。

![对话标签及简洁输入框（演示环境）](docs/images/conversation-tabs.png)

「上下文」页面包含 Token 构成、模型请求、事件耗时、工具与命令调用、上下文窗口占用、可点击的时间线、上下文浏览器以及轮次明细。

![会话上下文统计（演示数据）](docs/images/session-context.png)

*以上两张图均使用虚构会话和用量数据。实际页面按所选会话读取本机日志。*

## 功能

| 模块 | 说明 |
|---|---|
| 用量总览 | 本地 Token、活跃会话、缓存命中率、工具调用、会话轮次、官方累计 Token |
| 日期范围 | 今天、近 7 天、近 30 天 |
| 统计图表 | 每日 Token 趋势、缓存/非缓存输入及输出构成、按小时活动热力图 |
| 订阅额度 | 5 小时与 7 天剩余额度、重置时间（取决于账户可用数据） |
| 排行 | 项目、模型、工具调用 |
| 会话明细 | 按项目或会话 ID 搜索，按 Token、时间、工具调用或轮次排序 |
| 当前会话 | 累计 Token、上一轮消耗、执行耗时、输出速度 |
| 会话上下文 | 会话标题旁的「对话 / 上下文」标签，逐请求/轮次时间线、输入缓存构成、工具与命令、上下文窗口和事件耗时 |
| 监视器设置 | 在用量统计页打开原有指标设置及可选额度恢复续跑功能，输入框不再显示用量条 |

<details>
<summary>上游监视条与 API 配置</summary>

原版监视条的演示界面如下。可在本会话查看当前会话累计 Token、上次回答消耗 Token、缓存命中率及自动压缩上下文次数，订阅面板提供近7天 Token 等指标。支持极简模式和倒计时可视化，默认 60 秒刷新。社区重置预测（Tibo / latestTiboActivity）由上游实现，供参考。

![原监视条](docs/images/monitor-collapsed.png)
![原展开面板](docs/images/monitor-expanded.png)
![极简模式](docs/images/monitor-minimal.png)

可选 API 账户配置支持账户余额、请求状态和累计 Token 基准，API Key 配置支持限额读取（依服务商能力而定）。

![API Key 配置](docs/images/configure-api-key.png)

详见[数据源说明](docs/data-sources.md)、[故障排查](docs/troubleshooting.md)及[安装与验证说明](AGENTS.md)。若安全软件阻止启动，请核对来源和拦截记录，切勿直接关闭杀毒软件。

</details>

## 1. 三步开始使用

### 系统要求

- Windows 10 / 11，已安装并登录 Codex Desktop。
- Node.js 22 或以上版本。
- 推荐 PowerShell 7。安装脚本支持检测 Microsoft Store 和非 Store 版 Codex。

### 从源码安装

在 PowerShell 中运行：

```powershell
git clone https://github.com/jhaoclass/Codex-Usage-Dashboard.git
cd Codex-Usage-Dashboard
pwsh -NoProfile -File .\install.ps1
```

也可以从 GitHub 页面选择 **Code → Download ZIP**，解压后在目录内执行最后一条命令。日常使用不需要安装 npm 开发依赖。

安装成功后，正常退出 Codex，再从桌面 **Codex Usage Monitor** 快捷方式启动。进入 Codex 后，点击左侧「插件」下方的「用量统计」。选择其他侧边栏项目、点击「返回聊天」或按 Esc 可关闭统计页。

程序默认安装到：

```text
%LOCALAPPDATA%\Programs\CodexUsageMonitor\3.4.0
```

本项目沿用上游监视器的启动方式和版本目录。已有同版本上游安装时，建议先备份该目录。本项目当前通过源码安装，尚未发布独立安装包；请保持上游自动更新关闭，以免上游发布包覆盖本仓库新增功能。

## 工作原理与数据说明

- 使用现有监视器的本机 CDP（Chrome DevTools Protocol）连接，在 Codex Desktop 的渲染界面挂载菜单和统计页，监听地址为本机回环地址。
- 通过本地会话日志（通常位于 `%USERPROFILE%\.codex\sessions` 和 `archived_sessions`）读取 Token 计数事件、模型、项目和工具调用等统计信息，无需上传聊天内容进行仪表盘统计。
- 日志聚合按日期筛选，后台约每 45 秒至下一次监视器刷新时重新计算。只读可用日志，历史日志已清理或无法读取时，统计可能不完整。官方账户数值与本机日志总量属于不同统计口径。
- 缓存命中率为缓存输入 / 全部输入，Token 构成分为缓存输入、非缓存输入及输出。订阅额度以官方账户读取结果为准，页面不会估算账单金额。
- 上游可选功能（社区重置预测、API Provider、更新检查）及数据来源详见 [数据源说明](docs/data-sources.md)。新增仪表盘本身使用本地日志和既有监视器数据。

## 开发与测试

```powershell
npm ci
node tests/dashboard.mjs
node tests/session-context.mjs
pwsh -NoProfile -File .\tests\run-tests.ps1
```

| 路径 | 职责 |
|---|---|
| `assets/usage-dashboard.js` | 左侧入口、日期筛选、图表和会话明细 |
| `assets/usage-context.js` | 会话顶部入口、上下文窗口、逐请求时间线与详细统计 |
| `scripts/session-context.mjs` | 指定会话日志的逐请求聚合、工具事件与耗时元数据 |
| `scripts/dashboard-stats.mjs` | 本地日志聚合及统计缓存 |
| `scripts/injector.mjs` | CDP 数据发布和页面加载 |
| `assets/usage-inject.js` | 原监视器生命周期与仪表盘集成 |
| `install.ps1` | 安装文件及桌面启动入口 |
| `tests/dashboard.mjs` | 日期过滤、聚合一致性、Token 构成及历史回退测试 |

已在实际 Windows Codex Desktop 会话中验证入口、页面显示和时间筛选。核心统计、CDP 心跳与渲染生命周期测试已通过；完整上游回归测试的启动器端口检测曾因本机端口限制未能通过。欢迎通过 [Issues](https://github.com/jhaoclass/Codex-Usage-Dashboard/issues) 提交可复现的问题和改进建议。

## 鸣谢与许可证

- 上游项目 [JiaYang-BUAA/Codex-Desktop-Usage-Monitor-Windows](https://github.com/JiaYang-BUAA/Codex-Desktop-Usage-Monitor-Windows) 提供监视器、数据采集、安装器与运行时注入基础。
- 更早的运行时注入思路及第三方来源见 [NOTICE.md](NOTICE.md)。

本项目遵循 [MIT License](LICENSE)，保留上游版权声明。本项目是非官方开源项目，与 OpenAI 无隶属、赞助或认可关系。
