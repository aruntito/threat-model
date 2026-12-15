# Portability: same skill, different install per AI

These skills are written once as plain Markdown (`SKILL.md` with YAML frontmatter, following the open Agent Skills specification) so the **content** works across agents.

Installation is **not** globally the same. Each AI has its own skills folder, upload flow or invocation style. Use the route for your AI below; do not copy one agent's path into another and expect it to load.

Checked against vendor documentation summaries in December 2026. Paths and flags change; if an install does not load, check that agent's current skills documentation first.

## Per-agent installation

### Claude Code
- Personal: copy the skill folder to `~/.claude/skills/<skill-name>/`
- Project: copy it to `.claude/skills/<skill-name>/` in the repository
- Or: `npx skills add aruntito/skills --skill <skill-name> -a claude-code`
- Invoke with `/<skill-name>` or let the description trigger it.

### Claude apps (claude.ai, desktop, mobile)
- Zip the skill folder and upload it in the Skills settings (Customize / Skills), where available on your plan.
- Claude Code folders do not sync into the apps; upload separately.

### ChatGPT
- Use the Skills area in ChatGPT (plan and workspace dependent): create from chat or editor, or upload the skill where that option is offered.
- If your plan has no Skills, use the paste-in fallback below.

### Codex
- Personal: copy the skill folder to `~/.agents/skills/<skill-name>/`
- Project: copy it to `.agents/skills/<skill-name>/` (Codex also walks parent folders up to the repo root)
- Or: `npx skills add aruntito/skills --skill <skill-name> -a codex`
- Invoke by mentioning `$<skill-name>` or listing skills with `/skills`.

### Cursor
- Personal: `~/.cursor/skills/<skill-name>/` or `~/.agents/skills/<skill-name>/`
- Project: `.cursor/skills/<skill-name>/` or `.agents/skills/<skill-name>/`
- Or: `npx skills add aruntito/skills --skill <skill-name> -a cursor`

### GitHub Copilot / VS Code
- Personal: `~/.copilot/skills/<skill-name>/` or `~/.agents/skills/<skill-name>/`
- Project: `.github/skills/<skill-name>/`, `.claude/skills/<skill-name>/` or `.agents/skills/<skill-name>/`
- Or: `npx skills add aruntito/skills --skill <skill-name> -a github-copilot`

### Gemini CLI
- Personal: `~/.gemini/skills/<skill-name>/` or `~/.agents/skills/<skill-name>/`
- Project: `.gemini/skills/<skill-name>/` or `.agents/skills/<skill-name>/`
- Or: `npx skills add aruntito/skills --skill <skill-name> -a gemini-cli`
- Gemini CLI may ask for consent before a skill activates.

### Muse
- Muse reads custom skills as folders with a `SKILL.md`. Add the skill folder through Muse's custom-skills route for your workspace, or ask Muse to install it from this repository and verify it is discovered before relying on it.
- If your Muse surface has no custom-skills route yet, paste the skill body into the conversation or save it as a standing instruction. The content needs no Muse-specific fields.

### OpenAI Dots
- Dots works through your ChatGPT workspace, so skills reach it through that workspace's plugin and skill routes, not a local folder on your machine. Add the skill through the workspace route your plan offers, and keep the workspace's permission and action approvals on: a skill changes how your dot works, it does not grant new access.
- If your workspace offers no skill route yet, give your dot the skill body as standing instructions for the responsibility it should follow, or load it through an MCP-compatible route your workspace already approves.

### Grok Bot and Grok Build
- Grok Bot (Agent SDK): put the packaged skill at `bot/skills/<skill-name>/SKILL.md` with its reference files beside it. A flat `bot/skills/<skill-name>.md` also works for static content, but the packaged folder keeps references together.
- Grok Build terminal: project skills in `./.grok/skills/<skill-name>/`, personal skills in `~/.grok/skills/<skill-name>/`.
- Grok Build Agents Window: project skills in `.agents/skills/` or `.cursor/skills/`, personal skills in `~/.agents/skills/` or `~/.cursor/skills/`. `~/.agents/skills/` is the folder both Grok surfaces read.
- Or, where the skills CLI supports it: `npx skills add aruntito/skills --skill <skill-name> -a grok`
- Invoke with `/<skill-name>` or let the description trigger it.

### Bots on messaging platforms
Telegram, Discord, Slack, WhatsApp and similar bots, and bot frameworks such as OpenClaw:
- If the framework has a skills folder, copy the skill folder there unchanged, following that framework's own path.
- If it only has bot instructions or a system prompt, paste the skill body there. Keep the approval rules inside the skill: a bot must still show exact drafts and wait for the owner's go before sending, posting or paying.
- Test in a private or sandbox channel first, with no real recipients, and never put passwords, keys or private data into a bot's instructions to make a skill work.

### Other agents that read the Agent Skills format
Many newer agents (for example Antigravity, OpenCode, Cline, Amp, Warp, goose, OpenClaw) read `.agents/skills/` in a project or `~/.agents/skills/` for personal skills, or have their own folder. Check that agent's documentation for its exact path, then copy the same skill folder there unchanged. The `npx skills` CLI also supports many agents by flag; run it with `--help` for the current list instead of assuming a flag exists.

### Any AI without skills support (paste-in fallback)
Every skill here also works as plain instructions:
1. Open the skill's `SKILL.md`.
2. Paste the Markdown body (everything after the frontmatter) into the chat, a custom instruction, a system prompt or a rules file, with one line before it: "Follow these instructions for this task."
3. If the skill links a file under `references/`, paste that file too when the task needs it.

## How these skills stay portable

- Only specification frontmatter fields: `name`, `description`, `license`, `metadata`. No vendor-only fields, hooks or invocation settings.
- No required scripts, packages or network access. A skill is instructions an agent can follow with its normal tools.
- No tool names from any one vendor in the instructions. Actions are described by outcome (read the thread, check the live page), not by a product's button or API.
- References are relative Markdown files beside `SKILL.md`, so the folder moves as one unit.
- The folder name always matches the skill `name`, which several agents require.

## Honest limits

- "Works with all agents" means the same content installs through each agent's own route, or pastes into any chat AI. It does not mean every AI loads skills natively; some do not.
- Behaviour varies by model. A skill improves the odds and sets the standard; it cannot guarantee a weaker model follows every step. That is why each skill ships with evals: run them in your agent before trusting it on important work.
