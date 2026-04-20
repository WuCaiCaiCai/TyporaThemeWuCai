<h1 align="center">WuCai Theme for Typora</h1>

<p align="center">沉浸式冷灰双模式 Typora 主题，面向长文写作、低干扰阅读与统一的暗色代码体验。</p>

<p align="center">
  <a href="./README.md"><img alt="README 简体中文" src="https://img.shields.io/badge/README-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-2F4858?style=flat-square"></a>
  <a href="./README.en.md"><img alt="README English" src="https://img.shields.io/badge/README-English-B86B3D?style=flat-square"></a>
  <img alt="Typora Theme" src="https://img.shields.io/badge/Typora-Theme-4A5568?style=flat-square">
  <img alt="Modes" src="https://img.shields.io/badge/Modes-Light%20%2F%20Dark-5C7C6F?style=flat-square">
  <img alt="License" src="https://img.shields.io/badge/License-MIT-3C6E71?style=flat-square">
</p>

## 设计重点

- 正文采用黑体，连续段落轻缩进，更适合长文码字。
- 编辑区、菜单和弹层使用统一冷灰色系，降低界面割裂感。
- 标题和分隔线加入低干扰装饰，保留一点层级辨识度。
- 版心更宽，减少横向压迫感，兼顾阅读和编辑。
- 暗色代码块与源码模式统一处理，夜间使用更稳定。

## 包含内容

| 模块 | 说明 |
| --- | --- |
| `WuCai Light` | 亮色主题，保留冷灰基调与清晰层级 |
| `WuCai Dark` | 暗色主题，统一编辑区、代码块和源码模式观感 |
| `wucai/` | 字体与暗色附属样式文件 |

## 安装

1. 在 Typora 打开主题目录：`偏好设置 -> 外观 -> 打开主题文件夹`
2. 复制以下内容到主题目录：

   ```text
   wucai-light.css
   wucai-dark.css
   wucai/
   ```

3. 重启 Typora，在主题菜单中选择 `WuCai Light` 或 `WuCai Dark`

## 字体

仓库已包含字体文件。主题会优先使用本地已安装字体，不命中时回退到 `wucai/fonts/`。

| 字体 | 用途 | 文件 |
| --- | --- | --- |
| Sarasa Gothic SC | UI / 正文（黑体） | `SarasaGothicSC-Regular.ttf`, `SarasaGothicSC-Bold.ttf` |
| Source Han Serif SC | 标题层级 | `SourceHanSerifSC-Regular.otf`, `SourceHanSerifSC-Bold.otf` |
| Fira Code | 代码 | `FiraCode-Regular.woff2`, `FiraCode-Bold.woff2` |

## 文件结构

```text
.
|-- README.md
|-- README.en.md
|-- wucai-light.css
|-- wucai-dark.css
`-- wucai/
    |-- codeblock.dark.css
    |-- mermaid.dark.css
    |-- sourcemode.dark.css
    `-- fonts/
```

## 开发说明

- 主主题文件：`wucai-light.css`、`wucai-dark.css`
- 暗色代码区：`wucai/codeblock.dark.css`
- 暗色源码模式：`wucai/sourcemode.dark.css`
- Mermaid 暗色样式：`wucai/mermaid.dark.css`

## License

主题样式代码采用 MIT 许可证，见 [LICENSE](LICENSE)。

字体文件来自第三方项目，仍遵循其各自许可证，不受本仓库 MIT 条款替代。
