# WP-08 阶段 1：Reusable CI / Release 工作流迁移说明

> 状态：**纯模板 + 静态校验（未修改任何插件仓、未启用分支保护 / required checks）**
> 模板位置：
> - `.github/workflows/reusable-plugin-ci.yml`（两级 CI：`level-1-fast` + `level-2-full` + 可选并行 `ui-regression`）
> - `.github/workflows/reusable-plugin-release.yml`（Tag `v*` 统一发版，含无跳过开关的思源集市硬门禁）

---

## 1. Action SHA 锁定与上游版本核验表

以下 40 位 commit SHA 已于 **2026-12-23** 通过 GitHub API (`repos/<owner>/<repo>/commits/<sha>` 与 `/tags`) 实测核验，全部与 8 仓既有已验证引用或最新稳定标签一致：

| Action | 锁定 SHA | 真实标签 | 8 仓现有引用与勘误 |
| --- | --- | --- | --- |
| `actions/checkout` | `3d3c42e5aac5ba805825da76410c181273ba90b1` | `v7.0.1` | 拾遗 / 管家 / 考试 / 闪卡已用；常用 / 打卡 / 雷切为浮动 `@v4`，人脉为浮动 `@v7` |
| `pnpm/action-setup` | `73e46992e05b19abd31f2f3c20e0e7370d762115` | `v6.1.1`（原生支持 pnpm v12） | 考试 / 闪卡已用；管家 `0977fd99` 实际为较旧的 `v6.0.10`；常用 / 打卡 / 雷切为 `@v4`，人脉为 `@v6` |
| `actions/setup-node` | `8fccf151e3ba8038c300f83b40c8fd1e94f9c5ce` | `v7.2.0` | 闪卡已用（注：闪卡原注释误写 `v7.0.0`）；拾遗 / 管家 / 考试 `82076278` 实为 `v7.0.0`；常用 / 打卡 / 雷切为 `@v4`，人脉为 `@v7` |
| `actions/upload-artifact` | `cf430e030ddbb5b0abf93d22962f4752f3646cd9` | `v7.0.2` | 管家已用；常用 / 雷切为 `@v4`，人脉为 `@v7` |
| `ncipollo/release-action` | `339a81892b84b4eeb0f6e744e4574d79d0d9b8dd` | `v1.21.0` | 管家 / 考试 / 闪卡已用；**统一替代** 常用 / 打卡 / 拾遗 / 雷切 / 人脉的浮动 `softprops/action-gh-release@v2` |
| `browser-actions/setup-chrome` | `48ad923757ca74d66703209fe939badbdf80f2f4` | `v2.2.0` | 替代人脉浮动 `@v2` |

> 2026-12-29（Wave 1b）：本表已吸收 Dependabot PR #1 的 3 个 GH Actions SHA 更新（`pnpm/action-setup` v6.1.1、`actions/setup-node` v7.2.0、`actions/upload-artifact` v7.0.2）；`reusable-plugin-ci.yml` / `reusable-plugin-release.yml` 全部同步。

> 统一规范：`runs-on: ubuntu-24.04`、`node-version` 默认 `"24"`、`pnpm` 版本唯一来源为调用仓 `package.json` 的 `packageManager` 字段（`run_install: false`，不重复写死版本号）。

---

## 2. 权限、Secrets 与安全设计

| 维度 | `reusable-plugin-ci.yml` | `reusable-plugin-release.yml` |
| --- | --- | --- |
| 顶层 `permissions` | `contents: read` | `contents: read` |
| Job 级 `permissions` | 继承 `contents: read` | 仅 `release` job 提升为 `contents: write` |
| 调用仓必需 `permissions` | `contents: read` | **必须声明** `contents: write`（否则 `github.token` 无法创建 Release） |
| 自定义 Secrets | **零** | **零**（仅使用宿主注入的 `github.token`） |
| `persist-credentials` | `false` | `false`（`fetch-depth: 0` 已包含 `origin/main` 与标签引用，祖先校验无需留存凭据） |
| 注入防护 | 所有 `inputs.*` 经 `env:` 传入，绝不直接插值进 `run:` | 同左；`browser-env-var` 校验 `^[A-Z_][A-Z0-9_]*$` |
| `workflow_call` 输入上限 | **23 / 25** | **23 / 25** |
| 思源集市硬门禁 | — | **无跳过开关**，无条件执行 `node scripts/bazaar-release-preflight.mjs` |
| Tag 版本硬校验 | — | 仅允许三段 `^v[0-9]+\.[0-9]+\.[0-9]+$`，拒绝四段如 `v2026.12.34.1` |

