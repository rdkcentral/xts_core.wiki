xts is a framework for commands. You write the commands a project needs in a `.xts` file, in plain YAML, add the file as an alias, and run them by name: `xts <alias> <group> <command>`. Testing is one use; building, flashing a box, setting up a machine and installing agent skills are others. Whatever the commands do, everyone runs them the same way, and `--help` at any level shows what is there.

This page covers what xts gives you, and the skills that teach your AI CLI tool to use it.

```mermaid
flowchart LR
    you(["You, CI or<br/>your AI CLI tool"]) -- "xts cec build debug -j8" --> xts{{"<b>xts</b><br/>finds the alias,<br/>walks the menu"}}
    xts -- reads --> card["<b>build.xts</b><br/>build<br/>├ debug<br/>└ clean"]
    xts -- runs --> run["make#nbsp;DEBUG=1#nbsp;#8209;j8<br/><i>in your current directory</i>"]
    classDef person fill:#2e6db4,stroke:#1d4a7a,color:#ffffff
    classDef xts fill:#e0a526,stroke:#a3771a,color:#1a1a1a
    classDef card fill:#fdf3dc,stroke:#a3771a,color:#1a1a1a
    classDef tool fill:#3d8b5f,stroke:#265a3d,color:#ffffff
    classDef brick fill:#b5482f,stroke:#7a2e1c,color:#ffffff
    classDef store fill:#5f6b7a,stroke:#3c4550,color:#ffffff
    class you person
    class xts xts
    class card card
    class run tool
```

## One framework, many jobs

```mermaid
flowchart TB
    xts{{"<b>xts</b><br/>one way to run commands"}}
    xts --> t["<b>test.xts</b><br/>test core · test list"]
    xts --> b["<b>build.xts</b><br/>build debug · build clean"]
    xts --> a["<b>allocator</b><br/>book a box · release it"]
    xts --> k["<b>core.xts</b><br/>skills install · update · use"]
    t --> tt["pytest, ut-core suites"]
    b --> bb["make, cmake, sc docker"]
    a --> aa["the allocator server"]
    k --> kk["git, into your skills folder"]
    classDef person fill:#2e6db4,stroke:#1d4a7a,color:#ffffff
    classDef xts fill:#e0a526,stroke:#a3771a,color:#1a1a1a
    classDef card fill:#fdf3dc,stroke:#a3771a,color:#1a1a1a
    classDef tool fill:#3d8b5f,stroke:#265a3d,color:#ffffff
    classDef brick fill:#b5482f,stroke:#7a2e1c,color:#ffffff
    classDef store fill:#5f6b7a,stroke:#3c4550,color:#ffffff
    class xts xts
    class t,b,a,k card
    class tt,bb,aa,kk tool
```

Each card is only YAML naming commands; what the commands do is up to the card. The same handful of xts commands (`alias`, `--help`, `validate`) work on all of them.

## A command file

