---
name: mr-review-rules
description: 对 Vue 3 / Nuxt 4 项目的 app/pages/ 和 app/components/custom/ 目录进行代码审查，检测安全漏洞、内存泄漏、TypeScript 类型问题和性能风险，并生成带代码对比的暗色主题 HTML 报告。当用户要求进行 MR Review、全量代码审查、生成审查报告或检查内存泄漏/TS类型问题时使用此 skill。
---

# MR Review Skill

## 基本规则

1. 只审核 `app/pages/` 和 `app/components/custom/` 目录，其他文件跳过。
2. 只报告**安全漏洞、明显 Bug、性能风险**，风格 / 格式 / 可选优化不提。
3. 每条问题简洁扼要（中文），说清问题 + 修复方向。
4. 按严重程度标注：**高 / 中 / 低**，高危排最前。
5. 技术栈：Vue 3 · Nuxt 4 · TypeScript · Pinia · Element Plus

---

## 扫描工作流（必须按顺序执行）

### Step 1 — Grep 批量扫描（用 Grep 工具逐项执行）

```
console\.log                         → 裸日志（高）
process\.client|process\.server      → 废弃 API（高）
v-html=                              → XSS 风险（高）
deep: true                           → 深度监听（中）
setInterval|setTimeout               → 定时器泄漏（中）
addEventListener                     → 监听器（需交叉验证）
\.find\(|\.filter\(                  → 空值保护（中）
: any\b|as any\b|any\[\]             → TypeScript any（低）
ref\(null\)|ref\(\[\]\)              → 泛型缺失（低）
```

### Step 2 — addEventListener 逐文件交叉验证（重点，不能省）

对 Step 1 找到的每个 `addEventListener` 文件：
1. 列出所有注册语句 → 记录事件名 + 回调引用
2. 逐一比对 `removeEventListener` → 函数引用必须**完全相同**
3. **匿名函数 `() => {}` 注册后无法被移除** → 必须提取为具名函数报告
4. `setInterval`/`setTimeout` 返回值存在局部变量中 → 需提升为模块级才能在 `onUnmounted` 清理

### Step 3 — 读取可疑文件确认

对 Step 1/2 发现的可疑点，用 Read 工具读取上下文（前后 ±10 行）确认是否真实问题，排除误报。

### Step 4 — 汇总 & 生成报告

收集所有问题 → 按高/中/低分组 → 写入 HTML 报告（见下方导出规则）。

---

## 完整检查清单

### 🔴 高优先级

| 类别 | 检查项 |
|------|--------|
| 安全 | 裸 `console.log`（保留 `console.error`） |
| 安全 | `v-html` 渲染接口数据或用户输入（XSS） |
| 安全 | 动态注入 `<script>` 标签 |
| 架构 | `process.client` / `process.server` → 改为 `import.meta.client` |
| 架构 | SSR 阶段直接访问 `window` / `document` |
| 架构 | `window.location.reload()` 强刷 SPA |
| 配置 | `nuxt.config.ts` 中 `drop_console: false` |

### 🟡 中优先级

| 类别 | 检查项 |
|------|--------|
| 内存泄漏 | `addEventListener` 匿名回调无法被 `removeEventListener` 移除 |
| 内存泄漏 | `setInterval`/`setTimeout` 未在 `onUnmounted` 清除 |
| 内存泄漏 | `ResizeObserver` / `IntersectionObserver` 未 `disconnect` |
| 逻辑错误 | `.find()` 结果未判断 `undefined` 直接访问属性 |
| 逻辑错误 | `try/catch` 的 `catch` 块为空吞掉错误 |
| TypeScript | 变量 / 参数 / 返回值使用 `any` |
| TypeScript | `ref` / `reactive` / `computed` 未标注泛型 |
| TypeScript | Props 字段类型缺失或为 `any` |
| TypeScript | 接口返回数据以 `any` 接收 |
| TypeScript | Emits 无类型声明 |
| Vue 规范 | `watch` 对复杂对象使用 `deep: true` |
| Vue 规范 | `computed` 内有副作用（网络请求、修改 store） |

### 🔵 低优先级

- 图片无 `loading="lazy"`
- 注释掉的 dead code 未删除
- 长列表（>50 条）无虚拟滚动
- 相似逻辑重复超 20 行未抽为 composable
- Less 仍用 `px`（基准 20px 应改 `rem`）

---

## HTML 报告导出

报告保存路径：`{项目根目录}/prompts/mr-review-{项目名}.html`

模板文件：`skills/mr-review-rules/report-template.html`

### 导出步骤

1. 按高 / 中 / 低分组，统计问题数量和涉及文件数
2. 复制 `report-template.html` 内容，替换所有 `{占位符}`
3. 无某优先级问题时，删除对应 `section-title` + `issue-list` 整块
4. 每个问题复制一份 `issue-card`，序号连续递增
5. 用 Write 工具写入目标路径，告知用户文件路径

### 代码对比块规则

- 删除行：`<span class="line-bad">- 代码</span>`
- 新增行：`<span class="line-good">+ 代码</span>`
- 注释说明：`<span class="line-comment">// 说明</span>`
- 无需代码对比时可省略 `<pre>` 块
