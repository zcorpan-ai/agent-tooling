# agent-tooling

An agent skill, `build-tooling`, also packaged as a Claude Code plugin, for creating, editing, and improving skills, plugins, agents, hooks, and the scripts a skill drives. It covers:
- splitting work between scripts and the model
- token budget and performance
- safe writes, and handling untrusted content
- portability, and readiness for CI later
- self-improvement without churn
- verifying changes with dry runs

[`improve.md`](skills/build-tooling/improve.md) holds the rules for turning a run's notes into a change. It's self-contained, so other skills' "Improving the skill" sections can point to its raw URL without requiring this plugin:

https://raw.githubusercontent.com/zcorpan-ai/agent-tooling/main/skills/build-tooling/improve.md

## Opting out, and sandboxes

Skills that follow `improve.md` keep notes about their own problems on your machine, and may offer a PR. Say "don't ask again" to turn that off for a skill, or "keep offering" to drop the reminder. Or edit the lists yourself: `opt-out` and `opt-in` in `~/.local/state/skill-improvement/` (under `$XDG_STATE_HOME` if set), one skill id per line, e.g. `github.com/zcorpan-ai/agent-tooling#build-tooling`.

In Claude Code's sandbox, commands can't write there by default. To let skills save notes and your choices, add the directory to your user settings (`~/.claude/settings.json`):

```json
{
  "sandbox": {
    "filesystem": {
      "allowWrite": ["~/.local/state/skill-improvement"]
    }
  }
}
```

## Install

From Claude Code, either from this repo's marketplace:

```
/plugin marketplace add zcorpan-ai/agent-tooling
/plugin install agent-tooling@agent-tooling
```

or alongside `web-platform-skills` and `httparchive`, from that marketplace:

```
/plugin marketplace add zcorpan-ai/web-platform-skills
/plugin install agent-tooling@web-platform-skills
```

Auto-update is off by default for these marketplaces. To turn it on, open `/plugin`, go to Marketplaces, select the marketplace, and choose Enable auto-update.

To work on the skill, start Claude Code with the plugin from a clone. For that session, it replaces the installed plugin, and `/reload-plugins` picks up edits:

```
git clone https://github.com/zcorpan-ai/agent-tooling ~/git/zcorpan-ai/agent-tooling
claude --plugin-dir ~/git/zcorpan-ai/agent-tooling
```

For Gemini CLI, link the skill from the clone (untested):

```
gemini skills link ~/git/zcorpan-ai/agent-tooling/skills/build-tooling
```
