# Slide System Specification

## Purpose

This specification defines how to author, compose, build, and request Mikup animated presentations. Read it before creating or changing an episode, scene, presentation, player behavior, or generated slide bundle.

## Terms

- A **scene** is one complete animated slide. It is the smallest unit that may appear in a playlist.
- An **episode** is a named, reusable collection of related scenes.
- A **presentation** is an ordered playlist of complete episodes and/or selected complete scenes, plus player defaults and published metadata.
- The **runtime** is shared code that mounts the SVG shell and runs the player.
- A **launcher** is a generated, standalone HTML presentation that opens directly through `file://`.

## Source And Output

| Location | Responsibility | Edit directly? |
| --- | --- | --- |
| `slides/runtime/drawing.js` | Palette, fonts, seeded randomness, hand-drawn primitives, scene builder, heading and code helpers | Yes |
| `slides/runtime/presentation.js` | `definePresentation()` and the playlist resolver | Yes |
| `slides/runtime/shell.js`, `deck.css` | SVG stage, start screen, toolbar markup, styles | Yes |
| `slides/runtime/player.js` | Scene playback, timing, controls, keyboard and touch input | Yes |
| `slides/episodes/` | Reusable episode scene definitions | Yes |
| `slides/presentations/` | Playlist definitions and catalog registry | Yes |
| `scripts/build-slides.mjs` | Builds standalone HTML bundles and the catalog script | Yes, when adding an episode |
| `slides/<folder>/<id>.html` (e.g. `slides/yt/`, `slides/events/`) | File-launchable generated presentation bundles | No; rebuild |
| `slides/index.js` | Generated catalog script | No; rebuild |
| `slides/index.html` | Static catalog page that loads `index.js` | Yes |

Run `node scripts/build-slides.mjs` after any source change. The generated presentation HTML must work by direct filesystem opening; do not introduce module imports into generated HTML.

## Episode Contract

An episode has a stable id, a human-readable title, and complete scenes:

```js
import { C, head2, rect, arrow } from '../runtime/drawing.js';

export default {
  id: 'resource',
  title: 'The Resource',
  scenes: [
    {
      id: 'resource/anatomy',
      title: 'Anatomy',
      render: b => {
        head2(b, 'Anatomy', 'identity, always separate from the payload', 'a Resource is made of two parts');
        b.p(rect(200, 320, 500, 300), C.yel, 3);
      },
    },
  ],
};
```

