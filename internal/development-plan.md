# Performance Regression Detector — 详细开发计划

> 对比分支间 Lighthouse 分数、Bundle Size、Core Web Vitals，智能关联代码变更，给出可操作的优化建议。

---

## 一、项目概述

### 1.1 定位

一个 Claude Code Skill，在 PR 或 commit 维度上自动检测性能回归，不仅能报告"指标变差了"，更能指出**具体哪行代码导致了回归以及如何修复**。

### 1.2 核心差异

| 传统工具 | 本项目 |
|----------|--------|
| 只报告 Lighthouse 分数变化 | 关联代码变更，解释因果关系 |
| "LCP 变慢了 300ms" | "LCP 变慢 300ms，因为 PR 新增了 200KB 未懒加载的图片" |
| 规则匹配，泛泛而谈 | AI 语义理解，给出可操作修复方案 |
| 独立运行 | 深度集成 Claude Code 工作流 |

### 1.3 目标用户

- 前端团队（关注 Core Web Vitals）
- DevOps / SRE（关注构建产物体积与部署性能）
- 开源项目维护者（关注 PR 对性能的影响）

---

## 二、技术栈

| 层面 | 选型 | 理由 |
|------|------|------|
| 语言 | TypeScript (Node.js) | 生态丰富，前端团队熟悉 |
| 性能采集 | Lighthouse CI | 业界标准，支持 CI 集成 |
| Bundle 分析 | `rollup-plugin-visualizer` / `webpack-bundle-analyzer` | 主流构建工具兼容 |
| Core Web Vitals | `web-vitals` 库 + Lighthouse | 覆盖 LCP / INP / CLS |
| CI 集成 | GitHub Actions | 最广泛使用的 CI 平台 |
| CLI 框架 | `commander.js` | 轻量，Claude Code 可直接调用 |
| 报告输出 | Markdown + JSON | Markdown 供人类阅读，JSON 供 Claude 分析 |
| 数据存储 | 本地 JSON 文件 | 零依赖，MVP 阶段够用 |

---

## 三、架构设计

```
┌─────────────────────────────────────────────┐
│                用户触发点                      │
│  Claude Code Skill / CLI / GitHub Actions    │
└─────────────┬───────────────────────────────┘
              │
              ▼
┌─────────────────────────────────────────────┐
│             Orchestrator (核心编排)           │
│  1. 确定基准分支 && 目标分支                   │
│  2. 协调数据采集 → 对比 → 分析 流程            │
└──┬──────────┬──────────┬────────────────────┘
   │          │          │
   ▼          ▼          ▼
┌──────┐ ┌──────┐ ┌──────────────┐
│Lighthouse│ │Bundle │ │Git Diff      │
│Collector │ │Analyzer│ │Analyzer      │
└──┬───┘ └──┬───┘ └──┬───────────┘
   │          │          │
   ▼          ▼          ▼
┌─────────────────────────────────────────────┐
│              Metrics Comparator              │
│      基准指标 vs 当前指标 → 差异报告           │
└──────────────────┬──────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────┐
│           AI Regression Analyzer             │
│  结合差异报告 + 代码变更 → 因果分析 + 修复建议  │
└──────────────────┬──────────────────────────┘
                   │
                   ▼
┌─────────────────────────────────────────────┐
│             Report Generator                 │
│  Markdown 报告 / GitHub PR Comment / JSON     │
└─────────────────────────────────────────────┘
```

---

## 四、分阶段开发计划

### Phase 0: 项目骨架 (Day 1)

**目标**：搭建可运行的项目结构

**任务**：

| # | 任务 | 产出 |
|---|------|------|
| 0.1 | 初始化 npm 项目，配置 TypeScript、ESLint、Prettier | `package.json`, `tsconfig.json`, `.eslintrc` |
| 0.2 | 搭建 CLI 入口 (`commander.js`) | `src/cli.ts` |
| 0.3 | 定义核心类型接口 | `src/types/` |
| 0.4 | 配置 Vitest 测试框架 | `vitest.config.ts` |
| 0.5 | 编写 README 与 CLAUDE.md | 项目文档 |

**核心类型定义**：

