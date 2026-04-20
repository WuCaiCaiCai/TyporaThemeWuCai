<h1 align="center">WuCai Theme for Typora</h1>

<p align="center">An immersive cool-gray Typora theme with light and dark modes, tuned for long-form writing and low-distraction reading.</p>

<p align="center">
  <a href="./README.md"><img alt="README Simplified Chinese" src="https://img.shields.io/badge/README-%E7%AE%80%E4%BD%93%E4%B8%AD%E6%96%87-2F4858?style=flat-square"></a>
  <a href="./README.en.md"><img alt="README English" src="https://img.shields.io/badge/README-English-B86B3D?style=flat-square"></a>
  <img alt="Typora Theme" src="https://img.shields.io/badge/Typora-Theme-4A5568?style=flat-square">
  <img alt="Modes" src="https://img.shields.io/badge/Modes-Light%20%2F%20Dark-5C7C6F?style=flat-square">
  <img alt="License" src="https://img.shields.io/badge/License-MIT-3C6E71?style=flat-square">
</p>

## Highlights

- Sans-serif body text with subtle paragraph indentation for long writing sessions.
- Unified cool-gray palette across the editor, menus, and popovers.
- Low-noise decorative details for headings and separators.
- Wider content width to reduce horizontal pressure while editing.
- Consistent dark styling for code blocks and source mode.

## Included

| Module | Description |
| --- | --- |
| `WuCai Light` | Light mode with a restrained cool-gray visual tone |
| `WuCai Dark` | Dark mode with matching editor, code block, and source mode styling |
| `wucai/` | Fonts and dark-mode support styles |

## Installation

1. Open the Typora theme folder: `Preferences -> Appearance -> Open Theme Folder`
2. Copy the following into the theme folder:

   ```text
   wucai-light.css
   wucai-dark.css
   wucai/
   ```

3. Restart Typora and choose `WuCai Light` or `WuCai Dark` from the theme menu

## Fonts

The repository already includes the required font files. The theme prefers locally installed fonts and falls back to `wucai/fonts/` when needed.

| Font | Usage | Files |
| --- | --- | --- |
| Sarasa Gothic SC | UI / body text | `SarasaGothicSC-Regular.ttf`, `SarasaGothicSC-Bold.ttf` |
| Source Han Serif SC | heading hierarchy | `SourceHanSerifSC-Regular.otf`, `SourceHanSerifSC-Bold.otf` |
| Fira Code | code | `FiraCode-Regular.woff2`, `FiraCode-Bold.woff2` |

## Structure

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

## Development Notes

- Main theme files: `wucai-light.css`, `wucai-dark.css`
- Dark code block styles: `wucai/codeblock.dark.css`
- Dark source mode styles: `wucai/sourcemode.dark.css`
- Mermaid dark styles: `wucai/mermaid.dark.css`

## License

The theme stylesheet code is licensed under MIT. See [LICENSE](LICENSE).

Font files come from third-party projects and remain under their respective licenses.
