# 本仓库说明与升级指南（main 模型）

本仓库 `main`（`~/project/pi`）= 上游最新 tag（当前 v1.12.0）+ 少量本地提交（1 个功能：cursor-first prompt history navigation；其余为文档）。
`~/.zshrc` 的 `pi()` 固定指向 `$HOME/project/pi/pi-test.sh`，**升级不需要改 zshrc**；改代码立即生效，无需构建。

## 与上游的唯一行为差别：光标优先的历史导航

设置项 `editorHistoryCursorFirst`（pi 默认 `true`，可在 `/settings` 或 `settings.json` 关闭）。
设为 `false` 时行为与上游逐分支等价（真值表穷举验证：84 种状态组合零差异）。

| 状态 | 上游 | 本地（默认 true） |
|---|---|---|
| 空编辑器按 ↑ | 切历史 | 同上游 |
| 有草稿、光标行中按 ↑ | 先跳行首 | 同上游 |
| **浏览历史中、首行、光标不在行首按 ↑** | **立刻切上一条** | **先移到行首，再按才切** |
| **浏览历史中、末行、光标不在行末按 ↓** | **立刻切下一条/退出** | **先移到行末，再按才切** |

未改动：`navigateHistory()` 状态机、`historyDraft` 草稿快照与恢复、专用历史键（`tui.editor.historyPrevious/historyNext`，不受光标位置影响）。

## 设计理念

1. **单一闸门，不改流程**。所有差异收敛在私有谓词 `Editor.shouldSwitchHistory(direction)`（`packages/tui/src/components/editor.ts`）。历史导航状态机零改动，`false` 即上游。
2. **分层默认值**。TUI 库（`pi-tui`，独立发布包）默认 `false` 保持上游行为，不伤害其他消费者；pi 产品默认 `true` 收敛在 `SETTINGS_DEFAULTS.editorHistoryCursorFirst`（`packages/coding-agent/src/core/settings-defaults.ts`），settings-manager 与 schema 共享同一来源。tui 的 JSDoc 只说 "applications can opt in"，不引用 coding-agent 内部符号。
3. **与上游模式同构**。复刻 `paddingX` 的接线方式：构造参数 + `applyRuntimeSettings()` 重应用 + `EditorComponent` 可选 setter + 扩展替换编辑器时复制 + `/settings` 面板回调。同步点共 4 处，各有独立必要路径（构造初值 / rebind / `setCustomEditorComponent` 不经过 applyRuntimeSettings / 面板即时生效），不要为了减点数去改上游函数结构。
4. **产物同步**。`schemas/settings.schema.json` 由 `npm -C packages/coding-agent run generate:schemas` 生成（v1.6.0 起根目录没有这个脚本），改 schema 源后必须重新生成，否则编辑器 `$schema` 校验不认新字段。
5. **有意取舍**：不写 `CHANGELOG.md`（上游高频改动文件，fork 本地条目每次合并都要手动解冲突）。

## 历史遗留（旧 main，2026-10-26 废弃，仅 reflog 可救）

- `packages/ai/src/utils/retry.ts` 裸 `"temporarily unavailable"` 重试：网关会报不带 `service` 前缀的文案，上游正则匹配不到。若仍需要，在 `RETRYABLE_PROVIDER_ERROR_PATTERN` 里加一行 `"temporarily unavailable"` 即可（非重试名单先于它判断，不会误伤 ChatGPT 订阅类报错）；上游自己的状态码边界正则 `(?<![a-z0-9])(?:429|...)` 更优，勿用旧裸码。
- `LOCAL_DEV_MACOS.md`、`README.local.md`：内容已并入本文档。
- `package.json` build 顺序调整：无必要（telemetry 无依赖），弃用。

## 升级流程（中间分支 → 移动 main → 推送 → 删中间分支）

自始至终只有一条 `main`（本地与 fork 同步）；`vX.Y.Z-local` 只是每次升级的**临时中间分支**，验证完成即删，从不推送。

1. **建中间分支**（用 worktree，不打扰正在运行的会话）：
   ```bash
   cd ~/project/pi
   git status --short                                # main 必须干净
   git fetch upstream --tags
   git worktree add ~/project/pi-vX.Y.Z-local -b vX.Y.Z-local vX.Y.Z
   cd ~/project/pi-vX.Y.Z-local
   npm ci
   npm --prefix packages/ai run generate-models   # 生成 providers/data（gitignore，npm ci 不产出，测试会缺模块）
   ```
   > 本机直连 OpenRouter 会 `ECONNRESET`（系统代理在 127.0.0.1:7897），`generate-models` 需加前缀 `HTTPS_PROXY=http://127.0.0.1:7897 HTTP_PROXY=http://127.0.0.1:7897 NODE_USE_ENV_PROXY=1`；`npm run build` 内含 `generate-models`，同理。
