# LinkedIn Management HQ

Private ChatGPT-ready LinkedIn operating system for Sabastine Undie.

This repository stores the source setup for the private ChatGPT plugin and its 12 reusable workflows. The live ChatGPT plugin is available at:
https://chatgpt.com/plugins/plugins_6b1c87297ed8819191cc44f8a1787bc4

## Workflows
- `li-voice`: calibrate and maintain writing voice
- `li-post`: draft original thought-leadership posts
- `li-comment`: write substantive comments on supplied posts
- `li-reply`: draft replies to comments
- `li-profile`: audit and improve profile sections
- `li-plan`: build weekly/monthly content plans
- `li-human`: editorial quality and voice review
- `li-carousel`: develop slide-by-slide carousels
- `li-repurpose`: turn supplied source material into distinct content
- `li-dm`: draft connection notes and follow-ups
- `li-inbox`: triage messages supplied by the user
- `li-audit`: analyse performance metrics supplied by the user

## Brand configuration
See [references/brand-context.md](references/brand-context.md) for the professional positioning, content themes, evidence, writing preferences and operating rules.

## Safety and publishing
Draft-only by default. Nothing logs into LinkedIn, scrapes LinkedIn, accesses private inbox data, publishes posts or sends messages. The user reviews and approves every draft. Never invent metrics, experience, profile data or conversations.

## Repository structure
- `plugin.json`: ChatGPT-compatible plugin manifest
- `.codex-plugin/plugin.json`: Codex plugin metadata
- `references/brand-context.md`: user-specific LinkedIn brand context
- `skills/*/SKILL.md`: the 12 workflow definitions

## Upstream
Adapted from the MIT-licensed LinkedIn Agent Skills project:
https://github.com/HemanthMChakravarthy/linkedin-agent-skills
