---
name: kargul-dashboard-style
description: Design and restyle SaaS dashboards, admin panels, data tables, kanban boards, settings screens, modals and sidebars in the clean, dense, hairline-bordered product-UI style of Marcel Kargul's studio (kargul.studio), as seen in his "315 shots" product design thread. Use this skill whenever the user wants a dashboard, HRMS, CRM, admin or internal-tool UI designed, restyled, or reviewed in Figma, Framer, Webflow or code, or says "Marcel Kargul style", "Kargul dashboard", "restyle after Marcel", "clean modern SaaS dashboard", or asks to make a product UI feel polished, calm and premium, even if they don't name the style.
---

# Kargul Dashboard Style

A working style guide distilled from Marcel Kargul's product design thread (about ten shots reviewed
closely: a kanban issues board, a spreadsheet-style finance model, an app marketplace, a macro editor
modal, an ML run viewer, a community chat, a sound-design workspace, and three mobile apps).

It is a *style*, not a template. Copy the principles, proportions and component behavior. Never copy
his clients' branding, logos, copy or exact layouts.

> Values in `references/tokens.md` were estimated by eye from screenshots. Before shipping, sample
> real colors and sizes from the user's own file or the original shots and update the tokens.

## The style in one paragraph

Calm, dense and quiet. Content sits on a near-white (or near-black) canvas. Structure comes from
**1px hairline borders and spacing, not shadows or heavy fills**. Text is small (13-14px) with a strict
two- or three-tier gray hierarchy. One accent color does the work (blue by default; the finance dark
shots use orange). Status is communicated with small tinted pills and tiny colored dots. Everything
is rounded 8-12px, aligned to an 4px grid, and generously padded *inside* components while staying
compact *between* them. The result looks expensive because nothing shouts.

## Workflow

1. **Establish the screen's job.** What decision or action does this page serve? Name the one primary
   action. (Marcel's shots always have one obvious next click: Add data, Publish, Update, Install.)
2. **Pick the mode.** Light is default for collaboration, HR and community tools; dark suits data
   modeling, dev and analytics tools. Don't mix modes within one screen. Dark mode is a full
   re-token, not an inversion.
3. **Build the shell first**: sidebar, top bar (breadcrumb + tabs + search), content canvas.
   See `references/components.md`.
4. **Fill with the right pattern** for the data: kanban for status flow, grouped table for records
   with many attributes, cards for browse-and-choose, key-value panel for details.
5. **Apply tokens** from `references/tokens.md`. Use variables or styles, never raw hex in components.
6. **Design the states**: hover, selected, drag, empty, loading, overdue/error, disabled.
7. **Run the checklist** in `references/review-checklist.md` before handing off.

## Non-negotiable rules

- **Borders over shadows.** Use a 1px hairline for cards, inputs, tables and dividers. Shadow is
  reserved for things that float: dragged cards, popovers, modals.
- **Two accent jobs only**: primary action/active state, and semantic status (success, warning,
  danger). Never use the primary color for warnings.
- **Small, consistent type**: 13-14px body, 12px meta, 20-24px page title. Weight (400/500/600)
  creates hierarchy, not size jumps. Use mono only for IDs, variables, logs and code.
- **Tint, don't fill, for status.** Pills are a low-opacity tint of the status color with
  matching text and a small leading dot or icon. Solid fills only for the single primary button
  and for "positive completed" buttons like *Installed*.
- **Metadata lives in chips**: priority, assignee, date, team as small bordered or tinted chips with a
  leading 12-14px icon, in a consistent order.
- **Sidebar is quiet.** Muted labels, line icons at one stroke width, a soft filled rounded
  rectangle for the active item, tiny badges (Beta, New, counts) right-aligned.
- **Group, then label.** Section labels (MAIN, CREATE, Workspace) are small, muted, and sit with more
  space above than below.
- **Helper text under fields**, in muted 12px, never placeholder-only labels.
- **One destructive action per surface**, visually separated (left side or icon-only red), never next
  to the primary at equal weight.
- **Accessibility still applies.** Muted gray text must hit 4.5:1 on its background; status pills
  need an icon or text, not color alone; targets are at least 32px desktop and 44px mobile.

## When the user shares a Figma file or screenshots

Look at the file first (screenshot plus design context), list the components and tokens it already
has, and *map* them to this style instead of rebuilding from scratch: keep component names and
variants, change tokens, radii, borders, spacing and type. Propose the mapping in a short table
before making edits, and work on a duplicate page so the original stays intact.

## Output

For restyles: a before/after list of token and component changes, then the changes. For new screens:
the shell, the patterns used and why, and the states covered. Always say which values were
estimated and need sampling.

## References

| File | Read when |
|---|---|
| `references/tokens.md` | Setting up color, type, spacing, radius, border, shadow, light and dark |
| `references/components.md` | Building or restyling sidebar, top bar, tabs, cards, kanban, tables, chips, modals, forms |
| `references/screens.md` | Choosing a layout pattern; seeing what each observed shot demonstrates |
| `references/review-checklist.md` | Final polish and QA pass |
