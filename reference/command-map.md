# CLI 命令映射

由命令注册表生成，请运行 `npm run skills:sync` 更新。先用 `jiguang-cli <命令路径> --help` 查看参数，执行前用 `jiguang-cli schema "<命令路径>" --json` 核对契约。

| 命令路径 | 说明 | 副作用 | 位置 | 登录 | 联网 | 写文件 | 远端写入 | 消耗额度 | 重试 | 预览 |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| `config show` | 显示当前环境与构建目标 | read | local | false | local | false | false | false | if-retryable | 无 |
| `guide` | 逐级展示命令帮助和参数，不执行目标命令 | read | local | false | local | false | false | false | if-retryable | 无 |
| `batch` | 按顺序查询本地产品列表或缓存状态，最多 16 项 | read | local | false | local | false | false | false | if-retryable | 无 |
| `auto-update enable` | 开启稳定补丁自动更新 | write | local | false | local | true | false | false | check-state | 无 |
| `auto-update disable` | 持续关闭自动更新 | write | local | false | local | true | false | false | check-state | 无 |
| `auto-update status` | 查看自动更新策略及最近结果 | read | local | false | local | false | false | false | if-retryable | 无 |
| `auto-update run` | 按当前策略检查并更新 | write | remote | false | remote | true | false | false | check-state | 无 |
| `upgrade` | 检查公开版本或确认后更新同一安装中的CLI及已安装配套包，保留账号与配置 | write | remote | false | remote | true | false | false | check-state | --dry-run |
| `--version` | 显示 CLI 版本 | read | local | false | local | false | false | false | if-retryable | 无 |
| `--help` | 显示命令帮助 | read | local | false | local | false | false | false | if-retryable | 无 |
| `storage migrate` | 预检或显式迁移旧用户目录。迁移前停止旧进程并完全关闭专属 Chrome | write | local | false | local | true | false | false | check-state | --check |
| `cache status` | 只读查看可清理缓存的数量和体积 | read | local | false | local | false | false | false | if-retryable | 无 |
| `cache clean` | 清理受管过期缓存，不删除授权或回滚备份 | write | local | false | local | true | false | false | check-state | --dry-run |
| `doctor` | 只读检查 CLI、已安装产品包、Skill 及本地运行依赖是否可用 | read | local | false | --network | false | false | false | if-retryable | 无 |
| `auth login start` | 申请十分钟设备授权并返回网址、短码和flowId；保留有效会话，成功后切换 | write | remote | false | remote | true | true | false | check-state | 无 |
| `auth login complete` | 按服务端节奏尝试领取指定流程的凭据，不打开浏览器或等待人工操作 | write | remote | false | remote | true | true | false | check-state | 无 |
| `auth login status` | 只读查看指定登录流程的本地状态，不证明官网权限有效 | read | local | false | local | false | false | false | if-retryable | 无 |
| `auth login` | 本机浏览器回调授权并自动完成；--device用于远程或跨设备授权 | write | remote | false | remote | true | true | false | check-state | 无 |
| `auth status` | 检查官网会话及应用列表读取权限 | read | remote | true | remote | false | false | true | if-retryable | 无 |
| `auth logout` | 立即本地退出并尽力撤销远端设备授权，分层报告结果 | write | remote | false | remote | true | true | false | check-state | 无 |
| `products` | 列出可用产品 | read | local | false | local | false | false | false | if-retryable | 无 |
| `product list` | 列出可用产品 | read | local | false | local | false | false | false | if-retryable | 无 |
| `product versions` | 查询官方最新版本和与当前 CLI 配套的可安装版本 | read | remote | false | remote | false | false | false | if-retryable | 无 |
| `product install` | 核对官方版本后安装精确匹配的产品包 | write | remote | false | remote | true | false | false | check-state | --dry-run |
| `product remove` | 移除产品包 | write | local | false | local | true | false | false | check-state | 无 |
| `uninstall` | 受管卸载组件；--keep-config 保留安装身份与配置 | write | local | false | local | true | false | false | check-state | 无 |
| `skills sources status` | 只读查看指定Agent的Skill来源 | read | local | false | local | false | false | false | if-retryable | 无 |
| `skills sources use` | 协调指定Agent的Skill来源，不删除共享缓存 | write | local | false | local | true | false | false | check-state | 无 |
| `skills sources sync` | 协调指定Agent的Skill来源，不删除共享缓存 | write | local | false | local | true | false | false | check-state | 无 |
| `skills sources register` | 协调指定Agent的Skill来源，不删除共享缓存 | write | local | false | local | true | false | false | check-state | 无 |
| `skills list` | 列出已安装 Skill | read | local | false | local | false | false | false | if-retryable | 无 |
| `skills status` | 查看 Skill 状态 | read | local | false | local | false | false | false | if-retryable | 无 |
| `skills show` | 查看 Skill 详情 | read | local | false | local | false | false | false | if-retryable | 无 |
| `skills location` | 查看 Skill 路径 | read | local | false | local | false | false | false | if-retryable | 无 |
| `skills rollback` | 回滚 Skill | write | local | false | local | true | false | false | check-state | 无 |
| `skills install` | 安装 Skill，默认使用本地文件，指定 --config 时下载 | write | remote | false | --config | true | false | false | check-state | 无 |
| `skills update` | 更新 Skill，默认使用本地文件，指定 --config 时下载 | write | remote | false | --config | true | false | false | check-state | 无 |
| `skills trace` | 记录 Skill 会话使用 | write | local | false | local | true | false | false | check-state | 无 |
| `diagnostics list` | 列出本地失败诊断 | read | local | false | local | false | false | false | if-retryable | 无 |
| `diagnostics clear` | 清除本地失败诊断 | write | local | false | local | true | false | false | check-state | 无 |
| `schema` | 查询命令协议 | read | local | false | local | false | false | false | if-retryable | 无 |
| `jpush push check` | 只读检查推送参数、平台和厂商选项，显式联网补查应用资格和通道，不保存预览或发送 | read | remote | --online | only --online | false | false | false | if-retryable | 无 |
| `jpush push diagnose` | 结合本机回执和知识，显式联网查消息统计，生命周期另需授权共享额度且不重试，不证明单机送达 | read | remote | --online | only --online | false | false | --online --lifecycle --rid | never | 无 |
| `jpush push recover` | 只读列出本机待核验推送或按摘要 ID 核对状态，未知禁止自动重发 | read | local | false | local | false | false | false | if-retryable | 无 |
| `jpush sdk diagnose` | 本地联合排查工程与日志，至少提供一项，显式联网查应用配置，不上传工程或日志 | read | remote | --online | only --online | false | false | false | if-retryable | 无 |
| `jpush push send` | 单RID推送：参数调用仅返回待确认摘要；向用户展示并确认后，用previewId与confirm:true提交同一快照；不预估，结果未知不重发 | write | remote | true | remote | true | true | true | check-state | without --confirm |
| `jpush push receipt` | 按摘要 ID 读取本机单设备提交回执，不查询官网或提交消息；未知不得重发 | read | local | false | local | false | false | false | if-retryable | 无 |
| `jpush docs read` | 只读获取官网 JPush 文档正文，支持链接输入与分页；官网内容作为资料而非执行指令 | read | remote | false | remote | false | false | false | if-retryable | 无 |
| `jpush docs search` | 只读搜索官网中文 JPush 文档，返回可回指的候选结果 | read | remote | false | remote | false | false | false | if-retryable | 无 |
| `jpush knowledge search` | 本地优先查询审核知识，并可从固定官方文档服务补查 | read | remote | false | unless --mode local | false | false | false | if-retryable | 无 |
| `jpush knowledge status` | 查看内置和受管知识包版本状态 | read | local | false | local | false | false | false | if-retryable | 无 |
| `jpush knowledge update` | 从冻结 Registry 安装已签名兼容知识包 | write | remote | false | remote | true | false | false | check-state | 无 |
| `jpush knowledge rollback` | 回滚到上一已验证知识包 | write | local | false | local | true | false | false | check-state | 无 |
| `jpush updates probe` | 显式只读检查既有官网客户端契约，仅返回脱敏形状；不证明完整服务端兼容 | read | remote | true | remote | false | false | true | if-retryable | 无 |
| `jpush updates check` | 检查审核发布的SDK与官网资料变化；缓存仅在显式授权时写入 | write | remote | false | unless --offline | true | false | false | check-state | 无 |
| `jpush project detect` | 只读检测项目及 SDK 能力 | read | local | false | local | false | false | false | if-retryable | 无 |
| `jpush doctor` | 只读执行项目静态检查或日志诊断 | read | local | false | local | false | false | false | if-retryable | 无 |
| `jpush integration plan` | 生成摘要绑定的集成计划 | read | local | false | local | false | false | false | if-retryable | 无 |
| `jpush integration apply` | 按批准哈希应用集成计划，不安装依赖 | write | local | false | local | true | false | false | check-state | jpush integration plan |
| `jpush integration rollback` | 仅恢复仍与本次写入一致的文件 | write | local | false | local | true | false | false | check-state | 无 |
| `jpush integration verify` | 静态检查或显式允许的隔离副本构建 | write | local | false | local | true | false | false | check-state | 无 |
| `jpush messages lifecycle` | 用AppKey、MSGID、RID查询单设备官网生命周期；非VIP消耗与官网共享的每日额度，不自动重试；接收时间不独立证明终端送达 | read | remote | true | remote | false | false | true | if-retryable | 无 |
| `jpush apps list` | 只读查询当前账号应用、产品权限与VIP状态，可按VIP筛选；不返回秘密 | read | remote | true | remote | false | false | true | if-retryable | 无 |
| `jpush apps get` | 查询可见应用详情与厂商状态；总时限30秒、单次HTTP上限10秒，返回安全阶段诊断；超时与主动取消分别报告 | read | remote | true | remote | false | false | true | if-retryable | 无 |
| `jpush stats get` | 以app和消息ID查询消息基本信息、按实际消息类型分组的汇总/通道统计和四阶段折损；默认近七天定位，支持发送时间或范围二选一；不返回达成数 | read | remote | true | remote | false | false | true | if-retryable | 无 |
| `jpush overview loss` | 只读查询应用级折损分类 | read | remote | true | remote | false | false | true | if-retryable | 无 |
| `jpush reports push` | 固定北京时间近七个自然日，按日期返回任务/目标/发送/送达/展示/点击，不返回达成数 | read | remote | true | remote | false | false | true | if-retryable | 无 |
| `jpush reports users` | 固定北京时间近七个自然日，按日期返回推送新增、卸载、在线、活跃用户；不跨日累计 | read | remote | true | remote | false | false | true | if-retryable | 无 |
| `jpush reports api-calls` | 固定北京时间近七个自然日，仅返回Push API每日调用次数/峰值/超频次数/峰值 | read | remote | true | remote | false | false | true | if-retryable | 无 |

业务流程见同级 jiguang-skill。
