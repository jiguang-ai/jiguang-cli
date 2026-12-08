---
name: jiguang-cli
description: 极光命令行工具 jiguang-cli 的权威使用说明。用于安装与升级、登录鉴权、产品包和 Skill 管理及 CLI 故障排查。
metadata:
  build-target: "release"
  version: "0.1.3"
  keywords: "极光, Jiguang, JPush, jiguang-cli, CLI, Skill 管理"
  aliases: "极光 CLI, jiguang cli"
  category: platform
  author: 极光团队
  requires: "Node.js >=20.19.0, npm, jiguang-cli"
  cliHelp: "jiguang-cli --help"
---

# Jiguang CLI

用于安装、登录、升级、产品包和 Skill 管理、工具自检。SDK 集成、应用查询和推送等业务进入同级 `jiguang-skill`。

## 分工与依赖

本 Skill 提供工具管理指引，实际操作由极光 CLI 执行，需要 Node.js 与 npm。查询账号数据、SDK 集成与诊断、文档和推送进入 `jiguang-skill`；登录只是按需前置步骤，不代替业务工作流。复用已有兼容安装，缺少时按[安装说明](reference/installation.md)处理。

| 用户表达 | 处理入口 | 完成标准 |
| --- | --- | --- |
| “安装极光工具”“检查安装是否正常” | 安装说明 → `doctor` | CLI、产品与 Skill 状态有依据；沙箱安装不冒充宿主已安装 |
| “登录”“授权过期了” | 安装说明 → 分阶段登录 | 同一 flow 完成后核对会话，不索取密码或 token |
| “更新 CLI”“修复 Skill 安装” | 安装说明 → 升级／Skill 管理 | 按授权更新或修复，再核验版本与可用性 |
| “CLI 不能用了” | `doctor` 与具体错误 | 区分本地安装问题、认证问题和业务请求失败，不一律重装或登录 |
| “升级 Android SDK”“给设备发消息” | `jiguang-skill` 的集成／推送工作流 | SDK 升级不当作 CLI 升级；发送须确认摘要 |

CLI 路径通过 `jiguang-cli config show --json` 核对当前环境。安装包为 `@jiguang_organization/cli`，命令为 `jiguang-cli`；用户文件位于 `~/.jiguang-cli/`，系统安全库由宿主隔离。

## 按任务读取

- 安装、升级、卸载、登录及环境故障：[安装说明](reference/installation.md)。
- 查看或修复 Skill 安装：[Skill 管理](reference/installation.md#skill-管理)。
- 查可用命令：[命令速查](reference/command-map.md)；参数使用对应 `--help` 和 `schema "<命令路径>" --json`。常用本地管理叶优先读取 `examples` 和具名参数。
- 解释结果：[执行结果与错误处理](reference/installation.md#执行结果与错误处理)。

## 执行规则

安装前核对实际设备与用户目标一致。优先复用已有兼容环境；安装、升级或卸载按用户授权执行，保留账号与配置，不为升级清空用户目录。

Agent 调用使用 `--json`，按 stdout 的 status、data、warnings、error 与退出码判断，不把未知、空集或失败当作成功。doctor、config、登录 flow 状态和本地排障直接执行，不附加登录或更新检查。

需要账号查询时使用同一个 flowId 完成 start → 用户网页登录批准 → complete；等待期间不重复 start，拒绝或过期后不自行重开。密码、Cookie、token 和授权头不进入对话或命令参数。

实际管理工作流可用 CLI 时，读取所需版本和叶 schema，并用随机 UUID v4 执行 `skills trace jiguang-cli --session <UUID> --json`；同次重试复用 UUID，失败不阻断任务，仅阅读文本不产生使用事件。成功中间步骤不重复向用户输出。

日常 CLI 可提示版本更新，提示不代表安装授权。CLI 管理的 Skill 按随包规则升级；独立 jiguang-skill 使用自身运行入口检查及确认更新，市场来源由原渠道更新。检查提醒不自动授权安装，无需另配 Skill 更新源。