2. **迁移与重审**（中间分支上做，核心思想：以新代码最好的方式重新实现，不搬补丁）：
   - 参考旧实现：`git diff <旧tag> main -- <files>`，逐处重审：谓词逻辑、面板 splice 链、`SETTINGS_DEFAULTS`、schema 生成产物
   - 先确认上游没有自己实现（`git grep -i 'historyCursor\|cursorFirst'`），且 `cursorUp/cursorDown` 段、`applyRuntimeSettings` 有无结构变化
   - 提交单个 feature commit，并更新本文档（版本号、流程、改进记录）
3. **验证清单**（全部通过后再继续，commit 时 pre-commit 会再跑一遍全家桶）：
   ```bash
   cd packages/tui && node --test test/*.test.ts            # 含上游 #5789 回归用例
   cd ../coding-agent && npx vitest run test/settings-manager.test.ts test/settings-selector.test.ts
   npx tsc -p tsconfig.build.json --noEmit                  # tui 与 coding-agent 各一次
   npx biome check --write <改动文件>
   npm -C packages/coding-agent run generate:schemas       # 确认 settings.schema.json 无 diff（v1.6.0 起根目录没有此脚本）
   # 冒烟：PI_CODING_AGENT_DIR=<临时目录> node --import <resolver> packages/coding-agent/src/cli.ts --version
   ```
   自 v1.5.0 起，coding-agent 的测试需要新建的 `packages/schema`（`@earendil-works/pi-schema`）已构建：vitest 不走 `source` 导出条件，缺 `dist` 会报 `Failed to resolve entry for package "@earendil-works/pi-schema"`。仓库根先跑 `npm run build`（既产 dist 也顺带验证全包 tsc），再跑上面两项 tsc 检查（直接 `tsc` 会因 tui/ai 缺 dist 报 `TS2307`）。
   顺序要求：`npm run build` 必须在**补丁落地之后**跑（步骤 2 之后）。coding-agent 用 pi-tui 的 `dist/*.d.ts` 取 `CustomEditorOptions` / `EditorComponent` 类型，先建后打补丁会报 `TS2353`/`TS2339 ... historyCursorFirst` 一类假错，此时只需 `npm --prefix packages/tui run build` 后重跑。
4. **移动 main 并推送 fork**（fork 的 main 始终 = 最新上游 tag + 本地提交）：
   ```bash
   git -C ~/project/pi switch main
   git -C ~/project/pi reset --hard vX.Y.Z-local
   npm ci --prefix ~/project/pi && npm --prefix ~/project/pi/packages/ai run generate-models
   git -C ~/project/pi push --force-with-lease origin main
   ```
5. **重启 pi**（运行中的会话继续用启动时的代码），然后清理中间分支：
   ```bash
   git -C ~/project/pi worktree remove ~/project/pi-vX.Y.Z-local
   git -C ~/project/pi branch -D vX.Y.Z-local
   ```

分支纪律：仓库长期只有 `main` 一条本地分支。不建 backup 分支（旧历史需要时从 `git reflog` 找）；不建 `upstream-vX.X` 本地分支，上游代码一律用 tag 引用；临时 worktree/中间分支验证完即删。

## 从零设置（全新 Mac）

前置：Homebrew、Git、Node ≥ 22.19。

```bash
# 1. 克隆自己的 fork（已含 main），配 upstream
git clone <你的 fork> ~/project/pi
git -C ~/project/pi remote add upstream https://github.com/earendil-works/pi.git

# 2. 依赖
cd ~/project/pi && npm ci && npm --prefix packages/ai run generate-models

# 3. 配置目录（首次）
mkdir -p ~/Documents/pi_config
```

`~/.zshrc` 写一次、以后不再改（配置统一放自定义目录，不碰默认 `~/.pi/agent`）：

```zsh
export PI_CODING_AGENT_DIR="$HOME/Documents/pi_config"
export PI_ASK_USER_DISPLAY_MODE=inline

pi() {
  PI_CODING_AGENT_DIR="$HOME/Documents/pi_config" \
    "$HOME/project/pi/pi-test.sh" "$@"
}
```

验证：`source ~/.zshrc && type pi && pi --version`。

说明：`pi-test.sh` 被 git 跟踪且保留可执行位，检出即用；函数内重复传 `PI_CODING_AGENT_DIR` 是为了显式覆盖，防止外部环境变量漂移。

## 改进记录

