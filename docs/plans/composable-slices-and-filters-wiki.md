# Document Composable Slices and Filters

Status: Implemented
Owner: Shared
Last updated: 2026-09-24

Implementation completed on 2026-09-24. `Keyboard-Shortcuts.md` now documents
the six Ctrl overlay toggles and removes retired slicing keys.
`Graphic-User-Interface.md` documents the View controls, grid-filter scope,
and independent export-plane selection.

## Goal

Bring the wiki in line with Magnoom's composable visualization controls:
three independently visible one-layer slices and three independently visible
spin filters. Replace documentation for the removed exclusive slicing mode,
multi-layer slice controls, and their obsolete shortcuts.

## Repository Findings

- This is a compact GitHub-wiki repository: published pages live at the
  repository root and are linked from `_Sidebar.md` and `Home.md`.
- `Keyboard-Shortcuts.md` is the only page that documents the removed `/`,
  `?`, `.`, `,`, `<`, and `>` slice controls.
- `Graphic-User-Interface.md` names the View menu but does not describe its
  slice/filter controls.
- No navigation changes or new figure are needed for this documentation-only
  update.

## Scope

### Keyboard shortcuts

Update `Keyboard-Shortcuts.md` to:

1. Remove the obsolete exclusive slicing-mode and multi-layer shortcuts:
   `/`, `?`, `.`, `,`, `<`, and `>`.
2. Add `Ctrl+1`, `Ctrl+2`, and `Ctrl+3` for showing or hiding the a-normal,
   b-normal, and c-normal slices respectively.
3. Add `Ctrl+4`, `Ctrl+5`, and `Ctrl+6` for showing or hiding spin filters
   1, 2, and 3 respectively.
4. State that the controls are independent and can be combined; an
   intersection is rendered once rather than as duplicate geometry.

### View UI

Extend `Graphic-User-Interface.md` with a concise description of the View
menu's `Slices` and `Filters` groups:

- Each slice has a visibility control and a one-based integer layer control.
- Multiple slice planes and enabled filters render simultaneously.
- The c-normal slice is visible on startup; filters are initially hidden.
- Grid filter bounds constrain filter-derived selections only, not explicit
  slice planes.

### Export clarification

Document near the existing save/export controls that sliced CSV and PNG
exports use the independently chosen export plane and its layer. The selected
export plane is not inferred from currently visible overlays.

## Writing Rules

- Use the wiki's existing concise Markdown style and terminology: a, b, and c
  lattice axes; View menu; spin filter.
- Spell `Grid filter` consistently. Do not retain the former `Greed filter`
  name except when explaining a historical change, which is unnecessary here.
- Do not claim that all selected spins are rendered on arbitrarily large
  domains: rendering remains bounded and may omit geometry once its configured
  render capacity is reached.
- Do not add screenshots unless an existing figure demonstrably becomes
  misleading; the current GUI image is general and remains usable.

## Validation

1. Check that no obsolete slice shortcut or `Greed filter` wording remains in
   published wiki pages.
2. Verify the shortcut table includes all six Ctrl combinations with their
   correct targets.
3. Confirm the revised GUI page distinguishes overlay visibility from export
   selection.
4. Review the final diff and `git status` in `../magnoomwiki`; do not commit
   unless requested.

## Risks

- The legacy GUI screenshot may not show the new groups. Text should describe
  them accurately without asserting that the screenshot depicts every control.
- The wiki has no automated documentation test suite, so validation is a
  targeted content review and link check.
