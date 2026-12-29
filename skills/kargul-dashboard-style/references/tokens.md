# Tokens (estimated from screenshots; sample and replace)

## Color: light
| Token | Approx value | Use |
|---|---|---|
| bg/canvas | #FFFFFF | Main content area |
| bg/sidebar | #F7F7F8 | Sidebar, subtle panels |
| bg/subtle | #F4F4F5 | Inputs, placeholders, hover, empty image slots |
| border/default | #E7E7EA | Cards, inputs, dividers (1px) |
| border/strong | #D4D4D8 | Hover, focused container |
| text/primary | #111113 | Titles, item names |
| text/secondary | #5F5F68 | Body, nav items |
| text/muted | #8B8B94 | Meta, helper text, section labels (check 4.5:1) |
| accent/primary | #1F6BFF | Primary button, active tab underline, links, selected chip |
| accent/primary-tint | #EAF1FF | Selected row, variable chips |
| success | #16A34A / tint #E8F7EE | Done, Installed, Active |
| warning | #F59E0B / tint #FEF3DC | Pending, Beta |
| danger | #DC2626 / tint #FDECEC | Overdue, delete |
| priority/urgent | orange #F97316 | bar icon + label |
| priority/normal | blue #2563EB | bar icon + label |
| priority/low | green #16A34A | bar icon + label |

## Color: dark (data and dev tools)
| Token | Approx value | Use |
|---|---|---|
| bg/canvas | #0F0F10 | App background |
| bg/surface | #17171A | Sidebar, cards |
| bg/raised | #202024 | Active nav item, inputs |
| border/default | #2A2A2F | Hairlines |
| text/primary | #F2F2F3 | Titles |
| text/muted | #8E8E96 | Meta, section labels |
| accent/primary | #FF9F1A (orange, finance) or #3B82F6 (blue) | Primary button, toggles, tag outlines |
| data/colors | blue #38BDF8, pink #F472B6, green #4ADE80, orange #FB923C | Category dots, variable names |

Accent logic: one accent per product. Don't use both orange and blue as primaries.

## Typography
- Family: a neutral grotesque (Inter, Geist or similar). Optional serif for a single page title in
  analytical/editorial screens (e.g. a run or report title). Mono for IDs, variables, logs.
- Scale (px / line-height): Page title 22-24 / 30 (600) · Section title 16 / 24 (600) ·
  Body 14 / 20 (400-500) · Meta 12 / 16 (400) · Section label 11-12 / 16, muted, either sentence
  case or uppercase with +4% tracking. In dark sound-design style, nav items go up to 16-18px.
- Weights: 400 body, 500 labels and item names, 600 titles. Avoid 700 except big numbers.
- Numbers in tables: tabular figures, right-aligned.

## Spacing and layout
- 4px base grid; common steps 4, 8, 12, 16, 20, 24, 32.
- Component inner padding 12-16; gap between cards 12-16; page padding 24-32.
- Sidebar width 220-260 (collapsible to a 64px icon rail). Top bar height 48-56.
- Row heights: nav item 32-36, table row 40-48, kanban card about 88-100.
- The thread's core lesson: spacing consistency matters more than any other choice. Same padding
  inside every card, same gap between every card.

## Radius, border, shadow
- Radius: chips 6, inputs/buttons 8, cards 10-12, modals 14-16, mobile cards 16-20, avatars full.
- Border: 1px, always. Dashed borders only for drop zones, empty slots and playful mobile cards.
- Shadow: none by default. Floating (modal, popover, dragged card):
  `0 8px 24px rgba(0,0,0,.10), 0 1px 2px rgba(0,0,0,.06)`. Dragged card also rotates 1-2 degrees.

## Icons
- 16px line icons, 1.5px stroke, one family. Colored status icons (circle progress, check) are the
  only filled icons. Icons sit left of labels with an 8px gap.