```typescript
// src/types/metrics.ts
interface LighthouseMetrics {
  performance: number;
  accessibility: number;
  bestPractices: number;
  seo: number;
  lcp: number; // ms
  fid: number; // ms
  cls: number;
  inp: number; // ms
  ttfb: number; // ms
}

interface BundleMetrics {
  totalSize: number;       // bytes
  chunkSizes: ChunkSize[]; // 按入口点拆分
  assetSizes: AssetSize[]; // 按资源类型拆分
}

interface PerformanceSnapshot {
  commit: string;
  branch: string;
  timestamp: string;
  lighthouse: LighthouseMetrics;
  bundle: BundleMetrics;
}

interface RegressionReport {
  baseline: PerformanceSnapshot;
  current: PerformanceSnapshot;
  regressions: Regression[];
  improvements: Improvement[];
  suggestions: Suggestion[];
}

interface Regression {
  metric: string;
  baselineValue: number;
  currentValue: number;
  delta: number;
  deltaPercent: number;
  severity: 'low' | 'medium' | 'high' | 'critical';
  relatedFiles: string[];
}
```

**验证**：`npx tsx src/cli.ts --version` 正常输出

---

### Phase 1: 数据采集层 (Day 2-4)

**目标**：能从一个分支采集完整的性能数据

#### 1A: Lighthouse 采集器

| # | 任务 | 产出 |
|---|------|------|
| 1A.1 | 封装 Lighthouse CLI 调用 | `src/collectors/lighthouse.ts` |
| 1A.2 | 解析 Lighthouse JSON 输出为 `LighthouseMetrics` | 同上 |
| 1A.3 | 支持自定义 URL 和运行次数（取中位数） | 同上 |
| 1A.4 | 处理 Lighthouse 不可用时的降级（使用缓存数据） | 同上 |

**关键实现**：

```typescript
// src/collectors/lighthouse.ts
export async function collectLighthouse(
  url: string,
  options?: { runs?: number; config?: string }
): Promise<LighthouseMetrics> {
  // 1. 启动本地服务器 或 使用提供的 URL
  // 2. 运行 Lighthouse N 次
  // 3. 取各指标中位数
  // 4. 映射到 LighthouseMetrics 结构
}
```

#### 1B: Bundle 分析器

| # | 任务 | 产出 |
|---|------|------|
| 1B.1 | 扫描构建产物目录，统计文件大小 | `src/collectors/bundle.ts` |
| 1B.2 | 支持 Vite / Webpack / Rollup 产物格式 | 同上 |
| 1B.3 | 生成 BY ENTRY / BY TYPE 两维度报告 | 同上 |
| 1B.4 | gzip / brotli 压缩后大小计算 | 同上 |

#### 1C: 数据持久化

| # | 任务 | 产出 |
|---|------|------|
| 1C.1 | 将 `PerformanceSnapshot` 写入 `.perf-cache/` 目录 | `src/storage/snapshot-store.ts` |
| 1C.2 | 按 `branch + commit` 索引历史数据 | 同上 |
| 1C.3 | 读取指定 commit 的历史快照 | 同上 |

**验证**：
- `npx tsx src/cli.ts collect --url http://localhost:3000` 生成完整快照
- 快照正确持久化到 `.perf-cache/`
- 单元测试覆盖率 > 80%

---

### Phase 2: 对比分析层 (Day 5-6)

**目标**：两份快照之间自动检测回归

| # | 任务 | 产出 |
|---|------|------|
| 2.1 | 实现 `MetricsComparator`，计算各指标差异 | `src/comparator/metrics-comparator.ts` |
| 2.2 | 配置阈值体系（绝对值 + 百分比） | `src/comparator/thresholds.ts` |
| 2.3 | 回归严重度分级 (low/medium/high/critical) | 同上 |
| 2.4 | Bundle 差异下钻（大到小的 chunk 排序） | `src/comparator/bundle-diff.ts` |
| 2.5 | 生成结构化 `RegressionReport` | `src/comparator/report-builder.ts` |

**阈值配置示例**：

```yaml
# .perf-regressions.yml
thresholds:
  lighthouse:
    performance: -5        # 分数下降超过 5 分即回归
    lcp: +300              # LCP 增加 300ms 即回归
    cls: +0.1              # CLS 增加 0.1 即回归
    inp: +100              # INP 增加 100ms 即回归
  bundle:
    totalSize: +50000      # 总体积增加 50KB 即回归
    chunkSize: +20000      # 单 chunk 增加 20KB 即回归
severity:
  critical:  # 任一指标超过阈值 3 倍
    multiplier: 3
  high:      # 超过阈值 2 倍
    multiplier: 2
  medium:    # 超过阈值 1 倍
    multiplier: 1
  low:       # 接近阈值（80%）
    multiplier: 0.8
```

