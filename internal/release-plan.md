# Performance Regression Detector — 发版计划

> 版本生命周期、发布通道、变更策略与各版本详细规划。

---

## 一、版本策略

### 1.1 语义化版本

```
MAJOR.MINOR.PATCH

MAJOR: 不兼容的 API 变更
MINOR: 向后兼容的功能新增
PATCH: 向后兼容的 Bug 修复
```

### 1.2 预发布标识

| 标识 | 含义 | 稳定性 | 适用人群 |
|------|------|--------|----------|
| `-alpha.X` | 功能开发中，API 可能剧烈变动 | ⚠️ 不稳定 | 内部开发者 |
| `-beta.X` | 功能冻结，只修 Bug，API 基本不变 | 🔶 基本可用 | 早期采用者 |
| `-rc.X` | 候选版本，无新功能，只做最后验证 | ✅ 稳定 | 所有人 |

### 1.3 发布通道

| 通道 | npm tag | 说明 |
|------|---------|------|
| Canary | `canary` | 每次 main 合并自动发布，含最新代码 |
| Alpha | `alpha` | 对应 `-alpha` 版本 |
| Beta | `beta` | 对应 `-beta` 版本 |
| Stable | `latest` | 正式稳定版 |

安装示例：

```bash
npm install perf-regression-detector              # latest (stable)
npm install perf-regression-detector@beta          # beta 通道
npm install perf-regression-detector@alpha         # alpha 通道
npm install perf-regression-detector@canary        # canary 通道
```

---

## 二、版本时间线总览

```
Week 1          Week 2          Week 3          Week 4+
├── v0.1.0-a1 ─┤               │               │
│   (采集)      │               │               │
│   ├── v0.1.0-a2              │               │
│   │  (对比)   │               │               │
│   │  ├── v0.2.0-a1 ─────────┤               │
│   │  │  (AI 分析)            │               │
│   │  │  ├── v0.3.0-a1 ──────┤               │
│   │  │  │  (报告+GitHub)    │               │
│   │  │  │  ├── v0.4.0-b1 ──┤               │
│   │  │  │  │  (Skill)       │               │
│   │  │  │  │  ├── v0.5.0-b1 ├───────────────┤
│   │  │  │  │  │  (高级功能)  │              │
│   │  │  │  │  │  ├── v1.0.0-rc1 ──────────┤
│   │  │  │  │  │  │  (稳定版) │             │
│   │  │  │  │  │  │  ├── v1.0.0 ────────────┤
│   │  │  │  │  │  │  │  (正式发布)          │
```

---

## 三、各版本详细规划

### v0.1.0-alpha.1 — 采集可用

**对应开发阶段**：Phase 0 + Phase 1 (Day 1-4)

**发布日期**：Day 4

**核心能力**：

```bash
# 可以采集一个分支的完整性能快照
npx perf-regression-detector collect \
  --url http://localhost:3000 \
  --output .perf-cache/
```

**功能清单**：

| 功能 | 状态 |
|------|------|
| CLI 骨架 (`collect` 命令) | ✅ |
| Lighthouse 采集器 | ✅ |
| Bundle 大小采集器 | ✅ |
| 快照持久化 (.perf-cache/) | ✅ |
| 核心类型定义 | ✅ |
| Vitest 单元测试 | ✅ |

**不含**：对比功能、AI 分析、报告生成

**API 接口**：

```typescript
// 稳定 API (v0.1.x 内不变)
export function collectLighthouse(url: string, options?: CollectOptions): Promise<LighthouseMetrics>
export function collectBundle(buildDir: string, options?: BundleOptions): Promise<BundleMetrics>
export function saveSnapshot(snapshot: PerformanceSnapshot, cacheDir?: string): Promise<void>
export function loadSnapshot(branch: string, commit: string, cacheDir?: string): Promise<PerformanceSnapshot | null>
```

