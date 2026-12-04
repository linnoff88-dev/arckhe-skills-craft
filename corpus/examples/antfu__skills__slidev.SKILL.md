---
name: slidev
description: Create and present web-based slidedecks for developers using Slidev with Markdown, Vue components, code highlighting, animations, and interactive features. Use when building technical presentations, conference talks, code walkthroughs, teaching materials, or developer decks.
---

# Slidev - Presentation Slides for Developers

Web-based slides maker built on Vite, Vue, and Markdown.

## When to Use

- Technical presentations or slidedecks with live code examples
- Syntax-highlighted code snippets with animations
- Interactive demos (Monaco editor, runnable code)
- Mathematical equations (LaTeX) or diagrams (Mermaid, PlantUML)
- Record presentations with presenter notes
- Export to PDF, PPTX, or host as SPA
- Code walkthroughs for developer talks or workshops

## Quick Start

```bash
pnpm create slidev    # Create project
pnpm run dev          # Start dev server (opens http://localhost:3030)
pnpm run build        # Build static SPA
pnpm run export       # Export to PDF (requires playwright-chromium)
```

**Verify**: After `pnpm run dev`, confirm slides load at `http://localhost:3030`. After `pnpm run export`, check the output PDF exists in the project root.

## Basic Syntax

```md
---
theme: default
title: My Presentation
---

# First Slide

Content here

---

# Second Slide

More content

<!--
Presenter notes go here
-->
```

- `---` separates slides
- First frontmatter = headmatter (deck config)
- HTML comments = presenter notes

## Core References

