# Kargul Dashboard Style: a dashboard UI skill for Claude

A Claude skill for designing, restyling and reviewing SaaS dashboards, admin panels, data tables,
kanban boards, settings screens, modals and sidebars. The style is calm, dense and quiet: 1px
hairline borders instead of shadows, small consistent type, one accent color, and tinted status pills.

Put together by [Legit Design Studio](https://x.com/m_arhamasif) from studying product design shots
shared publicly by Marcel Kargul ([kargul.studio](https://kargul.studio)).

## Example prompts

```
Restyle this HRMS dashboard in the Kargul dashboard style. [Figma link or screenshot]
Design a CRM pipeline board with a sidebar, filters and card drag states.
Review this admin panel against the Kargul checklist and list what to fix.
```

## Install

### Claude Code

```
/plugin marketplace add mohdarhamasif/kargul-dashboard-style
/plugin install kargul-dashboard-style@kargul-dashboard-style
```

Or copy it in as a personal skill:

```bash
git clone https://github.com/mohdarhamasif/kargul-dashboard-style.git
mkdir -p ~/.claude/skills
cp -r kargul-dashboard-style/skills/kargul-dashboard-style ~/.claude/skills/
```

### Claude app

Zip the `skills/kargul-dashboard-style` folder and upload it as a custom skill. Anthropic's guide:
[Using skills in Claude](https://support.claude.com/en/articles/12512180-using-skills-in-claude).

## What's inside

| File | Covers |
|---|---|
| `SKILL.md` | The style in one paragraph, workflow, non-negotiable rules |
| `references/tokens.md` | Color (light and dark), type, spacing, radius, borders, shadow |
| `references/components.md` | Sidebar, top bar, kanban, tables, cards, chips, modals, forms, mobile |
| `references/screens.md` | Layout patterns and what each one teaches |
| `references/review-checklist.md` | Final polish and QA pass |

Token values were estimated by eye from screenshots. Sample real values before you ship.

## Credit

This is an independent project. It is **not affiliated with or endorsed by** Marcel Kargul or his
studio. It describes a visual style in original wording and contains none of his images, client
branding or layouts. Use it to learn the principles, not to copy his work.
