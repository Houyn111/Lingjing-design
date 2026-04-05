---
name: lingjing-ui-core
description: Official design system for Lingjing Aviation AI Agent. Enforces "Intelligent Aviation" visual style, prioritizing clean, smart, and ethereal aesthetics over heavy industrial effects.
license: MIT
compatibility: [Claude, GPT-4, Trae, Cursor, Windsurf]
metadata:
  version: 3.0.0
  updated: 2026-03-27
---

# 🎯 LingJing Core - 面向航空 AI 场景的 UI Skill

> **技能定位**: 将灵境设计规范内化为 AI 可理解、可执行的布局与组件调用逻辑。
> **核心逻辑**: 场景识别 → 模式选择 → 组件编排 → 质量对齐。
> **当前版本**: v3.0.0（版本唯一真相源：本文件 frontmatter `metadata.version` 字段；`README.md`、`package.json`、`scene_coverage_matrix.yml` 中的版本号均以此为准同步更新，不独立作为权威来源）
> **当前 Phase 1 优先场景**: `b_system` 与 `ue5_overlay`；其他场景在本版中保持兼容可用，但不作为中间层建设主线。

---

## ⚡ 使用技能包必读（5 条铁律）

> **适用于所有 AI**：拿到"遵循灵境 UI 规范"指令后，在写任何 HTML 前必须先完成以下 5 步。跳过任何一步都会导致页面不符合规范，需要推翻重做。

| # | 铁律 | 违反后果 |
|---|---|---|
| 1 | **读模板**：读取对应场景的参考文件（b_system → `examples/b-system/b-system-complete.html`；**ue5 → 先读 `docs/ue5-overlay-layout-playbook.md` 末尾快速决策树，确定布局模式编号（1~5），再按下方"UE5 布局模式参考文件表"选取对应文件**），不允许凭记忆直接写代码，**UE5 场景禁止未经决策树判定直接读 quality_tracking** | 框架错误、类名自造、所有页面收敛成同一张脸 |
| 2 | **读场景矩阵**：读取 `scene_coverage_matrix.yml` 中对应场景的 `shell_consistency` + `machine_rules` | 框架层骨架缺失 |
| 3 | **框架层先行**：在写任何业务内容前，先输出完整框架骨架（B端：`b-layout-sidebar > b-sidebar + b-main > b-header + b-content`） | skill-audit `frame_shell_missing: ERROR` |
| 4 | **类名验证**：每个 class 必须在 `data/class_registry.json` 中存在且 `type=canonical`；禁止自造类名 | skill-audit `unknown_classes: ERROR` |
| 5 | **运行审计**：生成完成后运行 `node scripts/skill-audit.js <html文件> --scene <b_system\|ue5_overlay\|website\|presentation>`，FAIL 时禁止交付 | 规范违规交付 |

**各场景 canonical 参考文件**：

| 场景 | 参考文件 | 框架骨架类 |
|---|---|---|
| B端管理系统 | `examples/b-system/b-system-complete.html` | `b-layout-sidebar + b-sidebar + b-main + b-header` |
| UE5 Web Overlay | **先走下方"UE5 布局模式参考文件表"** | `ue5-overlay-root + topbar-hud + ue5-overlay-safe-area` |
| 营销/企业门户 | `examples/website/website-complete.html` | `website-nav + website-hero + website-cta-card` |
| 专业演示 | `examples/presentation/presentation-product.html` | `presentation-slide + slide-title` |

**UE5 布局模式参考文件表**（选用前必须先读 `docs/ue5-overlay-layout-playbook.md` 决策树）：

| 布局模式 | 典型需求 | 参考文件 | 核心骨架类 |
|---|---|---|---|
| **模式 1** — 单 HUD | 顶部 HUD + 三维场景全屏 + world-marker，无侧边面板 | `examples/ue5-overlay/ue5_overlay_data_viz.html` | `topbar-hud`（无 `--with-sidepanel`） |
| **模式 2** — HUD + 侧边详情面板 | 顶部 HUD + 右侧详情/质量面板 | `examples/ue5-overlay/ue5_overlay_quality_tracking.html` | `topbar-hud--with-sidepanel` + `detail-panel` |
| **模式 3** — HUD + 告警中心 | 顶部 HUD + 左侧/下方告警列表 + world-marker | `examples/ue5-overlay/ue5_overlay_dashboard.html` | `topbar-hud` + `alert-center` + `ue5-overlay-bottom-dock` |
| **模式 4** — 紧急横幅（叠加） | 触发 P1 告警时在已有布局上叠加全幅红色告警条 | 见 `docs/ue5-overlay-layout-playbook.md §布局模式4` | `ue5-critical-banner` + `ue5-overlay-layer--critical` |
| **模式 5** — 双侧面板 + 底部 Dock | 左右双侧固定面板 + 中央三维场景 + 底部时间轴 | `examples/ue5-overlay/ue5_overlay_sidepanel_dock_layout.html` | `detail-panel--pinned × 2` + `ue5-overlay-bottom-dock` |

---

## 0.0 核心执行规约 (Core Execution Protocol - 必须遵循)

> **触发条件**：用户指令包含“遵循灵境UI规范”、“生成页面”、“完成xxx功能”等 UI 落地任务时，以下规约默认生效。

### 0.0.1 强制任务清单 (Atomic Task Template)

> **⚠️ 框架层先行强制门（PRE-GENERATION GATE）**
>
> 在输出任何 HTML 代码前，AI **必须先在回复中声明以下五项**，缺一不可：
>
> ```
> [PRE-GEN]
> scene      = <b_system|ue5_overlay|website|presentation>  ← 取值须与 scene_coverage_matrix.yml 的 scene_id 一致；从 UX ux_spec 衔接时参考 lingjing-ux-core/SKILL.md 的 product_scene→scene_id 映射表
> layout_mode= <ue5_overlay 场景必填：1-单HUD | 2-HUD+侧边面板 | 3-HUD+告警中心 | 4-紧急横幅叠加 | 5-双侧面板+Dock；其他场景填 n/a>
> frame_shell= <必须使用的框架骨架类，例：b-layout-sidebar + b-sidebar + b-main + b-header>
> template   = <参考模板文件路径；ue5_overlay 须按 layout_mode 从布局模式表选取，禁止默认填 quality_tracking>
> class_check= <已在 data/class_registry.json 确认所有待输出类名>
> ```
>
> 以上五项全部声明完毕才允许输出任何 HTML；若无法声明其中任意一项，**禁止输出 HTML**，应先补全取证步骤。
>
> **根本原则**：「遵循灵境规范」= 使用灵境提供的组件系统，而非模仿灵境视觉风格自建 CSS。

AI **必须**按以下原子步骤进行规划与执行，严禁合并或跳步：
1. **[分析] 对齐项目结构与内容 PRD**：使用 `read_file` 读取 `package.json` 或 `index.html`，同时读取业务 PRD，明确每一个核心功能模块在当前场景下的语义落点。
2. **[取证] 最小读探测**：必须读取 `1` 个官方样式入口 + `scene_coverage_matrix.yml` 中对应场景的判定、`machine_rules`、框架层约束与 `audit_contract`，再读取 `1` 个与需求最匹配的 canonical 参考文件。**ue5_overlay 场景强制子步骤**（顺序不可颠倒）：
   - **2a**. 先读 `docs/ue5-overlay-layout-playbook.md` 末尾"快速决策树"，逐条回答后确定 `layout_mode`（1~5），并在回复中声明；
   - **2b**. 再按 PRE-GEN 声明的 `layout_mode`，从"UE5 布局模式参考文件表"选取对应 canonical 文件读取；
   - **2c**. 禁止跳过 2a 直接读 `quality_tracking.html`——`quality_tracking` 仅代表模式 2，用于模式 1/3/5 会锚定错误骨架。

   b_system 场景 canonical 参考：`examples/b-system/b-system-complete.html`。
3. **[框架] 框架与容器先行 (Frame-first)**：在编写任何内容前，必须先在 HTML 中建立 `shell_consistency` 定义的强制骨架，并根据 `layout_shells` 的 `class_name` 设置防重叠容器（如 `ue5-overlay-safe-area` + `detail-panel/alert-center`），严禁在无容器情况下散装输出内容卡片。
4. **[资源] 官方资源落地**：按场景选择单文件入口 CSS 复制到项目样式目录（如 `styles/lingjing/`），严禁自行生成整份替代 CSS 或“大补丁 CSS”。
5. **[生成] 规范页面落地**：按 `3.0` 节的三级策略选择路径，**必须依据 PRD 的模块数量与优先级进行排版**。若 PRD 模块无法在 Level 1 模板内合理安置，必须强制升级到 Level 2 进行组件重排，**严禁为了“像模板”而删减 PRD 需求或机械套词**。
6. **[校验] 完工自检**：执行 `5.0` 质量清单，输出 3-5 行摘要，至少包含 `scene_id`、`chosen_level`、`template_match_score`、`missing_key_modules_count`、`retained_frame_shell`、`frame_shell_valid`、`style_integrity_valid`、`dom_shape_valid`、`chart_token_bound`、`prd_module_coverage_score`、`template_similarity_score` 与文件取证路径。**完工自检必须执行机器审计**（见下方 §0.0.1.audit）：

   **§0.0.1.audit 机器审计强制执行（skill-audit.js）**

   每次生成 HTML 文件后，**禁止输出最终交付结论前**，必须运行：
   ```
   node scripts/skill-audit.js <html文件路径> [--scene b_system|website|ue5_overlay|presentation]
   ```
   | 结果 | 要求 |
   |------|------|
   | `✗ FAIL`（含 ERROR 项） | 禁止声称完成交付；按 `audit-report.json` 中 `fail_items` 修复全部 ERROR，再重新运行 |
   | `⚠ WARN`（仅 WARN 项） | 可继续交付，须在摘要中列出警告项及处置说明 |
   | `✓ PASS` | 方可在交付摘要中写入 `delivery_gate: PASS` |

   审计报告自动写入 HTML 同目录 `audit-report.json`，须随 HTML 一并归档。

