# interactive-architecture-diagram

创建**可交互、可编辑**的架构图 / 逻辑图 / 流程图 / 边界图，输出为**单个离线 HTML 文件**。所有 CSS、JS、SVG 内嵌，不依赖 CDN、字体服务或图标库，双击即可在浏览器打开，可离线分享。

## 在线预览

脱敏示例（通用「在线订单处理系统」，非真实业务）：

**https://marsk1dd.github.io/interactive-architecture-diagram/examples/demo-order-logic.html**

打开后可直接体验：点击方框/链路高亮、图例胶囊过滤连线、深浅色切换、双击文字编辑、导出 SVG。

## 能力

- **点击高亮**：聚焦当前方框 + 相连链路 + 端点，淡化无关元素
- **悬停预览**：临时高亮，离开恢复
- **图例过滤**：按类别（读/写/控制/落库/仿真）开关连线
- **跳转联动**：点击图中编号链路跳到下方详细说明
- **深浅色主题**：跟随系统，也可手动切换
- **文字编辑**：双击任意文字编辑，Enter 提交 / Escape 取消；编辑模式开关
- **导出 SVG**：内联计算样式，保留当前明暗/高亮/过滤状态，可独立打开
- **响应式**：宽屏两列说明，窄屏横向滚动 + 单列说明，打印隐藏工具栏

## 安装

将本目录放入 Qoder 技能目录：

```
~/.qoder/skills/interactive-architecture-diagram/
```

或通过 Qoder 技能市场安装。

## 使用

在对话中用自然语言描述要可视化的系统，例如：

> 帮我画一张可交互的架构图，展示前端、后端、第三方服务和数据库之间的读写链路。

技能会生成单个离线 HTML 文件，并按内置验证清单自检（响应式、文字不溢出、链路不穿框、交互正常、控制台零报错、SVG 可独立打开等）。

## 何时不用

- 静态结构图（节点+连线就能讲清）：用 Mermaid
- 科研绘图 / 论文图表：用 matplotlib、plotly
- 一句话能说明的关系：用文字或表格
- 需要 PNG/PDF 正式交付物：用专业工具

## 版本

当前版本见 `SKILL.md` frontmatter `version` 字段。

| 版本 | 变更 |
|---|---|
| 1.1.1 | 发布整理：移除作者本机参考路径与本地安装说明；明确导出 SVG 需清除含 var(--) 的呈现属性 |
| 1.1.0 | 新增文字编辑：双击编辑、编辑模式开关、编辑后导出含修改 |
| 1.0.0 | 初版：点击高亮、悬停预览、图例过滤、SVG 导出、深浅色主题 |

## 仓库结构与维护

本目录（`publish_skills/interactive-architecture-diagram/`）是**唯一 git 工作副本**，remote 为 `MarsK1DD/interactive-architecture-diagram`（main）。

```
SKILL.md                  技能本体（frontmatter version 为提交版本）
README.md                 说明与在线预览链接
examples/                 脱敏示例图（GitHub Pages 在线预览源）
selftest/                 自测报告 md/pdf 与脱敏截图证据
```

维护流程：在本目录编辑 → 提交并推送 → 将 `SKILL.md` 同步到各安装副本（`~/.qoder/skills/`、`~/.codex/skills/`、`~/.qoder-cn/plugins/cache/local/`）。安装副本**不含 .git**，不做 git 操作。