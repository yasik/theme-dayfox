# Unmapped Zed Theme Colors

These are the colors and properties from the Zed theme that don't have direct equivalents in VSCode:

## Accent Colors
- `accents`: Array of accent colors with transparency
  - `#4863b680`
  - `#a5777980`
  - `#8452d580`
  - `#488d9380`
  - `#b3434e80`
  - `#577f6380`
  - `#b86e2880`

## Background Appearance
- `background.appearance`: "opaque" - Zed-specific property for background rendering

## Borders (partial mapping possible)
- `border.disabled`: `#f6f2ee`
- `border.transparent`: `#f6f2eeFF`
- `border.variant`: `#aab0ad`

## Version Control Colors (partial mapping)
- `conflict`: `#955f61`
- `created`: `#396847` 
- `deleted`: `#e6c8c8`
- `renamed`: `#ac5402`

## UI Elements
- `drop_target.background`: `#e4dcd4FF`
- `ghost_element.active`: `#a4c1c2FF`
- `ghost_element.hover`: `#a4c1c24D`
- `ghost_element.selected`: `#a4c1c2CC`
- `element.active`: `#e6d9d7`
- `element.background`: `#ded2cf`
- `element.disabled`: `#e7d2be`
- `element.hover`: `#e3d5d2`
- `element.selected`: `#e6d9d7`
- `elevated_surface.background`: `#e4dcd4`

## Editor Features
- `editor.active_wrap_guide`: `#dbd1ddFF`
- `editor.wrap_guide`: `#dbd1dd80`
- `editor.document_highlight.bracket_background`: `#e7d2beFF`

## Player/Collaboration
- `players`: Array with background, cursor, and selection colors
  - `background`: `#d3c7bb4D`
  - `cursor`: `#302b5d`
  - `selection`: `#a4c1c2CC`

## Status Indicators
- `hidden`: `#824d5b`
- `hint`: `#837a72`
- `hint.background`: `#bdc9bc`
- `ignored`: `#837a72`
- `modified`: `#ac5402`
- `predictive`: `#824d5b`

## Terminal Colors (Dim variants)
- `terminal.dim_foreground`: `#643f61`
- `terminal.bright_foreground`: `#302b5d`
- `terminal.ansi.dim_black`: `#2d251f`
- `terminal.ansi.dim_blue`: `#223d90`
- `terminal.ansi.dim_cyan`: `#22676d`
- `terminal.ansi.dim_green`: `#30583c`
- `terminal.ansi.dim_magenta`: `#5e2baf`
- `terminal.ansi.dim_red`: `#8c1d28`
- `terminal.ansi.dim_white`: `#cec6bf`
- `terminal.ansi.dim_yellow`: `#924702`

## Text Variants
- `text.accent`: `#7f5152`
- `text.placeholder`: `#824d5b`

## Surface Colors
- `surface.background`: `#e4dcd4FF`

## Scrollbar
- `scrollbar.thumb.background`: `#a4c1c2CC`
- `scrollbar.thumb.hover_background`: `#a4c1c2FF`
- `scrollbar.track.background`: `#e7d2be4D`

## Search
- `search.match_background`: `#a4c1c2FF`

## Panel
- `panel.focused_border`: `#a4c1c2FF`

## Version Control (additional)
- `version_control.added`: `#396847`
- `version_control.conflict`: `#955f61`
- `version_control.deleted`: `#a5222f`
- `version_control.ignored`: `#837a72`
- `version_control.modified`: `#ac5402`
- `version_control.renamed`: `#ac5402`

## Syntax-specific properties not commonly found in VSCode
- `syntax.variable.special`: `#a5222f`
- `syntax.string.special`: `#22676d`
- `syntax.string.special.symbol`: `#a5222f`
- `syntax.preproc`: `#8b369a`
- `syntax.text.literal`: `#396847`