### 0.0.2 行为黑名单 (Negative Constraints)
- **严禁路径漂移**：默认禁止创建新的“验证项目/子工程”并行目录，必须落在调用方现有项目结构内；仅当用户明确要求“新建验证项目”时可创建，并需在摘要中说明路径。
- **严禁口头复现**：禁止在未产出文件的情况下声称“已按规范复现”；禁止只给说明性 `.md`。
- **严禁命令滥用**：命令仅限单条 PowerShell，禁止 `&&`、`-p`；优先使用读/写文件工具。
- **严禁样式污染**：禁止在 HTML 中使用 `<style>` 标签定义布局、组件或场景样式（`:root` Token 自愈除外，见 `0.0.4`）；禁止内联 `style="..."` 中出现任何硬编码值（颜色、间距、字号等）。**唯一例外**：按 §3.0.c Step 4 进行安全扩展时，内联 `style` 若只包含 `var(--xxx)` Token 引用，视为合规，不属于样式污染。
  ```
  ❌ 错误：
  <style>
    .my-card { background: #fff; border-radius: 8px; }
    .dashboard-container { display: flex; }
  </style>
  <div class="my-card">…</div>

  ✅ 正确：直接使用官方组件，无需任何 <style>
  <div class="content-card">…</div>
  <div class="b-layout-sidebar">…</div>
  ```
- **严禁命名自定义**：严禁定义 `.my-sidebar`、`.dashboard-container`、`.metric-card`、`.global-filter-bar` 等近似类；必须命中 `ux_spec.component_roles[*].lingjing_core_class`，并在 `data/class_registry.json` 中验证 `type=canonical`。常见错误对照：
  | ❌ 自定义（禁止） | ✅ 规范类名（使用） |
  |---|---|
  | `.dashboard-container` | `.b-layout-sidebar` |
  | `.metric-card` | `.b-stat-card` |
  | `.global-filter-bar` | `.search-bar` + `.filter-select` |
  | `.my-header` | `.b-header` |
  | `echarts.init()` 裸调用 | `LingJingChart.init()` |
- **严禁内联坐标硬编码**：禁止在 Overlay 场景对业务面板（Aside/Div）使用内联 `style="top: ...; left: ...;"` 强行定位；必须通过 `layout_shells` 定义的布局容器进行排列。
- **严禁表格溢出 (No Table Overflow)**：禁止输出无水平滚动保护或未嵌套在 `data-table-container` 容器中的超宽表格；当表格列数较多（>6列）时，必须配置溢出滚动机制。
- **严禁图表空转 (No Hollow Charts)**：若业务 PRD 明确要求统计图表（如 ECharts、产量分析等），禁止仅输出含有 `chart-placeholder` 的静态卡片；必须产出对应的 ECharts DOM 结构及其初始化脚本/模拟数据逻辑。
- **严禁图表默认色盘漂移 (No Default Chart Palette Drift)**：图表初始化禁止直接使用库默认配色；必须显式声明并绑定灵境 Token 色板（含 series、axis、legend、grid 语义色）。
- **严禁 Demo 修饰类泄漏 (No Demo-only Modifiers)**：业务交付页禁止直接使用 `*-demo-*` 修饰类（例如 `world-marker--demo-a/b`）；若需定位或差异表达，必须改为业务语义化修饰符。
- **严禁无 PRD 套词 (No Mechanical Fit)**：禁止在不阅读业务 PRD 的情况下直接套用模板文案；AI 必须证明生成的 HTML 区块与 PRD 需求模块一一对应。

### 0.0.2.a 类名真值校验与缺失组件处理 (Mandatory Fallback Protocol)
- **语义字段与类名字段分离**：读取 `scene_coverage_matrix.yml.layout_shells` 时，`semantic_id` 仅用于语义识别，`class_name` 才是可落地类名；严禁把 `semantic_id/id` 直接输出到 HTML 的 `class="..."`。
- **生成前真值校验（Pre-check）**：在生成任何 HTML 前，必须在 `data/class_registry.json`（首选，机器可读分级注册表）或 `CLASS_NAME_REFERENCE.md` 中确认每个待输出类名存在且 `type` 为 `canonical` 或 `utility`；禁止输出 `type=demo_only` 的类（如 `world-marker--demo-a`）；`type=alias` 的类（如 `activity-timeline`、`hero-section`）必须归一化为其 `canonical` 字段值后再写入 HTML。
- **生成后真值校验（Post-check）**：生成完成后，必须反向扫描已输出 HTML 的类名集合，对照 `data/class_registry.json`；若存在 `type=demo_only`、`type=alias` 或未收录类名，必须在交付前替换为 canonical 类或删除该结构；可运行 `node scripts/skill-audit.js <html文件>` 自动完成扫描。
- **DOM 形态真值校验（Structure-check）**：必须校验关键组件的标签与层级形态，不得仅校验类名存在；例如 B 端表格必须满足 `div.data-table-container > table.data-table`，并确保 `thead/tbody` 结构完整。
- **canonical 优先**：若 `ux_spec`、历史示例或旧提示词中出现兼容别名（如 `hero-section`、`chat-turn`），必须先依据 `scene_coverage_matrix.yml.canonical_class_contract.aliases` 归一化为 canonical 类名后再落地，禁止把别名继续写入新页面。
- **缺失组件处理顺序**：当业务需要的视觉形态在技能包中不存在时，必须按以下顺序处理：
  1. 优先命中 `ux_spec.component_roles[*].lingjing_core_class` 中已存在的通用组件；
  2. 再选择最近似的核心组件组合（例如 `.content-card` + `.grid-dynamic`、`.advanced-data-table`、`.badge` 等）；
  3. 若现有组件仍不足，转入 `3.0` 的 Level 3，并在摘要中明确标注“本次存在未被技能包覆盖的业务组件，需要业务项目在灵境规范之上扩展”。
- **禁止样式绕行补丁**：严禁为了掩盖技能包缺失，通过新增 `<style>` 块或布局类、内联 `style="..."` 等方式“临时补丁”样式；如当前技能包无法满足需求，必须如实说明超出覆盖范围，并建议业务项目在此基础上扩展样式，而不是在技能包约束层自行突破。

### 0.0.2.b 框架层强一致性 (Frame-layer Consistency)
- **框架层定义**：B 端系统的顶部栏 + 左侧菜单、网站的顶部栏、UE5 Overlay 的顶部 HUD 均属于框架层，必须强一致；项目差异只能主要发生在框架层以下的主体内容区。
- **执行真相源**：框架层强一致的强制类与 DOM 骨架，以 `scene_coverage_matrix.yml.shell_consistency` 为唯一机器真相源；`SKILL.md` 仅负责解释执行意图。
- **B 端系统强一致**：必须复用 `.b-layout-sidebar`、`.b-sidebar`、`.b-main`、`.b-sidebar-header`、`.b-sidebar-nav-link`、`.b-header`、`.b-header-left`、`.b-header-right` 等官方框架类；禁止用自定义前缀重新做一套“新侧边栏 / 新顶栏”。
- **网站强一致**：必须复用 `.website-nav`、`.website-nav-glass`、`.website-nav-container`、`.website-nav-brand`、`.website-nav-links`、`.website-nav-link`、`.website-nav-actions` 等顶部栏骨架；允许调整导航项和 CTA 内容，但禁止脱离该体系另起一套顶部导航。
- **UE5 强一致**：必须复用 `.topbar-hud`、`.topbar-hud__headline`、`.topbar-hud__summary`、`.topbar-hud__actions` 以及 Overlay 根骨架；允许变化的是 HUD 内容与按钮，不允许替换整套 HUD 类体系。

### 0.0.3 验证/验收模式 (Audit Mode)
当需求包含”验证/验收/复现/对标/跑通/检查技能包”时，必须：
- **若当前会话已有 `ux_spec`**：以其定义的 `pages / zones / component_roles` 为准进行 UI 落地。
- **若当前会话无 `ux_spec`**：可直接使用 UI 技能包进行落地，跳过 UX 联动步骤；但需在摘要中注明”本次未经 UX 技能包输出，类名选取基于业务 PRD 直接映射”。
- 必须展示”文件取证 + 资源落地 + 类名命中”的完整证据链，不得绕过任何原子步骤。
- 必须按 `scene_coverage_matrix.yml.decision_matrix.audit_contract.required_summary_fields` 输出结构化摘要字段，不得只写主观结论。
- 必须给出运行态四项结果：`runtime_icon_ready`、`runtime_chart_ready`、`runtime_table_scroll_ready`、`runtime_overlay_chain_ready`（按场景适配，非适用项需标注 N/A）。
- 必须补充结构与语义验收字段：`frame_shell_valid`、`style_integrity_valid`、`dom_shape_valid`、`chart_token_bound`、`prd_module_coverage_score`、`template_similarity_score`，其中 `template_similarity_score` 仅用于识别是否机械复刻，不得作为“必须混用多模板”的硬性阈值。

### 0.0.4 交付物完整性自检 (Integrity Check)
- **品牌 Logo 资源**：`assets/logo-flat.png` 已随技能包分发，位于 `lingjing-ui-core/assets/`。生成 B 端或网站页面时**必须**将该文件复制到项目的 `assets/` 目录并引用（详见 §1.1.b.logo 和 §1.1.c.logo）：
  - **始终使用**：`<img src="assets/logo-flat.png" alt="灵境">`（浅色/深色主题均用同一文件，不切换）
  - 禁止用 SVG 内联图标、`logo.png` 占位文件名或任何非官方资源替代品牌 Logo
- **资源闭环**：若 HTML 引用了 `ue5-bg-scene.png` 等其他静态资源，必须确认对应文件真实存在于当前工作区；如仅为占位图，应在摘要中说明需由业务项目替换为正式资产。
- **Token 基座自愈**：接入任意场景 CSS（如 `lingjing-core-ue5-overlay.css`）时，必须确保已加载对应的基础设计令牌；若调用方项目未接入全量基础样式，AI 应优先复制包含 Token 定义的版本，或在局部 `<style>` 中仅补齐必要的 `:root { --bg-base: ... }` 等变量定义；禁止出现除 `:root` 外的任何选择器、`@keyframes`、媒体查询或组件/布局样式。
- **结构骨架校验**：对于 UE5 Web Overlay 场景，输出前必须检查 DOM 是否满足 `.ue5-overlay-root > .ue5-overlay-viewport > .ue5-overlay-safe-area` 的嵌套关系；不满足时不得声称“已按 UE 场景规范落地”。

### 0.0.5 官方资源访问与复制 (Skill Assets Access)
- **技能安装路径认知**：当用户指明”使用 XXX 技能包”时，AI 必须优先尝试从技能包安装目录读取官方示例与样式，而不是”凭记忆自行复刻”。各平台默认安装路径参考：
  | 平台 | 默认路径 |
  |---|---|
  | Trae / Trae CN | `c:/Users/<用户名>/.trae-cn/skills/lingjing-ui-core`（Windows） |
  | CodeBuddy | 由用户在技能管理界面查看实际路径 |
  | Cursor / Windsurf | 由用户在设置中查看实际路径 |
  - **若路径未知**：直接询问用户技能包所在路径，或要求用户将技能包目录授权给当前会话；禁止凭假设路径尝试读取后声称”找到了”。