**已知限制**：
- 仅支持本地 URL（需要手动启动 dev server）
- Lighthouse 运行 5 次取中位数，耗时约 2-3 分钟
- 不支持 Windows（路径分隔符问题）

---

### v0.1.0-alpha.2 — 对比可用

**对应开发阶段**：Phase 2 (Day 5-6)

**发布日期**：Day 6

**核心能力**：

```bash
# 对比两个分支的性能差异
npx perf-regression-detector check \
  --baseline main \
  --target feature-branch \
  --thresholds .perf-regressions.yml
```

**新增功能**：

| 功能 | 状态 |
|------|------|
| `check` CLI 命令 | ✅ 新增 |
| MetricsComparator | ✅ 新增 |
| 阈值配置 (.perf-regressions.yml) | ✅ 新增 |
| 严重度分级 (low/medium/high/critical) | ✅ 新增 |
| Bundle 差异下钻 | ✅ 新增 |
| 终端彩色报告 | ✅ 新增 |
| JSON 报告输出 | ✅ 新增 |

**新增 API**：

```typescript
export function compareMetrics(baseline: PerformanceSnapshot, current: PerformanceSnapshot, thresholds: Thresholds): RegressionReport
export function loadThresholds(configPath?: string): Thresholds
export function formatConsoleReport(report: RegressionReport): string
export function formatJsonReport(report: RegressionReport): string
```

**Breaking Change**：无（纯新增）

---

### v0.2.0-alpha.1 — AI 分析

**对应开发阶段**：Phase 3 (Day 7-9)

**发布日期**：Day 9

**核心能力**：

```bash
# 智能分析：关联代码变更 → 解释因果关系 → 给出修复建议
npx perf-regression-detector analyze \
  --baseline main \
  --target HEAD \
  --ai
```

**MINOR 版本上升原因**：新增核心差异化功能

**新增功能**：

| 功能 | 状态 |
|------|------|
| `analyze` CLI 命令 | ✅ 新增 |
| Git Diff 分析器 | ✅ 新增 |
| 变更分类 (JS/CSS/Image/Font/Config) | ✅ 新增 |
| Bundle 归因分析 | ✅ 新增 |
| 6 种高风险模式检测 | ✅ 新增 |
| AI Prompt 模板系统 | ✅ 新增 |
| Claude 因果分析集成 | ✅ 新增 |
| 修复建议生成 | ✅ 新增 |

**新增 API**：

```typescript
export function analyzeGitDiff(base: string, head: string): Promise<DiffSummary>
export function detectPatterns(diff: DiffSummary): PatternMatch[]
export function attributeBundleChanges(diff: DiffSummary, bundleDiff: BundleDiff): Attribution[]
export function analyzeRegressions(report: RegressionReport, diff: DiffSummary, options?: AnalyzeOptions): Promise<AIAnalysis>
```

**Breaking Change**：

| 变更 | 原因 | 迁移 |
|------|------|------|
| `collectLighthouse` 返回类型增加 `runs` 字段 | 支持多次运行数据追溯 | 无需迁移，新字段可选 |
| `Thresholds` 类型增加 `severity` 配置 | 严重度分级需要 | 旧配置自动兼容，默认分级 |

---

### v0.3.0-alpha.1 — 报告与 GitHub 集成

**对应开发阶段**：Phase 4 (Day 10-12)

**发布日期**：Day 12

**核心能力**：

```bash
# 对比 + 分析 + 发布 PR 评论
npx perf-regression-detector check \
  --baseline origin/main \
  --target HEAD \
  --ai \
  --comment --pr 42
```

**MINOR 版本上升原因**：新增 GitHub 集成（重要分发渠道）

**新增功能**：

| 功能 | 状态 |
|------|------|
| Markdown 报告生成 | ✅ 新增 |
| GitHub PR 评论发布 | ✅ 新增 |
| Commit status 设置 | ✅ 新增 |
| GitHub Actions workflow 模板 | ✅ 新增 |
| `--comment` / `--pr` CLI 参数 | ✅ 新增 |