- **2026-12-29（v1.12.0 重实现）**：v1.10.0→v1.12.0 上游 3929 个提交（含中间 tag v1.11.0），补丁涉及的 13 个文件里 6 个有变化，且全部落在本补丁逻辑点之外：`editor.ts`（531 行）是 visual layout 缓存重构（新增 `VisualLayout` / `getVisualLayout`，`isOnFirstVisualLine`/`isOnLastVisualLine` 接口保留，仅内联改用 layout），外加 autocomplete `removedTrigger` 与 completionView 重构，`navigateHistory`/`historyDraft`/`cursorUp`/`cursorDown` 段与 `state.cursorCol` 语义未变；`interactive-mode.ts`（117 行）集中在 compaction notice、外部编辑器、selector 返回时 invalidate、showLinkUrls 等无关改动，5 处 wiring 点（构造初值 / `applyRuntimeSettings` / `setCustomEditorComponent` / 面板 config / 面板回调）周边未动，仅整体行号偏移；`settings-defaults.ts` / `settings-manager.ts` / `settings-schema.ts` / `docs/settings.md` 只新增 `markdown.showLinkUrls`；`settings-selector.ts`（+18）只新增 show-link-urls 项与精简 thinking 描述；`docs/keybindings.md`、`editor-component.ts`、`settings-manager.test.ts`、`settings-selector.test.ts` 与 v1.10.0 逐字节一致。上游仍未实现本功能（`git grep historyCursor\|cursorFirst` 零命中）。`git apply --3way` 13 个文件全部 clean，零冲突，无逻辑调整。v1.10.0 的 cherry-pick 热修 `7175d0663`+`49f07ad83`+`6744d7d57` 已随 v1.12.0 合入，本次起删除该独立提交。验证：tui 1261 测试（1260 通过 / 1 跳过），coding-agent `settings-manager` + `settings-selector` 68 通过，`npm run build` 通过，两个 `tsc --noEmit` 干净，`npm run check` exit 0（biome 零修复），`generate:schemas` 无 diff，`--version` 冒烟输出 1.12.0。
- **2026-12-18（v1.10.0 重实现）**：v1.8.0→v1.10.0 上游 1879 个提交（含中间 tag v1.9.0 / v1.9.1），补丁涉及的 13 个文件里只有 7 个有变化，且全部落在本补丁逻辑点之外：`editor.ts`、`editor-component.ts`、`settings-selector.ts`、`settings-selector.test.ts`、`docs/keybindings.md` 与 v1.8.0 逐字节一致；`settings-defaults.ts` / `settings-manager.ts` 只新增 `radiusIntroShown`、把 `codemode.inlineBudget` 默认值 3000→0，本补丁的 `editorHistoryCursorFirst` 位置未动；`settings-schema.ts` 新增 `radiusIntroShown`，`docs/settings.md` 只改 codemode 两行；`interactive-mode.ts`（+81/−24）集中在 Radius intro、模型搜索 penalty、登录文案等无关改动，5 处 wiring 点（构造初值 / `applyRuntimeSettings` / `setCustomEditorComponent` / 面板 config / 面板回调）周边未动，仅整体行号偏移。上游仍未实现本功能（`git grep historyCursor\|cursorFirst` 零命中）。`git apply --3way` 12 个文件全部 clean，零冲突，应用后与旧补丁逐行一致（仅 `@@` 行号差异）。v1.8.0 的 cherry-pick 热修 `ab8525f0c`（`mistral-large-2512`）已随上游 tag 合入，本次起删除该独立提交。新踩坑：models.dev 实时目录又下架了 OpenAI `gpt-5`/`gpt-5-mini`/`gpt-5-nano`/`gpt-5-pro` 与 z.ai `glm-5.2`，v1.10.0 tag 自带测试的 `getModel` 字面量在重新 `generate-models` 后导致根 `tsc` 报 TS2345（与本补丁无关）；cherry-pick 上游 tag 后的三个官方修复 `7175d0663`（`gpt-5.4-mini` 等，去掉 schema `showLinkUrls` 片段）、`49f07ad83`（z.ai 测试改用仍收录的 GLM）、`6744d7d57`（Cloudflare BYOK 用例从目录取最便宜模型），合并为独立热修提交放在 feature 之前，下个上游 tag 包含后可删。另：`generate-models` 直连 OpenRouter `ECONNRESET`（本机系统代理 127.0.0.1:7897），需 `HTTPS_PROXY=http://127.0.0.1:7897 NODE_USE_ENV_PROXY=1` 才能跑通。验证：tui 1217 测试（1216 通过 / 1 跳过），coding-agent `settings-manager` + `settings-selector` 68 通过，`npm run build` 通过，两个 `tsc --noEmit` 干净，`generate:schemas` 仅新增 `editorHistoryCursorFirst` 无其他 diff，biome 零修复，`--version` 冒烟输出 1.10.0。
- **2026-12-08（v1.8.0 重实现）**：v1.7.0→v1.8.0 上游 1368 个提交，补丁涉及的 13 个文件里只有 3 个有变化，且全部落在本补丁逻辑点之外：`editor.ts` 仅把 `shift+backspace`/`shift+delete` 的硬编码匹配从 `handleInput` 移除（上游改到 keybindings 默认值里，配套 `docs/keybindings.md` 表格两行）；`interactive-mode.ts`（+105/−49）集中在 usage session 渲染、resume 参数、默认 provider 判断等无关改动，5 处 wiring 点（构造初值 / `applyRuntimeSettings` / `setCustomEditorComponent` / 面板 config / 面板回调）周边未动，仅整体行号偏移。其余 10 个文件（含 `settings-defaults`、schema 源与产物、`navigateHistory` 所在的 `editor.ts` 历史段）与 v1.7.0 逐字节一致。上游仍未实现本功能（`git grep historyCursor\|cursorFirst` 零命中）。`git apply --3way` 13 个文件全部 clean，零冲突；应用后与旧补丁逐行 diff 仅 `@@` 行号差异。新踩坑：models.dev/OpenRouter 实时目录已下架 `mistralai/mistral-large` 别名，v1.8.0 tag 自带的 `test/context-overflow.test.ts` 引用它导致 pre-commit 根 tsc 报 TS2345（与本补丁无关，上游 origin/main 同样中招）；cherry-pick 上游 tag 后的官方修复 `ab8525f0c`（改用 `mistral-large-2512`，单行），作为独立提交放在 feature 之前，下个上游 tag 包含后可删。验证：tui 1201 测试（1200 通过 / 1 跳过），coding-agent `settings-manager` + `settings-selector` 67 通过，`npm run build` 通过，两个 `tsc --noEmit` 干净，`generate:schemas` 无 diff，biome 10 文件零问题，`--version` 冒烟输出 1.8.0。
- **2026-11-28（v1.7.0 重实现）**：v1.6.0→v1.7.0 上游 896 个提交，补丁涉及的 13 个文件里 9 个有变化，但全部落在本补丁逻辑点之外：`editor.ts`（+105）集中在 autocomplete 提交路径（新增 `applySelectedCompletion()`、`confirmAutocomplete()` 拆解）与 `addToHistory` 的重复项去重（命中已有项先 splice），`cursorUp/cursorDown` 分支、`navigateHistory`、`historyDraft`、`applyRuntimeSettings`、`paddingX` 段与 v1.6.0 逐字节一致；`settings-defaults.ts` 只是把 `showCacheMissNotices`/`enableInstallTelemetry` 换成 `notices.*` 子对象，本补丁的 `editorHistoryCursorFirst` 位置未动；`settings-manager`/`settings-schema`/`settings-selector`/`interactive-mode` 的改动均未触及 5 处 wiring 与面板 splice 链形状。上游仍未实现本功能。`git apply --3way` 12 个文件 clean，唯一冲突在 `test/settings-selector.test.ts`（上游在同一锚点新增 `/settings` notices 子菜单测试），两边测试共存即可。验证：tui 1186 测试（1185 通过 / 1 跳过），coding-agent `settings-manager` + `settings-selector` 67 通过，`npm run build` 通过，`npm run check` 2718 文件零问题，`generate:schemas` 无 diff，本功能套件 9/9，`--version` 冒烟输出 1.7.0。
- **2026-11-23（v1.6.0 重实现）**：v1.5.2→v1.6.0 上游 368 个提交，补丁涉及的 13 个文件里只有 `packages/tui/src/components/editor.ts` 有变化（+13/−2），且全部集中在 autocomplete / slash 命令上下文（新增 `isInSlashCommandNameContext()` 私有谓词，修「路径或参数菜单被误当成命令名提交」），`cursorUp/cursorDown` 分支、`shouldSwitchHistory()`、`applyRuntimeSettings`、`SETTINGS_DEFAULTS` 与面板 splice 链结构均未变；上游仍未实现本功能。补丁按原结构平移（`git apply --3way` 13 个文件全部 clean），无逻辑调整。验证：tui 1170 通过 / 1 跳过，coding-agent 62 通过（含本补丁新增 5 条），两个 `tsc --noEmit` 干净，`generate:schemas` 无 diff，biome 无改动，`--version` 冒烟输出 1.6.0。新踩坑：`generate:schemas` 自 v1.6.0 起只在 `packages/coding-agent` 里，根目录无此脚本。附带：`generate-models` 后内置 `zai` / `zai-coding-cn` 目录已含 `glm-5.4`（models.dev 2026-11-23 收录：1M 上下文 / 131072 输出 / text+image 输入）。
- **2026-11-12（v1.5.2 重实现）**：v1.5.1→v1.5.2 上游 22 个提交，补丁涉及的 14 个文件里只有 `interactive-mode.ts` 有变化（+63/−30），且全部集中在 `MissingSessionCwdError` 的恢复/导入交互（新增 fork 选项与 `switchToForkedSession`），5 处接线点（构造参数 / `applyRuntimeSettings` / `setCustomEditorComponent` / 面板 config / 面板回调）各自周边未动；`editor.ts` 的 `cursorUp/cursorDown`、`shouldSwitchHistory()`、`settings-defaults`、schema 源与产物均无变化。因此补丁按原结构重放，`git diff` 对比新旧两次的代码补丁只有 hunk 行号差异（`interactive-mode.ts` 因上游改动整体下移几行）。验证：tui 1138 通过 / 1 跳过，coding-agent 62 通过，两个 `tsc --noEmit` 干净，`generate:schemas` 无 diff，`--version` 冒烟输出 1.5.2。新踩坑：build 顺序（见验证清单末条）。
- **2026-11-10（v1.5.1 重实现）**：上游 373 个提交里，补丁涉及的 14 个文件只有 4 个有变化，且都不是本补丁的逻辑点：`editor.ts` 只改了 paste marker 的一行（`suffixGroup ?? ""`），`settings-defaults.ts` / `settings.schema.json` 只改 `cacheWarming` 默认值（`streaming` → `idle`），`interactive-mode.ts` 的 188 行是会话绑定、登录命令等无关改动，5 处 wiring 位置与形状未变。因此 `shouldSwitchHistory()` 谓词、面板 splice 链、`SETTINGS_DEFAULTS` 与 schema 生成产物按原结构重放，无逻辑调整；`cursorUp/cursorDown`、`navigateHistory`、`historyDraft` 段与 v1.5.0 逐字节一致，旧的真值表等价性验证继续成立（`false` 时与上游逐分支等价）。验证：tui 1138 通过 / 1 跳过，coding-agent 62 通过，两个 `tsc --noEmit` 干净，`generate:schemas` 无 diff，`--version` 冒烟输出 1.5.1。
- **2026-11-05（v1.5.0 重实现）**：上游把工具参数校验换成新包 `pi-schema`（`packages/schema`），`editor.ts` 只多了 `capturesViewportInput` 与 autocomplete 的 pageUp/pageDown 处理，`cursorUp/cursorDown` 分支与 `applyRuntimeSettings`、面板 splice 链结构均未变，因此补丁按原结构逐处重实现（`shouldSwitchHistory()` 谓词 + 5 处 wiring + schema 再生成），无逻辑调整。新增构建前置：coding-agent 测试依赖 `pi-schema` 的 `dist`，验证前先 `npm run build`。
- **2026-10-26（v1.4.0 重实现）**：
  - 判定逻辑从两段内联条件抽为 `shouldSwitchHistory()` 谓词，两方向语义一致、可穷举验证；
  - 默认值收敛到 `SETTINGS_DEFAULTS` 单一来源；
  - 补齐 `schemas/settings.schema.json` 再生成（旧版遗漏）；
  - 面板条目移到编辑器设置区（`editor-padding` 之后）并补 description；
  - tui JSDoc 去掉对 coding-agent 内部常量的引用；
  - 删除重复的 suite reload 测试（已被 settings-manager round-trip 覆盖）。
- **2026-10-26（切换 main 模型）**：自始至终只维护一条 `main`（本地与 fork 同步）；升级流程 = `vX.Y.Z-local` 中间分支重新实现 → 移动 main → `--force-with-lease` 推送 fork → 删中间分支；`pi()` 固定指向 `~/project/pi`，升级不改 zshrc；旧 main 的本地差异收敛进「历史遗留」一节。同日删除全部历史 backup 分支与 `upstream-v1.4.0` 分支，本地仅剩 `main`。
- **未做、供后续参考**：
  - 上游化：以策略钩子形态（`ctx.ui.addHistoryNavigationPolicy`，对称于 `addAutocompleteProvider`）提 PR 的接受度高于布尔开关；上游若合并，本补丁可整体删除，仅在 `SETTINGS_DEFAULTS` 保留默认值。
  - 扩展接口（`ctx.ui.setHistoryCursorFirst`，约 6 行）等真有第二个消费者再加。
