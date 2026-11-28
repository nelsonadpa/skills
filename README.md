# skills

Agent skills by [@nelsonadpa](https://github.com/nelsonadpa) for Claude Code and compatible agents.

## Install

```bash
npx skills add nelsonadpa/skills
```

Or copy any skill folder into `~/.claude/skills/`.

## Skills

| Skill | What it does |
|---|---|
| [`sitio-cinematico`](./sitio-cinematico/SKILL.md) | Builds a premium website with an AI-animated cinematic hero from a single visual reference: reference → AI scene (desktop + mobile) → animation → hero-first build → real-data sections → multi-resolution QA → Vercel deploy. Battle-tested (Super White, Aug 2026). Works with Higgsfield, GPT Image 2, Nano Banana, Seedance, Veo, Kling. |

| [`mac-space-guardian`](./mac-space-guardian/SKILL.md) | Diagnoses macOS storage and recovers space with explicit approval per block; protects active projects, Docker, and personal data. Includes regression scenarios and optional GEPA optimization. |

## The method (short version)

1. **Never bake text into images** — AI generates only the scene; all text is real HTML on top.
2. **Verify business data before generating** — official sources only; zero invented reviews, stats or faces.
3. Scene 16:9 (45% left empty) + recomposed 9:16 → locked-camera loop video (<8 MB) → hero component → rest of the site → QA at 5 resolutions → deploy.

Full playbook and prompt templates inside the skill.