- **大文件复制方式**：当需要将官方 dist 资源（如 `components/dist/lingjing-core-ue5-overlay.css`、B 端 / 官网 CSS 或体量较大的 HTML / YAML 示例）复制到项目时，必须优先使用执行系统命令的工具完成一次性复制，而不是用 `read_file + write_to_file` 分段重写；超过 2000 行的文件禁止用读写工具”拼接复制”。（`RunCommand` 对应 CodeBuddy 中的 `execute_command`，对应 Cursor/Windsurf 中的终端命令工具，下同。）
- **命令形态约束**：复制命令必须保持为**单条命令**（路径替换为实际技能包安装路径）：
  - `copy “<技能包路径>/components/dist/lingjing-core-ue5-overlay.css” “项目根路径/styles/lingjing/lingjing-core-ue5-overlay.css”`
  - `copy “<技能包路径>/examples/ue5-overlay/ue5_overlay_quality_tracking.html” “项目根路径/pages/ue5_overlay_quality_tracking.html”`
- **禁止自行生成官方资源**：在任何情况下，禁止”从零生成一份看起来相似的 CSS / HTML”来代替官方 dist 或示例文件；若当前会话无法访问技能安装目录，即不得声称”已按灵境规范完全落地”，只能说明”本次仅依据记忆和文档片段进行近似实现”。
- **第三方依赖本地优先**：图标库与图表库（如 `lucide-umd-500.js`、`echarts.min.js`）在”验证/验收模式”必须优先落地到项目本地 `scripts/` 目录并使用本地路径引用；仅在用户明确允许时才可保留 CDN。
- **依赖闭环声明**：若项目中未提供本地脚本且当前会话无法落地依赖，摘要必须明确标注”运行依赖未闭环（图标/图表可能不显示）”，禁止给出”已完成验证可用”的结论。
- **访问失败时的行为**：若多次尝试访问技能安装目录仍失败，AI 必须在摘要中明确说明原因（如权限受限、路径未知），并提示用户当前结果存在偏差风险，而不是继续声称”与技能包示例完全一致”。

### 0.0.6 资源闭环判定协议与交付完整性硬约束 (Resource & Delivery Protocol)

> **补充背景**：历史问题中出现过”copy 失败但仍宣称已完成”和”只交付 2 页却声称整套系统已落地”两类错误。本节将这两类问题转化为可判定的硬约束。

#### A. resource_closure_ok 判定协议

`resource_closure_ok` 的值由以下三步共同决定，必须全部为 true 才能将其标注为 `true`：

| 步骤 | 检查项 | 判定方式 |
|---|---|---|
| Step 1 `target_dir_ready` | 资源目标目录是否存在 | 执行 copy 前先确认目录存在；若不存在，先建目录（单条命令：`mkdir`）再执行 copy |
| Step 2 `file_copy_success` | 资源文件是否已成功复制到项目内 | copy 命令执行后用 `read_file` 或 `RunCommand dir` 核验文件存在 |
| Step 3 `file_reference_reachable` | HTML 中引用路径是否指向真实存在的文件 | 对照已复制文件路径与 HTML 中 `href`/`src` 路径，二者必须一致 |

**结论降级规则（强制）**：
- 若 Step 1-3 任一为 false，`resource_closure_ok = false`。
- `resource_closure_ok = false` 时，禁止在摘要中输出以下任何表述：
  - “已严格遵循灵境规范完成落地”
  - “已完成验证，可正常运行”
  - “样式已正确引入”
- 只能输出：**”资源闭环未完成（原因：[Step 哪步失败]），当前交付为结构草案，样式可能无法正常渲染。”**

#### B. 交付完整性硬约束

在声明任何形式的”完成”之前，必须先完成以下对账：

1. **统计计划页面数**：从当前会话中已落盘的 `ux_spec.pages` 中读取 `planned_page_count`（页面列表长度）。
2. **统计实际交付数**：记录本轮实际写入的 HTML 文件数量为 `delivered_page_count`。
3. **判定交付范围**：
   - `delivered_page_count >= planned_page_count` 且 `resource_closure_ok = true` → `delivery_scope: full`，可写”已完成全部页面落地”。
   - `delivered_page_count < planned_page_count` 但已覆盖标注为 `priority: high` 的核心页 → `delivery_scope: partial`，只能写”已完成首批核心页原型（X/Y 页）”。
   - `delivered_page_count < planned_page_count` 且未覆盖全部核心页，或 `resource_closure_ok = false` → `delivery_scope: prototype`，只能写”已完成页面骨架草案，完整交付待补全”。

**禁止行为（强制）**：
- 禁止在 `delivery_scope: partial` 或 `prototype` 状态下声称”已完成完整页面落地”或”95% 覆盖”。
- 禁止在未统计 `planned_page_count` 的情况下声称”全套系统已落地”。
- `runtime_chart_ready = false` 时，不得声称”图表功能已完成”，只能写”图表 DOM 结构已就位，运行态初始化未完成”。

---

## 0.1 默认执行流程 (自然语言输入)

1. **抽取关键信息**：从用户语句中识别出场景与任务类型。
2. **执行 0.0 核心规约**：按原子步骤进行分析、取证、资源落地、生成与校验。
3. **协同 UX 链路**：若上下文中存在 `ux_spec`，优先以其定义的 `pages / zones / component_roles` 为准。

### 0.1.a UX → UI 协同流程 (推荐)
- 推荐在同一会话中按以下两步使用 UX 与 UI 技能包：
  1. **第一步 (UX)**：调用 `lingjing-ux-core` 产出结构化 `ux_spec`。
  2. **第二步 (UI)**：读取 `ux_spec` 中的 `route_path`、`lingjing_core_class`、`dev_handoff` 等字段，并结合 `scene_coverage_matrix.yml` 完成 Level 判定、类名归一化与框架层校验后，再按 `0.0` 规约执行落地。

### 0.2 输出形态与技术栈对齐
- AI 必须按以下优先级判断落点：**用户指定路径 > 现有页面目录 > 现有路由/布局目录 > 最小回退结构**。

| 识别信号 | 推荐输出形态 | 推荐落点 |
| :--- | :--- | :--- |
| `vue` 依赖、`App.vue`、`src/router` | `vue-sfc` | `src/views/`、`src/pages/` |
| `react` 依赖、`src/App.tsx`、`src/pages` | `react-jsx/tsx` | `src/pages/`、`src/components/` |
| `index.html`、`public/` | 多页面 `html` | `pages/`、`assets/` |
| 无明显前端结构 | 最小静态 Web 结构 | 根目录创建 `index.html` |

### 0.3 资源与交互细节规约
- **资源处理**：必须复制官方样式入口，引用路径必须可达且指向项目内资源。
- **图标初始化**：页面加载时必须调用 `lucide.createIcons()`（推荐放在 `DOMContentLoaded`）；动态场景需二次调用。
- **跳转绑定**：依据 `ux_spec` 的 `route_path / page_links` 生成真实跳转链接。
- **UE5 场景桥接**：当场景为 UE5 Web Overlay / 数字孪生叠加层时，应优先通过 `components/dist/lingjing-core-ue5-bridge.js` 提供的初始化函数完成与 UE 场景的事件桥接和面板拖拽，而不是每次从零实现高风险的底层交互逻辑；若因环境限制无法使用该脚本，应在摘要中说明原因。

---

## 1. 场景识别与模式选择

AI 在收到需求后，宜先判断所属场景，再选择更贴近该场景的样式入口与组件集。

| 场景识别 | 推荐样式入口 | 优先骨架 / 组件 | 视觉特征 |
| :--- | :--- | :--- | :--- |
| **B 端管理 / 作业系统** | `lingjing-core-b-system.css` | `.b-layout-sidebar`, `.b-sidebar`, `.b-main`, `.b-header`, `.b-sidebar-nav-link`, `.content-card`, `.data-table-container` | 高信息密度、结构化、高效办公 |
| **航空驾驶舱 / 常规监控台** | `lingjing-core-b-system.css` | `.b-header`, `.mission-status-board`, `.flight-metric-card`, `.chart-card`, `.metric-trend` | 玻璃拟态、实时数据、深色优先 |
| **UE5 Web Overlay / 数字孪生叠加层** | `lingjing-core-ue5-overlay.css` | `.ue5-overlay-root`, `.topbar-hud`, `.world-marker`, `.detail-panel`, `.alert-center`, `.layer-switcher`, `.ue-focus-banner` | 视口叠加、世界锚点、HUD、**极致通透玻璃 (无投影)**、低干扰信息层 |
| **AI 助手 / 工作台** | `lingjing-core-b-system.css` | `.chat-layout`, `.message-bubble`, `.tool-call-card`, `.task-status-card` | 交互驱动、面板化、状态敏感 |
| **营销 / 企业门户** | `lingjing-core-website.css` | `.website-nav`, `.website-hero`, `.feature-card`, `.website-cta-card` | 视觉冲击、流畅动画、宽阔留白 |
| **专业演示 / 汇报** | `lingjing-core-presentation.css` | `.presentation-slide`, `.slide-title`, `.presentation-slide-indicators`, `.presentation-highlight-box` | 大字号、沉浸感、叙事性 |

### 1.1 场景最小命中矩阵（用于快速验收）

> `UE5 Web Overlay / 数字孪生叠加层` 默认使用 `lingjing-core-ue5-overlay.css`；仅当页面明确同时包含后台导航、表格、筛选、表单等作业系统结构时，才额外引入 `lingjing-core-b-system.css`。

| 场景 | 最小命中（布局/组件） |
| :--- | :--- |
| **B 端管理 / 作业系统** | `.b-layout-sidebar` + `.b-sidebar` + `.b-main` + `.b-header` + `.b-sidebar-nav-link` + `.content-card`（数据页加 `.data-table-container > table.data-table`；复杂筛选页加 `.advanced-data-table`） |
| **航空驾驶舱 / 监控** | `.b-header` + `.mission-status-board` + `.chart-card` + `.metric-trend` |
| **UE5 Web Overlay / 数字孪生叠加层** | `.ue5-overlay-root` + `.topbar-hud` + `.world-marker` + `.detail-panel` + `.alert-center` + `.layer-switcher` |
| **AI 助手 / 工作台** | `.chat-layout` + `.message-bubble` + `.tool-call-card` + `.task-status-card` |
| **营销 / 企业门户** | `.website-nav` + `.website-nav-glass` + `.website-hero` + `.feature-card` + `.website-cta-card` |
| **专业演示 / 汇报** | `.presentation-slide` + `.slide-title` + `.presentation-slide-indicators` |

