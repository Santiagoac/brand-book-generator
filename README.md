# Brand Book Generator

A skill for Claude that interviews you about your brand and gives you:

1. **Design guidelines (`.md`)**: colors, type, spacing, logo rules, voice. The source of truth for designers, developers and AI tools.
2. **An interactive brand book (`.jsx`)**: the same system, shown visually.
3. **A brand kit (`.zip`, optional)**: your logo as SVG in every variant.

Start from scratch or from what you already have (a logo, a palette, a website, an old brand book). It only asks for what's missing. In a hurry? Give it a name, a main color, a font and three words for your tone, and it drafts a v1 you can iterate on.

**See a real example and the step-by-step guide:** [santiagoaceves.com/projects/brand-book-generator](https://santiagoaceves.com/projects/brand-book-generator)

## Install

### In the Claude app (web or desktop)

1. Download [`brand-book-generator.zip`](https://github.com/Santiagoac/brand-book-generator/releases/latest/download/brand-book-generator.zip).
2. Make sure **Code execution** is on: Settings → Capabilities → "Code execution and file creation".
3. Open **Plugins** in the sidebar (or [claude.ai/plugins](https://claude.ai/plugins)) → **Add** → **Upload plugin**, and pick the ZIP.

Works on every plan. Then ask: *"Make me a brand book for my company."*

### In Claude Code

```bash
git clone https://github.com/Santiagoac/brand-book-generator.git
cp -R brand-book-generator/brand-book-generator ~/.claude/skills/
```

## What's inside

| Path | What |
|---|---|
| `brand-book-generator/SKILL.md` | The workflow: intake, interview, tokens, logo, generate, verify |
| `references/` | Templates for the `.md` and `.jsx`, logo design notes, font fallbacks |
| `scripts/color_tools.py` | Builds full color scales from one hex and checks contrast |
| `scripts/check_consistency.py` | Makes sure the `.md` and the `.jsx` never disagree |
| `assets/brand-book-skeleton.jsx` | Starting point for the brand book |

---

## En español

Una skill para Claude que te entrevista sobre tu marca y te entrega guías de diseño (`.md`), un brand book interactivo (`.jsx`) y, si quieres, un kit con tu logo en SVG. Puedes empezar de cero o desde lo que ya tengas, y solo te pregunta lo que falta.

**Instalarla en la app de Claude:** descarga el [ZIP](https://github.com/Santiagoac/brand-book-generator/releases/latest/download/brand-book-generator.zip), activa "Ejecución de código" en Configuración → Capacidades, y súbelo en **Plugins → Add → Upload plugin**. Ejemplo y guía paso a paso: [santiagoaceves.com/projects/brand-book-generator](https://santiagoaceves.com/projects/brand-book-generator).

MIT License · Made by [Santiago Aceves](https://santiagoaceves.com)
