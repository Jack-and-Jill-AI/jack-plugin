# Jack plugin

Jack, the job search specialist from [Jack & Jill](https://www.jackandjill.ai), as a plugin for
Claude and ChatGPT.

| Folder     | Host                              | Released through                                               |
| ---------- | --------------------------------- | -------------------------------------------------------------- |
| `claude/`  | Claude: chat, Cowork, Claude Code | Anthropic's directory, which reads this folder                 |
| `chatgpt/` | ChatGPT and Codex                 | A zip of this folder, uploaded to OpenAI's plugin directory    |

## Don't change this repository

This repository is a mirror. The plugin is generated in Jack & Jill's main repository by
`platform_service/scripts/export_jack_plugin.py`, and every merge to its `main` that changes
`platform_service/plugins/jack/` pushes the result here. A ruleset rejects every other push and
pull request merge to `main`, so make changes in the main repository instead. Version
1.0.0 is the current release.

## Release zips

The `Jack plugin` workflow in the main repository builds `jack-chatgpt-<version>.zip` and
`jack-claude-<version>.zip` on every run and keeps them as workflow artifacts.
