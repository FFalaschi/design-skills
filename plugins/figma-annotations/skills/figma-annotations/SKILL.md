---
name: figma-annotations
description: Use when a designer asks to review Figma screens and annotate what's wrong, or to fix, work through or apply the annotations on a Figma page. Also when they ask how to write an annotation for an agent, which category or scope tag to use, or to set up annotation categories in a Figma file.
---

# Figma annotations: review and fix designs with an agent

Figma annotations are how the designer and the agent talk about design fixes. There are two modes, and both use the same eight categories:

- **Review:** the agent checks screens and files what it finds as annotations. The designer keeps, edits or deletes each one.
- **Fix:** the agent works through the annotations the designer has approved or written, and hands each one back for review.

This skill covers how annotations are written, read and handled. What counts as a correct design comes from the project's own rules, listed in its config file. Load `figma-use` before any `use_figma` call, and call Figma's `create_session` for the file first.

## Project config

Every project keeps its settings in **`.claude/figma-annotations.md`** at the project root: file keys, category IDs, pages to skip, the rules to read, the design system update steps, and who approves and publishes.

- **Read it first, every run.** Use its IDs, page list and rules wherever this skill says "the config".
- **No config file?** Run **Setup** below before anything else. Don't guess IDs and don't match categories by label.
- If the config names a person as the owner, use their name where this skill says "the designer".

## Setup (once per Figma file)

1. **Read the file first** with the categories script below: it lists the existing categories and the pages (name and ID).
2. **Ask, in one message, and wait for the answers:** the designer's name; a library file URL (optional); which pages to review and fix, which to skip (archives, docs, test fixtures) and which holds local components; and where the design rules live (a design doc, component or token skills, a copy guide, an accessibility standard). Leave a field empty rather than invent it.
3. **Propose the categories.** If a category with one of the eight labels already exists, reuse its ID. List the ones you would create and wait for a yes: creating categories writes to the file. Mention that Figma's preset categories can't be renamed or deleted through the Plugin API, so a designer who'd rather reuse presets renames them by hand and you re-read the IDs.
4. **Create the missing ones** with `figma.annotations.addAnnotationCategoryAsync({ label, color })`, using the labels and colours from the Categories table, and return the new IDs.
5. **Write `.claude/figma-annotations.md`** from `config-template.md` next to this skill, filled with what you found. Show it to the designer, then carry on with what they first asked for.

## Fixed facts (Figma Plugin API)

- **Match categories by ID**, never by label. Labels get renamed by hand; IDs don't change.
- In `use_figma`, annotation categories are plain objects: `setLabel`, `setColor` and `remove` don't exist. `figma.annotations.addAnnotationCategoryAsync({label, color})` works.
- `node.annotations` is read-only: copy the array, change the copy, assign it back. Reading gives **both** `label` and `labelMarkdown`, but writing accepts only one ("Only one of label or labelMarkdown should be given"). Rebuild each annotation with `clean()` from the scripts below, never with a plain `{...a}`. Optional fields are `properties` (pinned, e.g. `[{type:'fills'}]`) and `categoryId`.
- **The text can be in either field, and the other one comes back as an empty string, not null.** Notes written as plain text have their text in `label` and `labelMarkdown: ""`. So never read the text with `??`: `a.labelMarkdown ?? a.label` returns `""` for these notes, a `Claude:` suggestion stops looking like one, and a `clean()` that keeps `labelMarkdown` whenever it isn't null writes `""` back and **wipes the note**. Read with `textOf()` and rebuild with `clean()`; both check for a non-empty string.
- Write label text as plain characters, never HTML-escaped. An escaped apostrophe shows on the canvas as `&amp;#39;`.
- Switch pages at most once per `use_figma` call. For several pages, make one call per page, in parallel.
- Annotations without a category are notes for people (handoff, questions for developers). Read them for context, but never act on them, move them or edit them.

## Categories