### 1.1.a UE5 Web Overlay 场景专用执行规约
- **触发条件**：当用户需求、`ux_spec.design_request.product_scene` 或 `scene.mode_id` 指向”UE5 Web Overlay / 数字孪生叠加层 / web_overlay_runtime / world_space_ui”任一时，必须视为进入 UE Overlay 场景。
- **样式入口强制要求**：必须接入并仅接入 `lingjing-core-ue5-overlay.css` 作为叠加层视觉基线；在未接入该文件的情况下，禁止声称”已按灵境 UE 场景规范落地”，也禁止从零实现一整套 Overlay 样式替代之。
- **结构骨架约束**：页面必须以 `.ue5-overlay-root` 为顶层容器，内部使用 `.ue5-overlay-background` / `.ue5-overlay-viewport` / `.ue5-overlay-safe-area` 等现有骨架类组织 HUD、告警中心、详情面板等区域，禁止用 `.lj-overlay-*` 等新前缀替代整套 overlay 体系。详细布局模式与禁止做法见 `docs/ue5-overlay-layout-playbook.md`。
- **交互层约束**：必须复用 overlay 体系中已有的 HUD/告警/图层切换类（如 `.topbar-hud`、`.alert-center`、`.layer-switcher`、`.detail-panel` 等）承载交互；如确有未覆盖的业务控件，只能在这些组件内部通过内容与数据变化表达，不能通过新增一整套 overlay 类名自建独立体系。
- **品牌标识约束**：
  - **HUD Logo（UE5 专属形态）**：顶栏品牌区域使用 CSS 类 `.ue5-overlay-system-bar__brand-mark`，这是 UE5 场景的专属 Logo 实现方式（CSS 造型而非图片），目的是保持透明 HUD 的视觉纯净。禁止额外叠加 `<img src=”logo-flat.png”>` 或其他图片 Logo——不是”没有品牌”，而是”品牌形态不同于 B 端”。
  - **背景场景图（默认可替换）**：背景三维场景层使用 `<img class=”ue5-overlay-scene-image” src=”assets/ue5-bg-scene.png”>` 引用。`ue5-bg-scene.png` 已随技能包分发，是开箱即用的默认示例图；**开发者可按需替换为项目实际 UE5 截图或渲染资产**，审计只检查路径是否可达，不检查图片内容。若路径不可达，摘要须注明”背景资产待替换”。
- **world-marker 定位**：`.world-marker` 元素的 `top` / `left` 属性**必须**用内联 `style` 表达（三维场景坐标无法通过 CSS 类预设），这是规范允许的例外，`skill-audit.js` 已豁免此项 WARN。

#### §1.1.a.chart  UE5 Overlay 图表接入规范（强制）

> 适用场景：凡 `ue5_overlay` 页面需要数据可视化（折线、柱状、环形、散点等），必须遵循本节。

**容器类**（均已在 `lingjing-core-ue5-overlay.css` 中存在）：
- `.charts-grid` — 图表卡片网格容器（可叠加 `.charts-grid--single` 单列）
- `.chart-placeholder` — 图表挂载目标元素（ECharts 初始化传入此元素）
- `.table-ue` — UE5 专用精简表格，必须嵌套在 `.data-table-container` 内

**初始化规则**（强制）：
```html
<!-- ① 加载顺序：ECharts → 主题包 → 业务脚本，顺序不可颠倒 -->
<script src="scripts/echarts.min.js"></script>
<script src="scripts/echarts-theme-lingjing.js"></script>

<!-- ② 初始化：禁止裸 echarts.init()，必须经由 LingJingChart.init() -->
<script>
  var chart = LingJingChart.init(document.getElementById('myChart'), 'ue5_overlay');
  chart.setOption({ ... });
  window.addEventListener('resize', function(){ LingJingChart.resizeAll(); });
</script>
```

**颜色规则**：
- 系列颜色从 `LingJingChart.getTokens('ue5_overlay').series` 取值，顺序为：`[0]` 青色主线、`[1]` 绿色正向、`[2]` 琥珀警告、`[3]` 红色告警、`[4]` 靛蓝辅助、`[5]` 蓝色次线
- 渐变面积用 `echarts.graphic.LinearGradient`，透明度不超过 0.15（保证三维场景透视感）
- 禁止在 `setOption` 中硬编码颜色值

**UE5 场景图表视觉约束**：
- 折线图：`symbol: 'none'`（去端点）、`smooth: true`、`areaStyle.opacity: 0.12`，线条带 `shadowBlur: 8`（发光效果）
- 柱状图：`barMaxWidth: 28`，按数值映射颜色（≥85% 绿，≥70% 青，≥60% 琥珀，<60% 红）
- 环形图：`label.show: false`（不在环内显示文字），通过右侧 `legend` 说明
- 不允许使用三维图表（`bar3D`、`surface`等 GL 扩展）

**资源闭环**：
- `echarts.min.js` v5.6.0 已随技能包分发（`scripts/echarts.min.js`，~1MB），直接使用本地路径，禁止替换为 CDN 引用
- `skill-audit.js` 的 `resource_refs` 检查会验证此文件是否可达

**参考示例**：`examples/ue5-overlay/ue5_overlay_data_viz.html`（折线 + 环形 + 柱状 + table-ue 完整演示）

### 1.1.b B 端管理 / 作业系统 场景扩展规约
- **骨架约束**：页面应以 `.b-layout-sidebar` 包裹 `.b-sidebar` 与 `.b-main` 结构，列表主体优先采用 `.advanced-data-table` + `.table-toolbar` + `.filter-panel` 等官方组件组合。详细 DOM 骨架与最小可用片段见 `docs/b-system-composition-recipes.md`。

#### §1.1.b.quickref  B 端最常犯错速查（必读）

> 以下错误在 AI 生成 B 端页面时频繁出现，`skill-audit.js` 会报 ERROR 拦截。**生成前先对照本表自查。**

| ❌ 常见错误 | ✅ 正确做法 |
|:---|:---|
| `stats-grid` / `charts-grid` 套在 `content-card` 内 | 直接放 `b-content` 下，不嵌套 |
| `content-card-header` / `content-card-title` / `content-card-body` | 不存在——`content-card` 内部结构是：`card-header` > `card-title` + 右侧操作区；内容直接放 `content-card` 内，无需任何 body 包装 |
| 使用 `card-body` / `b-stat-body` / `b-stat-trend` / `b-stat-sub` | 不存在——`b-stat-card` 子类只有 `b-stat-header`、`b-stat-value`、`b-stat-change` |
| 在 `b-content` 直接子元素上加 `mt-xl` / `mb-xl` 控制模块间距 | 无需手动添加——`.b-content` 已内置 `gap: var(--spacing-xl)`，子元素自动获得模块间距；**不得**同时给直接子元素设置 `margin-top` / `margin-bottom`，否则与 gap 叠加导致双倍间距 |
| 用 `filter-panel` 做顶部全局筛选栏 | 顶部全局筛选用 `search-bar` + `filter-select`；`filter-panel` 仅用于 `advanced-data-table` 右侧列 |
| 图表 `axisLine/axisLabel/splitLine` 写 `color: 'var(--xxx)'` | ECharts 不解析 CSS 变量——删掉，轴颜色由 `LingJingChart.init()` 主题控制 |
| 图表用 IIFE 初始化 | 必须用工厂函数 + `initCharts()` 模式，主题切换才能重建 |
| `LingJingChart.init(el, 'b_system')` 固定传浅色场景 | 深色时必须传 `'b_system_dark'`：`var scene = isDark ? 'b_system_dark' : 'b_system'` |
| 页面没有主题切换按钮 | B 端页面**必须**在 `b-header-right` 放主题切换按钮（见 §1.1.b.theme） |
| 用户要求深色主题但默认仍是浅色 | 用户指定"深色/dark"时，`<html data-theme="dark">` 且回退值改为 `'dark'`（见 §1.1.b.theme） |
| `b-sidebar-logo` 用 SVG 图标或 Lucide 图标 | 必须用 `<img src="assets/logo-flat.png" alt="灵境" height="32">` |
| `data-table` 不包裹 `data-table-container` | 必须写 `<div class="data-table-container"><table class="data-table">` |
| 侧边栏没有展开/收起功能 | B 端页面**必须**在 `b-sidebar-footer` 内放 `b-sidebar-toggle` 按钮并实现 `toggleSidebarCollapse()`（见 §1.1.b.sidebar） |
| `b-sidebar` 没有 `id="sidebar"` | 必须加 `id="sidebar"`，`toggleSidebarCollapse()` 依赖此 id |

#### §1.1.b.theme  主题切换规范（强制）

**B 端页面必须内置主题切换功能**，不得只生成纯浅色静态页面。

**Header DOM**（放在 `b-header-right` 内）：
```html
<div class="b-header-right">
  <button class="btn-icon" id="btnTheme" title="切换主题" aria-label="切换深色/浅色主题">
    <i data-lucide="moon" id="themeIcon"></i>
  </button>
  <!-- 其他 header 按钮 -->
</div>
```

**JS 标准模式**（完整、可复用，直接照抄）：
```javascript
// ── 图表工厂函数 + initCharts 在此之前定义 ──
var charts = {};
function initCharts() { /* ... */ }

// ── 主题函数 ──────────────────────────────────
function applyTheme(isDark) {
  document.documentElement.setAttribute('data-theme', isDark ? 'dark' : 'light');
  document.getElementById('themeIcon').setAttribute('data-lucide', isDark ? 'sun' : 'moon');
  lucide.createIcons();
  // 重建图表（若页面有图表）
  Object.values(charts).forEach(function(c) { if (c && !c.isDisposed()) c.dispose(); });
  charts = {};
  if (typeof echarts !== 'undefined') { initCharts(); }
}

// ── 初始化：先设主题，再建图表 ─────────────────
document.addEventListener('DOMContentLoaded', function () {
  lucide.createIcons();
  var saved = localStorage.getItem('theme') || 'light';
  document.documentElement.setAttribute('data-theme', saved);
  document.getElementById('themeIcon').setAttribute('data-lucide', saved === 'dark' ? 'sun' : 'moon');
  lucide.createIcons();
  if (typeof echarts !== 'undefined') { initCharts(); }

  document.getElementById('btnTheme').addEventListener('click', function () {
    var isDark = document.documentElement.getAttribute('data-theme') !== 'dark';
    localStorage.setItem('theme', isDark ? 'dark' : 'light');
    applyTheme(isDark);
  });
  window.addEventListener('resize', function () { LingJingChart.resizeAll(); });
});
```

