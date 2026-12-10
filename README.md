# TPS Presentation Skill

A Claude skill for creating and reviewing TPS presentations with the company template and design rules.

| File | Content |
|---|---|
| [SKILL.md](SKILL.md) | When Claude uses the skill and the steps it follows |
| [DESIGN.md](DESIGN.md) | Colors, type, layouts, charts and delivery checks |
| [assets/template.pptx](assets/template.pptx) | Presentation template |

## Requirements

- Access to this private repository.
- The Google Sans font, for correct Thai and English rendering.
- PowerPoint, to check the result.

## Install in Claude Code

Run in PowerShell:

```powershell
git clone https://github.com/The-Practical-Solution-PLC/Skill-Powerpoint.git "$env:USERPROFILE\.claude\skills\tps-presentation"
```

Start a new Claude Code session afterwards.

To update:

```powershell
git -C "$env:USERPROFILE\.claude\skills\tps-presentation" pull
```

## Install in the Claude app

1. Clone the repository and open its folder.
2. Build the skill file:

```powershell
git archive --format=zip --prefix=tps-presentation/ -o ..\tps-presentation.skill HEAD
```

3. In Claude, open the skill management page in Settings and upload `tps-presentation.skill`. Your organization must allow custom skills.

## Use

Ask for what you need, for example:

> สร้างสไลด์ TPS เสนอลูกค้าเรื่อง ... จากเอกสารที่แนบ

Give the audience, purpose, presenter name and source material.

## Before sharing outside the team

- Sample slides come from Slidesgo and Storyset material. Check their terms.
- Confirm that the certification and partner marks are still current.
