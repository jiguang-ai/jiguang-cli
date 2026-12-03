# Jiguang CLI Skill

极光 CLI 的工具管理 Skill，用于安装、登录授权、升级、产品包和 Skill 管理，以及本地安装故障排查。

[文档中心](https://jiguang-ai.github.io/) · [极光开发者文档](https://docs.jiguang.cn/jpush) · [极光官方开源入口](https://github.com/jpush) · [Jiguang Skill](https://github.com/jiguang-ai/jiguang-skill)

## 安装与使用

需要 Node.js **20.19.0+** 与 npm，支持 macOS、Windows、Linux。

```sh
npm install --global @jiguang_organization/cli @jiguang_organization/product-jpush --registry=https://registry.npmjs.org/
jiguang-cli --version
jiguang-cli skills list --json
jiguang-cli doctor --json
```

全局安装会准备 `jiguang-cli` 与 `jiguang-skill`，并连接已存在的受支持 Agent 目录。正常安装后重新加载 Agent；缺失时按官方安装说明补齐，不重复覆盖其它来源的同名 Skill。

使用示例：“检查极光 CLI 是否安装正常”“帮我完成极光网页登录授权”“先查看升级计划，等我确认后再安装”。业务查询、SDK 集成与单设备验证推送使用 [Jiguang Skill](https://github.com/jiguang-ai/jiguang-skill)。

[快速开始](https://jiguang-ai.github.io/guide/getting-started) · [安装说明](reference/installation.md) · [命令速查](reference/command-map.md)

## 文件与发布来源

本仓库根目录的 `SKILL.md` 与 `reference/` 原样来自官方 npm 已发布包 **`@jiguang_organization/cli@0.1.2-beta.2`** 中的 `skills/jiguang-cli/`，保留内容、版本和内部相对路径，不上传 CLI 或 JPush 产品实现源码。根 README 单独维护介绍与导航。

`0.1.2-beta.2` 是已发布的预发布版本，不表示稳定正式版。运行时与配套 JPush 产品包按同一版本安装，版本记录和下载以 [CLI 官方 npm 包](https://www.npmjs.com/package/@jiguang_organization/cli)及 [JPush 产品包](https://www.npmjs.com/package/@jiguang_organization/product-jpush)为准。

Skill 文件存在不代表 CLI 运行时或账号权限已就绪。登录在普通浏览器中明确批准，密码、Cookie 和 token 不进入聊天。软件使用条款以官方安装包内 `LICENSE.md` 为准；公开介绍和分发不等于授予产品源码开源许可。
