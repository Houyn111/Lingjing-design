## 🛑 EXTENSION_GUARD — Phase 1 扩展与升级护栏（b_system + ue5_overlay）

> **目的**：约束 Claude Code / AI 在 `b_system` 与 `ue5_overlay` 场景下的扩展行为，明确哪些情况必须询问人类、复审 Level，哪些扩展是直接禁止的。
> **范围**：仅适用于当前 Phase 1 的 `b_system` 与 `ue5_overlay` 场景。

---

## 1. 何时必须停下来问人（stop & ask）

> 满足以下任一条件时，不得静默决策，必须在输出中明确提示“需要人工确认”，并给出当前判断与疑点。

### 1.1 Scene / Type / Mode 不明确
- 无法从需求中明确区分：
  - `b_system` vs `website`：既有运营后台元素，又强调营销转化时；
  - `b_system` vs `ue5_overlay`：既有后台指标，又要求三维视图与 world-marker 时；
- 无法从 `task_router.json` 与模板映射中确定唯一的：
  - `target_type`（system）；
  - `target_mode`（UE5）。

### 1.2 System 类型边界不清
- 需求同时满足多个类型特征：
  - 如“既像仪表盘，又要求完整工单列表 + 复杂筛选 + 详情浮层”；
- 当前候选任务中，`b_system_dashboard_overview` 与 `b_system_list` / `b_system_advanced_list` / `b_system_detail` 多个 id 均有较高匹配度，且无法通过简单关键词区分。
- 对于“任务清单 + 状态统计 + 异常提醒 + 少量筛选”这类生产管理任务：
  - 若未明确首屏主任务流到底是“看 KPI / 统计概览”还是“查表格列表并处理任务”，必须 stop&ask；
  - 至少补问两点：① 任务清单是否是页面主区主体；② 异常提醒是摘要卡片，还是独立待办 / 告警队列；
  - 未澄清前，不得静默默认回 `b_system_dashboard_overview`，也不得直接升级为 `b_system_advanced_list`。
- 推荐的澄清问题（b_system）：
  - dashboard vs list：
    - “首屏主视图是 KPI/图表为主，还是表格列表为主？”
    - “用户进入页面后，最常做的第一件事是看整体趋势，还是筛选并处理单条记录？”
  - list vs advanced_list：
    - “筛选条件是否需要长期占据左侧独立面板，并与表格并列展示？”
    - “筛选维度是否多到需要分组/折叠，而不是放在顶部一行 search-bar 内？”
  - detail vs dashboard / workspace：
    - “本页是否只关注单个实体的全链路信息，还是同时承载多个对象的整体运营视图？”
    - “顶部是否需要成组 KPI 网格（stats-grid / charts-grid），如果是，是否考虑拆出单独 dashboard？”



### 1.3 UE5 Mode / 驾驶舱边界不清
- 在以下模式之间摇摆不定：
  - Mode 2 vs Mode 3：需求同时强调右侧设备详情与左侧告警中心；
  - Mode 2/3 vs Mode 5：需求同时明确提出“双侧固定面板 + 底部 Dock”，但业务方对复杂度接受度不明；
  - Mode 2/3/5 vs 数字孪生驾驶舱：需求中出现“驾驶舱 / cockpit / control center”等字样，但同时又希望降低复杂度。
- 推荐的澄清问题（ue5_overlay）：
  - minimal vs Mode 1：
    - “是否明确需要顶部 HUD 展示全局 KPI 或快速操作？”
    - “页面的主要信息是 HUD + 面板，还是只在三维场景上做轻量标注？”
  - Mode 2 vs Mode 3：
    - “告警信息是用一个完整的告警中心面板来承载，还是只是详情面板里的一个区域？”
    - “用户主要流程是按设备/批次查看详情，还是在告警队列中逐条处理告警？”
  - Mode 3 vs 驾驶舱 / Mode 5：
    - “是否真的需要双侧固定面板 / 底部 Dock 等复杂布局元素？”
    - “业务方是否接受 cockpit 级复杂度，还是更希望保持轻量态势感知视图？”
- `ue5_overlay_digital_twin_cockpit` 的 `target_mode = "N/A"` 被命中时，必须提示“数字孪生驾驶舱仅在明确场景下启用”。