> **重要提醒**：`uses: xiaolv-suite/.github/.github/workflows/...@main` 的调用方**只能**在 workflow YAML 中传递静态可信命令字符串，严禁将 PR 标题/分支名等不可信输入拼进 `check-command` / `build-command` / `verify-commands`。

---

### 2.1 内置离线兼容入口（Wave 1b，0 新 input）

- `reusable-plugin-ci.yml` 的 `level-1-fast` 在 `Extra fast gates` 后自动检测并运行 `scripts/check-redlines.mjs`（兼容 `.cjs`/`.js` 同名脚本；存在即跑，缺失仅 `::notice::` 跳过，不阻断旧调用方）。
- `reusable-plugin-ci.yml` 的 `level-2-full` 在 `Build` 后自动检测 `scripts/bazaar-release-preflight.mjs`：仅当脚本支持 `--stage-json` 且 `Build` 产出 `package.zip` 时，以本地空 stage 快照（`{"repos":[]}`，零网络请求）运行离线结构/清单/zip 预检（tag 取 `plugin.json` 当前版本）；缺失脚本/旧版脚本/未产出 `package.zip` 仅 `::notice::` 跳过。Release 模板的在线 stage 硬门禁保持不变。
- `workflow_call` inputs 数量在 Wave 1b 保持不变（CI 23/25、Release 22/25；O1 的 `allow-asset-dir` 合入后 Release 为 23/25）；`report-only` 灰度仍由 job 级 `continue-on-error` 统一软失败；无需修改任何旧 caller。

## 3. 八大插件仓接入参数映射表

所有插件在阶段 2 迁入时，各自保留极薄的 `.github/workflows/ci.yml` 与 `release.yml` 调用模板（`linux-zip-preflight.yml` 与拾遗 `codeql.yml` 保持独立，不在阶段 1 改动）。

### 3.1 CI 映射（`reusable-plugin-ci.yml@main`）

