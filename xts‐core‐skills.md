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

## The core set

| Skill | What it teaches | Status |
| --- | --- | --- |
| `xts` | Finding, running and writing test suites with xts | Installable ([skills/xts](https://github.com/rdkcentral/xts_core/tree/develop/skills/xts)) |
| `ut-raft` | Running a ut-core suite binary on a box: ut-raft drives the suite's menu over the console, for L1-L3 on target and L3 stimulus ([ut-raft](https://github.com/rdkcentral/ut-raft)) | Installable from its PR branch ([ut-raft #70](https://github.com/rdkcentral/ut-raft/pull/70)) |
| `ut` | Writing L1-L3 tests with ut-core, and reading the results file | Planned ([ut-core #284](https://github.com/rdkcentral/ut-core/issues/284)) |
| `git-flow` | Branches, rebasing onto develop only just before a merge, merge commits, 50/72 commit messages, issues and PRs | Planned ([ut-core #284](https://github.com/rdkcentral/ut-core/issues/284)) |
| `rdk-engineering` | The RDK standards (Doxygen, changing an interface, versioning), the L1-L5 testing strategy (Brick Model), fixing forward, triggering suites through xts | Planned ([ut-core #284](https://github.com/rdkcentral/ut-core/issues/284)) |
| `ut-control` | KVP profiles, the control plane and logging for ut-core tests | Planned ([ut-control #136](https://github.com/rdkcentral/ut-control/issues/136)) |
| `linux-binder` | Building binder and the AIDL generator for Linux, and generating code from `.aidl` | Planned ([linux_binder_idl #109](https://github.com/rdkcentral/linux_binder_idl/issues/109)) |
| `raft` | python_raft itself, the framework under ut-raft: racks, consoles, power and capture; writing L4 tests; repeated runs and their combined results ([python_raft](https://github.com/rdkcentral/python_raft)) | Planned ([python_raft #245](https://github.com/rdkcentral/python_raft/issues/245)) |
| `sc` | Building and testing in RDK images with `sc docker` | Planned ([sc #93](https://github.com/rdkcentral/sc/issues/93)) |
| `allocator` | Booking a box and running on it | Planned ([xts_allocator_server #35](https://github.com/rdkcentral/xts_allocator_server/issues/35)) |

Each planned skill joins the list below when it lands, and `xts core check` then tells everyone with the alias that a new skill is missing.

To add a skill, add a line to [xts-core-skills.xts](https://raw.githubusercontent.com/wiki/rdkcentral/xts_core/xts-core-skills.xts): name, repo, ref (a tag, or a branch for tip), folder. Then `xts alias refresh core`.
