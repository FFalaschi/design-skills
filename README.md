# design-skills

Claude skills for product designers working in Figma. Built and used daily on a real product design system.

## Skills

### figma-annotations

Use Figma annotations as the channel between you and Claude:

- **Review:** Claude checks your screens and files each problem as an annotation, prefixed `Claude:`. You keep a suggestion by deleting the prefix, or reject it by deleting the annotation.
- **Fix:** Claude works through the annotations you approved or wrote, in dependency order, moves each one to **Fixed** and replies with what changed and what to check. You close it when it's right.

It uses eight categories (UI, UX, Copy, Accessibility, Component, Design System, Explore, Fixed), scope tags (`@here`, `@screen`, `@flow`, `@page`, `@file`, `@component`), and read/write scripts that handle the Plugin API's annotation quirks without wiping notes.

```
@flow  Cancel buttons: Ghost → Outline
why: secondary actions look the same across the settings flow
```

## Requirements

- [Claude Code](https://claude.com/claude-code) or Claude with skills
- The [Figma MCP server](https://help.figma.com/hc/en-us/articles/32132100833559) connected, with write access (`use_figma`)

## Install

In Claude Code:

```
/plugin marketplace add FFalaschi/design-skills
/plugin install figma-annotations@design-skills
```

In claude.ai: zip the `plugins/figma-annotations/skills/figma-annotations` folder and upload it under Settings → Capabilities → Skills.

## First run

Open your project and ask Claude to "set up Figma annotations for <Figma file URL>". It will:

1. Create the eight categories in your Figma file (or reuse ones with the same labels).
2. Write `.claude/figma-annotations.md` in your project with the category IDs, the pages to skip, and where your design rules live. See [config-template.md](plugins/figma-annotations/skills/figma-annotations/config-template.md).

Fill in the rules section (design doc, copy guide, component skills) so reviews check against your system, not generic taste. Then:

- "Review the Checkout page and annotate what's wrong"
- "Work through the annotations on the Settings page"

## License

MIT