| Colour | Category | The agent… | Checks after the fix |
|---|---|---|---|
| blue | **UI** | Changes the visuals: spacing, colour, type, radius, alignment. It uses tokens and text styles only, never raw values. | Every touched node bound to a variable or style; checked in every mode the file uses (e.g. Light and Dark) |
| violet | **UX** | Changes flow, hierarchy, states or behaviour. It adds a missing state (empty, error, loading) or screen. | The specs and decisions in the config |
| orange | **Copy** | Rewrites text. Words in quotes are used exactly; otherwise it writes the copy from the config's copy guide. Placeholder data (lorem ipsum, fake numbers) is Copy too: it is replaced with realistic data from the config's sample data. | Text fits, nothing truncated |
| pink | **Accessibility** | Fixes contrast, target size, focus order, labels and meaning carried by colour alone. | WCAG 2.1 AA, or the config's standard |
| teal | **Component** | Works on **instances** only. It swaps to a library component, sets a variant or property, or replaces a local copy or detached frame with the library one. | Instance is remote (library), overrides kept |
| red | **Design System** | Changes the **library component itself**: a new variant, property or token. | The full Update step (see below) |
| yellow | **Explore** | Leaves the original alone. It duplicates the frame beside it and builds 2–3 options, each labelled with its tradeoff. | Original frame untouched |
| green | **Fixed** | Never files a new annotation here. It moves an annotation here once its fix is done. | — |

**Component or Design System?**
- **Teal means the variant exists.** Change the instance on the screen.
- **Red means it doesn't exist,** or the component itself is wrong. Follow the Update step:
  1. Change the component in the library file.
  2. Document it and run the checks the config lists for the library.
  3. **Stop before publishing**: publishing belongs to the designer.
  4. In the reply, list the screens that change once the library is published and the update is accepted in the product file.
  5. Flag anything that breaks code, so the developers hear early.
- **Wrong category:** if a teal note's variant doesn't exist, move it to red with a reply saying why, then handle it as a red note in the same run. Never solve it with a local copy. If a red note's variant already exists, move it to teal and do it.
- **Waiting for a publish:** a note whose fix needs the library published stays in its category. Add the reply `— Claude: waiting for library publish: <what was changed in the library>`. The worklist marks these `waiting: true`; skip them until the designer says the library is published and the update is accepted, then finish them.
- **No library file in the config:** red notes stay open. Report them as waiting for a library.

## Scope tags

The first word of a note is its scope. No tag means `@here`.

| Tag | Reaches |
|---|---|
| `@here` | The annotated layer only |
| `@screen` | The top-level frame it sits in |
| `@flow` | Every frame in the same section (no section: treat it as `@screen` and say so) |
| `@page` | The whole page |
| `@file` | Every page except the ones the config skips |
| `@component` | Every copy of the annotated element, wherever it appears. Change the source, not each screen. |

**How `@component` works.** Find what the annotated layer is, then change it at its source:
- **Library instance:** change the main component in the library. That is a Design System (red) change, so follow its Update step and stop before publishing. If the note is in another category, say so in the reply.
- **Local component:** change its main component (on the local components page, if the config names one). Every instance updates.
- **Plain frame, not a component:** find every copy by structure (the same layer names and nesting) on every page the config doesn't skip. Change each copy and list them all in the reply. Then propose making it a local component, so the next change happens once.
- The designer's `@component` note is the approval for its matches, so it needs no dry run, however many copies there are. In the reply, say how many copies changed and on which screens.

- **Find matches by structure:** the same main component, the same text style or the same text. List anything matched only by eye in the reply before changing it.
- **Over 10 matches (any scope except `@component`): dry run first.** File the list as a new Explore annotation that starts `Claude:` on the same node as the original note, and wait for the designer.
- **Rule of two:** when the same visual fix lands in two or more places, say so and propose a Design System change instead. A library change reaches every screen when it is published.

## Writing a note (the designer's side, and the agent's in Review)

- One change per note. If a note mixes two kinds of change, the agent splits it into two annotations and says so.
- Write an instruction: what to do. Add `why:` on a second line when the reason helps.
- Use `from → to` for replacements: `Ghost → Outline`, `"Remove" → "Delete file"`.
- Pin the property the note is about (fills, text style, padding, main component).

```
@flow  Cancel buttons: Ghost → Outline
why: secondary actions look the same across the settings flow
```

## Review mode

Use when the designer asks to review, check, audit or critique screens.

1. **Scope.** Confirm the pages or frames to review. Default to the frames the designer named; never a page the config skips.
2. **Read the rules** the config lists: components, colour and type, accessibility, copy, the don'ts. For flows, also read the related specs and decisions. If the config lists no rules, review against what the file itself shows (its variables, styles and library components, consistency between screens) and WCAG 2.1 AA, and say in the report that there were no project rules.
3. **Scan** each page with the scan script below. It finds raw colours, text without a style, local and detached components, and placeholder text. Then screenshot the frames and look for what a script can't see: hierarchy, consistency between screens, missing states, copy.
4. **File one annotation per finding** on the most specific node, with the right category, a scope tag and a pinned property. Every label starts with `Claude: ` so the designer can tell suggestions from their own instructions. Group repeats into one note with a wider scope instead of filing the same thing ten times. Keep it to about 20 per page, most important first. Never edit the designer's annotations or the uncategorised ones.
5. **Report in chat:** count per category, the three most important findings, and anything you weren't sure how to categorise.