**新增 API**：

```typescript
export function formatMarkdownReport(report: RegressionReport, analysis?: AIAnalysis): string
export function postPRComment(owner: string, repo: string, pr: number, body: string, options?: GitHubOptions): Promise<void>
export function setCommitStatus(owner: string, repo: string, commit: string, state: 'success' | 'failure', description: string): Promise<void>
```

**Breaking Change**：

| 变更 | 原因 | 迁移 |
|------|------|------|
| `formatConsoleReport` 签名变更：增加 `analysis?` 参数 | 支持 AI 分析结果展示 | 旧调用无需修改，参数可选 |
| `RegressionReport` 增加 `github` 可选字段 | PR 关联信息 | 无需迁移 |

---

### v0.4.0-beta.1 — Claude Code Skill

**对应开发阶段**：Phase 5 (Day 13-14)

**发布日期**：Day 14

**渠道变更**：alpha → **beta**（功能冻结，进入稳定化）

**核心能力**：

```bash
# 在 Claude Code 中使用
/perf-check              # 对比当前分支 vs main
/perf-check --full       # 完整分析
/perf-check --bundle     # 仅 Bundle
/perf-check --lighthouse # 仅 Lighthouse
/perf-budget             # 查看/设置预算
```

**版本上升原因**：新增 Skill 集成（核心交付形态）

**新增功能**：

| 功能 | 状态 |
|------|------|
| `skill.md` Skill 定义 | ✅ 新增 |
| `/perf-check` 命令 | ✅ 新增 |
| `/perf-budget` 命令 | ✅ 新增 |
| `/perf-check --history` 历史趋势 | ✅ 新增 |
| CLAUDE.md 项目指引 | ✅ 新增 |
| 错误信息优化（可操作提示） | ✅ 新增 |

**新增配置**：

```yaml
# .perf-regressions.yml 新增
skill:
  auto_trigger: true          # PR 创建时自动触发
  default_baseline: main      # 默认基准分支
  commands:
    perf-check:
      full_analysis: false    # 默认快速模式
      max_diff_lines: 500     # diff 截断行数
```

**Breaking Change**：

| 变更 | 原因 | 迁移 |
|------|------|------|
| CLI 入口重命名 `check` → `analyze`（含 `check` 别名） | 与 Skill 命令对齐 | `check` 仍可用，为别名 |
| 配置文件 schema 版本号 `v1` → `v2` | 新增 `skill` 配置块 | 自动迁移，旧配置兼容 |

**Beta 质量标准**：
- [ ] 所有核心功能可用（无 crash）
- [ ] 单元测试覆盖率 ≥ 85%
- [ ] 集成测试通过（Lighthouse 采集 + GitHub 评论）
- [ ] 至少 3 个真实项目验证
- [ ] 文档完整（README + CLI --help + 示例配置）

---

### v0.5.0-beta.1 — 高级功能

**对应开发阶段**：Phase 6 (Day 15-21)

**发布日期**：Day 21

**核心能力**：趋势图 + 性能预算 + 自动修复代码

**新增功能**：

| 功能 | 优先级 | 版本 |
|------|--------|------|
| 历史趋势图 (ASCII/SVG) | P1 | v0.5.0-beta.1 |
| 性能预算 (CI 失败门控) | P1 | v0.5.0-beta.1 |
| 自动修复建议代码 | P2 | v0.5.0-beta.1 |
| 多页面路由采集 | P2 | v0.5.0-beta.2 |
| RUM 数据集成 (Sentry) | P3 | v0.5.0-beta.3 |
| Slack/飞书通知 | P3 | v0.5.0-beta.3 |
| 影响范围预估 | P3 | v0.5.0-beta.3 |

**新增 API**：

