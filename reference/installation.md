# 安装、登录、升级与卸载

## 快速检查

先确认命令执行在用户指定的电脑或服务器。Agent 沙箱中的安装不能当成宿主电脑已安装。

```sh
jiguang-cli --version
```

- 未安装：检查环境要求，再按用户授权选择全局或项目本地安装。
- 已安装且需要更新：优先检查现有安装与升级计划；使用 npm 更新时沿用原安装方式，同时更新 CLI 和 JPush 产品包。
- 已安装且无需更新：直接验证安装。缺少产品或 Skill 时只补齐缺失项，不先重装全部组件。

## 环境要求

支持 macOS、Windows、Linux，需要 Node.js >=20.19.0 与 npm。

```sh
node --version
npm --version
```

Node.js 缺失或版本过低时，按授权从 [Node.js 官网](https://nodejs.org/)安装符合要求的版本，再重新打开终端。安装需能访问官方 npm 源，当前用户主目录需可写。需要账号的功能还要求系统安全凭据库可用，其实际读写权限在登录时验证。

## npm 全局安装

以下命令可用于首次安装或明确要求通过 npm 更新。CLI 包提供命令与 Skill 管理，JPush 产品包提供配套业务能力。

```sh
npm install --global @jiguang_organization/cli @jiguang_organization/product-jpush --registry=https://registry.npmjs.org/
```

未指定标签时使用官方 npm 默认发布标签；有明确官方交付标签或版本时，两个包统一使用该标签或同一版本，不根据源码版本猜选发布渠道。包或版本不存在时明确报错，不自动换源、降级或反复安装。可信本地交付包须来自同一批交付清单。保留正常安装脚本，不添加 `--ignore-scripts`。

终端找不到命令时，重新打开终端，检查 npm 全局命令目录是否已加入 PATH；用 `npm prefix --global` 查看安装位置，不擅自提权或覆盖系统目录。

## 沙箱／项目本地安装

没有全局目录写权限或用户要求本地安装时，选择专用目录，不修改业务项目的依赖或全局 PATH。 **项目本地安装只改变 npm 包的位置，不改变用户数据目录。** 两个 Skill 仍使用 `~/.jiguang-cli/skills/`，初始化和更新需要该目录的读写权限；连接 Agent 还需要对应 Skill 入口目录的访问权限。项目目录可写不代表用户目录可写。跨 Agent 更新时，macOS 用户、HOME、CLI 实际路径及会话允许范围需分别核对。以下创建目录与安装步骤只在用户授权的目标位置执行；已有安装时进入原目录，仅执行 npm 安装命令更新，不重复初始化。

```sh
mkdir jiguang-cli-local
cd jiguang-cli-local
npm init -y
npm install @jiguang_organization/cli @jiguang_organization/product-jpush --registry=https://registry.npmjs.org/
```

macOS／Linux 用本地入口：

```sh
./node_modules/.bin/jiguang-cli --version
```

Windows PowerShell／CMD：

```powershell
.\node_modules\.bin\jiguang-cli.cmd --version
```

下文命令均替换为该本地入口；从其它目录或 Agent 调用时使用安装目录中的绝对路径。全局与本地安装并存时，核对实际执行路径：macOS／Linux 使用 `command -v jiguang-cli`，Windows 使用 `where.exe jiguang-cli`。不要用全局短命令的版本输出证明本地安装已更新。

## 验证安装

```sh
jiguang-cli --version
jiguang-cli --help
jiguang-cli product list --json
jiguang-cli skills list --json
jiguang-cli doctor --json
```

CLI 应能输出版本与帮助；需要 JPush 的任务应确认产品列表中 JPush 为 `installed: true`、自检可加载；Skill 列表应包含 `jiguang-cli`、`jiguang-skill`。安装或更新后让 Agent 重新加载对应 Skill，不能把文件存在等同当前会话已加载新内容。

全局安装会准备两个内置 Skill，并连接已存在的受支持 Agent 目录。正常完成时不重复执行安装；本地安装、初始化失败或 Agent 目录后来新增时，按下方[Skill 管理](#skill-管理)检查并修复。产品缺失时补装产品，Skill 缺失时补装 Skill。自检失败报告具体环境或能力问题，不将部分成功当作全部完成，也不自动删除用户数据。

## 环境诊断

```sh
jiguang-cli doctor --json
```

这是工具安装与本地可用性检查，与 `jpush doctor` 的工程/日志诊断不同。检查 Node、已安装产品包、Skill、已有 Agent 链接及系统安全库原生模块。支持 macOS、Linux、Windows；未安装可选产品不影响自检通过。不检查 npm 信任、更新配置、登录状态或远程服务，不联网、不读取凭据、不启动浏览器、不自动修复。安装及升级命令自身的执行安全规则不变。

`data.result` 为 `passed` / `degraded` / `failed`，分别退出 0 / 3 / 2。安装完整且本地能力可加载返回 passed；异常时按检查项说明受影响能力和处理方法。安全库模块可加载报告 passed / SECURE_STORE_MODULE_AVAILABLE，实际读写权限在登录时验证，不因尚未登录而降级。自检通过不代表已登录或远程接口可用。

## 本机与跨设备登录

```sh
jiguang-cli auth login
# 普通浏览器自动填码、展示授权说明，用户明确确认后自动完成
jiguang-cli auth login --device
# 远程/容器：不监听本机端口或自动打开浏览器，复制完整网址到日常设备确认
```

本机与跨设备模式共用设备授权轮询，不监听本机端口、不依赖网页回调。本机模式尝试打开日常浏览器，--device仅显示授权网址和短码；已有有效网页登录可复用，必要时仍需登录/MFA。最终以原终端领取并保存授权的结果为准。日常查询按需续期，无需重复login。

## 分阶段设备授权（Agent 推荐）

```sh
jiguang-cli auth login start --json
# 向用户显示已自动填码的 data.url，保留手工短码 data.userCode 和 data.flowId
# 用户在普通浏览器或另一设备上登录、完成必要验证并确认读写授权
jiguang-cli auth login status --flow <flowId> --json
jiguang-cli auth login complete --flow <flowId> --json
jiguang-cli auth status --json
```

`start` 申请最长十分钟的设备流程，尝试打开普通浏览器，返回 `awaiting-login`、`flowId`、固定授权页含预填fragment的 `url`、可公开展示的短验证码 `userCode`、毫秒时间戳 `expiresAt/nextPollAt` 和 `browserOpened`。浏览器打不开时仍可手动打开网址或换设备批准。

等待期间保留同一flowId，不重复start；新的显式start仅替换尚未完成的旧流程，不撤销仍有效的登录会话。新流程批准并成功保存后才切换账号，随后尽力撤销旧授权；新流程取消、拒绝、过期或申请断网时原会话继续可用。显式auth logout会同时清理当前会话和待授权流程。`complete`按nextPollAt尝试一次领取；尚未批准时继续返回awaiting-login。过早调用不会额外轮询，slow_down会增加后续间隔。拒绝、过期或取消结束本次流程，不静默重新登录。

`auth login status --flow`只读本地进度，`completed`不证明远端权限仍有效。`auth status`实际查询一页应用验证权限；业务调用也会验证当前授权。分阶段设备流不留下后台监听；交互终端`auth login`与`--device`共用轮询，两者等待到批准、拒绝或十分钟到期。

过期返回`AUTH_LOGIN_FLOW_EXPIRED`；已完成、被替换或退出后的旧流程返回`AUTH_LOGIN_FLOW_INVALID`；用户拒绝返回`AUTH_ACCESS_DENIED`；恢复超窗返回`AUTH_RECOVERY_EXPIRED`。这些情况均需用户显式决定是否重新登录。

## 凭据与续期

凭据只存系统安全库，不接收密码、Cookie或Token参数。访问凭据最长2小时，刷新凭据最长30天；实际远端调用时，访问期限不足5分钟按需轮换，成功后重算30天，但不能超过批准授权后固定90天的总期限。实际访问和刷新期限均受总期限截断。没有后台续期心跳，本地命令和只读流程进度不续期；刷新凭据过期或总期限到达后需显式重新授权。

一次授权覆盖账号当前和未来有权应用，但凭据只能访问网关声明的21个官网业务接口；其它接口拒绝。单设备通知还须具备当前账号的通知、平台及iOS环境权限，不能通过复制凭据绕过服务端白名单和权限校验。GET只有明确的访问过期才刷新后最多重试一次；403不刷新，推送POST不自动重放。

领取/刷新结果不明时只能在60秒窗口内恢复同一操作，超窗停止并要求重新授权，不用新操作ID反复提交。

## 退出与撤销

`auth logout --json`先禁用本地代际并清理安全库，再尽力撤销对应远端家族。`credentialState:cleared`说明本机已清；`remoteRevocation:confirmed`说明持有有效定位材料且服务端已受理。断网或远端失败返回`logged-out-local`及`REMOTE_REVOCATION_UNCONFIRMED`，不能称远端已撤销，可到官网CLI设备管理补充撤销。清库失败单独报告，不能保留可用凭据等待重试。

服务端受理后立即停止刷新，访问最迟30秒失效。本机退出不清理普通浏览器Cookie；网页普通退出也不撤销独立CLI设备授权。


## 登录页面与终端输出

普通`auth login`成功显示人读文本；自动化始终加`--json`，其stdout仍为标准JSON，进度仅写stderr。interactive login可返回脱敏account与accountStatus，unavailable仅代表展示查询失败，不等同授权失败；expiresAt与refreshExpiresAt为实际期限。

默认本机入口未登录时自动进入官网登录，返回后必须用户明确批准；切换账号复用网页退出，不撤销已有CLI授权。`--device`在手机或另一电脑打开设备确认页，核对短码后继续登录、批准，原终端保持运行自动领取。Linux无桌面显示变量时默认设备模式，仍需原生安全库；不复制Token到终端。网页批准后5秒进入官网首页，最终登录结果以原终端为准。

## 升级与卸载

```sh
jiguang-cli upgrade --check --json
jiguang-cli upgrade --dry-run --json
jiguang-cli upgrade
```

显式升级可先查看版本、来源及影响，确认后执行。独立安装使用 `runtime.mjs upgrade --check` 生成计划，确认后按本次 approvalHash 升级。更新后在新工作流重新加载 Skill。

卸载使用 `jiguang-cli uninstall --help` 核对组件及保留配置选项；只处理用户指定的 CLI 或 Skill。需要撤销授权先执行 `auth logout`，保留配置时不删除账号或其它 Agent 内容。

## 常见恢复

- `SKILL_BOOTSTRAP_FAILED`：Windows 显示 `acl-start-timeout` 时指 PowerShell 权限检查进程尚未就绪，`acl-request-timeout` 指已投递的权限检查未及时完成。请核对当前用户目录及具体失败项，按[Skill 管理](#skill-管理)修复；不要反复安装。
- `STORAGE_MIGRATION_REQUIRED`：先停止旧 CLI 和后台任务，按错误提示执行 `storage migrate --yes --json`；不要直接删除配置目录。
- 系统安全库错误：按具体失败阶段检查原生组件、会话和权限；doctor 默认仅确认模块可加载，不代替实际读写检查，不改用明文保存凭据。
- Windows 中文 JSON：必要时将终端输入、输出编码设为 UTF-8；输入文件使用 UTF-8，避免 CP936 转换。

## Skill 管理

### 查看与修复

```sh
jiguang-cli skills status --json
jiguang-cli skills show jiguang-skill --json
jiguang-cli skills install jiguang-cli --json
jiguang-cli skills install jiguang-skill --json
```

全局安装 CLI 会准备两个内置 Skill，并连接到已存在的受支持 Agent 目录；不会覆盖同名的非极光内容。正常同版本安装复用完整文件及正确入口。安装完成后让当前 Agent 重新加载 Skill。

### 更新与回滚

正式版默认在在线业务成功后检查并安装同一主次版本的稳定补丁，成功检查缓存 24 小时。使用 `jiguang-cli auto-update disable` 持续关闭，`enable` 恢复，`status` 查看最近结果，`run` 按当前策略执行。独立 Skill 可用 `node "<Skill目录>/scripts/runtime.mjs" auto-update status` 及相同子命令。市场目录由原渠道更新，旧包无完整性依据或安装文件已修改时暂停。新版下次调用生效，重新加载 Skill。

### 异常处理

- `AGENT_SKILL_LINK_SKIPPED`：存在同名入口或路径冲突，先确认来源；不删除其它 Skill 或共享目录。
- `SKILL_BUNDLED_CONTENT_CONFLICT`：使用更新版本的官方包，不为同版本覆盖删除缓存。
- `PACKAGE_STATE_INVALID`：文件完整性或来源校验失败，保留现场并按官方说明修复，不清空整个用户目录。
- 同名 Skill 重复：核对当前实际来源，只协调用户指定的入口。需要重新加载时开启新会话；不能声称已撤回当前会话加载的指令。

来源识别和平台目录适配由运行时处理。不要猜测当前 Agent 身份或套用其它产品的配置路径。

### Skill 目录访问与缓存异常

| 返回信息 | 含义与处理 |
| --- | --- |
| `PACKAGE_PERMISSION_DENIED`，退出 7 | 查看 `data.access`（read/write）、`operation`、`target`、`systemCode`；权限拒绝不等于缓存损坏。`permissionSource:undetermined` 表示仅凭系统错误不能区分操作系统权限、ACL 与 Agent 会话限制。 |
| `PACKAGE_STATE_INVALID` + `data.reason` | metadata-invalid 为元数据异常；content-mismatch 为文件与清单不符；source-mismatch 为同版来源不符；incompatible-cli 为兼容声明不符；state-invalid 为其它结构/活动状态异常。保留现场，按具体原因核对，不直接删缓存。 |
| `SKILL_BUNDLED_CONTENT_CONFLICT` | 同一版本的官方包带了不同 Skill 内容。取得更新版本或正确交付批次，不为覆盖而关闭校验。 |

路径使用 `~/.jiguang-cli/...` 等受控表示，不输出原始异常或凭据。先保留失败命令及 JSON；必要时在普通终端使用同一个 Node/CLI 路径对照。终端成功而 Agent 失败时再核对会话允许范围，不自行提权或修改权限。doctor 只读汇总中的权限失败不证明目录损坏，也不会自动修复；其整体退出码仍遵循 doctor 规则。

## 执行结果与错误处理

| 退出码 | 含义 | 处理 |
| --- | --- | --- |
| 0 | 已完成 | 读取 JSON 状态和 warnings |
| 2 | 完成但存在明确问题 | 展示 findings 并继续建议 |
| 3 | 完成但能力或兼容性未验证 | 保留 unknown，不推断支持 |
| 4 | 输入、包或本地状态无效 | 修正参数或受管状态后重试 |
| 5 | 内部错误 | 保留错误码，停止推断 |
| 6 | 需要登录 | 执行显式登录流程 |
| 7 | 权限不足 | 请求正确账号或人工处理 |
| 8 | 网络或远端响应不可验证 | 按具体错误与工作流处理，不复用失败响应；不自动重发推送或消耗额度的查询 |
| 130/143 | 用户取消或进程终止 | 不报告成功 |

`product install` 通过 npm 下载产品包。`skills install` 和 `skills update` 默认使用本地随包文件，仅指定 `--config` 时访问远端，schema 以 `remoteWhen` 标明该条件。`auth status` 请求超时返回 `REMOTE_TIMEOUT` 和退出码 8，不能据此判断需要重新登录。`cache status` 和 `cache clean --dry-run` 将早于上一分钟的查询时隙计为过期，实际清理也保留当前和上一分钟的时隙。

`jiguang-cli product versions jpush --json` 查询当前 CLI 要求的产品版本、官方最新版本和可安装版本。`jiguang-cli product install jpush --dry-run --json` 联网预检，不安装。正式安装只接受与 CLI 版本一致的产品包。若返回 `PRODUCT_VERSION_UNAVAILABLE`，请核对 `requiredVersion` 和 `latestAvailable`，等待对应版本发布，不要自动降级。

`jiguang-cli product list --fields id,installed --compact --json` 只保留所选数据字段和精简结果。执行前用 `schema` 或 `--help` 核对登录、联网、写入、配额和预览条件。失败时检查 `error.exitCode`、`retryable`、`retryAfter`、`suggestion` 和 `nextAction`。`retryAfter` 以秒计，未知时为 `null`。写操作中断后先核对状态，不自动重放。

`jiguang-cli doctor --json` 默认只读检查本机环境。加 `--credentials` 可核对本地登录记录和系统安全库中的凭据，加 `--network` 可检查官方 npm 源连通性。两项都不验证官网权限。升级中断后用 `auto-update status --json` 和 `doctor --json` 核对状态。回退前用 `upgrade --version <原版本> --dry-run --json` 检查计划，确认后再用 `--yes` 替换 `--dry-run`。Skill 可用 `skills rollback <名称> --json` 恢复保留的上一版。

始终以 JSON 的 `status`、`error.code`、`warnings` 和退出码共同判断，不能只看是否产生 stdout。

宿主 `doctor` 的 `data.result` 对应 passed=0、failed=2、degraded=3；安全库原生模块可加载即通过该安装检查，实际权限在登录时验证。`AUTH_LOGIN_FLOW_INVALID` / `AUTH_LOGIN_FLOW_EXPIRED` 退出 6，需要显式重新 start；complete 返回 awaiting-login 时退出 0，仅表示本次检查完成，不能报告已授权。带 flow 的 status 为 local-record-only，实际授权须用 `auth status` 验证。

本机与跨设备登录均不启动回调监听；浏览器无法自动打开时，使用返回的完整授权网址在日常浏览器或另一设备完成授权。最终以原终端领取结果为准。

远端查询或推送错误可附error.httpStatus、error.businessCode，仅输出有界数字与固定说明，不展示上游自由错误正文。1003仅表示参数被拒绝，不证明RID无效。REMOTE_RATE_LIMITED通过error.rateLimitSource区分local/remote；有明确等待时间才返回error.retryAfterSeconds，缺失不猜秒数。频率限制与每日查询额度耗尽分别报告；生命周期及推送不能因限流提示而自动重发。

`jpush integration verify` 的 data.state 为 completed 时退出 0，unverified / blocked 时退出 3。unverified 是证据不足或解析受限，blocked 是明确配置错误或构建无法完成；不要将两者混同为工程缺陷。

## 无桌面 Linux / Docker 登录

无桌面环境可用 `jiguang-cli auth login --device --json` 在另一设备批准，凭据仍保存在当前运行环境的 Secret Service。安装 dbus、gnome-keyring 或运行 dbus-run-session 只提供部分前置条件：同一用户的 D-Bus 会话必须可访问，默认密钥集合须初始化并解锁，且容器退出前可完成保存与读取。由镜像的密钥管理方案通过标准输入解锁，不将密码放入命令行、镜像或日志；CLI 不自动创建明文替代存储。

使用私有用户目录，准备新目录时设置 `umask 077`。CLI 数据目录与状态目录需属于当前用户且权限为 0700，状态文件需为 0600；不使用符号链接或多硬链接状态文件。遇到 `AUTH_SESSION_INVALID` 先按 `data.target/localReason` 处理本地目录或文件问题，不把它直接解释为系统安全库不可用。修复权限前先确认路径真实且属于当前用户，不删除授权文件或其它用户的安全库记录。

`AUTH_SECURE_STORE_UNAVAILABLE` 再检查原生组件、D-Bus、默认密钥集合和解锁状态。`doctor` 默认检查模块可加载与安装完整性，不读取真实凭据或写探针；passed 不表示已解锁、已登录或官网网络可达。网络错误按具体 DNS、连接或超时原因处理，不通过放宽本地安全检查解决。

在线业务结束后投递后台任务。使用 `auto-update status` 查看结果。独立 Skill 私有运行时准备新版时继续使用旧版，有活动业务时保留待切换状态。

参数校验失败时按提示修正。executionState 为 unknown 时先核对状态，不要重发写操作。通过 guide product 查看逐级帮助，batch 只支持限定的本地只读查询。doctor --report --json 仅输出脱敏诊断，显式提供 --report ./diagnostics.json 才导出新文件。