### 1.4 涉及跨业务域或跨场景混合
- 用户要求：
  - 在一个页面内同时承载多个业务域的工作台（例如“生产运营 + 市场运营 + 财务运营”全部混在一个 b_system 仪表盘）；
  - 在一个 UE5 Overlay 中同时做数字孪生驾驶舱 + 轻量监控视图 + 大量表格详情。 

### 1.5 需要使用 `limited` 模板或特殊角色模板
- 准备使用以下模板时：
  - `examples/ue5-overlay/ue5_overlay_sidepanel_dock_layout.html`（Mode 5，`use_scope: limited`）
  - `examples/ue5-overlay/digital_twin_overlay_dashboard.html`（数字孪生驾驶舱，`use_scope: limited`）
  - `examples/b-system/b-system-ai-assistant.html` 等非当前主线场景的 limited 模板
- 或准备使用在 `TRUTH_SOURCES.md` / `skill_version.json` 中被说明为仅用于 UE5 引擎集成 / 性能测试或 world-marker 测试、不作为普通业务任务主模板且未进入 `task_router` 主链的模板（例如 `examples/ue5-overlay/ue5_overlay_engine_test.html`）。

### 1.6 新增多个关键模块可能导致 Level 升级
- 在现有模板基础上，计划新增 ≥ 2 个 “scene_coverage_matrix.yml.decision_matrix” 所定义的关键业务模块；
- 新模块涉及新的信息架构层级（例如新增完整工作流区域、多视图联动区域等）。

---

## 2. 何时必须复审 Level（review Level）

> 以下情况不直接强制禁止，但必须重新评估当前 Level 是否合理，并在输出中说明理由。

### 2.1 b_system：从单模块扩展到多模块组合
- 原本选定 `level_1`，且仅在仪表盘中微调 KPI / 卡片内容；
- 后续 PRD 要求：
  - 新增完整的高级筛选区域（接近 `advanced_list`）；
  - 新增完整的详情区域（接近 `detail`）；
  - 新增新的工作流或审批轨迹模块；
- 若这些新增模块无法通过简单卡片重用实现，而需要明显重排布局，则应考虑从 `level_1` 升至 `level_2`。

### 2.2 b_system：需要多模板关键结构拼接
- 为了满足需求，计划在同一页面中同时引入：
  - `b-system-complete` 与 `b-system-production-plan` 等多模板的关键结构，而不仅是局部卡片参考；
- 此时应评估：
  - 当前页面是否仍属于“模板轻调”（Level 1）；
  - 还是已经进入“组件与规则编排”（Level 2）。

### 2.3 ue5_overlay：从 Mode 1/2/3 升级到 Mode 5 或 驾驶舱
- 当需求从：
  - 单 HUD 或 HUD + 右侧详情（Mode 1/2）
  - 升级为“双侧固定面板 + 底 Dock”（典型 Mode 5）；
- 或从普通监控/质量追踪场景升级为明确的“数字孪生驾驶舱”：
  - 必须重新评估 Level 是否应从 `level_1` 升至 `level_2` 甚至 `level_3`；
  - 并在 PRE-GEN 与后续说明中，明确这种升级的原因与对复杂度的影响。

### 2.4 审计结果提示关键结构变化
- `skill-audit.js` 的审计摘要中出现：
  - `template_match_score` 明显降低；
  - `missing_key_modules_count` 增加；
- 此时应复检当前 Level 判定是否与 matrix 中的规则仍然相符。

---

## 3. 何时禁止自动扩展（forbid auto extension）

> 以下行为在 Phase 1 中直接视为违规，应在输出中明确拒绝，并说明原因。

### 3.1 将 Mode 5 视为通用默认模板
- 在未得到明确业务指令与人工确认的前提下：
  - 不得将 `Mode 5`（双侧面板 + 底 Dock）用作任意 UE5 Overlay 的默认模式；
  - 不得在普通质量监控/态势感知场景中默认选用 `ue5_overlay_sidepanel_dock_layout`。

### 3.2 将 engine_test 拉入任务主链
- 不得：
  - 为 `examples/ue5-overlay/ue5_overlay_engine_test.html` 新增任务路由项；
  - 在普通业务需求（例如质量追踪、态势感知）中，将 engine_test 当作主模板使用；
- engine_test 仅可用于：
  - UE5 引擎集成测试；
  - world-marker 与桥接链路测试；
  - 不通过 `task_router` 主链进入。

