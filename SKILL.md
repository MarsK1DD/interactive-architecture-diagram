---
name: interactive-architecture-diagram
version: 1.1.0
description: 创建可交互、可编辑的架构图、逻辑图、流程图等可视化图表，输出为离线 HTML 文件。支持深浅色主题、点击高亮、图例过滤、SVG 导出、文字编辑。当用户需要可视化系统架构、业务流程、数据流向、环境边界时使用。
---

# 可交互架构图

## 适用范围

- **架构图**：系统组件关系、服务拓扑、部署环境
- **逻辑图**：业务流程、状态机、决策树
- **流程图**：工作流、数据管道、审批链路
- **边界图**：权限边界、网络分区、信任域

## 核心原则

### 图能说清就不写文字

图表是主体，文字是辅助。遵循：
- 方框内只放关键标识（名称、端口、状态），不放解释性段落
- 链路标签用简短描述（"① SSH 编排"），详细说明放在下方的链路说明列表
- 正文只说"这个图帮你看什么"，不重复图内已有信息
- 如果某个概念需要大段文字解释，考虑拆成多个图或增加子图

### 交互服务于理解

交互不是为了炫技，而是为了：
- **点击高亮**：聚焦当前关注的部分，淡化无关元素
- **图例过滤**：按类别开关连线，减少视觉噪音
- **跳转联动**：点击图中元素跳到下方详细说明
- **导出 SVG**：保留当前状态（明暗、高亮、过滤）用于文档或演示

### 离线自包含

输出是单个 HTML 文件：
- 所有 CSS、JS、SVG 内嵌，不加载外部资源
- 不依赖 CDN、字体服务、图标库
- 双击即可在浏览器打开，可离线分享

## 输出格式

### 文件结构

```html
<!doctype html>
<html lang="zh-CN">
<head>
  <meta charset="utf-8">
  <title>...</title>
  <style>
    /* CSS 变量支持深浅色主题 */
    :root { --bg: #fff; --fg: #1b1f24; ... }
    @media (prefers-color-scheme: dark) { ... }
    /* 图表样式 */
  </style>
</head>
<body>
  <div class="toolbar">
    <button>切换明暗</button>
    <button>导出 SVG</button>
    ...
  </div>
  
  <div class="diagram-scroll">
    <svg viewBox="0 0 1100 664">
      <!-- 方框、链路、标签 -->
    </svg>
  </div>
  
  <div class="info-panel" aria-live="polite">
    <!-- 点击元素后显示说明 -->
  </div>
  
  <ol class="legend-list">
    <!-- 链路详细说明 -->
  </ol>
  
  <script>
    /* 交互逻辑 */
  </script>
</body>
</html>
```

### 响应式布局

- 宽屏（≥900px）：图表占满宽度，链路说明两列
- 窄屏（<900px）：图表横向滚动，链路说明单列，显示"可横向滑动"提示
- 打印：隐藏工具栏，图表不分页

## 交互模式

### 点击高亮

```javascript
// 点击方框：高亮该方框 + 所有相连链路 + 链路端点方框
box.addEventListener('click', function() {
  clearFocus();
  svg.classList.add('has-sel');
  box.classList.add('hl');
  edges.forEach(e => {
    if (e.from === id || e.to === id) {
      e.classList.add('hl');
      // 高亮另一端方框
    }
  });
});
```

### 悬停预览

```javascript
// 悬停临时高亮，离开恢复选中状态
box.addEventListener('mouseenter', () => focusNode(id));
box.addEventListener('mouseleave', restore);
```

### 图例过滤

```javascript
// 点击图例胶囊：开关该类连线
chip.addEventListener('click', function() {
  const kind = this.dataset.kind;
  off[kind] = !off[kind];
  edges.forEach(e => {
    if (kindOf(e) === kind) {
      e.style.display = off[kind] ? 'none' : '';
    }
  });
});
```

### SVG 导出

```javascript
// 克隆 SVG，内联计算样式，序列化下载
function exportSVG() {
  const clone = svg.cloneNode(true);
  // 遍历所有元素，getComputedStyle 解析 CSS 变量
  // 内联 fill、stroke、opacity 等属性
  // 添加背景矩形
  // 序列化为 XML，Blob 下载
}
```

## 文字编辑

### 双击编辑任意文字

所有文字元素（方框标题、链路标签、说明列表）支持双击进入编辑模式：

```javascript
// 双击文字：弹出输入框编辑
svg.addEventListener('dblclick', function(e) {
  const target = e.target.closest('text, .editable');
  if (!target) return;
  
  const input = document.createElement('input');
  input.value = target.textContent;
  input.style.cssText = `
    position: fixed;
    left: ${e.clientX}px;
    top: ${e.clientY}px;
    font: inherit;
    padding: 4px 8px;
    border: 2px solid var(--accent);
    background: var(--bg);
    color: var(--fg);
    z-index: 1000;
    min-width: 120px;
  `;
  
  document.body.appendChild(input);
  input.focus();
  input.select();
  
  function commit() {
    target.textContent = input.value;
    input.remove();
  }
  
  input.addEventListener('blur', commit);
  input.addEventListener('keydown', e => {
    if (e.key === 'Enter') commit();
    if (e.key === 'Escape') input.remove();
  });
});
```