**验证**：
- 给定两份不同快照，正确识别出所有回归
- 严重度分级符合预期
- 阈值可自定义

---

### Phase 3: 代码关联分析 (Day 7-9)

**目标**：回答"哪个代码变更导致了这个回归"——这是 AI 价值的核心

#### 3A: Git Diff 分析

| # | 任务 | 产出 |
|---|------|------|
| 3A.1 | 获取两个 commit 之间的文件变更列表 | `src/analyzers/git-diff.ts` |
| 3A.2 | 分类变更：JS/TS / CSS / 图片 / 字体 / 配置 | 同上 |
| 3A.3 | 估算各文件对 bundle 体积变化的贡献 | `src/analyzers/bundle-attributor.ts` |
| 3A.4 | 识别高风险变更模式（大图片引入、同步重库、CSS 动画等） | `src/analyzers/pattern-detector.ts` |

#### 3B: AI 因果分析（Claude Code Skill 核心）

| # | 任务 | 产出 |
|---|------|------|
| 3B.1 | 设计分析 Prompt 模板 | `src/analyzers/ai-prompts.ts` |
| 3B.2 | 将回归报告 + 代码 diff 组装为上下文 | 同上 |
| 3B.3 | 调用 Claude 分析因果关系 | `src/analyzers/regression-analyzer.ts` |
| 3B.4 | 生成修复建议 | 同上 |

**Prompt 模板核心逻辑**：

```
你是一个性能回归分析专家。以下是当前 PR 的性能变化报告和代码变更。

## 性能变化
{regression_report}

## 代码变更
{git_diff_summary}

请分析：
1. 哪些代码变更最可能导致上述性能回归？
2. 给出具体的修复建议（含代码示例）
3. 评估修复优先级
```

#### 3C: 高风险模式检测

| 模式 | 检测方法 | 影响 |
|------|----------|------|
| 大图片未压缩/未懒加载 | 图片文件大小 + `<img>` 标签检查 | LCP ↑ |
| 同步引入重型库 | `import` 语句分析 + bundle 分析 | LCP ↑, Bundle ↑ |
| CSS 动画/transform 滥用 | CSS diff 中 `animation`/`transition` 频率 | CLS ↑, INP ↑ |
| 第三方脚本新增 | `<script>` 标签变化 | TTFB ↑, LCP ↑ |
| 字体文件新增/变更 | `@font-face` 变化 | LCP ↑ |
| 大量 DOM 节点新增 | HTML diff 结构分析 | INP ↑ |

**验证**：
- 给定一个包含大图片的 PR，正确关联 LCP 回退
- 给定一个引入 moment.js 的 PR，正确关联 Bundle 体积增长
- AI 分析结果的因果关系合理

---

### Phase 4: 报告与集成 (Day 10-12)

**目标**：输出可读报告，支持 GitHub PR 评论

#### 4A: 报告生成

| # | 任务 | 产出 |
|---|------|------|
| 4A.1 | Markdown 报告模板 | `src/reports/markdown-report.ts` |
| 4A.2 | 控制台彩色输出 | `src/reports/console-report.ts` |
| 4A.3 | JSON 结构化输出（供后续处理） | `src/reports/json-report.ts` |

**Markdown 报告示例**：

```markdown
## 🚨 Performance Regression Detected

### Summary
| Metric | Baseline | Current | Delta | Status |
|--------|----------|---------|-------|--------|
| Performance | 92 | 85 | -7 | 🔴 Critical |
| LCP | 1.2s | 1.8s | +600ms | 🔴 Critical |
| Bundle Size | 245KB | 312KB | +67KB | 🟡 Medium |

### Root Cause Analysis
**LCP regression (+600ms)** caused by:
- `src/components/Hero.tsx`: Added 200KB hero image without lazy loading
- `src/pages/Home.vue`: New font import blocking render

### Suggested Fixes
1. **[High]** Add `loading="lazy"` to hero image in `Hero.tsx:23`
   ```diff
   - <img src="/hero.jpg" alt="Hero">
   + <img src="/hero.jpg" alt="Hero" loading="lazy">
   ```
2. **[Medium]** Use `font-display: swap` for new font in `Home.vue:5`
```

#### 4B: GitHub 集成