| 插件仓 | `node-version` / `tz` / `fetch-depth` | 浏览器与字体 | `pre-check-command` / `check-command` / `extra-fast-commands` | `build-command` / `bundle-budget-command` / `test-command` / `post-test-commands` | 特殊项 |
| --- | --- | --- | --- | --- | --- |
| **小驴管家**（试点） | `24` / `UTC` / `1` | `playwright`, `install-cjk-fonts: true`, `scripts/gh5-font-evidence.cjs` | `''` / `pnpm run check` / `''` | `pnpm run build` / `node scripts/check-bundle-budget.mjs` / `pnpm test` / `pnpm run smoke` | `artifact-path: package.zip` |
| **小驴考试** | `24` / `UTC` / `1` | `playwright-core` | `pnpm lint` / `pnpm check` / `''` | `pnpm build`（单次双段 `chunks+app`） / `pnpm run check:bundle` / `pnpm test` / `pnpm verify:package` + `pnpm release:check` | 阶段 2 可一并消除 `release.yml` 双次 build |
| **小驴闪卡** | `24` / `UTC` / `1` | `none` | `''` / `pnpm check` / `node scripts/check-i18n.mjs`、`node scripts/check-governance.mjs`、`pnpm check:docs-facts` | `pnpm build`（`app+kernel`） / `pnpm run check:bundle && node scripts/check-governance.mjs` / `pnpm test -- --run` / `''` | 纯无浏览器极速流水线 |
| **小驴拾遗** | `24` / `Asia/Shanghai` / `1` | `none` | `git diff --check` / `pnpm check` / `if [ -f docs/HANDOFF.md ]; then pnpm task:ledger -- --check; fi` | `pnpm build` / `pnpm run check:bundle` / `GLEAN_REQUIRE_DIST=1 pnpm test` / `pnpm perf:check`、`pnpm visual:check`、`pnpm check:release` | `run-provenance-check: true`；保留独立 `codeql.yml`（需 `security-events: write`） |
| **小驴打卡** | `24` / `UTC` / `0` | `playwright` | `''` / `pnpm run check` / `''` | `pnpm run build` / `pnpm run check:bundle` / `pnpm test` / `pnpm run test:mobile`、`pnpm run check:release` | `run-provenance-check: true`；`ui-regression-commands`: `node tests/accessibility-audit.test.cjs` + `node tests/visual-qa.cjs` |
| **小驴常用** | `24` / `UTC` / `1` | `playwright`, `install-cjk-fonts: true`, `scripts/gh5-font-evidence.cjs` | `pnpm run check:errors` / `pnpm run check` / `pnpm run scan` | `pnpm run build`（webpack + repack） / `pnpm run check:budget` / `pnpm test` / `pnpm run check:package`、`pnpm run test:ui` | `run-provenance-check: true`；迁入时把 `install-args` 收紧为默认 `--frozen-lockfile`（必要时灰度期暂传 `--ignore-scripts`） |
| **小驴雷切** | `24.15.0` / `UTC` / `1` | `playwright`, `chromium-wrapper: true`, `install-cjk-fonts: true`, `scripts/gh5-font-evidence.cjs` | `''` / `pnpm exec tsc --noEmit` / `pnpm repro:audit`、`pnpm run quality:audit`、`pnpm run integration:audit`、`pnpm run current-status:audit` | `pnpm run build` / `pnpm run check:bundle` / `pnpm test` / `pnpm run release:check`、`pnpm test:smoke`、`pnpm test:smoke:browser`、`pnpm test:smoke:floating-ball`、`pnpm test:smoke:layout`、`pnpm test:smoke:surface-switch` | 修复浮动 `@v4`；`repro:audit` 等若依赖 `dist/` 则放入 `post-test-commands` |
| **小驴人脉** | `24` / `UTC` / `1` | `setup-chrome`, `browser-env-var: LVCT_TEST_BROWSER`, `install-cjk-fonts: true`, `scripts/e2e/gh5-font-evidence.cjs` | `''` / `pnpm check` / `''` | `pnpm build` / `pnpm run check:bundle` / `pnpm test:unit` / `pnpm test:ecosystem:reliability`、`node scripts/check-release.mjs` | 修复浮动 `@v7/@v6/@v2`；`artifact-path: "dist/\npackage.zip\npackage.zip.sha256"`；`ui-regression-commands`: `pnpm test:ui` + `pnpm test:ui:mobile`（并行 40min） |

### 3.2 Release 映射（`reusable-plugin-release.yml@main`）