### 3.3 使用 demo / forbidden 模板作为默认路由
- 所有在 `scene_coverage_matrix.yml` / `template_router.json` 中标记为：
  - `grade: demo` 或 `grade: anti_pattern`；
  - `use_scope: forbidden`；
- 一律不得作为：
  - `task_router.json` 中的 primary_templates / fallback_templates；
  - PRE-GEN 中的 `template` 字段值。

### 3.4 未经确认使用 limited 模板作为通用解法
- 对以下模板：
  - `ue5_overlay_sidepanel_dock_layout.html`、`digital_twin_overlay_dashboard.html` 等 `use_scope: limited` 的模板；
  - 在 `TRUTH_SOURCES.md` / `skill_version.json` 中被说明为仅用于 UE5 引擎集成 / 性能测试或 world-marker 测试、不进入 `task_router` 主链的模板（例如 `ue5_overlay_engine_test.html`）；
- 不得：
  - 在普通场景中直接使用作为主链模板；
  - 将其标记为新的任务路由 primary_template。

### 3.5 在 shell 与 class 真值之外自建骨架
- 对于 `b_system`：
  - 禁止替换 `b-layout-sidebar + b-sidebar + b-main + b-header` 框架壳；
- 对于 `ue5_overlay`：
  - 禁止替换 `ue5-overlay-root + ue5-overlay-viewport + ue5-overlay-safe-area` 外层骨架；`topbar-hud` 属于按需配置的 HUD 模块，而非强制框架层；
- 禁止：

  - 在上述框架层之外另起一套自定义根容器（如 `custom-overlay-root`、`my-dashboard-layout`）作为主要骨架。

### 3.6 普通列表误升为高级筛选列表
- 禁止仅因需求文案中出现“筛选”“过滤”等字样，就将普通列表页自动升级为 `advanced_list`：
  - 若筛选需求仍可由表格上方的筛选区 / 顶部筛选条承载，应优先保持 `list + top filter bar` 结构；
  - 只有当 PRD 明确要求“左侧独立筛选面板 / 多维复杂筛选 / 持续并列展示筛选条件”时，才可以考虑切换为 `advanced_list`，并按 `ROUTING_DECISION_PROTOCOL` 复查类型与 Level 判定。
- 当 PRE-GEN / 中间层已判定 `target_type = list` 时：
  - 若生成 HTML 中出现左侧 `filter-panel` / `advanced-data-table-side` 等高级筛选面板结构，应视为**违反本 Guard**，并由审计脚本给出 ERROR；
  - 在 Phase 1 中，除显式任务 id 为 `b_system_advanced_list` 外，默认禁止自动生成左侧筛选面板。
- 当 PRE-GEN / 中间层已判定 `target_type = advanced_list` 时：
  - 若生成 HTML 中未检测到 `advanced-data-table` + `filter-panel` / `advanced-data-table-side` 等典型高级筛选列表壳，应视为**advanced_list 壳缺失或类型判定错误**，由审计脚本给出 ERROR，建议降级为普通 list 或补齐左侧高级筛选面板结构。


### 3.7 Mode 2 误升为 Mode 3 / Mode 5
- 对于 `ue5_overlay_mode_2_hud_sidepanel`：
  - 默认布局为 HUD + 单侧质量/设备详情面板 + world-marker，不含告警中心面板、底部 Dock 或双侧固定面板；
  - 若 PRD 未明确出现“告警中心 / 告警列表 / 底部 Dock / 驾驶舱 / control center”等语义，不得从 Mode 2 升级为 Mode 3/5。
- 当 PRE-GEN / 中间层已判定 `target_mode = 2` 时：
  - 若生成 HTML 中出现 `.ue5-overlay-bottom-dock` / `.ue5-overlay-dock` 等 Dock 结构，或同时存在 `pj-ue5-layout-left` + `pj-ue5-layout-right` 这类双侧固定面板标记，应视为**布局升级跑偏**，由审计脚本给出 ERROR；
  - 如业务确需 Dock 或双侧固定面板，应改用 `layout_mode = 5` 候选模板，并在 PRE-GEN 中明确升级原因，由人工确认。

### 3.8 Mode 3 壳过轻 / 壳过重
- 对于 `ue5_overlay_mode_3_hud_alert_center`：
  - Mode 3 必须具备完整告警中心面板（`alert-center`），同时避免升级为驾驶舱级别布局；