| # | 任务 | 产出 |
|---|------|------|
| 4B.1 | GitHub Actions workflow 模板 | `.github/workflows/perf-check.yml` |
| 4B.2 | PR 评论发布（通过 GitHub CLI / API） | `src/integrations/github.ts` |
| 4B.3 | Commit status 设置（pass/fail） | 同上 |

**GitHub Actions workflow 示例**：

```yaml
name: Performance Check
on:
  pull_request:
    types: [opened, synchronize]
jobs:
  perf:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0  # 需要完整历史做对比
      - uses: actions/setup-node@v4
      - run: npm ci && npm run build
      - run: npx perf-regression-detector check \
          --baseline origin/main \
          --target HEAD \
          --url http://localhost:3000
      - name: Post PR Comment
        if: always()
        run: npx perf-regression-detector comment --pr ${{ github.event.pull_request.number }}
```

**验证**：
- Markdown 报告渲染正确、信息完整
- GitHub Actions workflow 可运行
- PR 评论正确发布

---

### Phase 5: Claude Code Skill 集成 (Day 13-14)

**目标**：作为 Claude Code Skill 开箱即用

| # | 任务 | 产出 |
|---|------|------|
| 5.1 | 编写 Skill 定义文件 | `skill.md` |
| 5.2 | 定义触发条件（PR 创建 / 手动 `/perf-check`） | 同上 |
| 5.3 | 设计交互命令 | `src/cli.ts` 扩展 |
| 5.4 | 编写 CLAUDE.md（项目指引） | `CLAUDE.md` |

**Skill 核心命令**：

```
/perf-check              — 对比当前分支与 main 的性能
/perf-check --full       — 完整 Lighthouse 分析 + Bundle 分析
/perf-check --bundle     — 仅分析 Bundle 变化
/perf-check --lighthouse — 仅分析 Lighthouse 分数
/perf-check --history    — 查看历史性能趋势
/perf-budget             — 查看/设置性能预算
```

**验证**：
- 在 Claude Code 中运行 `/perf-check` 正常工作
- 报告格式符合 Claude 解析需求
- 错误信息可操作（不是 "something went wrong"）

---

### Phase 6: 高级功能 (Day 15-21)

**目标**：从工具升级为助手

| # | 功能 | 描述 | 优先级 |
|---|------|------|--------|
| 6.1 | 历史趋势图 | 用 ASCII 或 SVG 绘制指标走势 | P1 |
| 6.2 | 性能预算 | 设置硬性预算，超标则 CI 失败 | P1 |
| 6.3 | 自动修复建议 | 分析后直接生成修复代码 | P2 |
| 6.4 | 多页面支持 | 对多条路由分别采集 | P2 |
| 6.5 | Web Vitals RUM 集成 | 对接真实用户监控数据 | P3 |
| 6.6 | Slack/飞书通知 | 回归时推送即时通知 | P3 |
| 6.7 | 变更影响范围预估 | PR 提交前预测性能影响 | P3 |

---

## 五、数据流

```
┌──────────┐     ┌──────────────┐     ┌──────────────┐
│  Git     │────▶│  Collector   │────▶│  Storage     │
│  Branch  │     │  (LH+Bundle) │     │  (.perf-cache)│
└──────────┘     └──────────────┘     └──────┬───────┘
                                              │
┌──────────┐     ┌──────────────┐     ┌───────▼───────┐
│  Git     │────▶│  Comparator  │────▶│  Regression   │
│  Diff    │     │  (baseline   │     │  Report       │
│          │     │   vs current)│     │               │
└──────────┘     └──────────────┘     └───────┬───────┘
                                              │
┌──────────┐     ┌──────────────┐     ┌───────▼───────┐
│  Claude  │────▶│  AI Analyzer │────▶│  Final Report │
│  API     │     │  (因果分析)   │     │  + Suggestions│
└──────────┘     └──────────────┘     └───────────────┘
```

---

## 六、项目目录结构