| 插件仓 | `zip-from-dist` | `checksum-mode` | `release-notes-mode` | `run-provenance` / `verify-tag-on-main` | 差异与修复点 |
| --- | :---: | --- | --- | :---: | --- |
| **小驴管家** | `true` | `sidecar` | `generated` | `false` / `true` | `post-verify-commands`: `node scripts/verify-loader-semantics.mjs` + `pnpm run smoke`；`bundle-budget-command`: `node scripts/check-bundle-budget.mjs` |
| **小驴考试** | `false` | **`sha256sums`**（`SHA256SUMS`） | `generated` | `false` / `true` | **修复双次 `pnpm build`**（改为单次 build 后跑 `pnpm guard` + `pnpm verify:package` + `pnpm release:check`） |
| **小驴闪卡** | `false`（建议保留确定性 zip；若复刻旧 CI `zip -r` 覆盖行为可设 `true`） | `sidecar` | **`summary`** | `false` / `true` | `verify-commands` 含 `pnpm check` / `pnpm test -- --run` / `pnpm check:docs-facts` / `node scripts/check-governance.mjs`；同步改 `tests/topic158-cards-sidecar-format.spec.ts` |
| **小驴拾遗** | `false` | `sidecar` | `generated` | `true` / `true` | `tz: Asia/Shanghai`；`GLEAN_REQUIRE_DIST=1 pnpm test`；`extra-release-assets: dist/index.js,dist/index.css,plugin.json` |
| **小驴打卡** | `false` | `sidecar` | `generated` | `true` / `true` | `extra-release-assets: dist/index.js,dist/index.css,plugin.json` |
| **小驴常用** | `false` | `sidecar` | **`script`** | `true` / `true` | `release-notes-script: 'node scripts/extract-release-notes.cjs "${GITHUB_REF_NAME#v}"'`；替代 `softprops/action-gh-release@v2` |
| **小驴雷切** | `false` | **`bare-hex`**（裸 64 hex） | `generated` | `false` / `true` | `post-verify` 后自动刷新 `bare-hex` sidecar（修复 `repro:audit` 双次构建覆盖 `package.zip`）；`verify-commands` 含 `node scripts/release-version-preflight.cjs` + `pnpm verify:release`；`post-verify-commands` 含 `SW_REQUIRE_PACKAGE=1 node --test tests/host/package-integrity.test.cjs tests/host/final-package-audit.test.cjs`；同步改 8 个 `tests/host/*.test.cjs` |
| **小驴人脉** | `false` | `sidecar` | **`changelog`** | `false` / `true` | `browser-mode: setup-chrome` + `LVCT_TEST_BROWSER`；`verify-commands` 显式列出 `pnpm test:unit` + `pnpm test:ecosystem:reliability`，`post-verify-commands` 跑 `node scripts/check-release.mjs`；保留 `.github/release.yml`；同步改 `tests/ci-release-wiring.test.mjs` |

### 3.3 调用方最简示例（以小驴管家 `ci.yml` / `release.yml` 灰度为例）

```yaml
# .github/workflows/ci-reusable-canary.yml（非必过影子灰度）
name: CI Reusable Canary
on:
  pull_request:
  workflow_dispatch:
permissions:
  contents: read
jobs:
  reusable:
    uses: xiaolv-suite/.github/.github/workflows/reusable-plugin-ci.yml@main
    with:
      plugin-name: siyuan-home
      browser-mode: playwright
      install-cjk-fonts: true
      cjk-evidence-script: scripts/gh5-font-evidence.cjs
      bundle-budget-command: node scripts/check-bundle-budget.mjs
      post-test-commands: pnpm run smoke
      artifact-path: package.zip
      report-only: false # 影子 workflow 不加入 required checks 时，保留真实红绿更利于观测
```

```yaml
# .github/workflows/release.yml（阶段 2 切换目标）
# 重要：不要在 caller 顶层再声明 concurrency: group: release-${{ github.ref }}！
# reusable-plugin-release.yml 已内置同组串行并发控制；caller 重复声明会触发
# GitHub Actions 死锁取消（2026-12-23 siyuan-home run 51295027502 实测）。
name: Create Release on Tag Push
on:
  push:
    tags: ["v*"]
permissions:
  contents: read
jobs:
  release:
    permissions:
      contents: write
    uses: xiaolv-suite/.github/.github/workflows/reusable-plugin-release.yml@main
    with:
      plugin-name: siyuan-home
      browser-mode: playwright
      install-cjk-fonts: true
      cjk-evidence-script: scripts/gh5-font-evidence.cjs
      zip-from-dist: true
      bundle-budget-command: node scripts/check-bundle-budget.mjs
      verify-commands: |-
        pnpm check
        pnpm test
      post-verify-commands: |-
        node scripts/verify-loader-semantics.mjs
        pnpm run smoke
```

### 3.4 `dry-run` 无升版演练用法与 2026-12-23 模板修复说明

