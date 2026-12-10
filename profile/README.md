<div align="center">

<img src="https://media.68298100.xyz/shots/compass-dock-1211-light.png" alt="小驴罗盘与快捷动作坞（v2026.12.11 实机）" width="880" />

# 🐴 小驴生态 · XiaoLv Suite

**让思源笔记不只会「记」——找回、坚持、提醒、管理、记忆，都留在你自己的知识库里。**

8 款插件 + 1 套共享底座（lv-kit），本地优先、开源透明。

[![文档中心](https://img.shields.io/badge/文档-docs.68298100.xyz-5e59cb)](https://docs.68298100.xyz)
[![当前版本](https://img.shields.io/badge/版本-v2026.12.11-blue)](https://github.com/xiaolv-suite)
[![思源笔记](https://img.shields.io/badge/思源笔记-%3E%3D%203.8.4-brightgreen)](https://b3log.org/siyuan)
[![License: MIT](https://img.shields.io/badge/license-MIT-green)](https://github.com/xiaolv-suite)

</div>

---

## 🧩 8 款插件，按「层」分工

| 层 | 插件 | 仓库 | 一句话定位 | 最低思源 |
| :--: | :--- | :--- | :--- | :--: |
| ⚡ 平台 | **小驴雷切** | [siyuan-speed-switch](https://github.com/xiaolv-suite/siyuan-speed-switch) | 三层穿透切换器 + 文档层级脉络 + 102 款 CSS 片段实验室 + 全局悬浮球 | 3.8.4+ |
| 📝 记录 | **小驴打卡** | [siyuan-checkin](https://github.com/xiaolv-suite/siyuan-checkin) | NextHero 习惯打卡、专注计时、农历事项与人生热力图 | 3.8.4+ |
| 📝 记录 | **小驴拾遗** | [siyuan-glean](https://github.com/xiaolv-suite/siyuan-glean) | 6 态读库、5 伴生栏伴读、Ghostreader 行内伴读与本地有据问答 | 3.8.4+ |
| 📝 记录 | **小驴常用** | [xiaolv-common](https://github.com/xiaolv-suite/xiaolv-common) | 8 种原生块资产、6 类变量表单与 70+ 动态宏引擎（含 14 种生态宏） | 3.8.4+ |
| 🎯 领域 | **小驴人脉** | [siyuan-contacts](https://github.com/xiaolv-suite/siyuan-contacts) | 一人一档、全国 3,237 区县离线地图与双模式关系图谱 | 3.8.5+ |
| 🎯 领域 | **小驴管家** | [siyuan-home](https://github.com/xiaolv-suite/siyuan-home) | 31 类家庭台账、10 大实体一物一档 `.sy` 与统一到期中枢 | 3.8.4+ |
| 🎯 领域 | **小驴考试** | [siyuan-exam](https://github.com/xiaolv-suite/siyuan-exam) | 本地题库、全真模考、错题靶向消灭与 A4 双栏印卷 | 3.8.4+ |
| 🎯 领域 | **小驴闪卡** | [siyuan-lv-cards](https://github.com/xiaolv-suite/siyuan-lv-cards) | 对齐 SiYuan 3.9 闪卡 V2 协议 8 项能力的全生命周期记忆引擎 | 3.8.4+ |

> **8 款均已上架思源官方集市（Bazaar）**，在 **设置 → 集市 → 插件** 搜索插件名即可一键安装。全系列已全面适配 **SiYuan v3.9**（含原生闪卡 V2 协议与引用角标避让）。

> 其中管家 / 考试 / 闪卡标记了 `disabledInPublish`，即新版本不会自动提交集市索引：若集市中的版本落后于 GitHub Release，请到对应仓库 Releases 下载 `package.zip` 覆盖安装。详见 [01-安装与获取](https://docs.68298100.xyz/01-安装与获取.html)。

---

## 🧱 一套共享底座（lv-kit）

8 款插件不是八座孤岛：安装任意一款，即自带同一套懒加载共享底座，**每项能力都有独立开关**，单插件用户也能按需关掉。

| 能力 | 你能得到什么 |
| :--- | :--- |
| 🧭 **小驴罗盘与快捷动作坞** | 顶栏常驻统一入口：20 项内置动作、日常/写作/复习 3 套场景、4/6/8 格自定义主坞、2 字母短别名直触发；无代码动作工坊可建 30 条模板/直达/命令/组合宏 |
| 🔔 **极简统一通知中心** | 内联反馈 → 微胶囊（可合并 ×N、一键撤销）→ 交互卡片 → 静默留档四级降噪；专注静音与分类免打扰跨端持久化 |
| 🧩 **桌面块助手（Alt+B）** | 默认关闭、零 `.protyle-wysiwyg` DOM 污染；块外 8px 微胶囊，5 套场景资产库，多选批量「超级块制卡 / 转拾遗 / 转常用 / 转考试」 |
| 🛟 **跨机容灾 lvSnapshotVault** | 按设备独占分片存 `/data/storage/petal/xiaolv-suite/vault/devices/<deviceId>/`，SHA-256 校验 + latest/prev1/prev2 三代轮转，恢复向导如实覆盖、自动备份、快照不含密钥 |
| 🤖 **AI 隐私闸门 lvAiGate** | 默认关闭、5 级瀑布调度（思源内置 AI → 自配端点 → 本地 Ollama → 公开免费池二次确认 → 离线兜底），去向明示、密钥入宿主密钥槽、PII 脱敏、原文永不改写 |
| 🔗 **不可伪造生态桥** | `callerProof` 运行时凭据 + 可重入跨窗互斥锁；拾遗→打卡、考试↔打卡、考试/拾遗→FSRS、管家↔人脉↔打卡、全生态→常用实时宏均走公开契约，写入开关默认关闭 |

<table>
<tr>
<td width="33%"><img src="https://media.68298100.xyz/shots/compass-workshop-ph3-light.png" alt="罗盘无代码动作工坊（v2026.12.11 实机）" width="100%" /><br/><sub>罗盘无代码动作工坊：模板 / 直达 / 命令 / 组合宏</sub></td>
<td width="33%"><img src="https://media.68298100.xyz/shots/block-assistant-altb-light.webp" alt="桌面块助手 Alt+B（v2026.12.11 实机）" width="100%" /><br/><sub>块助手 Alt+B：块外 8px 非侵入微胶囊</sub></td>
<td width="33%"><img src="https://media.68298100.xyz/shots/vault-restore-wizard-light.webp" alt="跨机容灾恢复向导（v2026.12.11 实机）" width="100%" /><br/><sub>跨机容灾：多设备快照槽位对比与安全合并恢复</sub></td>
</tr>
</table>

完整说明：[40-插件联动与共享底座](https://docs.68298100.xyz/40-插件联动指南.html) · [41-AI 接入与隐私闸门](https://docs.68298100.xyz/41-AI接入指南.html)

---

## 🖥️ 外部助手（Standalone Companion）

| 项目 | 仓库 | 说明 |
| :--- | :--- | :--- |
| **思源外骨骼** | [siyuan-exoskeleton](https://github.com/xiaolv-suite/siyuan-exoskeleton) | WPF + WebView2 的 Windows 原生桌面穿透工作台与本地生态连接中枢，毫秒级全局呼出，与 8 款插件双层互补 |
| **Gety 检索连接器** | [siyuan-gety](https://github.com/xiaolv-suite/siyuan-gety) | 通过本地 HTTP API 毫秒级增量索引思源文档，在 Gety 里与本地文件、代码仓统一检索，结果一键经 `siyuan://` 跳回定位编辑 |
| **Gety IMAP 邮箱连接器** | [gety-imap-mail](https://github.com/xiaolv-suite/gety-imap-mail) | 把 163/126、QQ、Gmail、iCloud、Fastmail 与自建 IMAP 邮箱只读同步为 Gety 可搜索的 Markdown |

---

## 📦 安装

### 方式一：思源官方集市（全部 8 款）

1. 打开思源笔记，进入 **设置 → 集市 → 插件**；
2. 搜索插件中文名（如「小驴雷切」）或包名（如 `siyuan-speed-switch`）；
3. 点击 **下载** 并打开启用开关；
4. 顶栏出现插件图标与 **小驴罗盘** 入口即安装成功。

### 方式二：GitHub Release 导入（需要最新版、或集市版本滞后时）

1. 进入上方表格对应仓库，点击右侧 **Releases**；
2. 下载最新正式版 `v2026.12.11` 资产中的 **`package.zip`**；
3. 在思源 **设置 → 集市 → 下载 → 导入安装包** 直接选择 zip；
   （或解压到 `工作区/data/plugins/<插件ID>/`，确保第一层直接包含 `plugin.json`、`index.js`、`index.css`）
4. 重启思源或在「已下载」中打开开关。

> 升级：集市版直接在集市点更新；Release 版下载新 `package.zip` 覆盖即可，磁盘上的开关与配置不会复位。
>
> 卸载插件不会删除你的笔记、块与数据库。

---

## 📚 文档与版本

| 入口 | 链接 |
| :--- | :--- |
| 文档中心 | https://docs.68298100.xyz |
| 系列导读（00） | https://docs.68298100.xyz/00-系列导读.html |
| 安装与获取（01） | https://docs.68298100.xyz/01-安装与获取.html |
| 插件联动与共享底座（40） | https://docs.68298100.xyz/40-插件联动指南.html |
| AI 接入与隐私闸门（41） | https://docs.68298100.xyz/41-AI接入指南.html |
| 各仓 Releases | [github.com/xiaolv-suite](https://github.com/xiaolv-suite?tab=repositories) → 进入仓库 → Releases |

当前生态基线：**v2026.12.11**（2026-12-10），8 仓同版本发布。

---

## 💎 设计原则

1. **本地优先与隐私守门**：业务数据只写进你的思源工作区（普通文档、块、属性视图与 `data/storage/petal/`）；AI 默认关闭，密钥存宿主密钥槽，快照与诊断导出自动剥离明文密钥。
2. **顶栏收敛与极简美学**：罗盘把多插件的入口收成一颗常驻图标，其余能力按场景展开；块助手与通知都主动避让思源原生 UI。
3. **可核对的工程门禁**：每仓发版前走 CI —— 类型检查（`tsc` / `svelte-check`）、i18n 键对齐、单元与契约测试、构建与打包校验、gzip 体积预算、桌面与 390 宽移动端 UI 回归、可复现构建与打包漂移审计。
4. **数据可带走，不锁死**：状态写文档属性与思源原生数据库，跨机容灾快照可逐设备对比恢复，卸载插件数据原样保留。

---

<div align="center">

**QQ 交流群：871707735**（[交流群与社区指南](https://docs.68298100.xyz/03-交流群与社区指南.html)） ｜ 问题反馈请到对应仓库 Issues

思源笔记小驴系列插件 · 全本地 · 共享底座 · 开源透明 · MIT

</div>
