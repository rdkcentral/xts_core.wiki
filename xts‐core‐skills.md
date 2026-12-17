xts is a framework for commands. You write the commands a project needs in a `.xts` file, in plain YAML, add the file as an alias, and run them by name: `xts <alias> <group> <command>`. Testing is one use; building, flashing a box, setting up a machine and installing agent skills are others. Whatever the commands do, everyone runs them the same way, and `--help` at any level shows what is there.

This page covers what xts gives you, and the skills that teach your AI CLI tool to use it.

## A command file

```yaml
build:
  description: Build the module
  debug:
    description: Debug build
    command: make DEBUG=1 $@
    params: {passthrough: true}
  clean:
    description: Remove build output
    command:
      - make clean
      - rm -rf out
```

- **Groups and commands.** A key with a `command` runs; a key with children becomes a menu. Nest as deep as the job needs: `xts <alias> build debug`.
- **A command** is one shell line, or a list run in order.
- **Passing arguments on.** With `params: {passthrough: true}`, everything after the command name replaces `$@`: `xts <alias> build debug -j8`.
- **Descriptions** become the help text, so every runnable command gets one.
- Keys xts does not recognise are ignored, so a file can carry its own data alongside its commands.

The full example is [examples/hello_world.xts](https://github.com/rdkcentral/xts_core/blob/develop/examples/hello_world.xts).

## Aliases

xts runs a file only through an alias, so every run names its project. The alias can come from a URL, a file, or a folder of `.xts` files:

```bash
xts alias add ./build.xts --name cec            # a file
xts alias add https://example.com/tools.xts     # a URL; the name defaults from it
xts alias add ./cards --name team               # a folder: team/<file> for each
xts alias list                                  # each alias and where it came from
xts alias refresh cec                           # fetch or copy it again from its source
xts alias remove cec
xts cec --help                                  # what this alias can do
```

xts keeps a copy of each file, so after you edit one, `xts alias refresh <name>` picks up the change. A command file published at a URL is how a team shares commands: everyone adds the same link, and a refresh brings them all up to date.

## Writing and checking a file

```bash
xts create                  # write a new file, step by step
xts validate build.xts      # report syntax and structure problems before you share it
xts demo                    # an interactive tour
```

Python plugins extend xts itself; the allocator client, which books a box to run on, is one ([plugins](https://github.com/rdkcentral/xts_core/tree/develop/src/xts_core/plugins)).

## The xts skill

[skills/xts](https://github.com/rdkcentral/xts_core/tree/develop/skills/xts) teaches your AI CLI tool to use xts: to find a project's commands through its alias, run them from the right directory with their own run directory, pass arguments through, and write and validate a `.xts` file. Its worked case is a project's test suites, the commonest use, but the same rules hold for any command.

Install it with the core set below, or copy the folder into `~/.agents/skills/`.

## The core skills

The core skills are what every RDK engineer's AI CLI tool should know, the xts skill among them. They install with xts, from a command file kept in ut-core, the source of truth for the set: [skills/core.xts](https://github.com/rdkcentral/ut-core/blob/develop/skills/core.xts). The set, what each teaches, and how to add one are in [ut-core's skills README](https://github.com/rdkcentral/ut-core/tree/develop/skills).

```bash
xts alias add https://raw.githubusercontent.com/rdkcentral/ut-core/develop/skills/core.xts --name core
xts core skills install               # all, from their listed links
xts core skills status                # each skill: ok, moved, missing or unreachable
xts core check                        # print each skill that has moved or is missing
xts core skills update                # update only what has moved or is missing
xts core skills install xts@2.1.0     # one, at another tag or branch
xts core skills install xts@pull/111  # one, from a pull request
```

Skills go into `~/.agents/skills`, and into your AI CLI tool's own skills folder where it keeps one. Each copy records the commit it came from. `xts alias refresh core` picks up skills added to the set since.

**Using your own.** Any core skill can be replaced with your own copy, from a link or a folder on your machine, and you can add skills of your own the same way:

```bash
xts core skills use xts ~/my-skills/xts   # your copy instead of ours
xts core skills use ut-raft off           # skip one
xts core skills use team-rules https://github.com/<you>/<repo>/tree/develop/skills/team-rules  # add one
xts core skills reset xts                 # back to ours (reset alone: all)
xts core skills update
```

Your choices are kept in `~/.config/xts/core-skills.list`, one `name link-or-folder` (or `name off`) per line, so updates never undo them. A folder you edit counts as moved, so `update` copies your changes in. A skill folder that xts did not install is never overwritten.
