# AI Bridge Advisor Plugin

This Codex plugin bundles the `ai-bridge-advisor` skill and its installer assets.

Use it when you want Codex and Claude Code to share an advisor workflow:

- Claude Sonnet remains the default writer.
- Claude Opus and GPT-5.5 act as read-only advisors/reviewers.
- gpt-5.4-mini handles read-only triage and summaries.
- `.ai-bridge/shared/current.md` stores continuity between tools.

## Included Skill

The plugin exposes:

```text
skills/
  ai-bridge-advisor/
```

The skill contains:

- project installer script
- `b-advisor` shell shortcuts
- Claude/Codex project instruction templates
- AI Bridge CLI implementation
- shared-state references

## Install Bridge Into A Project

After installing the plugin in Codex, ask:

```text
Use AI Bridge Advisor to install the bridge into this project.
```

Or run the bundled installer directly from this plugin checkout:

```powershell
py -3.10 skills\ai-bridge-advisor\scripts\install_project_bridge.py --project E:\YourProject
```

## Daily Usage In A Project

From a project where the bridge has been installed:

```powershell
.\b-advisor "review this architecture before implementation"
.\b-advisor review
.\b-advisor triage "summarize pytest failures"
.\b-advisor status
.\b-advisor sync "handoff note"
```

## GitHub Source

Skill repository:

```text
https://github.com/zejio/ai-bridge-advisor
```

Plugin repository:

```text
https://github.com/zejio/ai-bridge-advisor-plugin
```
