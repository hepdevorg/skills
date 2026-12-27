# skills

Agent skills that teach coding agents to use hepos products.

Each skill lives in `skills/<name>/SKILL.md`. They ship as built-in skills of the `hep` plugin
([hepdevorg/hep-plugins](https://github.com/hepdevorg/hep-plugins)) in every harness it supports: each
plugin release vendors a pinned commit of this repository, so updating the plugin brings the matching
skill set. Claude Code shows a skill as `/hep:hepos-<name>` and Codex as `$hep:hepos-<name>`; omp, Pi,
OpenCode, Kiro and Antigravity name it `hep-<name>` (`hep-qa-<name>` in the QA plugin).

| Skill | Teaches |
|---|---|
| [hepos-brain](skills/hepos-brain/SKILL.md) | Finding applicable guidance, searching the person's own past conversations, comparing and capturing shared knowledge, verifying outcomes, inspecting activity, correcting claims and refreshing repository instructions |
| [hepos-workspace](skills/hepos-workspace/SKILL.md) | Signing in, choosing the workspace, product access denials, scoped keys for CI, hep's exit codes |
| [hepos-gateway](skills/hepos-gateway/SKILL.md) | Gateway models in each harness, model refresh, direct Claude Code sessions, provider credentials (BYOK), key mode |
| [hepos-mcp](skills/hepos-mcp/SKILL.md) | The workspace's MCP tools through hepm: signing in, refused calls, connecting accounts |
| [hepos-registry](skills/hepos-registry/SKILL.md) | Finding, installing, updating and removing approved skills and agents for a person or a project, publishing a version |
| [hepos-approvals](skills/hepos-approvals/SKILL.md) | Capturing a visual change of one or several screens, proposing it, waiting for and checking the approval, design choices |
| [hepos-publish](skills/hepos-publish/SKILL.md) | Publishing documents, choosing who can open them, history and recovery |

The skills describe the `hep` command of [hepdevorg/hep-cli](https://github.com/hepdevorg/hep-cli)
(`docs/commands.md`); change a skill in the same rollout as the command it describes.

MIT licensed.
