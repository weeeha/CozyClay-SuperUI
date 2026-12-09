---
version: alpha
name: CozyClay Studio
description: "Dense dark production editor. Zinc surfaces from the Minimal Design System (#09090b page, #18181b card, #27272a raised), #fafafa text, one blue accent (#155dfc) for fills and #00a6f4 for blue text. Controls stay compact (11 px type, 22-28 px tall, 6 px radius) and sit next to the timeline state they change. The camera toolbar still carries the older violet identity as raw values; see Known Gaps."

colors:
  # Normative tokens: the :root custom properties in src/styles.css.
  bg: "#09090b"
  panel: "#18181b"
  card: "#27272a"
  raised: "#27272a"
  surface-bar: "#09090b"
  surface-sunk: "#09090b"
  track: "#3f3f46"
  scroll-thumb: "#3f3f46"
  scroll-thumb-hover: "#52525b"
  line: "#ffffff1a"
  line2: "#ffffff26"
  line-soft: "#ffffff0f"
  hover: "#fafafa1a"
  field: "#ffffff0b"
  fg: "#fafafa"
  fg-strong: "#fafafa"
  muted: "#a1a1aa"
  muted2: "#8d8d96"
  primary: "#155dfc" # spec key agents look for; same value as accent
  on-primary: "#fafafa"
  accent: "#155dfc"
  on-accent: "#fafafa"
  accent-2: "#00598a"
  accent-soft: "#155dfc38"
  focus-ring: "#0084d1"
  cyan: "#00a6f4"
  success: "#05df72"
  warn: "#ffb900"
  danger: "#ff6467"
  # Legacy camera-toolbar values. Raw hex in the stylesheet, recorded in
  # tools/token-baseline.json, not yet mapped onto the tokens above.
  camera-surface: "#2b2731"
  camera-surface-deep: "#201c28"
  camera-text: "#b9adc9"
  camera-active: "#7258a0"
  camera-active-border: "#a78bfa"
  destructive-legacy: "#e5484d"
  destructive-legacy-text: "#ffc9cb"

typography:
  body:
    fontFamily: Inter
    fontSize: 13px
    fontWeight: 450
  control:
    fontFamily: Inter
    fontSize: 11px
    fontWeight: 450
  control-strong:
    fontFamily: Inter
    fontSize: 11px
    fontWeight: 700
  micro:
    fontFamily: Inter
    fontSize: 10px
    fontWeight: 450
  inspector-status:
    fontFamily: Inter
    fontSize: 11px
    fontWeight: 450
    lineHeight: 1.45
  mono:
    fontFamily: ui-monospace
    fontSize: 11px
    fontWeight: 400

rounded:
  micro: 4px
  control: 6px
  card: 8px
  popup: 16px
  pill: 99px

spacing:
  unit: 4px
  gap: 8px
  control-height: 28px
  metric-height: 27px

components:
  camera-tool:
    backgroundColor: "{colors.camera-surface}"
    textColor: "{colors.camera-text}"
    typography: "{typography.control-strong}"
    rounded: "{rounded.control}"
    height: 28px
    padding: 0 7px
  camera-tool-active:
    backgroundColor: "{colors.camera-active}"
    textColor: "{colors.fg-strong}"
  camera-tool-danger:
    backgroundColor: "{colors.camera-surface}"
    textColor: "{colors.destructive-legacy-text}"
  camera-tool-danger-hover:
    textColor: "{colors.fg-strong}"
  camera-metric:
    rounded: "{rounded.control}"
    width: 50px
    height: 27px
    padding: 0 5px
  motion-readiness:
    textColor: "{colors.muted}"
    typography: "{typography.inspector-status}"
---

# CozyClay Studio Design Contract

## Overview

CozyClay is a dense production tool, not a dashboard. Controls stay compact,
technical, and close to the timeline state they change.

The tokens in the front matter are normative and mirror the `:root` custom
properties in `src/styles.css`. `npm run check:tokens` and
`npm run audit:contrast` enforce them in the stylesheet; this file is the
contract agents read before they touch the UI.

## Colors

- Page, card and raised surfaces are the zinc ladder: `{colors.bg}` →
  `{colors.panel}` → `{colors.card}`. Borders are white at 10% (`{colors.line}`)
  and 15% for inputs (`{colors.line2}`).
- Text is `{colors.fg}`; secondary text is `{colors.muted}`. `{colors.muted2}`
  is the darkest grey that still holds 4.5:1 on `{colors.card}`.
- `{colors.accent}` is the one fill accent (holds `{colors.on-accent}` at 5:1).
  Blue text uses `{colors.cyan}`, which reads on every surface.
- Status: `{colors.success}`, `{colors.warn}`, `{colors.danger}`. State is never
  colour-only.
- Camera/rail identity: the existing violet family (`{colors.camera-active}`,
  `{colors.camera-active-border}`) on the camera surface
  (`{colors.camera-surface}`, `{colors.camera-surface-deep}`).
- Destructive camera action: the existing product red
  (`{colors.destructive-legacy}`), used only for removal.

## Typography

- Inherit the existing editor font (Inter, with Pretendard and Noto Sans KR for
  the bilingual labels) and the 10–11 px control scale. Body copy is 13 px at
  weight 450.

## Layout

- Use the existing 4 px-based compact spacing and 28 px camera-tool height.
- Gaps inside action rows are 8 px.

## Elevation & Depth

- Cards sit on their border with no shadow. Menus take `--shadow-md`, dialogs
  `--shadow-lg`. Selection is a 1 px `{colors.focus-ring}` ring, not a glow.

## Shapes

