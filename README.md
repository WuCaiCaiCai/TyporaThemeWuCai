# WuCai Theme for Typora

沉浸式冷灰双模式 Typora 主题。

当前版本重点：

- 正文黑体，连续段落轻缩进（更适合长文码字）
- 编辑区与菜单/弹层背景统一色系
- 低干扰小装饰（`h1` 细渐变线、`h2` 圆点、`hr` 菱形）
- 宽版心布局，减少横向压迫感
- 暗色代码高亮与源码模式统一

## 安装

1. 在 Typora 打开主题目录：`偏好设置 -> 外观 -> 打开主题文件夹`
2. 复制以下文件到主题目录：
   - `wucai-light.css`
   - `wucai-dark.css`
   - 整个 `wucai/` 文件夹
3. 重启 Typora，在主题菜单选择：
   - `WuCai Light`
   - `WuCai Dark`

## 字体与分工

仓库已包含字体文件，默认会优先使用本地安装字体，不命中时回退到 `wucai/fonts/`。

| 字体 | 用途 | 文件 |
|------|------|------|
| Sarasa Gothic SC | UI / 正文（黑体） | `SarasaGothicSC-Regular.ttf` `SarasaGothicSC-Bold.ttf` |
| Source Han Serif SC | 标题层级 | `SourceHanSerifSC-Regular.otf` `SourceHanSerifSC-Bold.otf` |
| Fira Code | 代码 | `FiraCode-Regular.woff2` `FiraCode-Bold.woff2` |

## 文件结构

```text
wucai-light.css
wucai-dark.css
wucai/
  fonts/
  codeblock.dark.css
  mermaid.dark.css
  sourcemode.dark.css
示例/
```

## 开发说明

- 主主题：`wucai-light.css`、`wucai-dark.css`
- 暗色代码区：`wucai/codeblock.dark.css`
- 暗色源码模式：`wucai/sourcemode.dark.css`

## License

主题样式代码采用 MIT 许可证，见 [LICENSE](LICENSE)。

字体文件来自第三方项目，仍遵循其各自许可证，不受本仓库 MIT 条款替代。
