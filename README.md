> **From MattVidPro.** The prompts and skills used in videos on the [MattVidPro YouTube channel](https://www.youtube.com/@MattVidPro).

I'll be uploading all prompts used in videos and otherwise for free overtime right here!

## Skills

Agent skills (Claude Code, Codex and other agents that read `SKILL.md`).

| Skill | What it does |
|---|---|
| [video-to-unreal](skills/video-to-unreal/SKILL.md) | Rebuilds a short (AI) video clip as a fully procedural, playable Unreal Engine 5 scene through the official Unreal MCP, using gokaygokay's video-to-shader method. |
| [foreman](skills/foreman/SKILL.md) | Runs a big job like a foreman: one lead model plans the work in a North Star file, hands pieces to cheaper helper agents, checks everything before accepting it, moves stuck tasks up to a stronger model, and tracks API-equivalent cost and past mistakes every round. |

**Install (Claude Code):** copy the skill's folder (for example `skills/video-to-unreal` or `skills/foreman`) into `~/.claude/skills/`, or just paste this repo's link into Claude and ask it to install the skill.