**How the designer approves:** they delete the `Claude: ` prefix (editing the note if they want) to turn a suggestion into an instruction, or delete the annotation to reject it. Fix mode skips anything that still starts with `Claude:`.

## Fix mode

Use when the designer asks to fix, apply or work through the annotations.

1. **Read the rules** the config lists, as in Review mode: UX and Copy fixes depend on them.
2. **Build the worklist** with the worklist script (one call per page, in parallel). It skips uncategorised notes, Fixed and anything still starting `Claude:`. Before a large run, show the designer the list (count per category, any notes to split).
3. **Work in dependency order:** Design System, Component, UI, Accessibility, Copy, UX, then Explore (options only). If a red note is waiting on a publish, finish what you can and mark the notes that depend on it as waiting.
4. **After each fix:** run the check from the Categories table and any check the config lists, then hand the note back with the reply script. It moves the note to Fixed and adds `— Claude: <what changed, on how many nodes, where, what to check>`.
5. **Report in chat:** done, waiting (and why), and moved categories.
6. The designer deletes the annotation when the fix is right. If it isn't, they put it back in its category with a comment, and the next run picks it up again.

## Scripts

Fill `CAT` from the config's category IDs. Every script that reads or rewrites annotations uses `textOf()` and `clean()`. Copy them as they are: they check for a non-empty string, not for null (see Fixed facts).

```js
const CAT = { ui: '…', ux: '…', copy: '…', a11y: '…', component: '…', ds: '…', explore: '…', fixed: '…' }; // from the config
const textOf = a => a.labelMarkdown || a.label || '';
const clean = a => ({ ...(a.labelMarkdown ? { labelMarkdown: a.labelMarkdown } : { label: a.label ?? '' }), ...(a.properties?.length ? { properties: a.properties.map(p => ({ type: p.type })) } : {}), ...(a.categoryId ? { categoryId: a.categoryId } : {}) });
```

**Categories and pages** (read-only; Setup, or to check the config):
```js
const cats = await figma.annotations.getAnnotationCategoriesAsync();
return { categories: cats.map(c => ({ id: c.id, label: c.label, color: c.color })), pages: figma.root.children.map(p => ({ id: p.id, name: p.name })) };
```

**Worklist** (read-only; set `PAGE_ID` and `CAT`):
```js
const PAGE_ID = '…';
const CAT = { /* from the config */ };
const ORDER = { [CAT.ds]: 1, [CAT.component]: 2, [CAT.ui]: 3, [CAT.a11y]: 4, [CAT.copy]: 5, [CAT.ux]: 6, [CAT.explore]: 7 }; // work order; Fixed is left out
const textOf = a => a.labelMarkdown || a.label || '';
const page = await figma.getNodeByIdAsync(PAGE_ID); await figma.setCurrentPageAsync(page);
const items = [];
for (const node of page.findAll(n => 'annotations' in n && n.annotations.length)) {
  let frame = node; while (frame.parent && frame.parent.type !== 'PAGE' && frame.parent.type !== 'SECTION') frame = frame.parent;
  node.annotations.forEach((a, i) => {
    const text = textOf(a);
    if (!(a.categoryId in ORDER) || text.startsWith('Claude:')) return;
    const scope = (text.match(/^@(here|screen|flow|page|file|component)\b/) || [, 'here'])[1];
    const waiting = text.includes('— Claude: waiting for library publish');
    items.push({ order: ORDER[a.categoryId], categoryId: a.categoryId, nodeId: node.id, node: node.name, frame: frame.name, index: i, scope, waiting, text, pinned: (a.properties || []).map(p => p.type) });
  });
}
return items.sort((a, b) => a.order - b.order);
```

