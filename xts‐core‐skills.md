Core agent skills for RDK work: what every RDK engineer's agent (Claude Code, GitHub Copilot) should know, installed with xts from the projects that own them.

```bash
xts alias add https://raw.githubusercontent.com/wiki/rdkcentral/xts_core/xts-core-skills.xts --name core
xts core skills install             # all, at the listed ref
xts core skills status              # each skill: ok, moved, missing or unreachable
xts core skills update              # update only what has moved or is missing
xts core skills install xts@2.1.0   # one, at another tag or branch
```

Skills go into `~/.agents/skills` (read by Copilot), and into `~/.claude/skills` where Claude Code is set up. Each copy records the commit it came from.

**Knowing when to update.** `xts core check` prints each skill that has moved or is missing, and nothing when all are current. xts versions with the daily update check ([#107](https://github.com/rdkcentral/xts_core/issues/107)) run it for you once a day and show the result on any xts command.

To add a skill, add a line to [xts-core-skills.xts](https://raw.githubusercontent.com/wiki/rdkcentral/xts_core/xts-core-skills.xts): name, repo, ref (a tag, or a branch for tip), folder. Then `xts alias refresh core`.