```
performance-regression-detector/
├── src/
│   ├── cli.ts                      # CLI 入口
│   ├── types/
│   │   ├── metrics.ts              # 性能指标类型
│   │   ├── report.ts               # 报告类型
│   │   └── config.ts               # 配置类型
│   ├── collectors/
│   │   ├── lighthouse.ts           # Lighthouse 数据采集
│   │   ├── bundle.ts               # Bundle 大小采集
│   │   └── base-collector.ts       # 采集器基类
│   ├── storage/
│   │   └── snapshot-store.ts       # 快照持久化
│   ├── comparator/
│   │   ├── metrics-comparator.ts   # 指标对比
│   │   ├── bundle-diff.ts          # Bundle 差异
│   │   └── thresholds.ts           # 阈值管理
│   ├── analyzers/
│   │   ├── git-diff.ts             # Git 变更分析
│   │   ├── bundle-attributor.ts    # 变更归属
│   │   ├── pattern-detector.ts     # 高风险模式检测
│   │   ├── ai-prompts.ts           # AI Prompt 模板
│   │   └── regression-analyzer.ts  # AI 因果分析
│   ├── reports/
│   │   ├── markdown-report.ts      # Markdown 报告
│   │   ├── console-report.ts       # 终端报告
│   │   └── json-report.ts          # JSON 报告
│   ├── integrations/
│   │   └── github.ts               # GitHub 集成
│   └── utils/
│       ├── format.ts               # 数字格式化
│       └── git.ts                  # Git 操作封装
├── test/
│   ├── collectors/
│   ├── comparator/
│   ├── analyzers/
│   └── fixtures/                   # 测试快照数据
├── .github/
│   └── workflows/
│       └── perf-check.yml          # GitHub Actions 模板
├── .perf-regressions.yml           # 默认配置
├── skill.md                         # Claude Code Skill 定义
├── CLAUDE.md                        # 项目指引
├── package.json
├── tsconfig.json
├── vitest.config.ts
└── README.md
```

---

## 七、测试策略

### 单元测试（Vitest）

| 模块 | 测试重点 | 覆盖率目标 |
|------|----------|-----------|
| `collectors/` | Lighthouse 输出解析、Bundle 扫描逻辑 | 90% |
| `comparator/` | 阈值判断、严重度分级、差异计算 | 95% |
| `analyzers/` | Git diff 分类、模式检测 | 85% |
| `reports/` | Markdown 生成正确性 | 90% |

### 集成测试

| 场景 | 方法 |
|------|------|
| 完整采集流程 | 使用真实 Lighthouse 运行 |
| GitHub 评论发布 | Mock GitHub API |
| CI 环境运行 | act（本地 GitHub Actions 运行器） |

### E2E 测试

| 场景 | 方法 |
|------|------|
| PR 回归检测 | 创建测试 PR 并验证评论 |
| 无回归通过 | 验证零回归时正常通过 |

---

## 八、风险与缓解

| 风险 | 概率 | 影响 | 缓解策略 |
|------|------|------|----------|
| Lighthouse 分数波动大 | 高 | 中 | 多次运行取中位数 + 容差阈值 |
| 构建环境差异导致 Bundle 大小不一致 | 中 | 高 | 固定 Node 版本 + 锁定依赖 |
| AI 分析幻觉（错误归因） | 中 | 中 | 结合规则引擎校验 + 置信度标注 |
| 大型 MonoRepo 采集慢 | 中 | 低 | 支持 path 过滤 + 增量采集 |
| GitHub API 限流 | 低 | 中 | 缓存 + 重试 + 降级为文件输出 |

---

## 九、里程碑与交付

| Milestone | 时间 | 交付物 | 验收标准 |
|-----------|------|--------|----------|
| M0: 骨架 | Day 1 | 可编译运行的项目结构 | `cli --version` 正常 |
| M1: 采集可用 | Day 4 | Lighthouse + Bundle 采集器 | 可采集并持久化快照 |
| M2: 对比可用 | Day 6 | 指标对比 + 回归报告 | 可检测出回归并分级 |
| M3: AI 分析 | Day 9 | 代码关联 + 因果分析 | 可关联具体代码变更 |
| M4: 报告集成 | Day 12 | Markdown 报告 + GitHub 评论 | PR 可收到性能报告 |
| M5: Skill 发布 | Day 14 | Claude Code Skill 可用 | `/perf-check` 正常运行 |
| M6: 高级功能 | Day 21 | 趋势图 + 预算 + 自动修复 | 功能完整可用 |

---

## 十、后续演进方向

1. **多 CI 平台支持**：GitLab CI、Jenkins、CircleCI
2. **RUM 数据集成**：对接 Sentry Performance、DataDog RUM
3. **竞品对比**：接入 CrUX 数据，对比同行业基准
4. **自动修复 PR**：检测到回归后自动生成修复 PR
5. **性能预算市场**：分享行业性能基准数据
6. **VS Code 插件**：开发中实时性能提示