```mermaid
flowchart LR
    g["<b>build:</b><br/>a group:<br/>becomes a menu"]
    c1["<b>debug:</b><br/>command: make#nbsp;DEBUG=1#nbsp;$@<br/>passthrough: true"]
    c2["<b>clean:</b><br/>command: a list"]
    r1(["xts#nbsp;cec#nbsp;build#nbsp;debug#nbsp;#8209;j8<br/>runs<br/>make#nbsp;DEBUG=1#nbsp;#8209;j8"])
    r2(["xts#nbsp;cec#nbsp;build#nbsp;clean<br/>runs<br/>make#nbsp;clean, then rm#nbsp;#8209;rf#nbsp;out"])
    g --> c1 --> r1
    g --> c2 --> r2
    classDef person fill:#2e6db4,stroke:#1d4a7a,color:#ffffff
    classDef xts fill:#e0a526,stroke:#a3771a,color:#1a1a1a
    classDef card fill:#fdf3dc,stroke:#a3771a,color:#1a1a1a
    classDef tool fill:#3d8b5f,stroke:#265a3d,color:#ffffff
    classDef brick fill:#b5482f,stroke:#7a2e1c,color:#ffffff
    classDef store fill:#5f6b7a,stroke:#3c4550,color:#ffffff
    class g xts
    class c1,c2 card
    class r1,r2 tool
```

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
- **A setup command.** A top-level `on_add: <group> <command>` names a command to run straight after the file is added or refreshed as an alias. xts shows it and asks first; `--yes` on `alias add` or `alias refresh` runs it without asking, and with no terminal xts prints it instead ([#122](https://github.com/rdkcentral/xts_core/issues/122)).
- Keys xts does not recognise are ignored, so a file can carry its own data alongside its commands.

The full example is [examples/hello_world.xts](https://github.com/rdkcentral/xts_core/blob/develop/examples/hello_world.xts).

## Aliases

xts runs a file only through an alias, so every run names its project. The alias can come from a URL, a file, or a folder of `.xts` files:

```mermaid
flowchart LR
    url["A URL<br/>https://…/tools.xts"] --> add
    f["A file<br/>./build.xts"] --> add
    dir["A folder<br/>./cards/*.xts"] --> add
    add{{"<b>xts alias add</b>"}} --> cache[("Your copy<br/>~/.xts/cache")]
    add --> names["Alias names<br/>cec · tools · team/&lt;file&gt;"]
    names --> runit(["xts &lt;name&gt; …"])
    cache --> runit
    refresh{{"<b>xts alias refresh</b>"}} -. fetches or copies again .-> cache
    url -. source .-> refresh
    classDef person fill:#2e6db4,stroke:#1d4a7a,color:#ffffff
    classDef xts fill:#e0a526,stroke:#a3771a,color:#1a1a1a
    classDef card fill:#fdf3dc,stroke:#a3771a,color:#1a1a1a
    classDef tool fill:#3d8b5f,stroke:#265a3d,color:#ffffff
    classDef brick fill:#b5482f,stroke:#7a2e1c,color:#ffffff
    classDef store fill:#5f6b7a,stroke:#3c4550,color:#ffffff
    class url,f,dir card
    class add,refresh xts
    class cache store
    class names tool
    class runit person
```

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

```mermaid
flowchart LR
    core["<b>ut-core skills/core.xts</b><br/>one line per skill:<br/>name + link"]
    mine["<b>~/.config/xts/core-skills.list</b><br/>your own copies,<br/>skips and additions"]
    xts{{"<b>xts core skills install</b><br/>fetches each with git"}}
    s1["xts_core<br/>skills/xts"]
    s2["ut-raft<br/>pull/70"]
    s3["your repo<br/>or folder"]
    dest[("~/.agents/skills<br/>+ your AI CLI tool's folder")]
    agent(["Your AI CLI tool"])
    core --> xts
    mine -- wins over --> xts
    s1 --> xts
    s2 --> xts
    s3 --> xts
    xts --> dest --> agent
    classDef person fill:#2e6db4,stroke:#1d4a7a,color:#ffffff
    classDef xts fill:#e0a526,stroke:#a3771a,color:#1a1a1a
    classDef card fill:#fdf3dc,stroke:#a3771a,color:#1a1a1a
    classDef tool fill:#3d8b5f,stroke:#265a3d,color:#ffffff
    classDef brick fill:#b5482f,stroke:#7a2e1c,color:#ffffff
    classDef store fill:#5f6b7a,stroke:#3c4550,color:#ffffff
    class core,mine card
    class xts xts
    class s1,s2,s3 brick
    class dest store
    class agent person
```

```bash
xts alias add https://raw.githubusercontent.com/rdkcentral/ut-core/develop/skills/core.xts --name core --yes  # add the alias and install them all
xts core skills install               # all again, from their listed links
xts core skills status                # each skill: ok, moved, missing or unreachable
xts core check                        # print each skill that has moved or is missing
xts core skills update                # update only what has moved or is missing
xts core skills install xts@2.1.0     # one, at another tag or branch
xts core skills install xts@pull/111  # one, from a pull request
```

Skills go into `~/.agents/skills`, and into your AI CLI tool's own skills folder where it keeps one. Each copy records the commit it came from. The core card names `skills update` as its setup command, so adding the alias installs the set, and `xts alias refresh core` installs any skills added since. Without `--yes`, xts asks first; with an xts older than [#122](https://github.com/rdkcentral/xts_core/issues/122), run `xts core skills install` yourself.

**Using your own.** Any core skill can be replaced with your own copy, from a link or a folder on your machine, and you can add skills of your own the same way:

```bash
xts core skills use xts ~/my-skills/xts   # your copy instead of ours
xts core skills use ut-raft off           # skip one
xts core skills use team-rules https://github.com/<you>/<repo>/tree/develop/skills/team-rules  # add one
xts core skills reset xts                 # back to ours (reset alone: all)
xts core skills update
```

Your choices are kept in `~/.config/xts/core-skills.list`, one `name link-or-folder` (or `name off`) per line, so updates never undo them. A folder you edit counts as moved, so `update` copies your changes in. A skill folder that xts did not install is never overwritten.
