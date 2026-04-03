# examples/ 目录说明

本目录按**四大场景**组织，每个场景文件夹内混放 canonical（审计通过）和 demo/draft 文件，以文件名前缀和下方索引表区分合规等级。

**AI 生成页面时，只允许以 ★ canonical 文件作为结构参考。**

## 目录结构

```
examples/
├── b-system/              # B 端管理系统 / 作业后台
│   ├── b-system-complete.html       ★ canonical — B 端完整参考页
│   ├── b-system-charts.html         ★ canonical — B 端图表（折/柱/环/表）
│   ├── b-system-showcase.html         demo — 组件展示工具
│   ├── b-system-sidebar.html          demo — 侧边栏组件展示
│   └── aircraft-manufacturing-*.html  draft — 待审计通过
│
├── ue5-overlay/           # UE5 Web Overlay / 数字孪生叠加层
│   ├── ue5_overlay_quality_tracking.html  ★ canonical — 质量追踪看板
│   ├── ue5_overlay_data_viz.html          ★ canonical — 数据可视化（含图表）
│   ├── ue5_overlay_engine_test.html       ★ canonical — 发动机台架测试监控（雷达+折线+柱）
│   ├── ue5_overlay_mock_bridge.html       ★ canonical — 模拟驾驶桥
│   └── ue5_overlay_dashboard.html         draft — 待审计通过
│
├── website/               # 营销 / 企业门户网站
│   ├── website-showcase.html   demo — 组件展示工具
│   └── website-complete.html   draft — 待审计通过
│
├── presentation/          # 专业演示 / 汇报幻灯片
│   └── presentation-*.html     draft — 待审计通过（共 5 个）
│
├── shared/                # 跨场景通用工具
│   └── core-icon-library.html  demo — 图标库查阅工具
│
└── styles/                # demo 专用样式（仅 demo-showcase.css；禁止引入业务交付页）
    └── demo-showcase.css  # 注：业务/draft/canonical 模板的项目级 CSS 应与 HTML 同目录
                           #     (如 b-system/pj-b-system-ai.css)，禁止放在本目录
```

## 分级规则

| 分级 | 标记 | 审计状态 | AI 使用规则 |
|------|------|---------|-------------|
| canonical | ★ | `skill-audit.js` **PASS** | ✅ 可作为结构参考；调用前读取对应文件取证 |
| demo | （无标记） | 展示工具，不强制审计 | 🔧 仅限内部展示；**禁止作为业务交付模板** |
| draft | （无标记） | 审计 FAIL，待整改 | ⚠️ 过渡状态；通过审计后升级为 canonical |

### 三态治理模型（class 级别）

模板中使用的 CSS 类名按三个状态管理：

| 状态 | 审计结果 | 说明 |
|:---|:---|:---|
| `unknown`（不在 registry） | **ERROR** — 阻断交付 | 必须修复：改用 canonical 类或加 `pj-*` 前缀 |
| `candidate`（在 registry，type=candidate） | **WARN** — 可通过 | 业务已验证、设计未定稿的候选组件；允许使用但禁止跨项目复制 |
| `canonical`（在 registry，type=canonical） | PASS | 完全受信组件，可自由使用 |

> 候选组件晋升规则见 `SKILL.md §2.7`。

### 项目级 CSS 规范

- **co-located 原则**：模板需要项目级 CSS 时，必须与 HTML 放在同一目录，不得放入 `examples/styles/`
- **命名**：`pj-{scene}-{purpose}.css`，如 `pj-b-system-ai.css`、`pj-ue5-sidepanel-dock.css`
- **内容**：B 类（页面独有布局）用 `pj-*` 类名；A 类（candidate 组件样式）用裸类名（registry 已登记）

## ★ Canonical 文件完整索引

| 文件 | 场景 | 说明 |
|------|------|------|
| `b-system/b-system-complete.html` | `b_system` | B 端管理系统完整参考（布局、导航、表单、表格） |
| `b-system/b-system-charts.html` | `b_system` | B 端图表标准示例（折线 + 柱状 + 环形 + 数据表） |
| `b-system/b-system-ai-assistant.html` | `b_system` | B 端 AI 工作台（双栏布局 + 图表 + 问题监控；含 candidate 组件） |
| `ue5-overlay/ue5_overlay_quality_tracking.html` | `ue5_overlay` | UE5 质量追踪看板（决策指挥台 + 图层控制） |
| `ue5-overlay/ue5_overlay_data_viz.html` | `ue5_overlay` | UE5 数据可视化（折线 + 环形 + 柱状 + table-ue） |
| `ue5-overlay/ue5_overlay_engine_test.html` | `ue5_overlay` | UE5 台架测试监控（雷达图 + 双轴折线 + 偏差柱） |
| `ue5-overlay/ue5_overlay_mock_bridge.html` | `ue5_overlay` | UE5 模拟驾驶桥（纯组件参考，无场景标注） |
| `ue5-overlay/ue5_overlay_sidepanel_dock_layout.html` | `ue5_overlay` | UE5 双侧面板 + 时间轴 Dock（布局模式 5 参考） |

> **网站场景**和**演示场景**尚无 canonical 文件；AI 在这两个场景使用 Level 2/3 自行构建，
> 通过 `node scripts/skill-audit.js` 审计后可提交为该场景首个 canonical。

## 新增 canonical 文件的流程

1. 生成 HTML，运行 `node scripts/skill-audit.js <file> --scene <scene>` 审计
2. 确认 `delivery_gate: PASS`（无 ERROR 项）
3. 将文件移入对应场景文件夹（如 `examples/b-system/`），确认 CSS/script 路径为 `../../`
4. 在本 README 索引表和 `skill_version.json` 中登记
