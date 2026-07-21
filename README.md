# sci-ssci-polishing (personal fork)

A trimmed fork of [Yila-AI/sci-ssci-skills](https://github.com/Yila-AI/sci-ssci-skills):
one Agent Skill for polishing SCI/SSCI academic prose and translating Chinese
academic writing into publication-oriented English, with a preservation-first
workflow that never rewrites the science.

This fork keeps the skill and drops the upstream corpus tables, benchmarks,
marketing, and build docs. It adds an optional **author style overlay** so a
personal voice or house style can be layered on top of the fidelity-preserving
polish.

## What is here

```
skills/sci-ssci-polishing/
  SKILL.md                          entry point and workflow
  references/
    invariants.md                   what must never change (numbers, citations, claims)
    rhetorical-routing.md           section-aware editing (Abstract/Methods/Results/...)
    output-contract.md              response format
    author-style-overlay.md         optional personal/house style layer
  scripts/check_invariants.py       deterministic first-pass audit
  agents/openai.yaml                agent config
tests/test_check_invariants.py
```

## Use

The skill lives in `skills/sci-ssci-polishing/`. Point your agent's skills
directory at it (for Claude Code, symlink it into `~/.claude/skills/`):

```bash
ln -s "$PWD/skills/sci-ssci-polishing" ~/.claude/skills/sci-ssci-polishing
```

Then invoke it on a paragraph or section. To layer a personal voice, name the
overlay in the request:

```text
Polish this Discussion section. Apply my house style as an overlay:
British English, no em-dashes. Keep all claims, citations, and limitations
exactly as in the source.
```

Precedence is safety-first: `invariants > author style overlay > generic defaults`.
The overlay governs wording only and can never change a number, citation,
claim strength, or limitation.

## License and attribution

Apache-2.0, inherited from the upstream project. The skill instructions,
corpus method, and evaluation design originate with
[Yila-AI/sci-ssci-skills](https://github.com/Yila-AI/sci-ssci-skills); see
[LICENSE](LICENSE). The author-style-overlay addition and the trimming are the
only changes in this fork.