- 当 PRE-GEN / 中间层已判定 `target_mode = 3` 或任务 id 为 `ue5_overlay_mode_3_hud_alert_center` 时：
  - 若生成 HTML 中未检测到 `alert-center` 相关壳结构，应视为**Mode 3 壳过轻**，由审计脚本给出 ERROR，建议降级为 Mode 2（质量追踪）或补齐告警中心面板；
  - 若生成 HTML 中检测到 `.ue5-overlay-bottom-dock` / `.ue5-overlay-dock` 等 Dock 结构，或同时存在 `pj-ue5-layout-left` + `pj-ue5-layout-right` 这类双侧固定面板标记，应视为**Mode 3 壳过重**，由审计脚本给出 ERROR，建议改用 `layout_mode = 5` 候选模板并由人工确认。

### 3.9 b_system 详情页误升级为仪表盘 / 工作台
- 对于 `b_system_detail`：
  - 详情页用于展示单个实体的完整信息（基本信息 + 状态时间线 + 关联记录），主任务流应围绕该实体展开；
  - 可以包含少量关联列表/表格，但不应在同一视图中承载多个独立主任务流或整体运营工作台。
- 当 PRE-GEN / 中间层已判定 `target_type = detail` 或任务 id 为 `b_system_detail` 时：
  - 如页面中检测到 `stats-grid` / `charts-grid` 等 KPI 网格壳，应视为在详情页中混入了 Dashboard 壳；
  - 若 PRD 同时强调“运营总览 / 多业务域工作台 / KPI 总览”等语义，应优先评估拆分为 dashboard + detail，而不是在 detail 中堆叠仪表盘模块。
- 审计脚本行为（由 `skill-audit.js` 实现）：
  - 在 `scene = b_system` 且 `task = b_system_detail` 时，检查 HTML 中是否出现 `stats-grid` 或 `charts-grid`；
  - 若检测到上述类名，则触发 `b_system_detail_dashboard_shell_forbidden`，给出 ERROR，并提示“详情页不应使用仪表盘壳，建议拆分为 dashboard + detail 或调整任务类型”。

### 3.10 Mode 1 与 minimal overlay 边界（单 HUD vs 极简无 HUD）
- 对于 `ue5_overlay_mode_1_single_hud`：
  - Mode 1 适用于需要在顶部展示少量全局 KPI、下方主要为三维视图与 world-marker 的轻量监控场景；
  - 典型结构为：`ue5-overlay-root` + `ue5-overlay-viewport` + `ue5-overlay-safe-area` + `topbar-hud`，通常不包含完整 `detail-panel` / `alert-center` 面板。
- 对于 minimal overlay（如 `ue5_overlay_minimal_no_hud.html`）：
  - 用于仅需世界标注 + 轻量说明的极简叠加场景；
  - 结构通常为：`ue5-overlay-root` + `ue5-overlay-viewport` + `ue5-overlay-safe-area` + 少量 `world-marker`，**不包含 topbar-hud / alert-center / detail-panel / Dock**。
- 当 PRE-GEN / 中间层已判定 `target_mode = 1` 或任务 id 为 `ue5_overlay_mode_1_single_hud` 时：
  - 若生成 HTML 中未检测到 `topbar-hud` 类，说明页面实际更接近 minimal overlay，应触发审计 ERROR，并建议改用极简模板或补齐 HUD；
  - 若 PRD 明确仅需“无 HUD、仅 world-marker 标注”的视图，不应继续使用 Mode 1，而是选择 minimal overlay 路径。
- 审计脚本行为（由 `skill-audit.js` 实现）：
  - 通过文件路径推断 layout_mode，当 `layout_mode = 1` 时检查是否存在 `topbar-hud`；
  - 若未检测到，则触发 `ue5_mode1_hud_missing`（ERROR），提示“单 HUD 模式未检测到 HUD，建议改用 minimal overlay 或补齐 HUD”。

---

通过本 Guard 协议，Phase 1 的 `b_system` 与 `ue5_overlay` 中间层可以在不增加复杂 schema 的前提下，明确哪些扩展可以放心自动决策，哪些升级必须停下与人类确认，哪些行为则需要直接拒绝，从而减少 Claude Code / AI 在关键决策上的“自由脑补空间”。
