# 📚 LingJing Core 文档导航与版本状态一览

> **目的**: 帮助 AI 工具和开发者快速区分「当前主版本文档」与「历史背景文档」，避免引用过期口径。
> **当前主版本**: v3.0.0 (Stable)

---

## 1. 当前主版本文档（v3.0.0 应优先阅读）

- **核心入口**
  - `SKILL.md`：当前版本的主执行协议，已按场景重写（website / b-system / presentation / ai-assistant / ops-console 等）。
  - `README.md`：项目总览与快速开始；版本、结构与链接已对齐 v3.0.0。

- **迭代与风险**
  - `docs/ITERATION_GUIDE.md`：完整迭代路线与模块任务说明，包含 v3.0.0 当前执行进度小节。
  - `docs/HIGH_RISK_FILES_AND_PHASE1_ORDER.md`：高风险文件与处理优先级，仍对当前代码结构有效。
- **代码与产物**
  - `components/dist/lingjing-core-website.css`：网站场景 dist 入口。
  - `components/dist/lingjing-core-b-system.css`：B 端系统场景 dist 入口。
  - `components/dist/lingjing-core-presentation.css`：演示文稿场景 dist 入口。
  - `tools/preview-tool.html`：组件预览与验收工具，已对齐 v3.0.0 场景化组件集。
  - `examples/*.html`：按场景划分的页面示例（website / b-system / presentation / ai-assistant / ops-console / visualization）。

> **对 AI 的建议**: 生成页面时，优先读取 `SKILL.md` 与 `scene_coverage_matrix.yml`；若在外部项目中工作，先识别调用方技术栈与目录，再决定输出形态与资源落点；页面落地时应先完成 `Level 1 / Level 2 / Level 3` 判定，并保持 B 端顶部栏 + 左侧菜单、网站顶部栏、UE 顶部 HUD 的框架层强一致；`examples/*.html` 更适合作为结构参考，而不是默认输出目标。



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