### 编辑状态持久化

编辑后的内容保留在 DOM 中，导出 SVG 时会包含修改：

```javascript
// 导出前收集所有编辑
function exportWithEdits() {
  const clone = svg.cloneNode(true);
  // 遍历所有 text 元素，将 textContent 写入
  // 序列化为 XML，Blob 下载
}
```

### 编辑工具栏

工具栏增加"编辑模式"开关：

```html
<button id="btn-edit" aria-pressed="false">编辑模式：关</button>
```

编辑模式下：
- 所有文字元素显示虚线边框，提示可编辑
- 鼠标悬停显示"双击编辑"提示
- 点击文字直接弹出编辑框（无需双击）

```css
.editing text, .editing .editable {
  cursor: text;
  outline: 1px dashed var(--accent);
  outline-offset: 2px;
}
.editing text:hover, .editing .editable:hover {
  background: var(--surface);
}
```

## 设计要点

### 配色

使用 CSS 变量，跟随系统明暗主题：

```css
:root {
  --bg: #ffffff; --fg: #1b1f24; --muted: #5b6572;
  --line: #d8dde4; --accent: #2f6feb;
  /* 分类色 */
  --z1: #3b7ddd; --z2: #2f9e6f; --z3: #c2603a;
}
@media (prefers-color-scheme: dark) {
  :root {
    --bg: #14171c; --fg: #e6e9ee; --muted: #9aa4b2;
    --line: #333a44; --accent: #6ea0ff;
    --z1: #6ea0ff; --z2: #5cc79a; --z3: #e08a5f;
  }
}
```

### 线型区分

- 实线：主流程、强关联
- 虚线（`stroke-dasharray: 7 5`）：辅助链路、开发中转
- 点线（`stroke-dasharray: 2 4`）：只读数据、弱依赖

### 文字处理

- 方框内文字：11.5px，关键标识（名称、端口、状态）
- 链路标签：11px，简短描述（"① SSH 编排"）
- 详细说明：放在下方列表，点击链路编号可高亮

### 箭头与连线

- 箭头用 `<marker>` 定义，`orient="auto"` 自动旋转
- 连线交叉处：一条线断开留缺口（视觉跳跃），表示不连接
- 链路标签用 `paint-order: stroke fill` 加背景光晕，避免被线遮挡

## 验证清单

完成后用 Playwright 或浏览器开发者工具验证：

- [ ] 1280px 无页面横向溢出
- [ ] 360px 图表可横向滚动，链路说明单列
- [ ] 所有文字未超出所属方框（`getBBox()` 检查）
- [ ] 链路标签互不重叠
- [ ] 无链路穿过无关方框（采样路径点检查）
- [ ] 点击高亮、悬停预览、图例过滤、导出 SVG 均正常
- [ ] 深浅色切换配色正确
- [ ] 40 次混合交互后重置回干净状态
- [ ] 控制台零报错
- [ ] 导出 SVG 可独立打开（无 CSS 变量残留）
- [ ] 双击任意文字可编辑，Enter 提交，Escape 取消
- [ ] 编辑模式开关正常切换，编辑后导出包含修改

## 参考实现

完整示例见 `/Users/kidd/Desktop/Dev/TradeX/output/architecture/environment-boundaries.html`，包含：
- 六方环境框线图（Mac、WSL2、LZ、公网、my_dev、IMPTC）
- 八条编号链路 + 两条内部回环
- 图例过滤、端口标注切换、SVG 导出
- 点击方框高亮链路 + 跳转详细说明
- 深浅色主题、响应式布局

## 何时不用

- 静态结构图（节点+连线就能讲清）：用 Mermaid 代码块
- 科研绘图、论文图表：用专业绘图工具（matplotlib、plotly）
- 一句话能说明的关系：用文字或表格
- 需要导出为 PNG/PDF 的正式交付物：用 Canvas artifact 或专业工具

## 版本与升级

当前版本写在 frontmatter `version` 字段，改动本文件时同步更新。

| 版本 | 变更 |
|---|---|
| 1.1.0 | 新增「文字编辑」：双击编辑任意文字、编辑模式开关、编辑后导出含修改 |
| 1.0.0 | 初版：点击高亮、悬停预览、图例过滤、SVG 导出、深浅色主题 |

升级时按变更性质选号：

- **修订号**（1.1.0 → 1.1.1）：只改错别字、补充说明，不改变产出行为
- **次版本号**（1.1.0 → 1.2.0）：新增能力，既有产出的结构与交互不变
- **主版本号**（1.1.0 → 2.0.0）：改变输出结构或既有交互，旧图需重新生成

本技能在本机装了三份，升级必须同步且版本号一致：

- Qoder：`~/.qoder/skills/interactive-architecture-diagram/SKILL.md`
- Codex：`~/.codex/skills/interactive-architecture-diagram/SKILL.md`
- Qoder CN：插件包 `~/.qoder-cn/plugins/cache/local/interactive-architecture-diagram/<版本>/`，目录名与包内 `plugin.json` 的 `version` 同步改，并更新 `~/.qoder-cn/plugins/installed_plugins_v2.json` 中该条目的 `installPath` 与 `version`