针对 `2026.12.37` 发版前预演，本模板已合入 4 项修复（`fix/wp08-release-template-gaps`，`inputs` 21 → **22/25**；O1 的 `allow-asset-dir` 合入后为 **23/25**）：
1. **post-verify 校验和保证（0 新 input）**：在 `post-verify-commands` 后、`Verify release provenance` 与 `Prepare release asset list` 前复核/刷新 sidecar——`run-provenance: true` 或 `checksum-mode: skip` 时只校验不覆盖（防静默篡改）；`sidecar` / `sha256sums` / `bare-hex` 按原格式重写并打印日志（解决雷切 `repro:audit` 双次构建覆盖 `package.zip`）。
2. **`dry-run: boolean`（默认 `false`）**：通过 `workflow_dispatch` 触发并传 `dry-run: true`，即可在不升版、不打 tag、不建 Release 下跑完构建/产包结构/校验和/预算/验证/provenance 校验，并把 `package.zip` + sidecar（及可选 `release-provenance.json` / `release-notes.md`）作为 `release-dry-run-artifacts` 上传（保留 7 天）：
   - `bazaar-release-preflight.mjs` 正式 tag 模式**完全不动（硬门禁）**；仅 `dry-run: true` 时传当前清单版本 `--tag v<version>` 且只放行唯一码 `bazaar-version-not-greater`，其它任一 `bazaar-*` 问题仍 fail。
   - `release-provenance.mjs` 在 `dry-run` 下省略 `--tag`（走自带 `tag-skip`，仍核对 commit / dist / zip / sidecar）。
   - `extract-release-notes.cjs`（`常用`）、`release-version-preflight.cjs`（`雷切`）及 `changelog`/`summary` 预览在 `dry-run` 下使用当前清单版本做安全预览，3 个 `ncipollo/release-action` 步骤全部受 `!inputs.dry-run` 保护。
3. **`origin/main` 防御拉取**：`verify-tag-on-main: true` 前先尝试 `git fetch --no-tags origin refs/heads/main:refs/remotes/origin/main`（失败仅告警并回退至既有 `origin/main` ref，仍要求 ref 存在且包含 tag commit）。
4. **Release 元数据对齐**：3 个 `ncipollo/release-action` 步骤显式传 `tag: ${{ github.ref_name }}` 与 `name: ${{ github.ref_name }}`；`summary` 模式补回独立宿主验收提示句。

调用示例（`workflow_dispatch` 演练分支；**同样禁止在 caller 顶层声明 `concurrency: group: release-${{ github.ref }}`**）：

```yaml
on:
  push:
    tags: ["v*"]
  workflow_dispatch:
    inputs:
      dry-run:
        type: boolean
        default: true
permissions:
  contents: read
jobs:
  release:
    permissions:
      contents: write
    uses: xiaolv-suite/.github/.github/workflows/reusable-plugin-release.yml@main
    with:
      plugin-name: siyuan-home
      dry-run: ${{ github.event_name == 'workflow_dispatch' }}
```

> **防再犯规则（2026-12-23 管家 run `51295027502` 实测）**：
> - `reusable-plugin-release.yml` 自身已声明 `concurrency: group: release-${{ github.ref }}`（`cancel-in-progress: false`）；调用方（caller）**严禁**在顶层复制同组 `concurrency` 块，否则 GitHub Actions 启动即死锁取消（0 jobs）。
> - 后续 7 仓迁移时一律删除原 `release.yml` 的顶层 `concurrency` 块（如 `小驴雷切` 同步改 `tests/host/ci-gate-consistency.test.cjs` 改为断言模板/无同组重复声明，避免 caller 复制）。
> - 若某插件运行期需保留 `asset/`（如 `siyuan-home` 的 `src/core/pinyin.ts` 加载 `asset/pinyin-dict.json`），caller 用 `verify-archive-layout: true` + `allow-asset-dir: true`（推荐；`dot` 条目仍一律拒绝，`bazaar-release-preflight.mjs` 仍无条件强检根文件与 dotfiles）；旧模板未升级前可临时 `verify-archive-layout: false`。

### 3.5 `allow-asset-dir`（O1 方案 A，2027-01-02 孙堃批准）