| Topic | Description | Reference |
|-------|-------------|-----------|
| Markdown Syntax | Slide separators, frontmatter, notes, code blocks | [core-syntax](https://linnoff88-dev.github.io/arckhe-skills-craft/) |
| Animations | v-click, v-clicks, motion, transitions | [core-animations](https://linnoff88-dev.github.io/arckhe-skills-craft/) |
| Headmatter | Deck-wide configuration options | [core-headmatter](https://linnoff88-dev.github.io/arckhe-skills-craft/) |
| Frontmatter | Per-slide configuration options | [core-frontmatter](https://linnoff88-dev.github.io/arckhe-skills-craft/) |
| CLI Commands | Dev, build, export, theme commands | [core-cli](https://linnoff88-dev.github.io/arckhe-skills-craft/) |
| Components | Built-in Vue components | [core-components](https://linnoff88-dev.github.io/arckhe-skills-craft/) |
| Layouts | Built-in slide layouts | [core-layouts](https://linnoff88-dev.github.io/arckhe-skills-craft/) |
| Exporting | PDF, PPTX, PNG export options | [core-exporting](https://linnoff88-dev.github.io/arckhe-skills-craft/) |
| Hosting | Build and deploy to various platforms | [core-hosting](https://linnoff88-dev.github.io/arckhe-skills-craft/) |
| Global Context | $nav, $slidev, composables API | [core-global-context](https://linnoff88-dev.github.io/arckhe-skills-craft/) |

## Feature Reference

### Code & Editor

| Feature | Usage | Reference |
|---------|-------|-----------|
| Line highlighting | `` ```ts {2,3} `` | [code-line-highlighting](https://linnoff88-dev.github.io/arckhe-skills-craft/) |
| Click-based highlighting | `` ```ts {1\|2-3\|all} `` | [code-line-highlighting](https://linnoff88-dev.github.io/arckhe-skills-craft/) |
| Line numbers | `lineNumbers: true` or `{lines:true}` | [code-line-numbers](https://linnoff88-dev.github.io/arckhe-skills-craft/) |
| Scrollable code | `{maxHeight:'100px'}` | [code-max-height](https://linnoff88-dev.github.io/arckhe-skills-craft/) |
| Code tabs | `::code-group` (requires `comark: true`) | [code-groups](https://linnoff88-dev.github.io/arckhe-skills-craft/) |
| Monaco editor | `` ```ts {monaco} `` | [editor-monaco](https://linnoff88-dev.github.io/arckhe-skills-craft/) |
| Run code | `` ```ts {monaco-run} `` | [editor-monaco-run](https://linnoff88-dev.github.io/arckhe-skills-craft/) |
| Edit files | `<<< ./file.ts {monaco-write}` | [editor-monaco-write](https://linnoff88-dev.github.io/arckhe-skills-craft/) |
| Code animations | `` ````md magic-move `` | [code-magic-move](https://linnoff88-dev.github.io/arckhe-skills-craft/) |
| TypeScript types | `` ```ts twoslash `` | [code-twoslash](https://linnoff88-dev.github.io/arckhe-skills-craft/) |
| Import code | `<<< @/snippets/file.js` | [code-import-snippet](https://linnoff88-dev.github.io/arckhe-skills-craft/) |

### Diagrams & Math

| Feature | Usage | Reference |
|---------|-------|-----------|
| Mermaid diagrams | `` ```mermaid `` | [diagram-mermaid](https://linnoff88-dev.github.io/arckhe-skills-craft/) |
| PlantUML diagrams | `` ```plantuml `` | [diagram-plantuml](https://linnoff88-dev.github.io/arckhe-skills-craft/) |
| LaTeX math | `$inline$` or `$$block$$` | [diagram-latex](https://linnoff88-dev.github.io/arckhe-skills-craft/) |

### Layout & Styling

| Feature | Usage | Reference |
|---------|-------|-----------|
| Canvas size | `canvasWidth`, `aspectRatio` | [layout-canvas-size](https://linnoff88-dev.github.io/arckhe-skills-craft/) |
| Zoom slide | `zoom: 0.8` | [layout-zoom](https://linnoff88-dev.github.io/arckhe-skills-craft/) |
| Scale elements | `<Transform :scale="0.5">` | [layout-transform](https://linnoff88-dev.github.io/arckhe-skills-craft/) |
| Layout slots | `::right::`, `::default::` | [layout-slots](https://linnoff88-dev.github.io/arckhe-skills-craft/) |
| Scoped CSS | `<style>` in slide | [style-scoped](https://linnoff88-dev.github.io/arckhe-skills-craft/) |
| Global layers | `global-top.vue`, `global-bottom.vue` | [layout-global-layers](https://linnoff88-dev.github.io/arckhe-skills-craft/) |
| Draggable elements | `v-drag`, `<v-drag>` | [layout-draggable](https://linnoff88-dev.github.io/arckhe-skills-craft/) |
| Icons | `<mdi-icon-name />` | [style-icons](https://linnoff88-dev.github.io/arckhe-skills-craft/) |

### Animation & Interaction

| Feature | Usage | Reference |
|---------|-------|-----------|
| Click animations | `v-click`, `<v-clicks>` | [core-animations](https://linnoff88-dev.github.io/arckhe-skills-craft/) |
| Rough markers | `v-mark.underline`, `v-mark.circle` | [animation-rough-marker](https://linnoff88-dev.github.io/arckhe-skills-craft/) |
| Drawing mode | Press `C` or config `drawings:` | [animation-drawing](https://linnoff88-dev.github.io/arckhe-skills-craft/) |
| Direction styles | `forward:delay-300` | [style-direction](https://linnoff88-dev.github.io/arckhe-skills-craft/) |
| Note highlighting | `[click]` in notes | [animation-click-marker](https://linnoff88-dev.github.io/arckhe-skills-craft/) |

### Syntax Extensions

| Feature | Usage | Reference |
|---------|-------|-----------|
| Comark syntax | `comark: true` + `{style="color:red"}` | [syntax-comark](https://linnoff88-dev.github.io/arckhe-skills-craft/) |
| Block frontmatter | `` ```yaml `` instead of `---` | [syntax-block-frontmatter](https://linnoff88-dev.github.io/arckhe-skills-craft/) |
| Import slides | `src: ./other.md` | [syntax-importing-slides](https://linnoff88-dev.github.io/arckhe-skills-craft/) |
| Merge frontmatter | Main entry wins | [syntax-frontmatter-merging](https://linnoff88-dev.github.io/arckhe-skills-craft/) |

### Presenter & Recording

| Feature | Usage | Reference |
|---------|-------|-----------|
| Recording | Press `G` for camera | [presenter-recording](https://linnoff88-dev.github.io/arckhe-skills-craft/) |
| Timer | `duration: 30min`, `timer: countdown` | [presenter-timer](https://linnoff88-dev.github.io/arckhe-skills-craft/) |
| Remote control | `slidev --remote` | [presenter-remote](https://linnoff88-dev.github.io/arckhe-skills-craft/) |
| Ruby text | `notesAutoRuby:` | [presenter-notes-ruby](https://linnoff88-dev.github.io/arckhe-skills-craft/) |

### Export & Build

| Feature | Usage | Reference |
|---------|-------|-----------|
| Export options | `slidev export` | [core-exporting](https://linnoff88-dev.github.io/arckhe-skills-craft/) |
| Build & deploy | `slidev build` | [core-hosting](https://linnoff88-dev.github.io/arckhe-skills-craft/) |
| Build with PDF | `download: true` | [build-pdf](https://linnoff88-dev.github.io/arckhe-skills-craft/) |
| Cache images | Automatic for remote URLs | [build-remote-assets](https://linnoff88-dev.github.io/arckhe-skills-craft/) |
| OG image | `seoMeta.ogImage` or `og-image.png` | [build-og-image](https://linnoff88-dev.github.io/arckhe-skills-craft/) |
| SEO tags | `seoMeta:` | [build-seo-meta](https://linnoff88-dev.github.io/arckhe-skills-craft/) |

**Export prerequisite**: `pnpm add -D playwright-chromium` is required for PDF/PPTX/PNG export. If export fails with a browser error, install this dependency first.

### Editor & Tools

| Feature | Usage | Reference |
|---------|-------|-----------|
| Side editor | Click edit icon | [editor-side](https://linnoff88-dev.github.io/arckhe-skills-craft/) |
| VS Code extension | Install `antfu.slidev` | [editor-vscode](https://linnoff88-dev.github.io/arckhe-skills-craft/) |
| Prettier | `prettier-plugin-slidev` | [editor-prettier](https://linnoff88-dev.github.io/arckhe-skills-craft/) |
| Eject theme | `slidev theme eject` | [tool-eject-theme](https://linnoff88-dev.github.io/arckhe-skills-craft/) |

### Lifecycle & API

| Feature | Usage | Reference |
|---------|-------|-----------|
| Slide hooks | `onSlideEnter()`, `onSlideLeave()` | [api-slide-hooks](https://linnoff88-dev.github.io/arckhe-skills-craft/) |
| Navigation API | `$nav`, `useNav()` | [core-global-context](https://linnoff88-dev.github.io/arckhe-skills-craft/) |

## Common Layouts

| Layout | Purpose |
|--------|---------|
| `cover` | Title/cover slide |
| `center` | Centered content |
| `default` | Standard slide |
| `two-cols` | Two columns (use `::right::`) |
| `two-cols-header` | Header + two columns |
| `image` / `image-left` / `image-right` | Image layouts |
| `iframe` / `iframe-left` / `iframe-right` | Embed URLs |
| `quote` | Quotation |
| `section` | Section divider |
| `fact` / `statement` | Data/statement display |
| `intro` / `end` | Intro/end slides |

## Resources

- Documentation: https://sli.dev
- Theme Gallery: https://sli.dev/resources/theme-gallery
- Showcases: https://sli.dev/resources/showcases
