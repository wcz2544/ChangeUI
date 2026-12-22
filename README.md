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

顶部导航内置 **4 个真实可切换场景**，避免只在单一布局上盲调样式：

| 场景 | 可检验的关键元素 |
| --- | --- |
| **概览** | KPI 卡片与迷你折线、折线趋势图（7D/14D/30D）、柱状分布图、快捷表单与滑块、动态时间线、数据表及深浅自适应矢量画框 |
| **组件** | 按钮变体与状态矩阵、表单校验态（正常/通过/错误）、可切换标签、复选/单选、头像组、进度条、步骤器、可关闭告警横幅、折叠面板、气泡提示与空状态 |
| **数据** | 实时搜索与状态筛选、多选批量操作栏、行级详情检查器、分页控件与活跃度热力网格 |
| **排版** | 完整字号层级标本、`tabular-nums` 等宽数字、引用与可复制代码块、三栏方案对比卡及自适应矢量画廊 |

<p align="center">
  <img src="./assets/readme/workflow.svg" width="100%" alt="四步工作流：打开实验室、混搭 6 维令牌、多场景验证并保存快照、一键导出 Design Brief 或 CSS Tokens。">
</p>

### 自由混搭维度、背景与动效

- **核心视觉维度**：Dark / Light 主题 · 冷灰 / 纯中性 / 暖纸感色温 · 6 套预设主色与自定义取色 · 4 种字体组合与 `tabular-nums` · 紧凑 / 均衡 / 宽松密度 · 色阶 / 细线 / 柔影 / 毛玻璃 / 纸感无框材质 · 锐利（3px）/ 均衡（7px）/ 柔和（12px）圆角。
- **背景与动态壁纸**：支持独立「动态」开关与 **遮罩（0%–88%）/ 模糊（0px–20px）** 调节；内置 **7 种程序/纹理样式**（纯色、流动极光、粒子连线、胶片噪点、点阵、网格、地平光）、**高清壁纸模板库（11 张 `1344×756` HD 壁纸，按暗夜抽象 / 自然风光 / 建筑空间 / 光影极简分类弹窗挑选，开启「动态」时呈现缓慢呼吸推拉）** 以及 **自定义本地图片上传 / 清除**，搭配「毛玻璃」材质效果极佳。
- **PPT 式页面切换转场**：提供 **推入、覆盖、缩放、平滑、擦除、淡入** 6 种带方向感的双页联动过渡，点击转场按钮即自动切换下一页演示，并在「概览 / 组件 / 数据 / 排版」间切换时实时生效。
- **独立动效开关与强度调节**：聚光灯边框跟随、微幅 3D 透视倾斜、流体滑动指示块、模糊错落进场（支持重播）、扫光与磁吸按钮、KPI 数字滚动、单色氛围微光，并完整适配 `prefers-reduced-motion`。
- **对比与效率**：本地 `localStorage` 最多保存 **4 份自定义快照**，内置 `Ctrl+K`（macOS `Cmd+K`）快速跳转面板与骨架屏预览切换。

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

### 自定义项目内容与导出

- **替换示例数据**：只需编辑 `changeUI-V2/assets/lab-template.html` 中的 `PROJECT_CONFIG` 对象即可注入你的项目名、导航、KPI、图表与表格记录。
- **Design Brief**：导出包含主题、色温、背景样式（含动静/遮罩/模糊）、主色 Hex、字体、密度、材质、圆角、动效等级、页面转场与启用项的结构化清单，可直接粘贴回对话或写入文档。
- **CSS Tokens**：导出可直接引入样式表的 `:root` 变量（含背景、表面、文字、边框、主色衍生色、语义状态色与圆角）。

---

[MIT License](./LICENSE) · Copyright © 2026 [wcz2544](https://github.com/wcz2544)