**关键约束**：
- `document.documentElement.setAttribute('data-theme', saved)` 必须在 `initCharts()` 之前执行
- 无图表的页面省略 `Object.values(charts)...` 部分即可，其余结构不变
- 参考实现：`examples/b-system/b-system-charts.html`

**默认主题由用户需求决定**（B 端 / 网站 / 演示汇报 通用规则）：

| 用户在需求中说了什么 | HTML 初始值 | localStorage 回退值 |
|:---|:---|:---|
| "深色主题" / "暗色" / "dark" / "深色模式" | `<html data-theme="dark">` | `localStorage.getItem('theme') \|\| 'dark'` |
| "浅色主题" / "亮色" / "light" / "浅色模式" | `<html data-theme="light">` | `localStorage.getItem('theme') \|\| 'light'` |
| 未指定（默认） | `<html data-theme="light">` | `localStorage.getItem('theme') \|\| 'light'` |

示例——用户要求"深色主题"时的初始化写法：
```javascript
// HTML: <html lang="zh-CN" data-theme="dark">
var saved = localStorage.getItem('theme') || 'dark';  // 回退值改为 'dark'
document.documentElement.setAttribute('data-theme', saved);
document.getElementById('themeIcon').setAttribute('data-lucide', saved === 'dark' ? 'sun' : 'moon');
```

#### §1.1.b.sidebar  侧边栏展开/收起规范（强制）

**B 端页面必须内置侧边栏展开/收起功能**，不得生成无法折叠的固定宽度侧边栏。

**强制要求**：
- `b-sidebar` 必须带 `id="sidebar"`
- `b-sidebar-footer` 内必须有 `b-sidebar-toggle` 按钮
- 页面 JS 必须包含完整的 `toggleSidebarCollapse()` 实现
- 收起状态下侧边栏宽度收窄、仅显示图标，图标 tooltip 提示菜单名

**完整 DOM 结构与 JS 实现**：见 `docs/b-system-composition-recipes.md` **Recipe 2**（唯一权威来源，直接照抄）。

**关键约束**（此处只写规则，代码见 Recipe 2）：
- 收起类名为 `collapsed`（不带前缀），CSS 选择器为 `.b-sidebar.collapsed`；**禁止**写成 `b-sidebar--collapsed`（双破折号写法不存在于库中）
- `localStorage` 跨页保持收起状态
- 图表页须在 `initCharts()` 之后再执行收起状态恢复，避免 ECharts 尺寸计算错误
- 参考实现：`examples/b-system/b-system-complete.html`

#### §1.1.b.filter  筛选组件选择指南（强制）

| 场景 | 推荐组件 | 禁止 | 原因 |
|:---|:---|:---|:---|
| 页面顶部全局筛选栏（1–4 个条件） | `search-bar` + `filter-select` | `filter-panel` | `filter-panel` 是满屏侧边面板，会占用大量页面空间 |
| `content-card` 内表格头部搜索行 | `search-bar` + `search-input` | `filter-panel` | 同上 |
| `advanced-data-table` 右侧列（4+ 条件，需分组） | `filter-panel` | `search-bar` | `search-bar` 放不下多组条件 |

**全局筛选栏 DOM 结构**：
```html
<!-- ✅ 全局筛选行：search-bar 直接放在 b-content 下 -->
<div class="search-bar">
  <select class="filter-select"><option>全部年度</option></select>
  <select class="filter-select"><option>主机单位</option></select>
  <select class="filter-select"><option>风险等级</option></select>
  <button class="btn-primary">查询</button>
  <button class="btn-ghost">重置</button>
  <button class="btn-outline">导出报表</button>
</div>

<!-- ❌ 错误：用 filter-panel 做全局筛选栏 -->
<div class="filter-panel"><div class="filter-panel-body">...</div></div>
```

**KPI 指标卡完整 DOM 结构**（`b-stat-card` 合法子类仅以下 4 个）：
```html
<!-- ✅ 正确 -->
<div class="b-stat-card" data-color="blue">
  <div class="b-stat-header">
    <span class="b-stat-label">风险总数</span>
    <i data-lucide="alert-triangle" class="b-stat-icon"></i>
  </div>
  <p class="b-stat-value">347</p>
  <p class="b-stat-change b-stat-change--up">↑ 12 较上月</p>
</div>

<!-- ❌ 禁止：b-stat-body / b-stat-trend / b-stat-sub 不存在于技能包 -->
```
- **扩展梯度**：当列表或详情字段超出示例时：
  1. 优先在 `.content-card`、`.advanced-data-table` 等官方容器内部通过内容区块扩展，不新增业务类名；
  2. 如需强调状态，仅可在官方组件上叠加项目修饰符类（如 `b-stat-card--warning`），其样式由项目 CSS 提供；
  3. 确需业务专用组件时，只能使用项目前缀类（如 `.pj-b-system-maintenance-timeline`），并嵌套在 `.content-card` 或 `.activity-timeline` 等官方容器内，禁止替换 `.b-layout-sidebar` 骨架。

#### §1.1.b.chart  B 端图表接入规范（强制）

> 凡 B 端页面需要数据可视化（折线、柱状、环形、散点等），必须遵循本节。与 §1.1.a.chart 共享框架，视觉规则针对浅色专业风格调整。

**图表卡片 DOM 骨架**（严格遵守此结构）：
```html
<div class="charts-grid">                   <!-- 图表网格，可含多张卡片 -->
  <div class="b-chart-card">
    <div class="b-chart-header">
      <div>
        <h3 class="b-chart-title">图表标题</h3>
        <p class="b-chart-subtitle">时间范围或说明</p>
      </div>
      <button class="btn-text"><i data-lucide="download"></i><span>导出</span></button>
    </div>
    <div class="b-chart-body">
      <!-- ECharts 挂载目标：普通 div，指定高度，无需 chart-placeholder 类 -->
      <div id="myChart" style="height: 280px;"></div>
    </div>
  </div>
</div>
```

> **`chart-placeholder` 类仅用于无图表时的开发占位**，不得作为 ECharts 的挂载目标（该类含渐变背景，ECharts 透明背景会导致背景色外漏）。

**禁止嵌套规则**：
- `stats-grid` **不可**嵌套在 `content-card` 内 → 直接放在 `b-content` 下
- `charts-grid` **只能**包含 `b-chart-card`，不可包含 `content-card`
- `b-stat-card` **不可**放在 `b-chart-body` 内

**加载顺序**（不可颠倒）：
```html
<script src="scripts/echarts.min.js"></script>
<script src="scripts/echarts-theme-lingjing.js"></script>
```

**初始化规则**（强制）：
```javascript
// ✅ 必须根据当前 data-theme 动态选择 scene，保证深/浅色图表色板正确切换
function initCharts() {
  var scene = document.documentElement.getAttribute('data-theme') === 'dark'
              ? 'b_system_dark' : 'b_system';
  var tk = LingJingChart.getTokens(scene);
  var chart = LingJingChart.init(document.getElementById('myChart'), scene);
  chart.setOption(buildMyOption(tk));
}
window.addEventListener('resize', function(){ LingJingChart.resizeAll(); });

// ❌ 固定传 'b_system' 不感知主题——深色模式图表色板不会切换
var chart = LingJingChart.init(el, 'b_system');

// ❌ 禁止裸 echarts.init()
var chart = echarts.init(el);
```

**颜色规则**：
- 从 `LingJingChart.getTokens('b_system').series` 取色，顺序：`[0]` 航空蓝、`[1]` 脉冲青、`[2]` 信号绿、`[3]` 琥珀、`[4]` 错误红、`[5]` 靛蓝
- 状态映射色：直接用 `tk.series[N]`，不允许写 `'#0066CC'` 等硬编码
- **❌ 严禁在 ECharts option 内写 CSS 变量字符串**（如 `color: 'var(--border-default)'`）——ECharts 无法解析 CSS 变量，这类写法在任何主题下都不生效，坐标轴/刻度线颜色必须完全交由 `LingJingChart.init()` 注册的灵境主题控制，**不得在 option 里单独设置 `axisLine`、`axisLabel`、`splitLine` 的颜色**

**主题联动规则**（强制）：

图表配色与坐标轴样式均由灵境 ECharts 主题驱动，切换 `data-theme` 后必须销毁并重建实例，否则颜色不会跟随。

1. **先设主题，再初始化图表**：在脚本顶部最先完成 `html.setAttribute('data-theme', savedTheme)`，**然后**才调用 `initCharts()`——否则 `getTokens()` 会读到错误的主题色板

2. **工厂函数模式**（唯一允许的写法）：
```javascript
// ✅ 正确：工厂函数 + 命名 initCharts()，可在主题切换时复用
function buildXxxOption(tk) {
  return { /* option，用 tk.series[N] 取色，不写轴颜色 */ };
}
var charts = {};
function initCharts() {
  var tk = LingJingChart.getTokens('b_system');
  charts.xxx = LingJingChart.init(document.getElementById('chartXxx'), 'b_system');
  charts.xxx.setOption(buildXxxOption(tk));
}

// ❌ 禁止：IIFE 无法在主题切换时重建
(function() { var chart = LingJingChart.init(...); chart.setOption({...}); })();
```

3. **主题切换时重建**：在 `applyTheme(isDark)` 或等效的主题切换回调里，必须先 dispose 再 reinit：
```javascript
function applyTheme(isDark) {
  document.documentElement.setAttribute('data-theme', isDark ? 'dark' : 'light');
  // 销毁旧实例 → 用新主题重建（保证 getTokens 取到正确色板）
  Object.values(charts).forEach(function(c) { if (c && !c.isDisposed()) c.dispose(); });
  charts = {};
  initCharts();
}
```

4. **grid 间距**：含图例或较长轴名时，必须显式设置 `grid: { containLabel: true }`，防止 ECharts 自动计算导致各图表边距不一致：
```javascript
grid: { top: 36, right: 8, bottom: 0, left: 0, containLabel: true }
```

**B 端视觉约束**（区别于 UE5 的霓虹风格，B 端应专业克制）：
- 折线图：允许端点 `symbol: 'circle'`，`smooth: true`，面积填充 `areaStyle.opacity ≤ 0.08`
- 柱状图：`barMaxWidth: 36`，圆角 `borderRadius: [4,4,0,0]`，单色或按类别着色
- 环形图：`radius: ['48%','70%']`，`label.show: false`，右侧 `legend` 说明
- 不允许三维图表（`bar3D`/`surface` 等 GL 扩展）

**资源闭环**：
- `echarts.min.js` v5.6.0 已随技能包分发（`scripts/echarts.min.js`，~1MB），直接使用本地路径，禁止替换为 CDN 引用
- `skill-audit.js` 的 `bare_echarts_init` 检查：裸 `echarts.init()` 视为 **ERROR**

