# Skill: informes-seguridad

A Claude skill that turns public-safety and coexistence analyses into **operational insight**: where, when, who and what to do. It steers reports away from generic statistics and toward findings that change a decision.

I wrote it from years of producing security reports for Medellín's directors. It encodes the method I use:

- **A test for every finding:** can it be located, scheduled, named and acted on by a specific agency? If not, it goes to an appendix.
- **Questions that pay off:** extreme concentration, severity vs. volume, gaps between data sources, response vs. demand, context of escalation read from police narratives, useful time patterns, repetition, and "what if" scenarios.
- **How to present it:** three headline figures, four or five findings, three decisions, fine-grained maps and recommendations with time, place and owner.

The skill itself is written in Spanish, the language of its users.

## Installation

Copy the `informes-seguridad` folder into your skills folder:

- Windows: `C:\Users\<user>\.claude\skills\informes-seguridad\`
- macOS / Linux: `~/.claude/skills/informes-seguridad/`

Or inside a project: `<project>/.claude/skills/informes-seguridad/`.

```bash
git clone https://github.com/jdtrujillo1015/skill-informes-seguridad.git
cp -r skill-informes-seguridad/informes-seguridad ~/.claude/skills/
```

Claude uses it automatically when you ask for a report, analysis, diagnosis or "what if" on a security or coexistence issue.

---

*Español:* skill para Claude que orienta los informes de seguridad y convivencia hacia información operativa (dónde, cuándo, quién y qué hacer) y evita la estadística genérica.
