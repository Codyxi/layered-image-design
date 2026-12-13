# 图文分层制图

标识为 `layered-image-design`。适用于需要插画和准确文字的海报、封面、信息图与课程卡片。

## 安装与调用

在支持 Agent Skills 的工作环境中导入 `layered-image-design` 文件夹。文件夹内的 `SKILL.md` 是入口，`agents/openai.yaml` 提供界面显示名称。安装后在工作对话里输入：

> 用图文分层制图做一张 1080 × 1350 像素的活动海报。标题逐字保留为「社区绿植交换会」。把插画、可编辑 HTML/CSS 和 PNG 一起交付。

也可以通过技能选择器调用 `layered-image-design`，或在支持该语法的环境中输入 `$layered-image-design`。

## 工具与导出

- 素材层通常需要 AI 生图能力。没有生图能力时，可用纯图形 SVG/CSS 作装饰。
- 编辑层需要 UTF-8 文本编辑器和支持 CSS 的浏览器。使用物料中提供的字体或安装覆盖目标语言的系统字体。
- 导出可使用 Chrome/Edge 开发者工具，或 Playwright 等浏览器截图工具。以精确像素导出时，设置画布宽高和设备像素比 1，等字体与图片加载后截图，并核对 PNG 尺寸。
- 在 Chrome/Edge 手动导出时，打开本地 HTML，在开发者工具中将设备工具栏的画布宽高和 DPR 设置为目标尺寸与 1，随后在 Elements 面板选中画布节点，执行 `Capture node screenshot`。多页逐张操作。文字更新后保存并重新载入即可复用原插画。