```typescript
export function renderTrendChart(history: PerformanceSnapshot[], metric: string, options?: ChartOptions): string
export function checkBudget(snapshot: PerformanceSnapshot, budget: PerformanceBudget): BudgetResult
export function generateFixSuggestion(regression: Regression, analysis: AIAnalysis): FixSuggestion
export function collectMultiplePages(pages: PageConfig[], options?: CollectOptions): Promise<MultiPageSnapshot>
```

**性能预算配置**：

```yaml
# .perf-regressions.yml 新增
budget:
  # 硬性限制（超标 CI 失败）
  hard:
    lighthouse:
      performance: 80        # 最低 80 分
      lcp: 2500              # 最多 2.5s
    bundle:
      totalSize: 500000      # 最多 500KB
  # 软性警告（超标发出警告但不阻断）
  soft:
    lighthouse:
      accessibility: 90      # 建议 90 分以上
    bundle:
      chunkSize: 100000      # 单 chunk 建议 100KB 以内
```

**Breaking Change**：

| 变更 | 原因 | 迁移 |
|------|------|------|
| 配置 schema `v2` → `v3` | 新增 `budget` 配置块 | 自动迁移 |
| `collectLighthouse` 返回增加 `pageUrl` 字段 | 多页面支持 | 无需迁移，新字段可选 |

---

### v1.0.0-rc.1 — 候选版本

**发布日期**：Day 23

**渠道变更**：beta → **rc**（最终验证）

**重点**：Bug 修复、文档完善、性能优化，**无新功能**

**准入条件**：
- [ ] v0.5.0-beta.3 发布后至少 7 天
- [ ] 无 P0/P1 Bug
- [ ] 5+ 真实项目验证通过
- [ ] 文档审核完成
- [ ] 安全扫描无高危漏洞

**验证清单**：

| 场景 | 方法 | 通过标准 |
|------|------|----------|
| 全新项目接入 | `npx perf-regression-detector init` | 一键配置成功 |
| PR 性能检查 | GitHub Actions 自动运行 | 评论自动发布 |
| Claude Code 使用 | `/perf-check` | 报告正确输出 |
| 大型项目 (1000+ 文件) | 真实 MonoRepo 验证 | 60s 内完成分析 |
| 回归场景 | 模拟 LCP 劣化 PR | 正确检测 + 建议修复 |
| 零回归场景 | 无变更 PR | 正常通过无噪音 |

---

### v1.0.0 — 正式发布 🎉

**发布日期**：Day 25

**渠道变更**：rc → **latest**（正式稳定版）

**发布当天清单**：

| # | 任务 | 负责人 |
|---|------|--------|
| 1 | npm publish --tag latest | CI 自动 |
| 2 | GitHub Release 发布，附 changelog | CI 自动 |
| 3 | README 更新安装指引 | 手动 |
| 4 | 推文/文章发布 | 手动 |
| 5 | Claude Code Skill Registry 提交 | 手动 |
| 6 | 社区公告 (GitHub Discussions) | 手动 |

**v1.0.0 功能全貌**：

```
✅ Lighthouse 采集 (多路径、多次运行、中位数)
✅ Bundle 大小分析 (gzip/brotli、按入口/按类型)
✅ 快照持久化与历史查询
✅ 指标对比 + 阈值配置
✅ 回归严重度分级
✅ Git Diff 关联分析
✅ 6 种高风险模式自动检测
✅ AI 因果分析 (Claude)
✅ 修复建议 + 代码示例
✅ Markdown / Console / JSON 报告
✅ GitHub PR 评论 + Commit Status
✅ GitHub Actions workflow 模板
✅ Claude Code Skill (/perf-check, /perf-budget)
✅ 性能预算 (hard/soft 门控)
✅ 历史趋势图
✅ 多页面路由采集
✅ 自动修复建议代码生成
```

---

## 四、CI/CD 发布流水线

### 4.1 自动发布流程