**参考示例**：`examples/b-system/b-system-charts.html`（折线 + 柱状 + 环形 + 表格完整演示）

### 1.1.b.logo  B 端品牌 Logo 规范（强制）

统一使用 `logo-flat.png`，浅色和深色主题均用同一文件，**不做主题切换**。

**DOM 结构**：
```html
<!-- b-sidebar-logo 内放 img，禁止用 SVG 占位 -->
<div class="b-sidebar-logo">
  <img src="assets/logo-flat.png" alt="灵境" height="32">
</div>
```

**复制命令**（生成项目时必须执行）：
```
copy "<skill_root>/assets/logo-flat.png" "<project>/assets/logo-flat.png"
```

### 1.1.b.btn 按钮文案与溢出强制规范

> 本节约束所有场景（B 端 / UE5 / Website / Presentation）的按钮组件。

**文案长度**：按钮文案必须 ≤ 6 个汉字（含标点），采用"动词+宾语"格式（如：`新建工单`、`立即保存`、`下载报告`）。

**UI 层强制**：所有 `btn-primary`、`btn-secondary`、`btn-ghost` 类已设置 `white-space: nowrap; flex-shrink: 0`，**文案超长不会折行，而是按钮宽度溢出容器**，视为设计错误。

**违规示例**：
```html
<!-- ❌ 文案过长，按钮会溢出 -->
<button class="btn-primary">立即提交审核申请</button>

<!-- ✅ 简化文案 -->
<button class="btn-primary">提交审核</button>
```

**图标按钮**：`btn-icon` 仅放单个图标，无文字；必须提供 `aria-label`、`title` 属性说明操作语义。

### 1.1.c AI 助手 / 工作台 场景扩展规约
- **骨架约束**：页面应以 `.chat-layout` 为根布局，内部包含消息列表 `.message-bubble`、工具调用卡片 `.tool-call-card`、任务状态卡 `.task-status-card` 等官方组件。
- **扩展梯度**：当需要承载更复杂的 AI 结果面板或工单协同视图时：
  1. 优先在 `.message-bubble`、`.tool-call-card` 内通过内容和子区块扩展，不新增聊天气泡类名；
  2. 如需区分角色/状态，可在 `.message-bubble` 上叠加项目修饰符类（如 `message-bubble--assistant`、`message-bubble--warning`），样式由项目 CSS 提供；
  3. 确需新工作台组件时，只能定义项目前缀类（如 `.pj-ai-task-inspector`），并嵌套在 `.tool-call-card` 或 `.task-status-card` 等官方容器内部，禁止替换 `.chat-layout` 骨架。

### 1.1.website.logo  网站品牌 Logo 规范（强制）

统一使用 `logo-flat.png`，浅色和深色主题均用同一文件，**不做主题切换**。

**DOM 结构**（放在 `website-nav-brand` 内）：
```html
<a href="/" class="website-nav-brand">
  <img src="assets/logo-flat.png" alt="灵境" height="36">
</a>
```

### 1.1.d 框架层强一致性（B 端 / 网站 / UE 必须）
- **主定义入口**：框架层强一致的具体强制类与 DOM 骨架，以 `0.0.2.b` 与 `scene_coverage_matrix.yml.shell_consistency` 为准，本节不再重复罗列。
- **执行边界**：即使主体页面进入 Level 2 / Level 3，框架层也只能复用官方骨架，不得重做；项目级差异应落在主内容区的信息架构、模块组合、视觉节奏与交互流程。

---

## 2. 核心设计原则

### 2.1 内容驱动布局 (CDL)
布局应服务于内容，而非让内容去适应固定模板。
- **结构化数据**：优先使用 `.grid-dynamic` 或 `.grid-master-detail`。
- **任务流导向**：优先使用 `.stepper` 或左侧导航 + 右侧作业区。
- **高信息密度**：B 端系统宜保持 `.spacing-md` 到 `.spacing-lg` 的紧凑平衡，避免间距过大导致页面显得松散。

### 2.2 视觉降噪与一致性
- **避免硬编码样式**：页面主结构通常不建议直接使用 `style="..."`。
- **变量优先**：颜色优先使用 `var(--theme-*)` 或 `var(--neutral-*)`。
- **组件对齐**：卡片优先统一使用 `.content-card`、`.b-chart-card` 或 `.kpi-hero-card` 等规范类，保持投影与描边的一致性。

### 2.3 组件扩展梯度（通用）
- **一级：内容扩展（不新增类名）**：在官方组件（如 `.content-card`、`.advanced-data-table`、`.chart-card`、`.message-bubble` 等）内部，通过增加字段区块、说明文本、图表等方式承载新增需求，禁止为此创建新的组件前缀类名。
- **二级：修饰符扩展（modifier）**：确需视觉强化时，只能在官方组件类上叠加修饰符类（如 `b-stat-card b-stat-card--warning`、`message-bubble message-bubble--assistant` 等）；修饰符样式必须由调用方项目的 CSS 提供，技能包 dist 中不新增这些类。
- **三级：项目组件扩展（项目前缀）**：确需全新组合组件时，只能使用项目前缀类名（如 `.pj-b-system-*`、`.pj-ai-*`），并嵌套在对应场景的骨架与官方组件内部；不得以任何项目前缀替换或复制场景骨架类（如 `.b-layout-sidebar`、`.ue5-overlay-root` 等）。自定义类内部样式值**必须全部使用 CSS Token**（见 §3.0.c Step 4 和 §4），严禁硬编码颜色 / 间距 / 字号。

---

### 2.4 B 端场景推荐组件栈（快速选型清单）

> AI 生成 B 端页面时，**优先按此清单选类名**，不需要在 CLASS_NAME_REFERENCE 中逐字段查找。

| 功能区域 | 推荐类名组合 | 禁止使用 |
|:---|:---|:---|
| **页面骨架** | `b-layout-sidebar` > `b-sidebar` + `b-main` | `b-layout`、`b-body`（不存在） |
| **顶部栏** | `b-header` > `b-header-left` + `b-header-right` | 自定义 header 类 |
| **侧边导航** | `b-sidebar-header` + `b-sidebar-nav b-scrollable` + `b-sidebar-nav-list` + `b-sidebar-nav-item` > `b-sidebar-nav-link` | 自定义 nav/menu 类 |
| **侧边栏收起** | `b-sidebar-footer` > `b-sidebar-toggle`（**必须**，见 §1.1.b.sidebar） | 省略此按钮 |
| **内容区** | `b-content` > 直接放 `stats-grid` / `search-bar` / `content-card` | `b-content-wrapper`（不存在） |
| **KPI 指标卡** | `stats-grid` > `b-stat-card[data-color]` > `b-stat-header` + `b-stat-value` + `b-stat-change` | `card-body`、`b-stat-body`、`b-stat-trend`（不存在） |
| **全局筛选行** | `search-bar` > `filter-select` + `btn-primary` + `btn-ghost` | `filter-panel`（仅用于表格侧边） |
| **数据表格** | `data-table-container` > `data-table` | 裸 `<table>` 无容器 |
| **高级表格** | `advanced-data-table` > `table-toolbar` + `table-content` + `data-table-container` | — |
| **内容卡片** | `content-card` > `card-header`（含 `card-title` + 右侧操作区）+ 内容直接放卡片内 | `content-card-header`、`content-card-body`（不存在） |
| **状态时间线** | `status-timeline` > `status-timeline-item` > `status-timeline-dot` + `status-timeline-content` | 自定义 `.timeline` |
| **抽屉面板** | `drawer-overlay` + `drawer-container` > `drawer-header` + `drawer-body` + `drawer-footer` | 自定义 `.drawer`、`.modal` |
| **表单** | `form-group` > `form-label` + `form-input` / `form-select` / `form-textarea` | — |
| **按钮** | `btn-primary` / `btn-ghost` / `btn-outline` / `btn-icon` | `b-btn`、`b-button`（不存在） |
| **标签徽章** | `badge badge-success/warning/danger/primary` | 自定义 `.tag`、`.chip` |
| **主题切换** | `btn-icon#btnTheme` + `applyTheme()` JS（**必须**，见 §1.1.b.theme） | 省略主题功能 |

### 2.5 UX 角色 → UI 组件映射表

> 从 `ux_spec.component_roles[*].lingjing_core_class` 落到 HTML 时，参考此表直接选类名，避免猜测。

| UX 角色（component_role） | 推荐 UI 类名 | 说明 |
|:---|:---|:---|
| `kpi-card` / `stat-card` | `b-stat-card` + `stats-grid` | 必须用 `data-color` 区分颜色 |
| `filter-bar` / `search-bar` | `search-bar` + `filter-select` | 顶部全局筛选，不用 filter-panel |
| `data-table` / `list-table` | `data-table-container` > `data-table` | 必须有容器包裹 |
| `advanced-table` / `list-detail` | `advanced-data-table` + `table-toolbar` + `filter-panel` | filter-panel 放在表格右侧列 |
| `content-card` / `info-card` | `content-card` | 通用内容块 |
| `chart-card` / `viz-card` | `content-card` + ECharts canvas | 图表外壳用 content-card |
| `detail-panel` / `side-panel` | `drawer-overlay` + `drawer-container` | 触发：点击列表行 |
| `timeline` / `activity-log` | `status-timeline` / `activity-timeline` | 时间轴两种风格 |
| `form-page` / `edit-form` | `form-group` > `form-label` + `form-input` | — |
| `sidebar-nav` / `main-nav` | `b-sidebar` + `b-sidebar-nav-link` | 必须带展开/收起 |
| `topbar` / `page-header` | `b-header` + `b-header-left/right` | — |
| `badge` / `status-tag` | `badge badge-{type}` | type: success/warning/danger/primary |
| `progress-bar` | `task-progress` + `task-progress-inner` | 库内进度条类 |
| `modal` / `dialog` | `drawer-overlay` + `drawer-container`（居中定位） | 无独立 modal 类，用 drawer 变体 |
| `tabs` / `tab-bar` | `tab-bar` > `tab-item` | — |

### 2.6 项目扩展类白名单规则（pj-* 前缀）

> 解决自定义 utility 类被 `skill-audit.js` 报 `unknown_classes ERROR` 的问题。

**规则**：凡类名以 `pj-` 开头的，审计工具**只给 WARN 不给 ERROR**，不会阻断构建。

| 允许方式 | 说明 |
|:---|:---|
| `.pj-{scene}-*` | 场景级项目类，如 `.pj-b-system-maintenance-card`、`.pj-ue5-timeline` |
| 嵌套在官方容器内 | 必须是 `content-card`、`advanced-data-table` 等官方容器的**子元素**，不能替换骨架类 |
| 内部只用 CSS Token | 样式值必须全部引用 `var(--xxx)` token，禁止硬编码颜色/间距/字号 |

