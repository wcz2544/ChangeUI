<p align="center">
  <img src="./assets/readme/hero.svg" width="100%" alt="ChangeUI — 零外部依赖的单文件交互式 UI 风格与动效实验室，支持混搭主题、色板、字体、材质与动效并导出 Design Brief 与 CSS Tokens。">
</p>

**ChangeUI** 收录 **`changeUI-V2`** —— 一个纯 HTML / CSS / 原生 JS 打造的零依赖交互式 UI 风格实验室。无需构建工具或外网 CDN，打开浏览器即可实时混搭主题、色温、**动态背景与高清壁纸**、字体、密度、材质、圆角、动效与 **PPT 式页面切换转场**，再将选定配置导出为结构化 **Design Brief** 或 `:root` **CSS Tokens**。

<p align="center">
  <img src="./assets/readme/section-presets.svg" width="100%" alt="01 四套预设风格并排对比">
</p>

<p align="center">
  <img src="./assets/readme/presets-wall.svg" width="100%" alt="四套内置预设方案对比墙：冷灰精密工具、纯中性创意画布、暖白编辑纸感与清爽浅色 SaaS。">
</p>

点击任意预设卡片即可一键载入「自由混搭」模式继续微调，并实时显示主按钮与文本的 **WCAG AA** 对比度读数（自动衍生 `--accent-solid`、`--accent-text` 与 `--accent-soft`）。

<p align="center">
  <img src="./assets/readme/section-scenes.svg" width="100%" alt="02 四场景多样化测试台与工作流">
</p>

顶部导航内置 **5 个真实可切换场景**，避免只在单一布局上盲调样式：

| 场景 | 可检验的关键元素 |
| --- | --- |
| **概览** | KPI 卡片与迷你折线、折线趋势图（7D/14D/30D）、柱状分布图、快捷表单与内嵌标签滑块（Scrubber）、动态时间线、数据表及深浅自适应矢量画框 |
| **组件** | 按钮变体与状态矩阵、表单校验态（正常/通过/错误）、可切换标签、复选/单选、头像组、进度条、步骤器、可关闭告警横幅、折叠面板、气泡提示与空状态 |
| **数据** | 实时搜索与状态筛选、多选批量操作栏、行级详情检查器、分页控件与活跃度热力网格 |
| **排版** | 完整字号层级标本、`tabular-nums` 等宽数字、引用与可复制代码块、三栏方案对比卡及自适应矢量画廊 |
| **落地页** | 营销 Hero 与实时令牌读数预览框、指标条、同心圆角 Bento 特性网格、引述背书与 CTA 横幅 |

<p align="center">
  <img src="./assets/readme/workflow.svg" width="100%" alt="四步工作流：打开实验室、混搭 6 维令牌、多场景验证并保存快照、一键导出 Design Brief 或 CSS Tokens。">
</p>

### 自由混搭维度、背景与动效

- **核心视觉维度**：Dark / Light 主题（原生 `View Transition` 平滑切换 + 单键 `D` 快捷切换）· 冷灰 / 纯中性 / 暖纸感色温 · **OKLab 感知均匀衍生主色**（6 套预设、自定义色盘、可编辑 Hex 输入与原生 `EyeDropper` 屏幕吸管）· 4 种字体组合与 `tabular-nums` · 紧凑 / 均衡 / 宽松密度 · 色阶 / 细线 / 柔影 / 毛玻璃 / 纸感无框材质 · **同心圆角公式**（锐利 3px / 均衡 7px / 柔和 12px）。
- **背景模板库（34 套方案）**：统一弹窗内置 **22 款原创零依赖程序化背景**（5 大类：织物纸感 `手作纹纸 / 细亚麻纹 / 羊皮古卷 / 粗织画布`、光影流体 `流动极光 / 地平光 / 水面焦散 / 薄雾云层 / 光学暗场`、几何拓扑 `点阵 / 蓝图网格 / 波纹点阵 / 六边形蜂巢 / 等高地形线`、字符粒子 `粒子星连 / ASCII 光迹 / 字符微雨 / 景深微尘`、复古肌理 `胶片噪点 / Bayer 抖动 / CRT 扫描线 / 透视地平网`）**+** **11 张 `1344×756` HD 本地壁纸** + 纯色与自定义本地图片上传。动画循环内置 `visibilitychange` + `prefers-reduced-motion` 自动停帧与像素预算上限（`8192px` / `16MP`）。
- **无障碍与偏好适配**：完整适配 `prefers-reduced-motion`、`prefers-contrast: more`（增强边框对比度）以及 `prefers-reduced-transparency: reduce`（毛玻璃自动回退实色）。
- **PPT 式页面切换转场与折叠高级区**：提供 **推入、覆盖、缩放、平滑、擦除、淡入** 6 种带方向感的双页联动过渡；7 个独立动效开关（聚光灯、微幅 3D 倾斜、流体指示块、模糊错落进场、扫光磁吸、数字滚动、单色氛围微光）收拢在可折叠「高级动效与转场」区域中。
- **对比、同步与效率**：自动 **URL Hash 双向同步**（跳过临时上传图片）+ 一键「重置」；本地 `localStorage` 最多保存 **4 份自定义快照**；内置 `Ctrl+K`（macOS `Cmd+K`）快速跳转面板、骨架屏预览切换与左侧栏滚动边缘渐隐。

<p align="center">
  <img src="./assets/readme/section-start.svg" width="100%" alt="03 快速开始与导出">
</p>

### 方式一：直接在浏览器体验

```bash
git clone https://github.com/wcz2544/ChangeUI.git
```

直接用浏览器打开 `changeUI-V2/assets/lab-template.html` 即可开始测试。

### 方式二：作为 Agent Skill 安装

将 `changeUI-V2/` 复制到你的 Agent Skills 目录：

```bash
# macOS / Linux
cp -r ChangeUI/changeUI-V2 ~/.agents/skills/

# Windows PowerShell
Copy-Item -Recurse -Force ".\ChangeUI\changeUI-V2" "$HOME\.agents\skills\"
```

安装后在对话中显式指定使用 `changeUI-V2`，实验室会生成在工作区的 `.ui-lab/changeUI-lab.html`（不会修改业务源码）。详细规范见 [changeUI-V2/SKILL.md](./changeUI-V2/SKILL.md)。

### 自定义项目内容与多格式导出

- **替换示例数据**：只需编辑 `lab-template.html` 中独立的 `<script id="project-config">`（`window.CHANGEUI_PROJECT_CONFIG`）覆盖对象即可注入项目名、主色、导航、KPI、图表与表格记录，无需改动核心引擎。
- **AI 交付包（主按钮）**：一键打包 Design Brief + 完整 CSS Tokens + **仅当前启用的动效代码片段（diff-only）** 与分享 Hash，可直接粘贴回对话稳定还原。
- **完整 CSS Tokens**：导出包含 `color-scheme`、OKLab 衍生主色、语义状态色、字体栈、密度、同心圆角、材质、动效曲线及 `prefers-contrast` / `prefers-reduced-transparency` / `prefers-reduced-motion` 规则的 `:root`。
- **Tailwind v4 `@theme`**：可直接粘贴到 `globals.css` 的完整映射与基础变量。
- **Design Brief & 分享链接**：支持导出简洁结构化清单或含当前 URL Hash 参数的可分享链接。

---

[MIT License](./LICENSE) · Copyright © 2026 [wcz2544](https://github.com/wcz2544)
