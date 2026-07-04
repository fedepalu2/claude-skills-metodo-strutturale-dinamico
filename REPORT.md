# Metodo Strutturale Dinamico Skill: Codex and Claude Versions

This report documents the two compatible versions of the Metodo Strutturale Dinamico skill.

## Summary

The two versions share the same methodological core:

- delimit the problem;
- formulate one central question;
- define Object-Interest;
- locate the object statically;
- study it dynamically through process, relations, and composition;
- synthesize a new view;
- answer the initial question with a first operational step.

The difference is packaging. The Codex version includes Codex UI metadata. The Claude version keeps only Claude-compatible skill files.

## Version 1: Codex

Repository:

```text
https://github.com/fedepalu2/metodo-strutturale-dinamico
```

Purpose:

```text
Codex skill for applying the Metodo Strutturale Dinamico with explicit workflow gates.
```

Structure:

```text
metodo-strutturale-dinamico/
├── SKILL.md
├── agents/
│   └── openai.yaml
└── references/
    ├── msd-guide.md
    ├── msd-prompting-guide.md
    └── sources.md
```

Codex-specific file:

```text
agents/openai.yaml
```

Installation target:

```text
~/.codex/skills/metodo-strutturale-dinamico/
```

## Version 2: Claude / Anthropic

Repository:

```text
https://github.com/fedepalu2/claude-skills-metodo-strutturale-dinamico
```

Purpose:

```text
Claude-compatible skill for applying the Metodo Strutturale Dinamico with explicit workflow gates.
```

Structure:

```text
metodo-strutturale-dinamico/
├── SKILL.md
├── README.md
├── REPORT.md
└── references/
    ├── msd-guide.md
    ├── msd-prompting-guide.md
    └── sources.md
```

Claude-specific compatibility choices:

- Keep `SKILL.md` with YAML frontmatter using `name` and `description`.
- Keep the skill name free of reserved words such as "claude" or "anthropic".
- Remove Codex-specific `agents/openai.yaml`.
- Keep supporting files in `references/` and link them from `SKILL.md`.
- Add `README.md` for installation and sharing through GitHub.

Installation target for Claude Code:

```text
~/.claude/skills/metodo-strutturale-dinamico/
```

Direct invocation:

```text
/metodo-strutturale-dinamico
```

## Shared Methodological Core

Both versions use the same gate sequence:

| Gate | Name | Required output |
|---|---|---|
| 0 | Context | Known facts, assumptions, missing non-blocking information |
| 1 | Problem | Delimited problem, scope, stakes |
| 2 | Question | One central question |
| 3 | Object-Interest | Object of Study and fixed Interest |
| 4 | Static Analysis | Major, middle, and minor fields |
| 5 | Dynamic Analysis | Process, relations, composition |
| 6 | Synthesis | New view of the object, not a recap |
| 7 | Response | Answer, reasoning, first step, observation criteria |

Each gate must be marked:

```text
PASS
PASS WITH ASSUMPTIONS
STOP
```

## Source References

Both versions use the same source hierarchy:

1. Spanish original for conceptual fidelity:

```text
https://www.csusalvatorepuledda.org/dokuwiki/lib/exe/fetch.php?media=archivio%3A200806-metodo_estructural_dinamico-jorgepompei_etal-esp.pdf
```

2. Italian translation for Italian terminology:

```text
https://www.csusalvatorepuledda.org/dokuwiki/lib/exe/fetch.php?media=archivio%3A200806-teoria_e_pratica_del_msd-j.pompei-ita.pdf
```

3. CSU Salvatore Puledda archive page listing both ESP and ITA versions:

```text
https://www.csusalvatorepuledda.org/dokuwiki/?id=archivio%3Atutto
```

4. Centro Mundial de Estudios Humanistas page for the Spanish document:

```text
https://www.cmehumanistas.org/es/metodo-estructural-dinamico-teoria-y-practica
```

## Maintenance Notes

When changing the workflow:

1. Update the Codex `SKILL.md`.
2. Port the same method changes to the Claude `SKILL.md`.
3. Keep `references/` aligned unless a platform-specific reason requires divergence.
4. Do not copy Codex `agents/openai.yaml` into the Claude version.
5. Re-check source references if any URL changes.
