<div align="center">

<img src="assets/readme-banner.png" alt="青竹 Buddy —— WorkBuddy / CodeBuddy 多账号管理" width="100%">

# 🎋 青竹 Buddy

**多账号，用一扇窗管清楚。**

把多个 WorkBuddy / CodeBuddy 账号收进一张表 —— 自动签到、自动刷新积分、自动跑成长中心，要切账号一键搞定，对话还能跨电脑导出导入。

[![版本](https://img.shields.io/github/v/release/qingzhu-ai-public/workbuddy-account-manager-public?style=flat&logo=github&logoColor=white&label=%E7%89%88%E6%9C%AC&color=1F6FEB)](https://github.com/qingzhu-ai-public/workbuddy-account-manager-public/releases/latest)
[![下载量](https://img.shields.io/github/downloads/qingzhu-ai-public/workbuddy-account-manager-public/total?style=flat&logo=github&logoColor=white&label=%E4%B8%8B%E8%BD%BD&color=10B981)](https://github.com/qingzhu-ai-public/workbuddy-account-manager-public/releases)
[![License: MIT](https://img.shields.io/badge/License-MIT-8B5CF6?style=flat&logo=opensourceinitiative&logoColor=white)](LICENSE)
[![Platform](https://img.shields.io/badge/Platform-Win%20%7C%20macOS%20%7C%20Linux-F43F5E?style=flat&logo=windows&logoColor=white)]()
[![Stars](https://img.shields.io/github/stars/qingzhu-ai-public/workbuddy-account-manager-public?style=flat&logo=github&logoColor=white&color=F59E0B)](https://github.com/qingzhu-ai-public/workbuddy-account-manager-public/stargazers)

**[🌐 产品官网](https://qingzhu-ai-public.github.io/workbuddy-account-manager-public/)** ·
**[⬇️ 下载最新版](https://github.com/qingzhu-ai-public/workbuddy-account-manager-public/releases/latest)** ·
**[📦 全部版本](https://github.com/qingzhu-ai-public/workbuddy-account-manager-public/releases)** ·
**[💬 问题反馈](https://github.com/qingzhu-ai-public/workbuddy-account-manager-public/issues)**

</div>

> 手上有几个、十几个账号的人都在做同一件事：每天早上挨个打开官网，看积分、点签到、试到底哪个还能用。**青竹 Buddy 把这堆重复劳动收进一个本地桌面工具里**，一次配置，之后丢进托盘就不用管了。
>
> 👤 作者：[青竹 AI](https://github.com/qingzhu-ai-public) · 📦 仓库：[github.com/qingzhu-ai-public/workbuddy-account-manager-public](https://github.com/qingzhu-ai-public/workbuddy-account-manager-public)

> [!IMPORTANT]
> **📦 本仓库是发行仓，不含源码。** 这里只放产品介绍与安装包：源码在私有仓，安装包由私有仓的 GitHub Actions 跨平台构建后自动推送过来，**版本号与私有仓完全同步**。下载请直接去 [Releases](https://github.com/qingzhu-ai-public/workbuddy-account-manager-public/releases)，不用 Clone。

---

## ✨ 特性

| | 特性 |
|:---:|---|
| 🗂️ | **一张表管两端** —— WorkBuddy 与 CodeBuddy 共用同一份账号库，按端自动分类，顶部实时汇总两边总积分 |
| ➕ | **三种导入方式** —— 扫码授权 / 导入本机登录态 / 选择 `.info` 文件；按凭证代次取舍（判据 JWT `iat`），旧包不覆盖新凭证 |
| 🏷️ | **账号分组** —— 自定义分组、分组优先排序，支持折叠与组内上下移；备份一并带上分组信息，桌面端与网页端互通 |
| ⏰ | **自动签到（幂等）** —— 运行期间每分钟检查一次，今天还没签的 WorkBuddy 账号自动补签，已签的直接跳过 |
| 📈 | **自动刷新积分** —— 按设定频率刷新全部账号的积分 / 权益包 / 连签 / 到期时间（纯查询，不会顺带签到） |
| 🧭 | **自动旅行挣积分** —— 每 15 分钟自动派出 / 到点领取，每账号每天 1 次，并留下每日积分流水账本 |
| 🌱 | **自动成长中心** —— 任务自动接单 / 自动领奖、能量自动开 Buddy 盲盒（写请求每账号每日上限 **20 次**） |
| 🛡️ | **不可逆的只查不做** —— 连登兑换 / 盲盒抽奖 / 补登卡只查状态并提示，**绝不代为发出** |
| 🔍 | **可用性检测** —— 查积分时附带发 hi 心跳，正常回复即判定可用；也支持手动批量实查 |
| 🔀 | **一键切换登录态** —— 切换前自动备份原登录态、支持回滚；CodeBuddy 走 Electron safeStorage 解密，切完自动重启 |
| 🚀 | **任务接力** —— 勾选多个账号投入一个大目标，交给 CodeBuddy CLI 无人值守执行；某个账号积分耗尽时**自动换下一个账号接着跑**，进度写入共享的 `progress.md` 跨账号续传（**v1.8.0 起入口暂时下线**，见下方说明） |
| 🧩 | **接力 · 一键装 CLI** —— 本机没装 CodeBuddy CLI 时，接力页的徽标就是安装入口，点开弹框即可安装（官方安装器免 Node / npm 两条路），装完自动识别 |
| ⏯️ | **接力 · 中断即续** —— 任何原因中断后点「继续」即可在原任务上接着跑；也能直接在输出底部的输入框补一句话，让 AI 在原任务上迭代，**不必重开任务**。实时输出显示当前执行账号（可复制），并按每轮积分差值实算消耗 |
| 🪟 | **会话状态监听 + 悬浮监视** —— 置顶小窗常驻显示 WB / CB 两侧**正在跑**的会话，可切大小模式、跟随深浅主题、一键停用；后台任务不会被误判成已结束 |
| 💾 | **导出 / 导入备份** —— 完整登录态 JSON，换电脑一步搬过去 |
| 📤 | **对话导出导入（跨电脑迁移）** —— 在「会话管理」面板勾选对话导出成标准 `zip` 包，拷到另一台电脑后导入到任意账号；可选工程路径映射，目标已有同一条对话时覆盖旧副本，导入完成清单立即刷新（详见下方 v1.8.0 专章） |
| 🔒 | **纯本地** —— 账号与登录态只写在你自己的电脑上，没有云端同步 |
| 🔔 | **更新检查 + 应用内更新** —— 有新版本时侧栏亮起徽标；可直接在应用内下载安装（弹框选方式、显示进度、随时取消），也可跳转下载页手动装 |

---

## 🆕 v1.8.7 更新：修复 WorkBuddy 5.13.2 切号与分组恢复

- 修复切号后本地登录态缺少 `account.type`，导致会话初始化报 `providerIdentity.accountType` 错误及错误码 `10000` 的问题。
- 统一切换、扫码、跨端重建和令牌续期的 UID、JWT 归属及账号类型校验，写后回读，校验失败自动恢复原登录态。
- 启动时自动回填存量 WorkBuddy 账号类型，并仅在 WorkBuddy 空闲时受控修复当前 `.info`；修复前保留原始文件备份。
- 恢复旧版迁移遗留的对话分组引用：安全预检确认确有修复项后先生成 SQLite 一致性快照，再严格复用或克隆目标账号分组并回读确认。
- 会话迁移以及归档导入、导出都会保留分组元数据；遇到歧义或悬挂引用时不猜测，也不写入坏引用。
- 升级后请完全退出并重新启动青竹 Buddy 与 WorkBuddy，使登录态和分组修复生效。

[下载 v1.8.7](https://github.com/qingzhu-ai-public/workbuddy-account-manager-public/releases/tag/v1.8.7)

---

## 🆕 v1.8.6 更新：修复 WorkBuddy 切号和会话分组

- 适配 WorkBuddy 5.13.2，修复切换后客户端仍显示原账号的问题。
- 迁移 WorkBuddy 会话时保留本地分组，同一分组分批迁移时复用目标账号下的分组。

[下载 v1.8.6](https://github.com/qingzhu-ai-public/workbuddy-account-manager-public/releases/tag/v1.8.6)

---


## 🆕 v1.8.5 更新：续期恢复、导入即验、适配新版客户端

平台 12 月调整了登录态接口的网络栈校验，**v1.8.4 及更早版本会出现「所有账号续期失败」**；v1.8.5 把续期 / 扫码这类请求改走直连，并明确区分「平台拒绝网络栈」与「刷新令牌真的失效」，不再误导你去重登一个本来没问题的账号。

| 修复 | 说明 |
|---|---|
| **续期恢复** | 登录态接口固定直连；平台拒绝网络栈时只写退避标记、不误标「需重新登录」 |
| **导入即验** | 导入备份后自动对相关账号做一次登录态判断，成功立刻清掉失效标记，**不用重启客户端** |
| **新版客户端适配** | 适配 WorkBuddy 5.13.1 的 `versions/<版本>/WorkBuddy-app.exe` 布局，`.info` 解密、当前账号名与登录槽位识别恢复正常 |
| **会话历史** | 修切换 / 导入 CodeBuddy 账号后部分对话报 `HISTORY_LOAD_FAILED` 的问题 |
| **回写安全** | 续期写回 `.info` 前校验文件归属 uid，避免两个账号指向同一文件时互相覆盖 |
| **网页端** | 修「导出备份」按钮点击无反应，并讲清网页端自动打卡 / 桌面端手动续签的分工 |

> [!IMPORTANT]
> **旧版本不会自己修好**：续期链路的修复在这个版本里，请到 [Releases 页](https://github.com/qingzhu-ai-public/workbuddy-account-manager-public/releases/latest) 下载最新版覆盖安装一次。

---

## 🆕 v1.8.2 更新：登录态会自动续期，不再「放着放着就掉号」

老版本只有**你手动点「续期登录态」那一刻**才会去续，而且判断依据是「访问令牌快到期了才续」。问题是：刷新令牌在平台侧**约 30 天不用就会作废**，而访问令牌的有效期有 60 天 —— 等你等到该续的时候，刷新令牌早就死了，点了也没用，账号直接掉。

v1.8.2 改成按刷新令牌自己的年龄来续：

| 做法 | 说明 |
|---|---|
| **自动续期** | 启动后检查一次，之后每 6 小时巡视；刷新令牌满 **15 天**就自动换新（平台侧上限约 30 天，留一倍余量） |
| **开关可关** | 设置 →「自动续期登录态」（默认开）。关掉后就只能手动续，忘了点仍会掉号 |
| **失败不静默** | 全部失败时明确提示「续期失败：N 个账号都续不上」，不再显示「续期完成：成功 0 / 1」 |
| **不再拼接** | 重新登录若没带回新的刷新令牌，不会拿旧令牌硬凑成「看起来正常」的账号；旧令牌过老会直接提示需要重登 |
| **死号不硬撞** | 平台判定刷新令牌无效时立刻标记「需重新登录」，不再每 24 小时白试一次、持续喂风控 |

> [!IMPORTANT]
> **已经失效的账号，升级后不会自己变好** —— 它们的刷新令牌已经作废，必须重新扫码登录或用 `.info` 重新导入一次。v1.8.2 保证的是「以后不会再放着放着就掉」。

---

## 🆕 v1.8.1 更新：检查更新不再被 GitHub 限流

老版本点「检测更新」时不时报 **403 / 检查失败**，不是功能坏了 —— 是它每次都直接问 GitHub 的接口，而未登录访问每小时只有 **60 次**额度，同一个出口 IP（公司网络、共用代理）几个人用一下就耗光了。

v1.8.1 换了数据来源：

| 做法 | 说明 |
|---|---|
| **优先读静态页** | 先读发行页的 `latest.yml` 与 `releases.atom`，都是普通静态资源，**不占 API 配额**；已是最新时一次接口都不调 |
| **确认有新版才补一次** | 只有真的判定「有新版本」时，才调一次接口补上更新说明与资产清单 |
| **限流也照样能升级** | 万一那一刻又被限流，仍然会告诉你「有新版本 V1.8.x」，只是详情暂缺，可点下面的按钮直接去下载页 |
| **常驻下载入口** | 设置 → 关于，「检测更新」旁边新增 **「GitHub 下载页」** 按钮，一键在浏览器打开发行页，**不依赖任何检查结果**，限流、断网都能用 |

> [!IMPORTANT]
> 这个修复只对 **v1.8.1 及以后**生效。装在 **1.6.3 / 1.8.0** 等旧版本的，代码里还是老的纯接口路径，自救不了 —— 请手动到 [Releases 页](https://github.com/qingzhu-ai-public/workbuddy-account-manager-public/releases/latest) 下载 v1.8.1 覆盖安装一次，之后就不用再管了。

---

## 🆕 v1.8.0 新功能：对话导出导入（跨电脑迁移）

以前「切换账号」时可以把对话一并带到另一个账号；现在可以把某个账号的**对话打包带走**，在另一台电脑导入到任意账号名下 —— 换电脑、重装、把工作从笔记本挪到台式机，都不用丢聊天记录和上下文。

**怎么用**

| 步骤 | 操作 |
|---|---|
| 1️⃣ 导出 | 在账号行点「会话管理」→ 勾选要带走的对话 → 点 **「导出所选」**，保存为一个标准 `.zip` 包 |
| 2️⃣ 拷贝 | 把 zip 拷到目标电脑（U 盘 / 网盘 / 任意方式，纯本地文件，不经过服务器） |
| 3️⃣ 导入 | 在目标账号的「会话管理」面板点 **「导入对话」** → 选 zip → 预览清单与冲突、按需映射工程 → 勾选 → **「导入所选」** |
| 4️⃣ 完成 | 导入结束面板**立即刷新**，新对话直接出现在清单里，可以马上接着聊 |

**几个关键设计**

- **两套归档互不串用**：WorkBuddy 打的是 sqlite 会话行 + `jsonl` 正文 + 会话产物，CodeBuddy IDE 打的是会话文件树与索引；导入时校验客户端类型，拿错包会拒绝并提示。
- **工程路径可映射**：目标电脑没有原来的工程目录时，导入预览里可把它映射到本机已有工程；不映射也能导进去，只是续聊需要那个目录存在。
- **同一条对话不堆叠**：目标账号已有同一条对话时按「覆盖旧副本」处理 —— 先复制新份，成功后才删旧副本并留档，中途失败不会两头落空。
- **归属目标账号**：导入会生成新的会话 id，不会把源账号的 uid 或登录态带过来。
- **安全边界**：标准 zip + `manifest.json`，逐文件 sha256 与字节数校验、路径穿越（zip-slip）防护、版本闸门、逐条隔离；某一条坏了不影响其它对话，全程留备份。

> [!TIP]
> **和「导出 / 导入备份」不是一回事**：备份是完整登录态 JSON（含明文 token），用来搬账号；对话包是 zip，装的是对话正文与产物，**不含登录态**。两者搭配就是「账号 + 对话」整套搬家。
>
> 导入 **CodeBuddy IDE** 的会话包前请先保存工作：导入会关闭 CodeBuddy 客户端，避免它退出时把索引写回去覆盖导入结果。

---

## 📦 下载

当前最新版本 **v1.8.7**。全部安装包都在 [Releases 页](https://github.com/qingzhu-ai-public/workbuddy-account-manager-public/releases/latest)，按平台挑一个即可：

| 平台 | 产物 | 体积 | 说明 |
|---|---|---|---|
| **Windows** x64 | `Qingzhu-Buddy-Setup-1.8.7.exe` | ~107 MB | NSIS 安装向导，自动创建桌面与开始菜单快捷方式 |
| **macOS** Apple Silicon | `Qingzhu-Buddy-1.8.7-arm64.dmg` | ~124 MB | M 系列芯片 |
| **macOS** Intel | `Qingzhu-Buddy-1.8.7-x64.dmg` | ~128 MB | Intel 芯片 |
| **Linux** x64 | `Qingzhu-Buddy-1.8.7.AppImage`<br>`workbuddy-account-manager_1.8.7_amd64.deb`<br>`workbuddy-account-manager-1.8.7.x86_64.rpm` | ~121 / 97 / 86 MB | AppImage 免安装 |
| **Linux** arm64 | `Qingzhu-Buddy-1.8.7-arm64.AppImage`<br>`workbuddy-account-manager_1.8.7_arm64.deb`<br>`workbuddy-account-manager-1.8.7.aarch64.rpm` | ~122 / 92 / 82 MB | 树莓派 / ARM 服务器 |

> [!NOTE]
> **Windows 提示「未知发布者」** —— 未购买代码签名证书，SmartScreen 会拦一下：点「更多信息 → 仍要运行」即可。
>
> **macOS 提示「已损坏」/「无法验证开发者」** —— 未签名且未公证，属正常现象。右键 App 选「打开」，或执行一次：
>
> ```bash
> xattr -dr com.apple.quarantine "/Applications/青竹 Buddy.app"
> ```
>
> **Linux AppImage 双击没反应** —— 先给可执行权限，并确保装了 FUSE：
>
> ```bash
> chmod +x Qingzhu-Buddy-1.8.7.AppImage && ./Qingzhu-Buddy-1.8.7.AppImage
> ```
>
> 只有安装 Windows 版需要过一次 UAC（要写 `Program Files`）；**日常运行不需要管理员权限**。

---

## 🖼️ 界面预览

![青竹 Buddy 主界面（浅色主题）：账号列表、积分进度、当前登录槽位与批量操作条](assets/product-screenshot.png)

<p align="center"><sub>账号列表 · 积分与剩余百分比 · 当前登录槽位 · 批量签到 / 更新 / 查可用 / 切换 · 账号名默认脱敏</sub></p>

<details>
<summary>🌙 深色主题预览（点击展开）</summary>

<br>

![青竹 Buddy 主界面（深色主题）](assets/product-screenshot-dark.png)

<p align="center"><sub>深色 / 浅色主题在侧栏底部一键切换，跟着你的桌面环境走</sub></p>

</details>

> 完整产品介绍与更多截图见 **[产品官网](https://qingzhu-ai-public.github.io/workbuddy-account-manager-public/)**。

---

## 🚀 快速上手

**第 1 步 · 装好并启动**

从 [Releases](https://github.com/qingzhu-ai-public/workbuddy-account-manager-public/releases/latest) 下载对应平台的安装包，装好打开。

**第 2 步 · 把账号收进来**

- 点 **「＋ 添加 WorkBuddy」** —— 可以扫码授权，也可以导入本机登录态，或直接选一个 `.info` 文件（支持多选）
- 点 **「＋ 添加 CodeBuddy」** —— 扫描**当前 CodeBuddy CN 客户端已登录的账号**存进账号库（一次只能扫到当前登录的那个）

**第 3 步 · 拉一次全量数据**

勾选账号 → 点 **「更新」**，同步积分、权益包、连签天数、到期时间与可用状态。先弄清楚手上这批账号到底能不能用。

**第 4 步 · 打开自动化，然后就不用管了**

到 **「设置」** 里确认四个开关（默认都是开的）。之后丢进托盘让它自己跑，需要用时再从列表里挑一个可用账号点 **「切换」**。

> [!TIP]
> **最省事的路径**：第 2 步用「＋ 添加 WorkBuddy → 扫码授权」，第 3 步直接点批量条的「更新」，第 4 步保持默认设置不动。跑一天之后回「账号」页看结果就行。

---

## 🤖 自动化：设一次，之后不用管

四个模块都在 **「设置」** 里，开关、频率、上次 / 下次执行时间、以及「立即执行」按钮集中在一处；改动即时生效并自动保存。

| 模块 | 频率 | 它做什么 | 边界（为什么这样设计） |
|---|---|---|---|
| ⏰ **自动签到** | 运行期间每 **1 分钟**检查 | 今天还没签的 WorkBuddy 账号自动补签 | 服务端幂等，已签的会自动跳过，**不会重复领积分** |
| 📈 **自动刷新积分** | **1 ~ 1440 分钟** | 刷新全部账号的积分、权益、连签、到期时间 | 纯查询，不签到；档位 1/2/5/10/15/30/60 分钟 + 自定义（1–1440 分钟），默认 30 分钟。密集连打 CodeBuddy 接口会吃风控限流（HTTP 418），自动轮只作兜底，日常请用「更新」按钮主动拉 |
| 🧭 **自动旅行挣积分** | 运行期间每 **15 分钟** | 自动派出 Buddy / 到点领取积分，并记账 | 服务端每账号**每天只放行 1 次**派出，名额用完即停 |
| 🌱 **自动成长中心** | **15 / 30 / 60 / 180 / 1440 分钟** | 任务接单、领取任务奖、能量开 Buddy 盲盒 | 写请求**每账号每日上限 20 次**，超限即停，防重复消耗 |

> [!NOTE]
> **桌面端的自动化是「软件运行期间」生效**，不是系统级定时任务 —— 关掉应用它就不跑了。所以推荐装完就缩进托盘常驻，而不是每次手动开。
>
> **轮次之间互斥**：签到 / 刷新 / 旅行 / 成长四类任务不会挤在一起执行，避免同时打接口被限流。

> [!IMPORTANT]
> **为什么有些成长玩法不自动执行？** 连登奖励兑换、盲盒抽奖、补登卡这三项一旦发出就**不可逆**，所以本工具只帮你**查状态并在成长表里标出来**，实际动作请到官网「成长中心」自己点一下。这是有意为之，不是漏做。

> [!TIP]
> **旅行 / 成长都带独立账本**：设置页里可以打开「自动旅行日志」和「自动成长日志」，看每日积分统计与逐次明细，记录保留天数也能自己调。

---

## 🚀 任务接力：用多个账号的积分，跑完一个大目标

> [!WARNING]
> **本节描述的能力自 v1.8.0 起暂时下线**：平台对「token 注入官方 CLI + 多账号无人值守轮换」的风控收紧，为避免连累整个账号池，入口已关闭（代码保留，随时可恢复）。当前版本里看不到这个入口，以下内容仅作历史说明。

手上账号很多、单个额度又不够干一件大事（写一个完整项目、跑一批重构、做一轮长调研）？**任务接力**就是为这个场景做的：

| | 能力 |
|:---:|---|
| 🎯 | **一个目标，多账号轮流跑** —— 勾选要投入的账号，填一个目标交给 CodeBuddy CLI 无人值守执行。当前账号积分耗尽时**自动换下一个账号接着跑**，进度写入共享的 `progress.md`，新账号读它继续，**不会从头再来** |
| ⏱️ | **可定时启动、可指定工作目录** —— 支持设定启动时刻，到点自动开跑；模型会**探测当前账号真实可用的模型**再选，不写死 |
| ⏯️ | **中断随时续** —— 限流、关窗、手动停，任何原因中断后点「继续」即可在原任务上接着跑；也能直接在实时输出底部的输入框补一句话，让 AI 在原任务上迭代，**不必重开任务** |
| 👁️ | **看得见进度与消耗** —— 实时输出里显示当前执行账号（可复制），并按每轮 attempt 前后的积分差值**实算消耗的 CodeBuddy 积分** |
| 🧩 | **没装 CLI 也能一键装** —— 本机没有 CodeBuddy CLI 时，接力页的 CLI 徽标就是安装入口，点开弹框走官方安装器（免 Node）或 npm，装完自动识别 |

> [!NOTE]
> 接力会把每个账号的登录态注入**独立的 CLI 配置目录**，不会污染你在 CodeBuddy 客户端里的配置与会话历史。每个账号可用的积分有限，接力按「投入顺序 × 可用额度」自动排队。

---

## 🪟 会话状态监听 + 悬浮监视

一个置顶小窗常驻显示 WorkBuddy / CodeBuddy 两侧**正在跑**的会话（跑了多久、在哪个工作区），大 / 小两种模式随意切，跟随深浅主题，右上角一键停用，位置也会记住。

判据经过实测校准：只有真正在跑（`status=working` 且活动新鲜）的会话才算数，已结束、失败的不会误报；**后台任务（`run_in_background`）在子任务跑完前也不会被误判成已结束**。

---

## 🧪 常见问题

| 问题 | 说明 |
|---|---|
| 检测更新报 403 / 检查失败怎么办？ | 旧版本才会（GitHub 接口未登录访问每小时仅 60 次，共用 IP 很容易耗尽）。升到 **v1.8.1** 后改为优先读静态页，不再受限；眼下临时要下载，直接点「检测更新」旁边的 **「GitHub 下载页」** 按钮 |
| 账号为什么放着放着就失效了？ | 登录态里的**刷新令牌**在平台侧约 **30 天不用就会作废**，比访问令牌的 60 天有效期短得多。v1.8.2 起会自动续期（刷新令牌满 15 天换一次，每 6 小时检查）；**v1.8.5 修好了平台改路由策略后的续期失败**。已经失效的号要重新扫码或导入新凭证，升级本身救不回来（导入后会自动做一次登录态判断） |
| 「自动续期登录态」要不要关掉？ | 一般不用关，默认就是开的。关掉后只能手动点「续期登录态」，忘了点账号就会在约 30 天后失效。除非你刻意要让某台机器完全不碰令牌，否则保持开启 |
| 能把对话搬到另一台电脑吗？ | 能。在「会话管理」里勾选对话导出成 zip 包，拷过去在目标账号的同一面板导入；可选工程路径映射，导入完清单立即刷新（v1.8.0 起） |
| 导出的对话包和备份文件是一回事吗？ | 不是。备份是完整登录态 JSON（**含明文 token**）；对话包是 zip，装对话正文与产物、**不含登录态**，但内容本身可能敏感，同样别外传 |
| 会重复领积分吗？ | 不会。签到是幂等的（今日已签自动跳过）；成长中心的写请求每账号每日上限 20 次，超限即停 |
| 点「更新」会顺带签到吗？ | 不会。「更新」只查积分 / 权益 / 连签 / 可用性，签到要靠手动点或自动签到，两者分开 |
| 「查可用」会消耗积分吗？ | **会。** 先打 `console/accounts` 预检，再发一次 hi 做 chat 实测（**这才是权威结论**，能查出「接口正常但账号被限制」）；本身有成本 —— 所以每个账号**每天最多实查一次**，当天查过的读缓存。请按需使用，别反复点 |
| 自动刷新频率能调多快？ | 档位 1/2/5/10/15/30/60 分钟，也可自定义（钳到 1–1440 分钟），默认 30 分钟。密集请求 CodeBuddy 接口会触发风控限流（HTTP 418），所以自动轮只作兜底，主动刷新走「更新」按钮 |
| 我的账号和 Token 会上传到哪里吗？ | 不会。纯本地桌面工具，账号数据与登录态只保存在你自己的电脑上，没有云端同步 |
| 截图里的账号名为什么打了码？ | 账号名默认脱敏显示，避免你录屏、截图或分享时泄露自己的账号 |
| 导出的备份文件安全吗？ | 备份是完整的登录态 JSON，**含明文 token**。安全性取决于你怎么保管 —— 存在自己信任的地方，别外传、别公开分享 |
| 一台机器能同时挂两个客户端登录态吗？ | 不能。WorkBuddy / CodeBuddy 各自只保留一份「当前登录态」，所以才有「切换」功能 —— 想用什么账号就切过去 |
| 支持哪些系统？ | Windows 10/11（**实测可用**）、macOS（Apple Silicon / Intel）、Linux x64 / arm64 都产出安装包 |
| 需要提前装好官方客户端吗？ | 不强制：WorkBuddy 可以扫码授权；但要「添加 CodeBuddy」扫描当前登录态时，得先登录 CodeBuddy CN 客户端 |
| 任务接力需要预先装 CodeBuddy CLI 吗？ | 建议装 —— 没装时接力页的 CLI 徽标就是入口，点开弹框一键安装（官方安装器免 Node / npm 两条路），装完自动识别 |
| 任务接力会弄乱我的 CodeBuddy 配置吗？ | 不会。接力给每个账号用**独立的 CLI 配置目录**，不碰你在客户端里的配置与会话历史 |
| 任务接力消耗的积分怎么算？ | 每个账号按自己的可用额度出，接力按投入顺序排队；实时输出里会显示每轮实际消耗（按 attempt 前后积分差值实算） |
| 提了 Issue 没人理怎么办？ | [Issues](https://github.com/qingzhu-ai-public/workbuddy-account-manager-public/issues) 会看，但这是个人项目，回复不一定及时。描述问题时**请勿贴 token 或 `.info` 原文** |

---

## 🔐 安全与隐私

- **纯本地运行** —— 账号库与登录态写入本机用户数据目录（`%APPDATA%/workbuddy-checkin-manager/checkin-users.json`，macOS / Linux 为对应的 `appData` 路径），**不做云端同步、不上传任何服务器**
- **只连官方域名** —— 工具只与 WorkBuddy / CodeBuddy 官方接口通信（拉积分、签到、成长中心），外加向 GitHub 查版本号（v1.8.1 起只读发行页静态资源，不占接口配额、不上传任何信息）
- **不会打印凭据** —— 日志与界面不输出 access token，账号名默认脱敏
- **不可逆操作一律不做** —— 见上文「不可逆的只查不做」
- ⚠️ **但导出的备份文件含明文 token**，请妥善保管，**不要外传或公开发布**
- 🔐 **对话导出包不含登录态**，但里面是完整对话正文与会话产物，按同样的谨慎程度保管

---

## ⚠️ 免责声明

> [!WARNING]
> 本项目为**非官方**工具，与腾讯 / WorkBuddy / CodeBuddy 无任何隶属关系。所有接口均以官方客户端自身发出的请求为准，工具只是把它们按你的账号批量执行一遍。
>
> 使用风险自负：接口可能随时变动且不另行通知，**请自行遵守目标平台的服务条款**。因使用本工具导致的账号异常、积分损失等后果，作者不承担责任。
>
> **请勿**把账号、token、`.info` 文件或导出的备份发给任何人（包括提 Issue 时）。

---

## 📊 Star History

[![Star History Chart](https://api.star-history.com/svg?repos=qingzhu-ai-public/workbuddy-account-manager-public&type=Date)](https://star-history.com/#qingzhu-ai-public/workbuddy-account-manager-public&Date)

<div align="center">

**如果这东西帮你省下了每天早上挨个登官网的那十分钟 —— 那就[点个 ⭐ Star](https://github.com/qingzhu-ai-public/workbuddy-account-manager-public) 吧**

</div>

---

## 📄 协议

[MIT](LICENSE) © 2026 Qingzhu AI Office · 官网：[qingzhu-ai-public.github.io/workbuddy-account-manager-public](https://qingzhu-ai-public.github.io/workbuddy-account-manager-public/)