- Scene ids must be stable, globally descriptive, and use the `episode-id/scene-id` form.
- Do not renumber scenes or derive their ids from presentation order. The player derives the deterministic drawing seed from the scene id (FNV-1a hash), so renaming an id changes how the scene is drawn.
- Scene order is the order of the `scenes` array. Render functions may be declared elsewhere, for example in a `const scenes = [...]` array or with parallel `sceneIds`/`titles` arrays, as long as each scene object has its own `id`, `title`, and `render`.
- A scene must render a complete visual/narrative unit. Do not make playlist entries that select a fragment of a scene.
- `title` is shown in the toolbar scene dots and their accessible labels.
- Use the shared primitives from `slides/runtime/drawing.js` (see [Drawing API](#drawing-api)). Add a primitive there only when it is reusable across episodes; keep episode-specific helpers inside the episode file.
- Design in the fixed `1600 x 900` SVG coordinate system.

`manifest.js` is an episode that presentations may include as an optional opening and/or closing item; the player has no reserved manifest scene index. See [Builder Constraints](#builder-constraints) for how the builder treats it differently.

## Drawing API

A scene's `render(b)` receives a scene builder. The render function only **records** operations; the player then plays them in order. The player calls `render` after it has reseeded the random generator and mounted the drawing layer, so text measurement and seeded randomness are available inside `render`.

### Scene builder

All builder methods return `b` and can be chained.

| Method | Effect |
| --- | --- |
| `b.p(d, color = C.chalk, width = 3, { blink })` | Draws one SVG path, or each path in an array, as a stroke. `blink: true` makes the stroke pulse three times once drawn (suppressed under `prefers-reduced-motion`). |
| `b.t(x, y, text, options)` | Writes text with the baseline at `y`. |
| `b.w(ms)` | Pauses for `ms` virtual milliseconds. Skipped when the draw mode is `none`. |

Text options:

| Option | Default | Meaning |
| --- | --- | --- |
| `size` | `40` | Font size in SVG units. |
| `c` | `C.chalk` | Fill color. |
| `f` | `'h'` | Font key: `'h'` handwritten headings (Caveat), `'l'` legible body text (Patrick Hand), `'m'` monospace. |
| `wt` | `500` | Font weight. Caveat is loaded with weights 500, 600, and 700. |
| `a` | `'start'` | `text-anchor`: `'start'`, `'middle'`, or `'end'`. |
| `u` | none | Color of a hand-drawn underline drawn after the text. |

### Palette and fonts

`C` holds the palette: `chalk` (default foreground), `dim` (secondary text and muted icons), `yel` (titles, key terms), `cy`, `red`, `grn`, `org` (accents). `FONT` maps the font keys `h`, `l`, and `m` to font-family stacks. The board background is black.

### Primitives

Primitives return an SVG path string or an array of path strings; pass the result to `b.p`. Every primitive consumes seeded randomness for its hand-drawn wobble.

- Lines and shapes: `line(x1,y1,x2,y2,bow)`, `poly(points, closed, bow)`, `rect(x,y,w,h,bow)`, `ell(cx,cy,rx,ry[,a0,sweep,wob])` (also arcs), `arrow(x1,y1,x2,y2,bow,headSize)`, `check(x,y,s)`, `star4(cx,cy,r)`, `wave(x,y,w,amplitude)`, `scribble(x,y,w,h,n)`.
- Dashed outlines for optional elements: `dashPts(points, dash, gap)`, `dashRect(x,y,w,h)`, `dashEll(cx,cy,rx,ry)`.
- Icons: `cyl` (database), `doc`, `folder`, `monitor`, `phone`, `gear`, `person`, `bubble`, `lock`, `globe`, `cube`, `cloud`, `bolt`, `picture`. Positional icons take `(x, y, w, h)`; centered ones take `(cx, cy, r)` or a scale factor `s`, as declared in `drawing.js`.

### Helpers

- `head2(b, kicker, title, subtitle, underline)` draws the standard scene heading: a dim kicker at `(110, 110)`, the title at `(110, 174)` size 58, an optional subtitle at `(110, 230)`, and an underline in `C.yel` when `underline` is truthy, then pauses 250 ms. Keep scene content below `y ≈ 280` when using it.
- `head(b, n, title, subtitle, underline)` is the older variant with the fixed kicker "It means…"; prefer `head2` for new scenes.
- `code(b, x, y, tokens, size)` writes one line of colored code from `[text, color]` tokens using the `'l'` font. Leading spaces in a token advance the cursor. It returns the x after the last token.
- `meas(text, size, fontKey, weight)` returns the rendered text width; use it to place elements after text.
- `rnd()` and `j(amplitude)` are seeded random helpers. Never use `Math.random()` in scenes, or redraws stop being deterministic.

### Timing model

Operations play strictly in sequence, with a 60 ms gap between them and a 350 ms lead-in per scene. A stroke takes between 160 and 1600 virtual ms depending on its length, and text between 300 and 2600 virtual ms depending on its width. Virtual time runs at the player speed, so `speed: 5` plays five times faster. Use `b.w(ms)` to pace the narration between groups of elements. In automatic mode a finished scene holds for `2600 / speed` ms plus `holdSeconds`, then fades out over `700 / speed` ms.

## Presentation Contract

Presentations use `definePresentation()` and own their metadata, playlist, and player defaults:

```js
import { definePresentation } from '../runtime/presentation.js';
import manifest from '../episodes/manifest.js';
import microApp from '../episodes/micro-app.js';
import resource from '../episodes/resource.js';

export default definePresentation({
  name: 'product-overview',
  id: 'overview',
  folder: 'events',
  title: 'Mikup - Product Overview',
  subtitle: 'A concise overview of Mikup.',
  publishedAt: '2026-10-23',
  ariaLabel: 'Animated Mikup product overview',
  playlist: [
    { episode: manifest, role: 'opening', optional: true },
    { episode: microApp },
    { episode: resource, scenes: ['anatomy', 'metadata'] },
    { episode: manifest, role: 'closing', optional: true },
  ],
  player: { speed: 5, drawMode: 'simple', holdSeconds: 1, manual: true },
});
```

- `name` matches the presentation source filename without `.js`.
- `id` determines the generated filename, and `folder` its publication directory: the build writes `slides/<folder>/<id>.html`.
- `title` is the single source of truth for the presentation name. `subtitle` is the supporting description shown in both the catalog and the start screen.
- `publishedAt` is an ISO `YYYY-MM-DD` date. The catalog and start screen display it, and the catalog orders presentations newest first.
- `ariaLabel` labels the SVG board for assistive technology.
- The build derives all publication metadata and the catalog href from the presentation configuration; do not duplicate them in the registry.

Playlist rules:

- `{ episode }` includes every scene in that episode in episode order.
- `{ episode, scenes: [...] }` includes only the named complete scenes, in the exact order listed by the presentation.
- Scene selection accepts a scene id suffix such as `anatomy` or a full id such as `resource/anatomy`. An id that matches no scene is silently dropped, so check the resolved scene count after building.
- `role: 'opening'` and `role: 'closing'` together with `optional: true` make an item controllable by the player's opening/closing toggles. A role without `optional: true` has no effect; the item always plays. Roles do not move items: playback order is always playlist order.
- The player renders a role toggle only when the resolved presentation contains an optional item for that role.
- When an optional role is absent from a presentation, its player state is `false`. For a present optional role, `player.opening` or `player.closing` can explicitly set the initial state; both otherwise default to `true`.
- The same episode may be included multiple times, either complete or as different selections.
- A user may refer to a scene by its visible position, for example "scene 3 of Resource." Resolve that request against the current episode order, confirm the resolved title when ambiguity is possible, then write the stable scene id into the playlist.

Player options and their runtime defaults:

| Option | Default | Meaning |
| --- | --- | --- |
| `speed` | `5` | Initial speed; the toolbar cycles 0.75, 1, 1.5, 2, 2.5, 3, 4, 5. |
| `drawMode` | `'simple'` | `simple` (animated strokes), `pencil` (animated strokes with a visible pencil), or `none` (instant). |
| `holdSeconds` | `1` | Extra hold after a scene in automatic mode, 0–60. |
| `manual` | `true` | When `true`, each finished scene waits for Enter, `next`, or a swipe; `false` advances automatically after the hold. |
| `opening`, `closing` | `true` | Initial state of the optional role toggles. |

The runtime defaults equal the standard player configuration `{ speed: 5, drawMode: 'simple', holdSeconds: 1, manual: true }`. Still write it explicitly in every new presentation unless the requester asks otherwise, so each presentation documents its own playback.

## Builder Constraints

`scripts/build-slides.mjs` is dependency free: it concatenates source text and rewrites it with string and regular-expression replacements instead of a JavaScript parser. Source must respect these rules, or the build fails or produces a broken bundle:

- **Episode names are fixed.** The builder reads every episode file explicitly and binds it to a fixed constant: `microApp`, `resource`, `objects`, and `manifest`. Imports are stripped, so a presentation must import each episode under exactly that name. A new episode needs a new `read(...)` entry and a new `episode(source, 'name')` line in the runtime sequence, and presentations must import it under that name. Every bundle contains every listed episode, used or not.
- **Single-line imports.** Each `import` statement must fit on one line ending with `;`.
- **One `default ` occurrence.** The builder replaces the first `default ` in each episode and presentation file. Do not write `default ` (with a trailing space) in comments or strings before `export default`.
- **Episode scope.** Regular episodes are wrapped in their own function scope, so their top-level helpers stay private. `manifest.js` is not wrapped: its top-level declarations become globals of the bundle and must not collide with runtime names. Keep `manifest.js` to its single default export.
- **Metadata literals.** `id`, `folder`, `title`, `subtitle`, and `publishedAt` are read with regular expressions. Each must be on its own line, indented by exactly two spaces, written as a single-quoted string with no escaped quotes, and followed by a comma. Apostrophes are therefore not allowed in a title or subtitle; use a typographic apostrophe (`’`) instead. Titles and subtitles are inserted into HTML without escaping, so do not use `<` or `&`.

## Publishing A Presentation

To add a new published presentation:

1. Create `slides/presentations/<name>.js` using the presentation contract.
2. Add `{ name: '<name>' }` to `slides/presentations/registry.js`.
3. If it imports a new episode, register that episode in the builder as described in [Builder Constraints](#builder-constraints).
4. Run `node scripts/build-slides.mjs`.
5. Open `slides/index.html` and the generated `slides/<folder>/<id>.html` directly from the filesystem.

## Creating Or Extending Episodes

For a new episode, obtain or define:

- Episode id and title.
- Audience and the one-sentence outcome of the episode.
- Ordered scene titles and the narrative progression between them.
- Required technical terms, code snippets, assets, and any factual constraints.
- Whether it should be included in an existing presentation, a new presentation, or both.

For a new scene in an existing episode, obtain or define:

- Target episode and insertion point. A position alone is acceptable if the existing episode has an unambiguous order.
- Scene title and the single message it must communicate.
- Required visual elements, labels, code, data, and transitions from the preceding/following scenes.
- Whether the scene is reusable outside the current presentation.

When adding a scene, add the render function and its stable id to the episode. Update any presentation that should include it: complete-episode entries gain it automatically, while explicit scene selections must be updated deliberately.

Scene layout conventions used by the existing episodes:

- Start content at `x = 110`, the heading's left margin, and keep it inside about `110–1490` horizontally and `280–860` vertically below a `head2` heading.
- Center title and closing scenes on `x = 800` with `a: 'middle'`.
- Use `f: 'l'` for sentences and code, and the default `'h'` font for titles and short labels.
- Use `C.dim` for secondary text and background icons, and one or two accent colors per scene.

## Prompt Handling And Clarification

Accept requests in plain language, such as:

- "Create a presentation named `sales-overview` with this subtitle. Include the full Micro App episode and scenes 2, 4, and 5 from Resource."
- "Create an episode about permissions with these scene titles and this narrative."
- "Add a slide after Metadata in Resource explaining ownership."

Ask one concise clarification batch before editing when any of these is missing or ambiguous:

- The target episode or presentation cannot be identified.
- A requested scene position maps to multiple plausible scenes or the episode order is not known.
- A new presentation lacks a name, id, folder, title, subtitle, or requested episode/scene sequence.
- A new episode or scene lacks its intended message, title, or placement.
- Content requires factual, visual, asset, or branding decisions that the request does not supply.

Do not ask for information already available in the repository. If a safe default is explicit here, use it: the standard player configuration `{ speed: 5, drawMode: 'simple', holdSeconds: 1, manual: true }`, and optional manifest opening/closing only when the requester asks for them.

When a prompt creates or changes an episode, scene, presentation, runtime, or catalog entry, run `node scripts/build-slides.mjs` before reporting completion. This keeps the file-launchable HTML presentations and catalog script synchronized with their source modules.

## Player Controls

The verification steps below exercise these controls.

| Input | Action |
| --- | --- |
| `▶` on the start screen | Start the presentation |
| Space | Pause or resume; restart when finished |
| `→` / `←` | Next / previous scene |
| Enter | Advance a scene waiting in manual mode, otherwise go to the next scene |
| `Home`, `R` | Restart from the first scene and reset the timer |
| `End` | Jump to the last scene |
| `D` | Cycle draw mode `simple → pencil → none` |
| `P` | Toggle pencil mode |
| `M` | Toggle manual mode |
| `T` | Toggle the elapsed timer |
| `F` | Toggle fullscreen |
| Horizontal swipe (≥ 60 px) | Next / previous scene on touch devices |
| Pointer near the bottom edge | Show the toolbar: restart, previous, play, next, scene dots, draw mode, optional opening/closing, manual, hold seconds, timer, speed, fullscreen |

## Verification

After a source change:

1. Run `node scripts/build-slides.mjs`.
2. Confirm modified generated HTML has no module syntax and opens via `file://`.
3. Confirm the scene count shown by the player matches the intended playlist, which catches dropped scene ids.
4. Manually check the start screen, scene sequence, optional opening/closing scenes, draw modes, timer, keyboard and touch controls, and a narrow viewport.
5. Confirm the catalog links to each new generated presentation.
