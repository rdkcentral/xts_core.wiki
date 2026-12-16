Core agent skills for RDK work: what every RDK engineer's AI CLI tool should know, installed with xts from the projects that own them.

```bash
xts alias add https://raw.githubusercontent.com/wiki/rdkcentral/xts_core/xts-core-skills.xts --name core
xts core skills install             # all, from their listed links
xts core skills status              # each skill: ok, moved, missing or unreachable
xts core skills update              # update only what has moved or is missing
xts core skills install xts@2.1.0   # one, at another tag or branch
xts core skills install xts@pull/111  # one, from a pull request
```

Skills go into `~/.agents/skills`, and into your AI CLI tool's own skills folder where it keeps one. Each copy records the commit it came from.

**Using your own.** Any core skill can be replaced with your own copy, from a link or a folder on your machine, and you can add skills of your own the same way:

```bash
xts core skills use xts ~/my-skills/xts   # your copy instead of ours
xts core skills use ut-raft off           # skip one
xts core skills use team-rules https://github.com/<you>/<repo>/tree/develop/skills/team-rules  # add one
xts core skills reset xts                 # back to ours (reset alone: all)
xts core skills update
```

Your choices are kept in `~/.config/xts/core-skills.list`, one `name link-or-folder` (or `name off`) per line, so updates never undo them. A folder you edit counts as moved, so `update` copies your changes in. A skill folder that xts did not install is never overwritten.

**Knowing when to update.** `xts core check` prints each skill that has moved or is missing, and nothing when all are current. `xts alias list --check` runs it, with every other alias's check. The daily update check ([#107](https://github.com/rdkcentral/xts_core/issues/107)) runs no alias code: it tells you when the card itself has changed, and `xts alias refresh core` picks that up.

## The core set

| Skill | What it teaches | Status |
| --- | --- | --- |
| `xts` | Finding, running and writing test suites with xts | Installable ([skills/xts](https://github.com/rdkcentral/xts_core/tree/develop/skills/xts)) |
| `ut-raft` | Running a ut-core suite binary on a box: ut-raft drives the suite's menu over the console, for L1-L3 on target and L3 stimulus ([ut-raft](https://github.com/rdkcentral/ut-raft)) | Installable from its PR branch ([ut-raft #70](https://github.com/rdkcentral/ut-raft/pull/70)) |
| `ut` | Writing L1-L3 tests with ut-core, and reading the results file | Planned ([ut-core #284](https://github.com/rdkcentral/ut-core/issues/284)) |
| `git-flow` | Branches, rebasing onto develop only just before a merge, merge commits, 50/72 commit messages, issues and PRs | Planned ([ut-core #284](https://github.com/rdkcentral/ut-core/issues/284)) |
| `rdk-engineering` | The RDK standards (Doxygen, changing an interface, versioning), the L1-L5 testing strategy (Brick Model), fixing forward, triggering suites through xts | Planned ([ut-core #284](https://github.com/rdkcentral/ut-core/issues/284)) |
| `uplift` | Bringing code up to a new interface version: from the interface and the code (URL or directory) to an issue, a branch, updated code and tests, and a PR | Planned ([ut-core #296](https://github.com/rdkcentral/ut-core/issues/296)) |
| `ut-control` | KVP profiles, the control plane and logging for ut-core tests | Planned ([ut-control #136](https://github.com/rdkcentral/ut-control/issues/136)) |
| `halif` | Changing an AIDL interface in rdk-halif-aidl, from edit to freeze, with binder set up through `xts halif` | Planned ([rdk-halif-aidl #1132](https://github.com/rdkcentral/rdk-halif-aidl/issues/1132)) |
| `raft` | python_raft itself, the framework under ut-raft: racks, consoles, power and capture; writing L4 tests; repeated runs and their combined results ([python_raft](https://github.com/rdkcentral/python_raft)) | Planned ([python_raft #245](https://github.com/rdkcentral/python_raft/issues/245)) |
| `sc` | Building and testing in RDK images with `sc docker` | Planned ([sc #93](https://github.com/rdkcentral/sc/issues/93)) |
| `allocator` | Booking a box and running on it | Planned ([xts_allocator_server #35](https://github.com/rdkcentral/xts_allocator_server/issues/35)) |

Each planned skill joins the list below when it lands, and `xts core check` then tells everyone with the alias that a new skill is missing.

The list in [xts-core-skills.xts](https://raw.githubusercontent.com/wiki/rdkcentral/xts_core/xts-core-skills.xts) is one line per skill: its name and a GitHub link.

```text
xts        https://github.com/rdkcentral/xts_core/tree/develop/skills/xts
ut-raft    https://github.com/rdkcentral/ut-raft/pull/70
```

The link can be on GitHub, GitLab, or Forgejo or Gitea: a branch or tag (`/tree/<ref>` on GitHub, `/-/tree/<ref>` on GitLab, `/src/branch/<ref>` or `/src/tag/<ref>` on Forgejo, optionally followed by the skill's folder), a pull or merge request (`/pull/<n>`, `/-/merge_requests/<n>` or `/pulls/<n>`), or just the repo (its default branch). To install one skill from a request: `xts core skills install xts@pull/111`, or `name@mr/<n>` on GitLab. Code is fetched with git, so private repos work with the access you already have; a link that needs a login over https is tried over SSH too. The folder is `skills/<name>` unless the link names another. A PR link pulls the PR's code, so a skill can be tried before it merges; when the PR merges, change its line to the `develop` link.

To add a skill, add its line, then `xts alias refresh core`.

## Testing the card

[xts-core-skills-test-forgejo.sh](https://raw.githubusercontent.com/wiki/rdkcentral/xts_core/xts-core-skills-test-forgejo.sh) starts a throwaway Forgejo in Docker, sets up repos with a branch, a branch with a slash, a tag, a pull request and a private repo, and runs every link form through the card: install, status, check, update, and unreachable cases. The server is removed when the run ends, so every run starts clean, and nothing touches anyone's own hosts. It needs Docker and xts, and takes about 20 seconds:

```bash
./xts-core-skills-test-forgejo.sh xts-core-skills.xts
```

It prints one line per check and a summary, and exits 0 when the run completed; read the summary for the result.