```
main 分支合并
    │
    ▼
┌─────────────────┐
│ CI 测试通过      │
│ (lint + test + build) │
└────────┬────────┘
         │
         ▼
┌─────────────────┐
│ Changeset 机器人 │
│ 检测版本变更     │
└────────┬────────┘
         │
    ┌────┴────┐
    │ 有变更？ │
    ├─── 是 ──┤━━━━━━━━━━━━━━━┓
    │         │               ┃
    │    否   │          ┌──── ▼ ────┐
    │         │          │ Canary 发布 │
    ▼         │          │ (每次合并) │
┌─────────┐  │          └───────────┘
│ 跳过发布 │◄─┘
└─────────┘
```

### 4.2 正式发布流程

```bash
# 1. 开发者提交 changeset
npx changeset
# → 选择变更类型 (patch/minor/major)
# → 填写 changelog 描述

# 2. 合并 changeset 到 main
# CI 自动创建 "Version Packages" PR

# 3. 合并 Version Packages PR
# CI 自动执行：
#   - npm version (bump 版本)
#   - npm publish (发布到 npm)
#   - git tag (创建 Git 标签)
#   - GitHub Release (创建发布说明)
```

### 4.3 GitHub Actions 发布配置

```yaml
# .github/workflows/release.yml
name: Release
on:
  push:
    branches: [main]

concurrency: ${{ github.workflow }}-${{ github.ref }}

jobs:
  release:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      - uses: actions/setup-node@v4
        with:
          node-version: 20
          registry-url: 'https://registry.npmjs.org'

      - run: npm ci

      - name: Build & Test
        run: npm run build && npm test

      - name: Create Release Pull Request or Publish
        uses: changesets/action@v1
        with:
          publish: npx changeset publish
          version: npx changeset version
          title: 'chore: version packages'
          commit: 'chore: version packages'
        env:
          GITHUB_TOKEN: ${{ secrets.GITHUB_TOKEN }}
          NPM_TOKEN: ${{ secrets.NPM_TOKEN }}
```

---

## 五、Changelog 策略

### 5.1 格式规范

