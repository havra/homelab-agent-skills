# Homelab agent skills

Reusable [Hermes](https://github.com/NousResearch/hermes-agent) / agent
skills from Ricardo Havranek's home lab, sanitized for public use.

## Built with Grok / Grok Bot

These skills were written and revised with Grok Bot and the on-prem Hermes
agents that Grok Bot orchestrates. They are meant to be dropped into a
skills directory and used by any compatible agent, including Grok-based
ones.

## Skills

- `inference-optimisation` — hill-climb serving speed of a local LLM
  (any vendor, any quantization): ceilings, benches, memory caps, and
  full-context stability.
- `home-assistant-ups-monitoring` — hook a UPS into Home Assistant via NUT.

Example configs use placeholder hosts only. MIT licensed (see frontmatter
in each `SKILL.md` and the repo `LICENSE`).

## License

MIT. See `LICENSE`.