- **背景**：`common` / `contacts` / `exam` / `home` / `speed` 5 仓发行包顶层含 `asset/`（如 home 的 `asset/pinyin-dict.json`），模板原先 `verify-archive-layout` 写死拒绝 `asset/`，导致 5 仓只能把整步设为 `false`。实测 v2027.1.0 这 5 仓 Release zip 仅多 `asset/`、0 个 dot 条目，`bazaar-release-preflight.mjs` 也不拒绝 `asset/`。孙堃批准方案 A（根仓 msg#24449）。
- **模板改动（1 个新 input，Release 22→23/25，默认 `false` 向后兼容）**：仅当 `verify-archive-layout: true` 且 `allow-asset-dir: true` 时放行顶层 `asset/` 目录；dot-prefixed 条目仍一律拒绝，根 `plugin.json` / `index.js` 检查与 bazaar 硬门禁不变。
- **5 仓 caller 迁移**：`release.yml` 改为 `verify-archive-layout: true` + `allow-asset-dir: true`（先合模板 PR，再合 caller PR，避免空窗）。

推荐切换顺序：① 本仓模板 PR 合并 → ② `siyuan-home` 试点 `workflow_dispatch dry-run: true` → ③ Wave 1 `lv-cards`（1 测试）→ `exam`（等 `fix/exam-dialog-focus-timer` 收口后）→ `glean` → ④ Wave 2 `checkin` → `common` → ⑤ Wave 3 `contacts`（1 测试）→ `speed-switch`（8 host 测试）→ ⑥ 正式 `2026.12.37` 升版、`release.py bazaar-check/tag` 与回写 `release-manifest.json`。

---

## 4. 灰度迁移路线（管家 report-only → enforce → 8 仓铺开）

1. **阶段 1（本单，已完成模板）**：公开仓 `xiaolv-suite/.github` 新增两级 reusable 模板与本迁移文档；零插件仓改动、零分支保护变更。
2. **阶段 2A — 管家试点（report-only 灰度）**：
   - 在 `xiaolv-home` 新增非必过影子 `ci-reusable-canary.yml`（先**不替换**原 `ci.yml`、不加入 `required_status_checks`）；若合入主 `ci.yml` 观测也可暂传 `report-only: true`（在 reusable job 内软失败并写 Step Summary 告警；GitHub Actions 不允许在调用方 `uses:` job 上直接写 `continue-on-error`）。
   - 连续观察 2–3 个 PR：对比耗时、缓存命中、GH5 字体证据产物、budget 与 `smoke` 退出码。
3. **阶段 2B — 管家 enforce 切换**：
   - 切主 `ci.yml` / `release.yml` 指向 reusable 模板（保留一次 `workflow_dispatch` 或真实发版演练核对 `package.zip` + `package.zip.sha256` 资产与集市预检日志），下线影子文件，再为 `main` 启用 `required_status_checks`（先 `strict: false` → 稳定后 `strict: true`）。
4. **阶段 2C — 其余 7 仓分批接入**：
   - **第一批（低风险，已 SHA-pin）**：`siyuan-lv-cards`、`siyuan-exam`（顺便消除双次 build）、`siyuan-glean`。
   - **第二批（含 GH2 provenance / UI 回归）**：`siyuan-checkin`、`xiaolv-common`（顺便补 `dependabot.yml` 并核实 `--frozen-lockfile`）。
   - **第三批（高收益修复浮动引用与 softprops）**：`siyuan-speed-switch`、`siyuan-contacts`。

---

## 5. Dependabot 分组与冷却建议

现状盘点（阶段 1 只读）：
- `小驴常用`：缺失 `.github/dependabot.yml`。
- `小驴打卡`：`package-ecosystem` 写了 `pnpm`（GitHub Dependabot 对 `pnpm-lock.yaml` 标准生态标识为 `npm`，建议迁移时核对改为 `npm`）。
- 其余 6 仓存在频率不一（`weekly` / `monthly`）、分组缺失（管家 / 考试 / 闪卡 / 雷切未设 `groups`）的漂移。

建议统一模板（待阶段 2 经 lead 批准后下发）：