- Radius rungs are one step denser than the system's web defaults because the
  controls are 22–28 px tall: 4 px ticks and keys, 6 px controls, 8 px cards,
  16 px popups, pill only for chips.

## Components

- `.tl-camera-tool` (`camera-tool`): compact camera-toolbar action.
- `.tl-camera-tool.active` (`camera-tool-active`): active/engaged action.
- `.tl-camera-tool.danger` (`camera-tool-danger`): destructive camera-toolbar
  action.
- `.tl-camera-metric` (`camera-metric`): read-only measured camera value.
- `.tl-motion-clip`: one cut Full-Body segment.
- `.tl-motion-clip.selected`: segment currently under the playhead.
- `.tl-motion-speed-editor`: fixed header slider + numeric stepper for the
  Full-Body segment under the playhead.
- `.tl-crane-editor`: card-local time/height graph; the whole graph is a
  click target for insertion, points have enlarged pointer targets, and
  vertical drags edit height without moving the Shot block.
- `.motion-readiness` (`motion-readiness`): compact, text-labelled generation
  status beside the existing generation controls. It distinguishes checking,
  ready, not configured, unavailable, and unsupported request routes without
  gating authoring. It inherits `--fg`, `--muted`, `--cyan`, `--panel`,
  `--line2`, `--radius`, the 11 px inspector type scale, and 4/8 px spacing.
  State is never colour-only.
- `.motion-setup`: an explicitly opened region in the existing Settings popover,
  not a modal or another topbar control. Setup documentation opens separately;
  Retry only probes health. Both preserve the scene and prompt blocks.
  The popover scrolls within the viewport, commands wrap, and controls remain
  reachable at 390 px. Status updates use polite announcements, visible keyboard
  focus, and immediate state changes without decorative animation.
- `.camera-tutorial-handoff`: contextual action row inside the existing
  tutorial. It wraps at narrow widths and has visible keyboard focus.

## Do's and Don'ts

### Do

- Keep keyboard focus visible.
- State binary actions in text (`Follow On` / `Follow Off`) and expose
  `aria-pressed`.
- Give every destructive action a red hover/focus cue and an explicit text
  label.
- Use text for pending, error and download-requested states.

### Don't

- No icon-only or right-click-only deletion.
- No modal, second menu or decorative animation where a local, reversible state
  change will do.
- No new dependency, font, layout primitive or motion token without updating
  this file and the `:root` tokens together.
- No `transition: all`, backdrop blur, or new gradients (enforced by
  `check:tokens`).

## Motion and Interaction

- Camera toolbar actions respond immediately.
- Crane editing exposes explicit Add point and Remove point actions beside the
  selected point height and count. Add point fills the largest un-authored
  interval and selects the new mark; Remove point is enabled only for a
  selected interior mark. The scene double-click/Delete gestures remain
  accelerators, never the only discoverable route.
- When a Shot uses Rail + Crane, its lower key strip represents crane progress:
  clicking the strip authors a crane point at that rail position, and the
  matching purple/amber marker stays synchronized with the scene handle.
- Binary camera actions state themselves in text (`Follow On` / `Follow Off`)
  and expose `aria-pressed`; Follow sits directly beside `Draw rail` and uses
  the existing violet Camera Block active state.
- Active drawing state continues to use the existing filled violet state.
- Destructive rail deletion uses a red hover/focus cue and an explicit text
  label; no icon-only or right-click-only deletion.
- Keyboard focus must remain visible.
- The camera tutorial's existing card owns the first-shot handoff: one primary
  Export action and one Continue editing dismissal. It uses existing panel,
  border, text and accent tokens, 8 px gaps and the 11 px control scale. Only
  buttons take pointer input. The existing Export popover owns delivery and
  keyboard focus; no second menu or modal is introduced.
- The hosted tutorial reuses its completion area for the edited-project
  download and local Studio instructions. Continue editing keeps the iframe
  alive. Pending/error/download-requested states use text, not animation.
- Full-Body editing is direct and frame-addressed: `Cut` splits at the
  playhead, while each resulting green segment owns a compact speed selector.
  Speed changes redraw the segment width immediately; there is no decorative
  transition because the new duration is the information.
- Full-Body speed runs from `0.1×` to `4.0×` in `0.1×` steps. The current
  segment is identified by the playhead and receives the brighter green
  selected state. Its slider and numeric stepper stay in the fixed timeline
  header instead of inside the segment, so a one-frame segment remains
  editable. Outer trim handles continue to own only the complete take's
  in/out points.
- Motion tokens: `--fast` 0.1 s, `--med` 0.2 s, `--ease`
  `cubic-bezier(.2, 0, 0, 1)` with no overshoot.

## Research Log

- Existing product surface: preserved the current dark Unity-like editor,
  compact timeline controls, violet camera identity, and bilingual labels.
- Interaction reference: the destructive action uses the existing immediate
  editor-button mechanism; no modal or animation is introduced because rail
  geometry is reversible by drawing it again and the state change is local.
- No new dependency, font, layout primitive, or motion token is required.

## Known Gaps

- The camera toolbar and timeline still use raw violet and legacy red values
  (`camera-*` and `destructive-legacy*` colors above). They predate the move to
  the Minimal Design System tokens and sit in the `check:tokens` ratchet
  baseline. Mapping them onto `{colors.accent}` / `{colors.danger}` is a design
  decision, not a lint fix.
- Alpha borders and washes are written as 8-digit hex here; the stylesheet uses
  `rgba()`. Same values.
- The front matter lists only components with fixed values. Segment, crane and
  setup primitives are described in prose because their geometry is computed
  from timeline state.
- No light theme exists.
