# Figma annotations config

<!-- Copy to .claude/figma-annotations.md at the project root. The figma-annotations skill reads it on every run. Leave a field empty rather than guess. -->

## Owner
- **Designer:** <name> (approves suggestions, closes annotations, publishes the library)

## Files
- **Product screens:** <file name> `<fileKey>`
- **Library:** <file name> `<fileKey>` (empty if the project has no library)

## Categories
Match by ID, never by label.

| Key | Label | Colour | ID |
|---|---|---|---|
| ui | UI | blue | `…` |
| ux | UX | violet | `…` |
| copy | Copy | orange | `…` |
| a11y | Accessibility | pink | `…` |
| component | Component | teal | `…` |
| ds | Design System | red | `…` |
| explore | Explore | yellow | `…` |
| fixed | Fixed | green | `…` |

Categories exist only in the product file unless listed here for the library too.

## Pages
- **Review and fix:** <page name> `<id>`, …
- **Local components page:** <page name> `<id>` (empty if none)
- **Skip (never review or fix):** <page name> `<id>`, …

## Rules to read
- **Design rules:** <path or URL> (sections for accessibility, copy, choosing components, don'ts)
- **Skills:** <component, colour-token and type-style skills, if any>
- **Specs and decisions:** <paths>
- **Copy guide:** <path or section>
- **Accessibility standard:** WCAG 2.1 AA
- **Sample data:** <where realistic names, numbers and places come from>

## Design system update
- **Process:** <path to the update steps, if any>
- **Checks to run after a library change:** <script or command>
- **Local component naming:** <how a screen-only component is named until it joins the library, e.g. "Card — local">
- **Allowed local components (scan skips them):** <regex, e.g. `local asset`>
- **Code sync:** <who to tell, or which skill to use, when a change breaks code>