**不允许**：
- `pj-layout-sidebar`、`pj-sidebar`——替换框架骨架，**仍报 ERROR**
- 不带前缀的自定义类（如 `.section-header`、`.timeline-item__meta`）——**仍报 ERROR**（未知类检查无豁免；若需扩展请使用 `pj-*` 前缀）


### 2.7 候选组件晋升规则（candidate → canonical）

> **三态治理模型**：`unknown → ERROR`（必须修复）·  `candidate → WARN`（允许并标注）·  `canonical → PASS`（完全受信）

#### 什么是 candidate 组件

- 业务场景中已验证功能价值，但设计尚未定稿（间距 / 颜色方案待评审）
- 已在 `data/class_registry.json` 中以 `"type": "candidate"` 登记
- `skill-audit.js` 对其产生 **WARN**（`candidate_classes`），不产生 ERROR
- **禁止跨项目直接复制**——设计不稳定，复制后难以统一升级

#### 晋升条件（candidate → canonical）

| 晋升门槛 | 说明 |
|:---|:---|
| 2+ 独立模板引用 | 组件在两个或以上互相独立的 HTML 页面中被使用，证明需求通用性 |
| 设计评审通过 | 视觉规范（颜色/间距/圆角/状态变体）已明确并写入组件文档 |
| CSS 移入 dist | 组件样式进入 `components/src/styles/` 并通过 `npm run build:css` 编译 |
| 审计 PASS | 在示例模板中运行 `skill-audit.js` 后无 ERROR，candidate_classes 清零 |

#### 当前 candidate 组件清单

| 组件 | 基础类 | 首次出现模板 | 晋升状态 |
|:---|:---|:---|:---|
| 设备状态矩阵 | `device-matrix` / `device-card` | b-system-ai-assistant.html | 待第2个模板 |
| 迷你趋势图 | `stat-sparkline` / `stat-spark` | b-system-ai-assistant.html | 待第2个模板 |
| 超时进度条 | `overrun-bar` / `overrun-fill` | b-system-ai-assistant.html | 待第2个模板 |
| 工时标签 | `duration-tag` | b-system-ai-assistant.html | 待第2个模板 |
| 问题列表行 | `issue-row` | b-system-ai-assistant.html | 待第2个模板 |
| AI 解决方案步骤 | `ai-solution-steps` / `ai-step-num` | b-system-ai-assistant.html | 待第2个模板 |

#### 使用限制

- 同一项目内可使用 candidate 类，视为稳定约定
- **禁止**将含 candidate 类的模板直接作为跨项目交付物（应标注"含候选组件，交付前需确认晋升状态"）
- 若 3 个大版本（v3.x → v6.x）未晋升，自动降级为 `pj-*` 项目前缀类，并从 registry 中移除


## 3. 典型场景组件推荐 (Scenario-Based Recommendation)

### 3.0 场景-模板应用顺序与三级策略

1. **Level 1：模板直用 / 轻调 (Template-first)**：现有模板与目标场景高度相似时，优先复用骨架与关键组件矩阵，可以调整内容分组、模块显隐与组件排序，但必须保持整体导航结构与基线布局不被拆散。
2. **Level 2：组件与规则编排 (Composition)**：当无单张模板能直接覆盖（如复杂列表页、详情页、配置页、驾驶舱等）时，应基于场景规则和 `1.1` 的最小矩阵，重新编排官方组件与布局外壳，产出“同一设计语言下的新页面结构”，而不是勉强把需求塞进某一张模板里。
3. **Level 3：基于规范的场景扩展 (Spec-based Extension)**：当业务进入新领域或为多场景混合时，在继续复用设计令牌、间距节奏和核心组件的前提下，可以为该项目定制新的模块组合与信息架构；不同项目**必须**在信息结构、模块组合或视觉节奏中至少一处做出项目级差异，避免所有项目页面“长成同一张脸”，整体观感应是“同一家族”而非“同一模板改文案”。

### 3.0.a Level 判定矩阵（执行前必须回答）
- 在动手前，AI 必须先读取 `scene_coverage_matrix.yml`，并按 `decision_matrix.*.machine_rules` 至少回答以下字段：
  1. `template_match_score` 是否达到 `level_1.machine_rules.template_match_score_min`，且主任务流 / 导航骨架 / 信息架构一致？若是，优先进入 **Level 1**。
  2. 若未达到 Level 1，现有组件与模块骨架是否仍覆盖 `level_2.machine_rules.module_coverage_percent_min` 所要求的主模块比例？若是，进入 **Level 2**。
  3. 若 `missing_key_modules_count >= level_3.machine_rules.min_missing_key_modules`，或进入新业务域 / 新信息架构，则必须进入 **Level 3**。
- 若需求包含“对齐技能包 / 对标示例”，表示**框架层必须强一致**，但并不自动等于整页必须停留在 Level 1；主体内容仍可按证据进入 Level 2 / Level 3。
- 最终摘要必须写明：`scene_id`、`chosen_level`、`template_match_score`、`missing_key_modules_count`、`retained_frame_shell`，以及进入该 Level 的证据。
- 模板取用必须“需求驱动”：允许单模板直用，也允许多模板片段编排；判定标准是 PRD 覆盖与结构合理性，而非“是否使用了某个指定模板/组件数量”。

### 3.0.b 模块骨架层（Module Shell Layer）
- 除整页模板外，AI 还必须把 `scene_coverage_matrix.yml.scene_coverage[*].module_shells` 视为**二级骨架资产**，优先用于 Level 2 页面编排。
- 当前可直接复用的模块骨架包括：
  - `b_system_dashboard_shell` / `b_system_list_detail_shell`
  - `website_landing_shell`
  - `ue5_overlay_shell`
  - `ai_workspace_shell`
  - `presentation_story_shell`
- 当整页模板不合适时，应先复用模块骨架，再补齐组件组合；只有当模块骨架也无法承载时，才进入 Level 3 的规范扩展。

> 以上三级策略适用于 B 端系统、官网、UE5 Overlay、AI 工作台等所有场景；AI 在执行时必须根据需求实际落点判断当前处于哪个 Level，并在摘要中用一句话标明（例如：“本次采用 Level 2：组件与规则编排”）。

| 场景 | 可优先参考的默认模板 / 受限模板 | 更适合的页面类型 |
| :--- | :--- | :--- |
| **B 端系统 / 作业后台** | `examples/b-system/b-system-complete.html` | 后台首页、生产计划、列表管理 |
| **UE5 Web Overlay / 数字孪生叠加层** | 默认模板：`examples/ue5-overlay/ue5_overlay_quality_tracking.html`、`examples/ue5-overlay/ue5_overlay_data_viz.html`、`examples/ue5-overlay/ue5_overlay_dashboard.html`；受限测试模板：`examples/ue5-overlay/ue5_overlay_engine_test.html`（仅限 UE5 引擎桥接 / 性能 / world-marker 测试，不进入任务主链） | UE5 Overlay 主线页、数字孪生监控、告警总览 |
| **营销 / 企业网站** | `examples/website/website-complete.html` | 官网首页、落地页 |
| **专业演示 / 汇报** | `examples/presentation/presentation-product.html` | 产品展示、商务汇报、项目规划 |

### 3.0.c 组件缺失扩展规约（Component Gap Protocol）

当没有任何现有组件 / 模板能完整覆盖业务需求时（通常对应 Level 2 编排阶段或 Level 3 扩展阶段），按以下六步顺序执行。**这是一个决策树，不是并行菜单——每向下走一步，意味着前一步确实不够用。**

#### Step 1 — 锁定框架层（必须保持不变）
- 保留场景外壳类：`ue5-overlay-root` + `ue5-overlay-safe-area` / `b-layout-sidebar` + `b-layout-topbar`
- 保留分区结构：topbar-hud、左侧 alert-center / 右侧 detail-panel（UE5）；侧边栏导航 + 内容区（B 端）
- 参照 §1.1.a / §1.1.b 最小命中矩阵确认外壳完整，此层不接受任何定制

#### Step 2 — 选用安全容器类承载自定义内容
从下表中选择最接近的容器作为父节点，将自定义内容填入其中：

| 适用场景 | 安全容器类 | 承载内容类型 |
| :--- | :--- | :--- |
| **UE5 / B 通用** | `detail-panel__body` | 右侧面板主体（可放任意 section） |
| **UE5 / B 通用** | `detail-panel__section` | 带 `<h3>` 标题的内容区块 |
| **UE5 / B 通用** | `alert-center__list` | 垂直滚动条目列表 |
| **UE5** | `charts-grid` / `charts-grid--single` | UE5 图表网格（子元素：`chart-placeholder`） |
| **B 端** | `charts-grid` → `b-chart-card` → `b-chart-body` | B 端图表卡片（子元素不可是 `content-card`；ECharts 挂在 `b-chart-body` 内的普通 div，不用 `chart-placeholder`） |
| **UE5 / B 通用** | `data-table-container` | 横向滚动表格保护层 |
| **B 端** | `content-card` | 通用内容卡片：表格、表单、自定义文本区块的标准外壳（含 `card-header` + `card-title`）。⚠ **不用于包裹** `stats-grid` / `charts-grid` / `b-chart-card`，这些组件自身已含卡片样式，嵌套会造成双层内边距 |
| **B 端** | `stats-grid` | KPI 指标网格（⚠ 不可嵌套在 `content-card` 内，直接放 `b-content` 下） |
| **B 端** | `kpi-dashboard-grid` | 仪表盘指标网格（⚠ 同上，直接放 `b-content` 下） |
| **B 端** | `filter-panel-body` | 筛选条件区域 |
| **B 端** | `form-section` / `form-group` | 表单分组 |
| **Website** | `website-section` | 页面区块 |
| **Website** | `website-section-header` | 区块标题 + 副标题组合 |

#### Step 3 — 在容器内优先填入已有原子类
用注册表中的原子组件填充容器，不要重造轮子：

