# Components

## App shell
- **Sidebar**: workspace switcher at top (rounded-square logo tile + name + up/down chevron or
  collapse button) · primary nav · section label · secondary nav / team tree · footer utilities
  (Help, Import, Invite, user card with avatar, name, email). Active item = soft rounded fill
  (light: subtle gray; dark: raised surface) with primary text, no left accent bar. Right-aligned
  badges: `New` (blue tint), `Beta` (neutral outline), counts (red pill, 99+ cap).
- **Icon rail variant** (community apps): 64px rail of rounded-square workspace tiles with small
  unread dots, then a 220px contextual list beside it.
- **Top bar**: breadcrumb (parent > page icon + page name), star and kebab beside it; tabs under or
  beside it; search on the far right (bordered, 8px radius, muted placeholder); actions as a
  ghost "Share" and a primary button.
- **Tabs**: two styles. Segmented (light gray track, white selected pill) for view switching
  (Overview | Update | Issues; Spreadsheet | Dashboard). Underline (2px primary) for sections
  (Explore | History | Favorite).

## Kanban board
- Columns ~280px wide, no column background, 12px gap. Column header: status icon (colored,
  distinct per status) + name + count + `+` and `...` right-aligned.
- Card: white, 1px border, 10px radius, 12px padding. Title 13-14/500. Meta line muted
  ("Created Aug 9 · 3 Musketeers"). Chip row at bottom: priority chip, assignee chip (avatar or
  initial + name, "+2" overflow), date chip. Overdue shows red text or tint instead of the date
  color, never a separate banner.
- Drag state: the lifted card rotates slightly with a soft shadow; the origin slot shows a
  subtle gray ghost; the target column gets a gap, not a border flash.
- Hidden columns collapse to a right-side list with a count.

## Data table / model view
- Sticky header row: muted 12px column labels. Group rows are collapsible with a colored dot,
  bold group name, and a right-aligned count. Child rows show an icon or `#` prefix, a mono
  variable name (colored), the description, then numeric columns (Current, Previous) right-aligned.
- Row actions appear on hover. Inline "+ New variable" at group end, muted.
- Toolbar above: expand, sigma/formula, primary `+ Add data`, and outlined tag-style filters
  (Trend, Data, Formula) in the accent color.
- Right inspector panel: sections of label + 12px muted description + control. Toggles use the
  accent when on, gray when off; helper text sits under each toggle.

## Cards and browse grids (marketplace)
- Hero banner: one gradient panel with a single illustration and one outlined/solid CTA.
- Item card: colored logo tile, title 14/600, 2-line muted description, rating row (star, 5.0,
  count in muted), price bold with a green "Free Trial" tag, tag chips (Partner, Integration) in
  tinted colors, full-width action: solid green `Installed` or outline `Install App`.
- Filters: chip row (Verified Only (12), SMS Focused (35)) with counts, then selects for Setup,
  Price, Sort, aligned right.

## Detail panels
- Key-value list: label muted on the left, value primary on the right with a leading icon (Type,
  Cluster, GPUs, Repository, Branch, Runner, Created At). 12-16px row spacing, 1px divider on
  the container only, not per row.

## Chips and pills
- Height 24, 8px horizontal padding, 6px radius, 12px/500 text, 12px icon, tint background or
  1px border. Status pills may be fully rounded. Keep chip order consistent across cards.

## Modal
- 14-16px radius, 24px padding, header (title + close icon), optional filter row, labeled fields
  with helper text beneath, editor/toolbars inside a bordered sub-container, inline variable chips
  (accent tint), footer with a ghost Discard on the left, destructive icon-only button, secondary
  icon buttons, and a solid primary `Update` on the right. Dim the page behind with 40-60%
  scrim and blur-free overlay.

## Forms
- Persistent label above (13/500), input 36-40 high, 8px radius, 1px border, muted placeholder,
  helper or error text below in 12px. Selects show current value with a chevron; "detected" or
  "auto" hints appear as muted suffix text.

## Mobile patterns (from the app shots)
- Soft tinted cards with 16-20px radius (blue Tasks with a dashed border, yellow Notes) for
  glanceable modules; pill counters ("2 new"); list rows with 40px avatar, name, preview, time
  and a pink/red unread badge; chat bubbles in neutral gray with replied-to quote blocks;
  waveform player; bottom tab bar with 5 line icons and a clear active state; settings as
  rows with icon, title, muted description.

## Empty and loading
- Empty image/media slots: neutral gray block with a centered muted icon. Empty lists: one line
  of explanation and one primary action, no illustration unless the product is playful.
