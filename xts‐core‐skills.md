Core agent skills for RDK work, installed with xts from the projects that own them.

```bash
xts alias add https://raw.githubusercontent.com/wiki/rdkcentral/xts_core/xts-core-skills.xts --name core-skills
xts core-skills skills list                # what's on offer
xts core-skills skills install             # all, at the listed ref
xts core-skills skills install xts@develop # one, at another tag or branch
```

Skills go into `~/.agents/skills`, and into `~/.claude/skills` or `~/.copilot/skills` where that folder exists.

To add a skill, add a line to [xts-core-skills.xts](https://raw.githubusercontent.com/wiki/rdkcentral/xts_core/xts-core-skills.xts): name, repo, ref (a tag, or a branch for tip), folder.
