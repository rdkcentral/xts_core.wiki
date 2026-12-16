How to install xts, write an `.xts` card, and use aliases. What xts is for, with pictures, is on [Home](Home).

## Install

```mermaid
flowchart LR
    A{"uv installed?"} -- yes --> U["uv tool install …@master"]
    A -- no --> B{"pipx installed?"}
    B -- yes --> P["pipx install …@master"]
    B -- no --> V["pip install …@master<br/>then xts-install"]
    U --> C["xts --help"]
    P --> C
    V --> C
    classDef ask fill:#fdf3dc,stroke:#a3771a,color:#1a1a1a
    classDef tool fill:#3d8b5f,stroke:#265a3d,color:#ffffff
    classDef xts fill:#e0a526,stroke:#a3771a,color:#1a1a1a
    class A,B ask
    class U,P,V tool
    class C xts
```

You need Linux and Python 3.10 or later. `@master` is the latest release; pin a tag such as `@2.0.0` for CI, so a run is the same tomorrow.

| Tool | Install | Upgrade | Remove |
| --- | --- | --- | --- |
| uv (recommended) | `uv tool install git+https://github.com/rdkcentral/xts_core.git@master` | the same, with `--reinstall` | `uv tool uninstall xts` |
| pipx | `pipx install git+https://github.com/rdkcentral/xts_core.git@master` | the same, with `--force` | `pipx uninstall xts` |
| pip | `pip install git+https://github.com/rdkcentral/xts_core.git@master`, then `xts-install` | the same two commands | `pip uninstall xts` and remove `~/.xts/bin` |

uv and pipx put `xts` on your PATH. With plain pip, `xts-install` places it in `~/.xts/bin`; add that to your PATH:

```bash
echo 'export PATH="$HOME/.xts/bin:$PATH"' >> ~/.bashrc
```

Check it worked:

```bash
xts --help
```

## Anatomy of an `.xts` card

Each top-level key is a group; each key under it is a command or a further group. A command has a `command` (one line, or a list run in order) and a `description`, shown by `xts --help`. Comment generously: the card is how the next person learns the brick.

```yaml
run:
  description: "Run a command."
  # xts run hello_world
  hello_world:
    description: print hello world in stdout
    command: echo "hello world"
  # xts run echo_passthrough a b c  →  echo a b c
  echo_passthrough:
    description: Print all arguments passed after echo_passthrough.
    command: echo $@
    params:
      passthrough: true   # $@ becomes every argument after the command name
  example:
    description: "Example of how nested commands work."
    # xts run example list  →  runs each line in turn
    list:
      description: "Run a list of commands"
      command:
        - echo "These"
        - echo "are"
        - echo "separate"
```

The full example is [`examples/hello_world.xts`](https://github.com/rdkcentral/xts_core/blob/master/examples/hello_world.xts). Check a card before you share it with `xts validate <file>`, or write one step by step with `xts create`.

## Aliases

```mermaid
flowchart LR
    F["test.xts<br/>(file, folder or URL)"] -- "xts alias add … --name cec" --> A[("your aliases")]
    A -- "xts cec test l1" --> R["runs the command<br/>from the card"]
    classDef card fill:#fdf3dc,stroke:#a3771a,color:#1a1a1a
    classDef store fill:#5f6b7a,stroke:#3c4550,color:#ffffff
    classDef tool fill:#3d8b5f,stroke:#265a3d,color:#ffffff
    class F card
    class A store
    class R tool
```

An alias is a card you have picked up under a short name. xts keeps a copy, so the alias works from any folder.

```bash
xts alias add test.xts --name cec          # from a file
xts alias add https://…/test.xts --name cec  # or from a URL
xts alias list                             # the cards you hold
xts alias refresh cec                      # fetch the card again from where it came from
xts alias remove cec                       # drop it
```

Then run its commands by name, one word per level of the card:

```bash
xts cec --help           # what this card can do
xts cec test l1          # run test → l1
xts cec test --help      # the commands under test
```

## Commands

| Command | Does |
| --- | --- |
| `xts <alias> …` | Runs a command from that alias's card |
| `xts alias add / list / refresh / remove` | Manages aliases |
| `xts validate <file>` | Checks an `.xts` file and reports what is wrong |
| `xts create` | Writes a new `.xts` file, asking as it goes |
| `xts demo` | A short interactive tour |

## Troubleshooting

| Problem | Fix |
| --- | --- |
| `xts: command not found` | uv or pipx: run `uv tool update-shell` or `pipx ensurepath` and open a new shell. pip: add `~/.xts/bin` to your PATH. |
| An alias is missing from `xts --help` | `xts alias list` shows what you hold; add it again if it is not there. |
| A card from a URL will not add | The URL must return the raw file (on GitHub, the `raw.githubusercontent.com` link), readable without signing in. |
| A command does nothing you expected | `xts validate` the card; YAML is strict about indentation. |
