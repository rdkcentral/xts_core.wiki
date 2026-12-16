# xts: one handle for every brick

![xts: one front door to testing](https://raw.githubusercontent.com/wiki/rdkcentral/rdk-halif-aidl/images/brick-model/p62-xts-front-door.png)

Every brick in RDK (a HAL, a test framework, a tool, the device allocator) is built, tested and run its own way: one uses `make`, another a Python script, a third needs a box booked first. Each brick carries a card, its `.xts` file, that names its commands in plain words and says what each one runs. xts reads the card and runs the command. You learn one tool, not one per brick, and people, CI and AI assistants all run a brick the same way.

New to testing in RDK? Start with [Testing from the bottom up](Testing-from-the-bottom-up): the test levels, the tools, what is expected of you, and how an assistant writes the test plan and suites with you.

## How it fits together

```mermaid
flowchart TB
    you(["You, CI or an assistant"]) -- "xts cec test l1" --> xts{{"<b>xts</b><br/>reads the card, runs the command"}}
    xts --> b1["<b>HDMI-CEC brick</b><br/>card test.xts:<br/>build · test l1 · test l2"]
    xts --> b2["<b>Audio brick</b><br/>card test.xts:<br/>build · test l1 · test l3"]
    xts --> b3["<b>Allocator</b><br/>card allocator.xts:<br/>alloc · release_me"]
    classDef brick fill:#b5482f,stroke:#7a2e1c,color:#ffffff
    class b1,b2,b3 brick
```

One test run, end to end: xts books a device through the allocator, the test host drives the suite, and the suite tests the brick on the device.

![The big picture: one test run, end to end](https://raw.githubusercontent.com/wiki/rdkcentral/rdk-halif-aidl/images/brick-model/p61-big-picture.png)

## Install

You need Linux and Python 3.10 or later.

```bash
uv tool install git+https://github.com/rdkcentral/xts_core.git@master
xts --help
```

No `uv`? Use `pipx install git+https://github.com/rdkcentral/xts_core.git@master` instead. Every other way to install, upgrade and remove xts is on [Install and usage](XTS-Core-%E2%80%94-Install-&-Usage).

To upgrade, run the same `uv tool install` line with `--reinstall`.

## Your first commands

A card is a short YAML file:

```yaml
build:
  description: Build the HDMI-CEC test suites
  command: ./build.sh linux
test:
  description: Run the HDMI-CEC test suites
  l1:
    description: Every function, good and bad inputs
    command: ./bin/hal_test -b -e 1
```

Pick a card up once, under a short name, from a file or a URL, then use it:

```bash
xts alias add test.xts --name cec   # pick up the card
xts cec --help                       # what this brick can do
xts cec build
xts cec test l1
xts alias list                       # the cards you hold
xts validate test.xts                # check a card before you share it
xts create                           # write a new card, step by step
```

## The core skills

Your AI assistant (GitHub Copilot, Claude) learns how to use each brick from short skills. Install the RDK core set once:

```bash
xts alias add https://raw.githubusercontent.com/wiki/rdkcentral/xts_core/xts-core-skills.xts --name core
xts core skills install
```

The list is on [Core skills](xts%E2%80%90core%E2%80%90skills).

## Pages

| Page | For |
| --- | --- |
| [Testing from the bottom up](Testing-from-the-bottom-up) | Testing in RDK, from the first test to an assistant writing the suites |
| [Install and usage](XTS-Core-%E2%80%94-Install-&-Usage) | Every install option, the `.xts` file in full, aliases and troubleshooting |
| [Core skills](xts%E2%80%90core%E2%80%90skills) | The skills for AI assistants, and keeping them current |
