# Safety-Critical Code Skill

A portable agent skill for designing and reviewing code using Gerard J. Holzmann's [The Power of Ten](https://spinroot.com/gerard/pdf/P10.pdf). It preserves the paper's C-oriented rules and explains how to assess their intent in other languages without presenting an adaptation as literal C compliance.

## Focused language context

The shared [SKILL.md](SKILL.md) contains the ten rules and routes the agent to a single language reference for each language actually involved in the task. The profiles cover C, C++, Rust, Python, JavaScript, TypeScript, Java, C#, Go, Swift, Kotlin, PHP, Ruby, SQL, shell/Bash, and Ada/SPARK. For another language, the agent uses the shared rules and states its adaptations without reading unrelated profiles. The separate [review checklist](references/review-evidence.md) is optional shared guidance.

The skill directs agents not to load all language files. Hosts control how skills and references enter context, so actual loading and instruction following depend on the agent implementation and configuration.

## Install for an agent

Clone the entire repository into the appropriate skills directory **of the project you want the agent to work on**. The folder name must remain `safety-critical-code-skill`. For example, for Codex:

```sh
mkdir -p .agents/skills
git clone https://github.com/aarsht7/safety-critical-code-skill.git .agents/skills/safety-critical-code-skill
```

Other clients use their own documented project paths. Substitute the corresponding parent directory in the command above:

| Agent | Project skills parent | Official documentation |
| --- | --- | --- |
| Codex | `.agents/skills/` | [Codex skills](https://learn.chatgpt.com/docs/build-skills) |
| Claude Code | `.claude/skills/` | [Claude Code skills](https://code.claude.com/docs/en/skills) |
| Gemini CLI | `.gemini/skills/` | [Gemini CLI skills](https://geminicli.com/docs/cli/skills/) |
| OpenCode | `.opencode/skills/` | [OpenCode skills](https://opencode.ai/docs/skills/) |
| GitHub Copilot CLI | `.github/skills/` | [Copilot CLI skills](https://docs.github.com/en/copilot/how-tos/copilot-cli/customize-copilot/add-skills) |
| Cursor / Grok Build Agents Window | `.cursor/skills/` | [Agent skills](https://cursor.com/docs/context/skills) |

A clone inside another Git project is a nested repository. To version the skill with that project, follow the project’s convention for submodules or copy the skill files without the nested `.git` directory.

These are project paths; personal, cloud, and SDK setups can differ. Follow the relevant client's documentation for discovery, activation, permissions, and cloud availability. A language model does not automatically gain access to files just because it comes from a listed provider. On a host without skill discovery, provide `SKILL.md` and the one relevant file in `references/` as task instructions; include the shared review checklist only if needed. The optional `agents/openai.yaml` supplies OpenAI-specific interface metadata and is not required by other hosts.

Example prompt:

> Use safety-critical-code-skill to review this Rust code. Load only the Rust reference, cite evidence for findings, and identify checks you could not verify.

This skill supports review and analysis; applying its rules alone does not establish system safety or certification.
