# 📚 LingJing Core 文档导航与版本状态一览

> **目的**: 帮助 AI 工具和开发者快速区分「当前主版本文档」与「历史背景文档」，避免引用过期口径。
> **当前主版本**: v3.0.0 (Stable)

---

## 1. 当前主版本文档（v3.0.0 应优先阅读）

- **核心入口**
  - `SKILL.md`：当前版本的主执行协议，已按场景重写；版本唯一真值源在其 frontmatter 中声明。
  - `README.md`：项目总览与快速开始；版本、结构与链接已对齐 v3.0.0。
  - `TRUTH_SOURCES.md`：真值源总览，说明版本/场景/模板/类名的权威来源与优先级。
  - `QUICKSTART_FOR_AGENT.md`：面向 AI 工具的 5 分钟起步卡。
  - `docs/CLAUDE_CODE_START_HERE.md`：Claude Code 进入本仓库时的首要入口。

- **迭代与风险**
  - `docs/ITERATION_GUIDE.md`：完整迭代路线与模块任务说明，包含 v3.0.0 当前执行进度小节。
  - `docs/HIGH_RISK_FILES_AND_PHASE1_ORDER.md`：高风险文件与处理优先级，仍对当前代码结构有效。

- **代码与产物**
  - `components/dist/lingjing-core-website.css`：网站场景 dist 入口。
  - `components/dist/lingjing-core-b-system.css`：B 端系统场景 dist 入口。
  - `components/dist/lingjing-core-presentation.css`：演示文稿场景 dist 入口。
  - `tools/preview-tool.html`：组件预览与验收工具，已对齐 v3.0.0 场景化组件集。
  - `examples/*.html`：按场景划分的页面示例（`b_system` / `ue5_overlay` / `website` / `presentation`），并包含 `shared` / `design-system` 等通用辅助目录。
  - `docs/PHASE1_REGRESSION_BASELINES.md`：Phase 1 回归基线与一键审计说明（b_system list/advanced_list/detail + UE5 Mode 1/2/3/minimal）。
  - `docs/PHASE1_VALIDATION_REPORT.md`：Phase 1 正式验证报告，沉淀 13 个样例的实际验证结果与阶段结论。
  - `docs/PHASE1_USABILITY_VALIDATION.md`：Phase 1 真实任务可用度验证记录，聚焦实际使用下的稳定性与可用度。
  - `docs/PHASE1_GENERATION_PLAYBACK.md`：Phase 1 代表性任务生成回放记录（8 条样本，覆盖 b_system + ue5_overlay 主线）。
  - `docs/PHASE2_GENERATION_STRESSCHECK.md`：Phase 2 更大样本生成压测记录（20+ 样本，检验主线在更广泛任务下的稳定性）。
  - `PHASE1_MAINLINE_OPTIMIZATIONS_SUMMARY.md`：Phase 1 主线治理与可用度提升阶段总结（仓库根目录）。
  - `docs/RELEASE_READINESS_SUMMARY.md`：主线发布准备摘要，串联回归、验证、生成回放与压测结论。
  - `docs/PRE_RELEASE_CHECKLIST.md`：发版前轻量检查清单（仅作发布前自检，不代表已正式发版）。






> **对 AI 的建议**: 生成页面时，优先读取 `SKILL.md` 与 `scene_coverage_matrix.yml`，并结合 `TRUTH_SOURCES.md` 识别当前版本的真值源；若在外部项目中工作，先识别调用方技术栈与目录，再决定输出形态与资源落点；页面落地时应先完成 `Level 1 / Level 2 / Level 3` 判定，并保持 B 端顶部栏 + 左侧菜单、网站顶部栏的框架层强一致；在 UE5 Overlay 场景下，则必须保留 `ue5-overlay-root` / `ue5-overlay-viewport` / `ue5-overlay-safe-area` 外层骨架，HUD 等模块按场景按需配置；`examples/*.html` 更适合作为结构参考，而不是默认输出目标。

---

## 1.1 当前 Phase 1 执行主线

> 本小节说明**当前阶段（Phase 1）应优先使用的规则与文档主链**，以免 AI 工具在所有场景之间平均发力。

- **优先深做场景**
  - `b_system` — B 端管理系统 / 作业系统
  - `ue5_overlay` — UE5 Web Overlay / 数字孪生叠加层
