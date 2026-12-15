# Safety-Critical Code Skill

An agent skill for applying and reviewing Gerard J. Holzmann's [The Power of Ten: Rules for Developing Safety Critical Code](https://spinroot.com/gerard/pdf/P10.pdf). It translates all ten rules into actionable instructions, with a checklist for review evidence and common failure cases. The original paper primarily targets C; the skill distinguishes literal C rules from adaptations for other languages.

## Use with an agent

Clone this repository into a folder named `safety-critical-code-skill`:

```sh
git clone https://github.com/aarsht7/safety-critical-code-skill.git safety-critical-code-skill
```

Place the folder in your agent's configured skills directory or otherwise configure it to load the folder. Skill discovery and installation paths vary by agent. An agent without native skill discovery can be given both [SKILL.md](SKILL.md) and [the review evidence checklist](references/review-evidence.md) as task instructions.

Example request:

> Use the safety-critical-code-skill to review this embedded C code. Identify each applicable rule, cite evidence, and report checks you could not verify.

The skill covers design, implementation, and review. It asks agents to report deviations and missing evidence instead of assuming that passing tests or a clean search proves compliance. `agents/openai.yaml` provides optional interface metadata for compatible OpenAI agents; the core instructions are in `SKILL.md`.

Applying these rules alone does not establish that a system is safe or certified. Follow the project's requirements, toolchain, and assurance process as well.