**Reply and move to Fixed** (set `NODE_ID`, `INDEX`, `REPLY`, and `TO` to the Fixed ID; to re-file a wrong category instead, set `TO` to that category's ID):
```js
const NODE_ID = '…', INDEX = 0, REPLY = 'Changed 4 Cancel buttons on Checkout 1–3 to Outline; check Dark', TO = '…';
const clean = a => ({ ...(a.labelMarkdown ? { labelMarkdown: a.labelMarkdown } : { label: a.label ?? '' }), ...(a.properties?.length ? { properties: a.properties.map(p => ({ type: p.type })) } : {}), ...(a.categoryId ? { categoryId: a.categoryId } : {}) });
const node = await figma.getNodeByIdAsync(NODE_ID);
const list = node.annotations.map(clean);
const a = list[INDEX], key = 'labelMarkdown' in a ? 'labelMarkdown' : 'label';
if (!a[key]) throw new Error('Annotation text read as empty; stop and check the note before writing');
a[key] = `${a[key]}\n\n— Claude: ${REPLY}`; a.categoryId = TO;
node.annotations = list;
return { mutatedNodeIds: [node.id], annotation: node.annotations[INDEX] };
```

**File a finding** (Review mode, or a dry-run list in Fix mode; set `NODE_ID` and the new annotation):
```js
const NODE_ID = '…';
const clean = a => ({ ...(a.labelMarkdown ? { labelMarkdown: a.labelMarkdown } : { label: a.label ?? '' }), ...(a.properties?.length ? { properties: a.properties.map(p => ({ type: p.type })) } : {}), ...(a.categoryId ? { categoryId: a.categoryId } : {}) });
const node = await figma.getNodeByIdAsync(NODE_ID);
const before = node.annotations.filter(a => a.labelMarkdown || a.label).length;
const kept = node.annotations.map(clean);
if (kept.filter(a => a.labelMarkdown || a.label).length !== before) throw new Error('clean() would empty an existing note; stop');
node.annotations = [...kept, { labelMarkdown: 'Claude: @screen Card padding: 12 → 16 (spacing token)\nwhy: the other cards on this screen use 16', categoryId: '…' /* CAT.ui */, properties: [{ type: 'padding' }] }];
return { mutatedNodeIds: [node.id] };
```

**Scan a page for rule breaks** (read-only; set `PAGE_ID`; review the results, they aren't all findings):
```js
const PAGE_ID = '…';
const LOCAL_OK = null; // regex for local components the project allows on purpose, from the config, e.g. /local asset/
const page = await figma.getNodeByIdAsync(PAGE_ID); await figma.setCurrentPageAsync(page);
const out = { rawFill: [], noTextStyle: [], local: [], detached: [], placeholder: [] };
const push = (k, n) => out[k].push({ id: n.id, name: n.name });
const walk = async n => {
  if (n.type === 'INSTANCE') { // don't descend: instance internals belong to the component
    const main = await n.getMainComponentAsync();
    if (main && !main.remote && !(LOCAL_OK && LOCAL_OK.test(main.name))) push('local', n);
    return;
  }
  if (n.detachedInfo) push('detached', n);
  if ('fills' in n && Array.isArray(n.fills) && n.fills.some(f => f.type === 'SOLID' && f.visible !== false && !f.boundVariables?.color) && !n.fillStyleId) push('rawFill', n);
  if (n.type === 'TEXT') {
    if (!n.textStyleId) push('noTextStyle', n);
    if (/lorem|ipsum|placeholder|xxx|tbd/i.test(n.characters)) push('placeholder', n);
  }
  if ('children' in n) for (const c of n.children) await walk(c);
};
for (const c of page.children) await walk(c);
return Object.fromEntries(Object.entries(out).map(([k, v]) => [k, { count: v.length, sample: v.slice(0, 15) }]));
```
The scan doesn't look inside instances, because those are the component's own layers. Overrides on instances are still worth checking in the screenshots. Treat what it finds as leads to check, not findings. In a file with no library, `local` lists every instance; skip that list.

## Don'ts

- Don't act on, move or edit uncategorised annotations or the designer's notes, except for the reply and the category move in Fix mode.
- Don't publish the library, and don't accept library updates in the product file. Both belong to the designer.
- Don't solve a Component note with a local or detached copy.
- Don't change more than 10 matches for one note without a dry run, unless it is the designer's `@component` note.
- Don't touch the pages the config skips.
- Don't delete annotations. The designer closes them.
- Don't read annotation text with `??` or rebuild annotations with a null check on `labelMarkdown`; use `textOf()` and `clean()`.
- Don't guess category IDs or match them by label. No config means Setup first.
