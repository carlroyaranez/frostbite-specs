# 02 — Project structure

**Purpose:** Locate project material and decide where future files belong.

**Confidence note:** Verified against the checkout tree on 2026-11-21. Code wins (see 16).

## Current top level

```text
frostbite-ecosystem/
  frostbite-api/       API component repository
  frostbite-android/   Android component repository
  frostbite-web/       Web component repository
  frostbite-specs/     Specification repository
    planning/          MVP scope and planning
    analysis/          Business logic and use cases
    design/            Architecture and database design
    development/       Skills, engineering guides, and git rules
    deployment/        Environment and release rules
    testing/           Test cases and audits
    maintenance/       Handoff guides and glossary
  AGENTS.md            Ecosystem instruction pointer (references AGENTS.md patterns)
  business-logic-v1.0.md  Unfilled business-logic template
  git-guidelines.md    Commit and release conventions
  handoff.md           Skills authoring instructions
  sense-making.md      Research workflow instructions
```

Each component currently has only an `AGENT.md` file describing its role. No source tree or naming convention can be verified. Put engineering knowledge in `frostbite-specs/development/skills/NN_TOPIC.md`; do not invent product source paths. The workspace root `AGENTS.md` directs contributors to `*-specs/AGENTS.md`; engineering knowledge lives in `frostbite-specs/development/skills/`.
