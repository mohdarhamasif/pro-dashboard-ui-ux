# Pro Dashboard UI/UX: a dashboard design skill for Claude

A Claude skill for designing, restyling and reviewing SaaS dashboards, admin panels, data tables,
kanban boards, settings screens, modals and sidebars. The style is calm, dense and quiet: 1px
hairline borders instead of shadows, small consistent type, one accent color, and tinted status pills.

Put together by [Legit Design Studio](https://x.com/m_arhamasif).

## Example prompts

```
Restyle this HRMS dashboard in the Pro Dashboard style. [Figma link or screenshot]
Design a CRM pipeline board with a sidebar, filters and card drag states.
Review this admin panel against the Pro Dashboard checklist and list what to fix.
```

## Install

### Claude Code

```
/plugin marketplace add mohdarhamasif/pro-dashboard-ui-ux
/plugin install pro-dashboard-ui-ux@pro-dashboard-ui-ux
```

Or copy it in as a personal skill:

```bash
git clone https://github.com/mohdarhamasif/pro-dashboard-ui-ux.git
mkdir -p ~/.claude/skills
cp -r pro-dashboard-ui-ux/skills/pro-dashboard-ui-ux ~/.claude/skills/
```

### Claude app

Zip the `skills/pro-dashboard-ui-ux` folder and upload it as a custom skill. Anthropic's guide:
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

## License

[MIT](LICENSE) © 2026 Legit Design Studio LLC.