- **中间层主链相关文档**
  - `SKILL.md` — 核心执行规约与行为黑名单
  - `scene_coverage_matrix.yml` — 场景覆盖矩阵（Level、shell、一致性规则）
  - `TRUTH_SOURCES.md` — 真值源总览
  - `QUICKSTART_FOR_AGENT.md` — 面向 AI 的快速起步卡
  - `docs/CLAUDE_CODE_START_HERE.md` — Claude Code 入口说明
  - `docs/ROUTING_DECISION_PROTOCOL.md` — Phase 1 中间层路由决策协议（b_system + ue5_overlay）
  - `docs/EXTENSION_GUARD.md` — Phase 1 扩展与升级护栏（b_system + ue5_overlay）
  - `docs/b-system-layout-playbook.md` — B 端系统布局决策卡
  - `docs/ue5-overlay-layout-playbook.md` — UE5 Overlay 布局决策卡
  - `docs/system-template-map.md` — 系统场景模板映射
  - `docs/ue5-template-map.md` — UE5 场景模板映射
  - `data/task_router.json` — 任务 → 场景 → 模板的轻量路由
  - `data/template_router.json` — 模板 → 场景 / 等级 / 使用范围索引
  - `data/class_registry.json` — 类名真值注册表


- **暂按兼容维护的场景**
  - `website` / `presentation` / `ai_assistant` 仍有对应模板与样式，但当前阶段不作为中间层建设的优先对象；router 与模板只做必要修正，不做扩写。

---




---

## 2. 历史文档（v2.7.x / v1.x 阶段，供背景参考）

以下文档已在各自开头显式标注为「历史文档」，内容仍有参考价值，但**不代表当前主版本口径**：

- 组件与交互
  - `docs/COMPONENT_CATALOG.md`：组件目录（v2.7.1），已标注历史文档。
  - `docs/INTERACTIONS.md`：交互效果指南（v1.8.1），已标注历史文档。
  - `docs/PRESENTATION_GUIDE.md`：演示文稿使用指南（2.7.1），已标注历史文档，示例路径已修正为当前仓库结构。
- 分析与流程
  - `docs/WORKFLOW_GUIDE.md`：v2.7.4 工作流程说明。
  - `docs/COMPONENT_USAGE_ANALYSIS.md`：v2.7.4 组件实际应用分析。
  - `docs/RATIONALITY_ANALYSIS.md`：v2.7.4 技能包合理性分析。
- 规划与优化
  - `docs/V3.0_IMPLEMENTATION_SUMMARY.md`：面向 v3.0.0 的实施总结。
  - `docs/OPTIMIZATION_PLAN.md`：面向 v3.0.0 的系统性优化方案。

> **使用建议**: 如需理解历史设计决策、演进路径或早期约束，可以查阅以上历史文档；但在具体实现时，优先以 `SKILL.md`、`README.md`、调用方项目现有结构以及按需参考的 `examples/` 为准。


---

## 3. 推荐阅读顺序（给 AI 与开发者）

1. **理解当前协议与场景**
   - 先读取 `SKILL.md`，根据用户需求判断所属场景、输出形态与推荐样式入口。
2. **判断调用方项目结构**
   - 若在外部项目中工作，先判断现有技术栈、页面目录、路由目录与资源组织方式；
   - 若仅在仓库内做示例验证，再从 `examples/` 中选择最接近的页面结构作为参考。
3. **选择实现层级**
   - 优先复用高匹配模板；
   - 若没有直达模板，则按 `SKILL.md` 中的场景推荐和组件规则组织布局；
   - 若场景较新或跨域，再依据现有规范生成页面结构，并先说明关键假设。
4. **组织页面与样式资源**
   - 资源可根据项目情况选择 dist、本地导入或 npm / CDN，不把 `src/styles` 当作外部项目默认入口；
   - 若页面落在独立项目中，更稳妥的做法是先把样式资源放入调用方项目，再回写 `<link>` / `import` 路径，并检查页面从实际落点访问时样式是否可达。
5. **如需深入理解或排查问题**
   - 参考当前版：`ITERATION_GUIDE.md`、`HIGH_RISK_FILES_AND_PHASE1_ORDER.md`；
   - 参考历史版：上述“历史文档”，用于理解设计背景与演进原因，而不是直接作为现行协议。



---

通过这一文档导航，你（以及未来的 AI 工具）可以快速判断：**哪些文档代表 v3.0.0 的最新规范