```yaml
version: 2
updates:
  - package-ecosystem: "npm"
    directory: "/"
    target-branch: "main"
    schedule:
      interval: "weekly"
    cooldown:
      default-days: 7 # 避免刚发布 0-day 的依赖立即进入 PR
    open-pull-requests-limit: 5
    labels: ["dependencies", "npm"]
    groups:
      npm-minor-patch:
        update-types: ["minor", "patch"]
        exclude-patterns: ["siyuan"]
    ignore:
      - dependency-name: "*"
        update-types: ["version-update:semver-major"]

  - package-ecosystem: "github-actions"
    directory: "/"
    target-branch: "main"
    schedule:
      interval: "monthly"
    open-pull-requests-limit: 3
    labels: ["dependencies", "github-actions"]
    groups:
      github-actions:
        patterns: ["*"]
```

> `xiaolv-suite/.github` 本仓在阶段 2 同样可加入仅包含 `github-actions` 的 `dependabot.yml`，以自动维护两份 reusable 模板的 SHA pin；注意 8 仓通过 `@main` 引用时，集中升级一处即全生态生效，因此 `.github` 的 Actions 升级 PR 必须经管家试跑通过后合并。

---

## 6. 分支保护与 Required Checks API 操作计划（阶段 1 不执行）

**当前只读基线**（2026-12-23 `gh api` 实测）：
- `xiaolv-suite/siyuan-home`：已开启 `main` 分支保护（`required_approving_review_count: 1`, `dismiss_stale_reviews: true`, `required_conversation_resolution: true`, `enforce_admins: false`, `allow_force_pushes: false`, `allow_deletions: false`），且已启用 tag ruleset `protect-release-tags`；**尚未配置 `required_status_checks`**。
- `xiaolv-suite/.github`：当前未开启分支保护（HTTP 404）。

**后续阶段 2B 启用 `required_status_checks` 的精确 API 模板**（GitHub Actions 调用 reusable workflow 后，check run 上下文名称格式为 `<caller_job_name> / <reusable_job_name>`，须以管家试点首次实跑为准核对）：

```bash
# 仅作阶段 2B 审批后执行参考（stage 1 禁止执行）
gh api -X PUT repos/xiaolv-suite/siyuan-home/branches/main/protection/required_status_checks \
  --input - <<'EOF'
{
  "strict": false,
  "checks": [
    { "context": "ci / Level 1 - Fast Gates" },
    { "context": "ci / Level 2 - Full Gates" }
  ]
}
EOF
```

稳定运行 1–2 周后再将 `"strict": true` 打开（确保 PR 合并前包含最新 `main`）；同时建议给 `xiaolv-suite/.github` 的 `main` 也加上分支保护（PR + 禁止 force push），避免单点误改影响全部 8 仓 CI/发版。

---

## 7. 待 lead 确认项（进入阶段 2 前）

1. **公开 `.github` 可见性与组织 Actions 策略**：`xiaolv-suite/.github` 当前为 `PUBLIC`（私仓可直接调用其 reusable workflows），请确认组织级 Actions 策略允许复用外部/本组织工作流，且无需对 `xiaolv-suite/.github` 立即开分支保护或先开 PR 保护。
2. **Required checks 上下文与严格度**：确认是否按 `Level 1 - Fast Gates` + `Level 2 - Full Gates`（人脉另加 `Level 2 - UI Regression`）设必过，以及灰度期是否先 `strict: false`。
3. **Secrets 核验**：本方案**不需要任何自定义 org/repo secret**（发布仅使用 `github.token`）。请确认 8 仓 Settings → Actions → General 中 Workflow permissions 没有被限制到阻止 job 级 `permissions: contents: write`。
4. **小驴雷切 `node-version` 与常用 `install-args`**：是否将雷切从 `24.15.0` 对齐为 `"24"`、将常用 CI 安装从 `--ignore-scripts` 对齐为 `--frozen-lockfile`。
5. **小驴拾遗 `check-command` / `repro:audit` 等小差异**：阶段 2 切换时由各仓 owner 核对每条命令在 `ubuntu-24.04` 下的实跑结果（尤其是雷切 `repro:audit` 是否依赖前置 `build`）。
6. **Dependabot `cooldown` 支持**：确认启用 7 天 `cooldown` 参数及是否同步下发至 `小驴常用` 与修正 `小驴打卡` 的 `package-ecosystem: pnpm` → `npm`。