遵循 [Conventional Commits](https://www.conventionalcommits.org/) + [Keep a Changelog](https://keepachangelog.com/)：

```markdown
# Changelog

## [0.5.0-beta.1] - 2026-07-11

### Added
- 历史趋势图 (ASCII / SVG)，支持 LCP/INP/CLS/Bundle Size 指标绘制
- 性能预算门控：hard 限制 CI 失败，soft 限制仅警告
- 自动修复代码建议：从回归分析直接生成 diff 格式修复

### Changed
- `collectLighthouse` 返回值新增 `pageUrl` 字段 (向后兼容)

### Fixed
- 修复 Lighthouse 采集因 Chrome 超时导致的进程残留 (#42)
- 修复 Windows 路径分隔符不一致问题 (#38)
```

### 5.2 Commit 约定

| 前缀 | 含义 | Changelog 分类 |
|------|------|----------------|
| `feat:` | 新功能 | Added |
| `fix:` | Bug 修复 | Fixed |
| `perf:` | 性能优化 | Changed |
| `refactor:` | 重构 | (不入 changelog) |
| `docs:` | 文档 | (不入 changelog) |
| `chore:` | 杂项 | (不入 changelog) |
| `feat!:` 或 `BREAKING CHANGE:` | 破坏性变更 | Changed / Removed |

---

## 六、Breaking Change 迁移策略

### 6.1 原则

1. **至少保留一个 MINOR 版本的兼容期**：标记 `@deprecated`，控制台打印迁移提示
2. **迁移指南必须随版本一同发布**：在 GitHub Release 和 README 中标注
3. **提供自动迁移脚本**（当可行时）

### 6.2 示例

```typescript
// v0.4.0 — 标记废弃
/** @deprecated Use `analyze()` instead. Will be removed in v1.0.0 */
export function check(baseline: string, target: string, options?: CheckOptions): RegressionReport {
  console.warn('[perf-regression-detector] `check()` is deprecated. Use `analyze()` instead.');
  return analyze(baseline, target, options);
}

// v1.0.0 — 移除旧 API
export function analyze(baseline: string, target: string, options?: AnalyzeOptions): RegressionReport {
  // ...
}
```

---

## 七、npm 包信息

```json
{
  "name": "perf-regression-detector",
  "version": "0.1.0-alpha.1",
  "description": "AI-powered performance regression detector — correlates code changes with metric shifts",
  "main": "dist/index.js",
  "types": "dist/index.d.ts",
  "bin": {
    "perf-regression-detector": "dist/cli.js"
  },
  "files": [
    "dist",
    "skill.md",
    ".github/workflows/perf-check.yml"
  ],
  "keywords": [
    "performance",
    "regression",
    "lighthouse",
    "bundle-size",
    "core-web-vitals",
    "claude-code",
    "ci-cd"
  ],
  "license": "MIT",
  "repository": {
    "type": "git",
    "url": "https://github.com/saqqdy/performance-regression-detector"
  },
  "engines": {
    "node": ">=18.0.0"
  }
}
```

---

## 八、版本矩阵

| 版本 | 开发阶段 | 渠道 | 关键词 | 目标用户 |
|------|----------|------|--------|----------|
| v0.1.0-a1 | Phase 0+1 | alpha | 采集可用 | 内部 |
| v0.1.0-a2 | Phase 2 | alpha | 对比可用 | 内部 |
| v0.2.0-a1 | Phase 3 | alpha | AI 分析 | 早期尝鲜者 |
| v0.3.0-a1 | Phase 4 | alpha | GitHub 集成 | 早期尝鲜者 |
| v0.4.0-b1 | Phase 5 | beta | Skill 发布 | 早期采用者 |
| v0.5.0-b1 | Phase 6 | beta | 高级功能 | 早期采用者 |
| v1.0.0-rc1 | 验证期 | rc | 稳定候选 | 全部用户 |
| v1.0.0 | 发布日 | latest | 正式版 | 全部用户 |

---

## 九、v1.0 后路线图

### v1.x — 增量迭代

| 版本 | 功能 | 预计时间 |
|------|------|----------|
| v1.1.0 | GitLab CI / Jenkins 支持 | v1.0 后 2 周 |
| v1.2.0 | Sentry Performance RUM 集成 | v1.0 后 4 周 |
| v1.3.0 | CrUX 行业基准对比 | v1.0 后 6 周 |
| v1.4.0 | 自动修复 PR 生成 | v1.0 后 8 周 |
| v1.5.0 | Slack / 飞书 / 钉钉通知 | v1.0 后 10 周 |

### v2.0 — 下一代

| 功能 | 描述 |
|------|------|
| 性能预算市场 | 分享和下载行业性能基准数据 |
| VS Code 扩展 | 编码时实时性能提示 |
| 多语言支持 | 中文/英文/日文界面与文档 |
| Plugin 系统 | 第三方采集器和分析器接入 |
| 私有部署 | 企业内部完整部署方案 |
| Dashboard | Web 界面查看历史趋势和预算状态 |

---

## 十、发布检查清单

每次发布前必须通过：

```
准备阶段
  □ 所有 PR 已合并到目标分支
  □ changeset 已提交
  □ 版本号正确更新

质量门控
  □ npm run lint 无错误
  □ npm test 全部通过
  □ npm run build 无错误
  □ 测试覆盖率 ≥ 85%

文档检查
  □ CHANGELOG.md 已更新
  □ README.md 与版本一致
  □ CLI --help 输出正确
  □ 迁移指南（如有 Breaking Change）

发布执行
  □ npm publish --tag [alpha|beta|latest]
  □ Git tag 已创建
  □ GitHub Release 已发布
  □ 社区公告已发布

发布后验证
  □ npx perf-regression-detector@latest --version 正确
  □ 全新项目 npm init + 安装成功
  □ GitHub Actions 使用新版本正常
```
