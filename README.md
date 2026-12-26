# muse-poteto-mode

Rigorous engineering mode for Muse, adapted from **pstack** by poteto
(Lauren Tan), the skill set behind `/poteto-mode` in Cursor.

Original: https://github.com/cursor/plugins/tree/main/pstack (MIT)

AI writes too much slop code. This skill is the opposite: less output,
verified. Every task matches a playbook first (bug fix starts with a repro,
feature starts with the data shape), work splits into verifiable units, and
done means verified against the real artifact.

## What is inside

One file: `SKILL.md`. No scripts, no setup.

- 9 playbooks: investigation, bug fix, feature, refactoring, perf issue,
  prototype, authoring a skill, autonomous run, shipping
- 24 engineering principles: laziness protocol, prove it works, fix root
  causes, build the lever, and the rest
- Unslop rules for cutting AI tells from writing
- Subagent rules: fan-out, bakeoff, interrogate

## What changed from pstack

pstack targets Cursor. This version keeps the playbooks, principles, and
writing rules, and replaces the Cursor-only parts (per-role model routing,
bugbot, `/loop`, plugin commands) with Muse equivalents (subagents, todo
checklists, browser verification).

One guard added: the user's standing instructions and approval rules outrank
this skill. Irreversible writes still pause for approval.

## Install

Give `SKILL.md` to your Muse as a custom skill, then say:

> pakai poteto mode

or in English:

> use poteto mode

## License

MIT. Original work copyright (c) 2026 Lauren Tan. See `LICENSE`.