| 原子类 | 用途 |
| :--- | :--- |
| `status-dot status-dot--success/warning/error` | 状态圆点 |
| `badge-primary` / `badge-success` / `badge-warning` / `badge-error` | 标签徽章（B 端 CSS 实际用**单破折号**，⚠ 禁用 `badge--success` 双破折号写法）|
| `data-trend data-trend--up/down` | 趋势箭头 + 数值 |
| `topbar-hud__stat topbar-hud__stat--success/warning/critical/info/brand` | KPI 指标卡（UE5 topbar 专用） |
| `detail-panel__list-row` + `__list-label` + `__list-value` | 键值对列表行 |
| `detail-panel__metric` + `__metric-label` + `__metric-value` | 指标数值行 |
| `table-ue` | 精简表格（用在 `<table>` 上，UE5 overlay 场景） |
| `data-table` | 标准数据表格（用在 `<table>` 上，B 端场景；必须套 `data-table-container`） |
| `advanced-data-table` | B 端**布局容器 `<div>`**（非 `<table>`）：三比二双列 grid，左侧放 `data-table`，右侧放筛选面板；**勿直接用在 `<table>` 元素上** |
| `chart-placeholder` | ECharts 图表容器（必须配合 `LingJingChart.init()`） |

#### Step 4 — 自定义 DOM 只允许使用 CSS Token，禁止硬编码任何值

```html
<!-- ✅ 正确：Token 着色 -->
<div style="background: var(--bg-card); border: var(--glass-border);
            border-radius: var(--radius-md); padding: var(--spacing-md);
            color: var(--theme-text-primary);">
  自定义内容
</div>

<!-- ❌ 错误：硬编码颜色与间距 -->
<div style="background: rgba(255,255,255,0.9); border: 1px solid rgba(28,102,196,0.15);
            border-radius: 8px; padding: 16px; color: #0F172A;">
  自定义内容
</div>
```

完整可用 Token 见 §4 速查表和 `docs/css-token-reference.md`。

#### Step 5 — 项目前缀类（仅 Level 3 最后手段）
仅当 Step 2–4 仍无法满足视觉需求时，可自定义新类名：
- 格式：`.pj-{scene}-{component}` 例如 `.pj-b-system-kanban-card`、`.pj-ue5-process-node`
- **类内部所有样式值必须通过 CSS Token 引用，严禁任何硬编码**
- 不得用项目前缀类替换场景骨架类（`ue5-overlay-root` 等）

#### Step 6 — 运行 Audit，修复所有 ERROR
```bash
node scripts/skill-audit.js <html文件> --scene <场景id>
# 场景 id：b_system | ue5_overlay | website | presentation
```
有 ERROR → 修复后再重跑，确认 PASS 才可交付。WARN 须在交付说明中标注原因。

> **大多数业务场景在 Step 2–3 就能完成落地**，需要 Step 4 的情况少，Step 5 应极少出现。

---

### 3.1 航空 B 端列表页 (Standard List)
- **推荐布局**: `grid-fixed-4` (统计区) + `advanced-data-table` (主体区)
- **核心组件**: `.advanced-data-table`, `.table-toolbar`, `.filter-panel`, `.status-dot`, `.badge`

### 3.2 航空驾驶舱/监控 (Aviation Ops Console)
- **推荐布局**: `grid-dynamic` + `glass-surface`
- **核心组件**: `.flight-metric-card`, `.route-leg-card`, `.mission-status-board`, `.chart-card`, `.metric-trend`

---

## 4. 样式令牌 (Tokens) 核心索引

> **完整参考：`docs/css-token-reference.md`**（含所有场景的完整变量表、深色/浅色对照、自定义组件用法示例）
> 本节仅列 §3.0.c Step 4 中最常用的速查集合。

### 4.1 跨场景通用 Token（Light/Dark 主题自动切换）

| 分类 | Token | 语义用途 |
| :--- | :--- | :--- |
| **品牌色** | `--theme-primary` | 主按钮、激活态、主要高亮 |
| **品牌色** | `--theme-secondary` | 辅助操作色、次级高亮 |
| **品牌色** | `--theme-accent` | 成功态、正向反馈 |
| **文字** | `--theme-text-primary` | 标题、正文、核心数值 |
| **文字** | `--theme-text-secondary` | 描述、标签、元信息 |
| **背景** | `--bg-base` | 页面底色 |
| **背景** | `--bg-card` | 卡片 / 面板背景（最常用） |
| **背景** | `--bg-glass` | 玻璃拟态浮层背景 |
| **边框** | `--glass-border` | 容器边框（完整 border 值，直接赋给 `border:`） |
| **阴影** | `--shadow-sm` / `--shadow-md` / `--shadow-lg` | 层次阴影 |
| **状态** | `--success-base` / `--warning-base` / `--error-base` / `--info-base` | 状态色 |
| **间距** | `--spacing-xs/sm/md/lg/xl` | 4 / 8 / 16 / 24 / 32 px |
| **圆角** | `--radius-sm/md/lg` | 6 / 8 / 12 px |
| **字号** | `--font-size-xs/sm/base/lg/xl/2xl` | 12~32 px |

### 4.2 UE5 Overlay 场景专属 Token

| Token | 值 / 语义 |
| :--- | :--- |
| `--ue5-overlay-text-strong` | `#f2f7ff` 最强文字（告警标题、大数值） |
| `--ue5-overlay-text-base` | `rgba(221,230,242,0.88)` 正文 |
| `--ue5-overlay-text-muted` | `rgba(185,201,220,0.72)` 次要文字 |
| `--ue5-overlay-panel-bg` | 面板半透明渐变（直接赋给 `background:`） |
| `--ue5-overlay-panel-border` | 面板边框（低对比白半透明） |
| `--ue5-overlay-card-bg` | 卡片深色背景 |
| `--ue5-overlay-card-border` | 卡片边框 |
| `--ue5-overlay-brand` | `#4f8df5` 品牌蓝 |
| `--ue5-overlay-success` | `#02c39a` 成功绿（霓虹调） |
| `--ue5-overlay-warning` | `#ffb547` 警告琥珀（霓虹调） |
| `--ue5-overlay-danger` | `#ff4a5b` 危险红（霓虹调） |
| `--ue5-overlay-info` | `#37c3ff` 信息蓝（霓虹调） |

### 4.3 B 端管理系统专属 Token

| Token | 值 / 语义 |
| :--- | :--- |
| `--color-aero-blue` | `#0066CC` 航空蓝（主操作色） |
| `--color-pulse-cyan` | `#0099AA` 脉冲青（次操作色） |
| `--color-signal-green` | `#00A383` 信号绿（正向状态） |
| `--color-warning-amber` | `#D97706` 警告琥珀 |
| `--color-error-red` | `#DC2626` 错误红 |
| `--neutral-50` ~ `--neutral-900` | Slate 中性色阶（背景→文字，共 10 级） |
| `--glass-shadow` | `0 8px 32px rgba(28,102,196,0.08)` 品牌蓝浅阴影 |
| `--bg-glass-accent` | `rgba(0,102,204,0.05)` 品牌蓝极浅填充（hover/active） |

---

## 5. 质量检查清单 (AI 自检)

**硬门槛（必须）**：进入最终输出前，以下关键项必须全部满足：

- [ ] **项目结构对齐**：是否优先复用了调用方项目现有技术栈、目录和路由？
- [ ] **引用路径**：是否在调用方项目的有效路径下接入了灵境样式资源？
- [ ] **运行依赖闭环**：图标库/图表库是否优先本地落地并以本地路径引用（验收模式禁止仅 CDN）？
- [ ] **文件证据**：是否至少读取过一个最接近的模板或样式入口，并读取了 `scene_coverage_matrix.yml`？
- [ ] **Level 判定**：是否已根据 `3.0.a` 明确给出 `scene_id / chosen_level / template_match_score / missing_key_modules_count / retained_frame_shell`，且证据充分？
- [ ] **类名归一化**：是否已将历史别名统一归一化为 canonical 类名？
- [ ] **类名真值双校验**：是否完成“生成前 + 生成后”类名命中校验？是否杜绝了把 `semantic_id/id` 直接写入 HTML class？
- [ ] **框架层强一致**：B 端顶部栏 + 左侧菜单、网站顶部栏、UE5 顶部 HUD 等框架层是否严格复用 `scene_coverage_matrix.yml.shell_consistency` 中的官方骨架，而非自建平替？
- [ ] **布局容器防撞与防溢出**：对于 Overlay 场景是否使用了 `layout_shells.class_name` 对应容器？对于 B 端超宽表格是否使用了 `data-table-container` 溢出滚动保护？
- [ ] **DOM 形态真值**：关键组件是否满足结构约束（例如 `div.data-table-container > table.data-table > thead/tbody`），避免“类名存在但结构错误”导致样式错位？
- [ ] **PRD 需求覆盖与图表落地**：是否完整覆盖了业务 PRD 的所有模块？生成的 HTML 结构是否基于内容需求而非机械复刻模板？PRD 要求的图表是否已完成 DOM + 脚本初始化，而非占位图标？
- [ ] **图表 Token 绑定**：图表是否显式绑定灵境 Token 色板与轴线/图例语义色，而非沿用库默认主题？
- [ ] **Level 判定合理性**：若 PRD 模块显著多于模板，是否已根据 Level 2/3 重新排版，而不是在 Level 1 上强行删减？
- [ ] **语义类名**：是否优先复用了规范类？
- [ ] **图标初始化**：是否在 DOM 就绪时全量调用 `lucide.createIcons()`？
- [ ] **表格密度**：表格行高是否符合 B 端可读密度？
- [ ] **布局与间距节奏**：页面主区域是否遵循 4/8px 间距节奏，模块间距与内部元素间距是否拉开足够层次，避免“所有东西一股脑堆在一起或白到空心”？
- [ ] **样式完整性**：页面是否至少命中了当前场景的最小组件矩阵（见 `1.1`），核心区域是否有明显的视觉样式支撑（卡片、面板、HUD 等），而不是仅有裸 HTML 结构？若因为技能包覆盖度限制确实无法提供样式，是否在摘要中说明“仅提供结构，无专用样式”？
- [ ] **反同质化**：若本次为 Level 2 / Level 3，是否至少明确了一项项目级差异（信息结构 / 模块组合 / 视觉节奏），而不是仅在模板上改文案？
- [ ] **模板复用边界**：若本次为 Level 1，是否证明模板覆盖足够高；若为 Level 2 / Level 3，是否说明复用了哪些框架层、模块骨架与组件，而非“整页照搬再换词”？
- [ ] **UE5 HUD / 告警 / 图层观感**（仅限 UE5 场景）：HUD 顶栏、告警中心、图层切换、世界标注详情等区域是否基于官方骨架实现，并在视觉上保持通透、低干扰、信息有层次；是否避免大面积不透明块遮挡三维视图核心区域？
- [ ] **路由与跳转**：是否依据 `ux_spec` 关键操作生成了真实可点击流转？

---

## 6. 进阶参考
- **文档导航**: `docs/DOCS_STATUS_SUMMARY.md`
- **详细目录**: `docs/COMPONENT_CATALOG.md`
- **交互规范**: `docs/INTERACTIONS.md`
