# ChangeUI

一个面向 UI 视觉风格与动效调优的开源 Skill 集合。当前收录 **`changeUI-V2`** —— 零外部依赖的单文件交互式 HTML 风格实验室，用于在修改项目代码前实时混搭与对比主题、色板、字体、密度、材质、圆角与动效，并一键导出结构化 Design Brief 或 CSS Tokens。

## 特性亮点

- **零依赖单文件**：纯 HTML + CSS + 原生 JavaScript，无需构建工具、无需 CDN 或外网资源，双击即可在浏览器运行。
- **双模式对比**：
  - **自由混搭**：独立调整主题（Dark / Light）、色温（冷灰 / 纯中性 / 暖纸感）、主色（6 套预设 + 自定义取色器）、字体组合（无衬线 / 衬线标题 / 几何现代 / 等宽标题）、密度（紧凑 / 均衡 / 宽松）、材质（色阶 / 细线 / 柔影 / 毛玻璃 / 纸感无框）与圆角（3px / 7px / 12px）。
  - **四方案并排**：直观对比 4 套完整预设风格，点击即可载入并微调。
- **四场景多样化测试台**：
  - **概览**：KPI 卡片与迷你趋势线、折线趋势图（7D/14D/30D）、柱状分布图、快捷表单控件、动态时间线、数据表及深浅自适应矢量画框。
  - **组件**：按钮全变体与状态矩阵、表单校验态、筛选标签、复选/单选、滑块、头像组、进度条、步骤器、语义告警横幅、折叠面板、气泡提示与空状态。
  - **数据**：实时搜索与状态筛选、多选批量操作栏、行级详情检查器、分页控件与活跃度热力网格。
  - **排版**：完整字号层级标本、`tabular-nums` 等宽数字、引用与可复制代码块、三栏方案对比卡及自适应矢量画廊。
- **动效实验室与可访问性**：
  - 支持独立开关并调节强度的动效套件：聚光灯边框跟随、微幅 3D 透视倾斜、流体滑动指示块、模糊错落进场（支持重播）、扫光与磁吸按钮、KPI 数字滚动、单色氛围微光。
  - 实时计算并显示 **WCAG AA** 对比度读数，自动衍生可读的 `--accent-solid`、`--accent-text` 与 `--accent-soft`。
  - 遵循系统 `prefers-reduced-motion` 设置。
- **快照与导出**：
  - 本地 `localStorage` 最多保存 4 份自定义快照，方便来回对比。
  - 一键 **复制 Design Brief**（结构化配置清单）或 **复制 CSS Tokens**（`:root` 变量）。
  - 支持 `Ctrl+K`（macOS `Cmd+K`）快速跳转面板与骨架屏预览切换。

## 目录结构

```text
ChangeUI/
├── changeUI-V2/
│   ├── SKILL.md                  # Skill 定义与使用规范
│   └── assets/
│       └── lab-template.html     # 零依赖单文件交互实验室模板
├── .gitignore
├── LICENSE
└── README.md
```

## 快速开始

### 方式一：直接在浏览器打开

克隆仓库后，直接用浏览器打开模板文件即可体验：

```bash
git clone https://github.com/wcz2544/ChangeUI.git
```

打开 `changeUI-V2/assets/lab-template.html`。

### 方式二：作为 Agent Skill 安装使用

将 `changeUI-V2/` 目录复制到你的 Agent Skills 目录中（例如 `~/.agents/skills/changeUI-V2`）：

```bash
# macOS / Linux
cp -r ChangeUI/changeUI-V2 ~/.agents/skills/

# Windows PowerShell
Copy-Item -Recurse -Force ".\ChangeUI\changeUI-V2" "$HOME\.agents\skills\"
```

安装后在对话中显式指定使用 `changeUI-V2`，Agent 会将实验室文件生成到工作区的 `.ui-lab/changeUI-lab.html`（不会修改你的业务源码），供你在浏览器中调优并导出方案。

## 自定义项目内容

编辑 `changeUI-V2/assets/lab-template.html` 中的 `PROJECT_CONFIG` 对象即可替换为你的项目名称、导航标签、KPI、图表数据与示例表格记录，无需改动其余模板逻辑。

## 导出说明

- **Design Brief**：包含选定的主题、色温、主色 Hex、字体、密度、材质、圆角、动效等级与启用项，可直接粘贴回对话或写入设计文档。
- **CSS Tokens**：可直接放入项目样式表的 `:root` 变量定义，涵盖底色、表面色、文字色、边框色、主色衍生色、语义状态色与圆角令牌。

## 许可证

本项目基于 [MIT License](./LICENSE) 开源。
