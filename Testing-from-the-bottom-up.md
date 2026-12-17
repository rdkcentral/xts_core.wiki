# Testing from the bottom up

For an engineer new to testing in RDK: what a test suite is, what each level checks, which tools you use, what is expected of you, and how your AI CLI tool writes the plan and the tests with you. The rules behind it are in [Whitepaper: Test strategy in the Brick Model](https://github.com/rdkcentral/rdk-halif-aidl/wiki/Whitepaper:-Test-strategy-in-the-Brick-Model-%E2%80%94-a-failure-becomes-a-brick-test); this guide shows how to work with them.

Parts marked **planned** are not built yet; each links the ticket that builds it.

## The test ladder

```mermaid
flowchart BT
    L1["<b>L1 · Functions</b><br/>each function of one component,<br/>good and bad inputs"]
    L2["<b>L2 · Module</b><br/>the component working as a whole"]
    L3["<b>L3 · Stimulus</b><br/>the component reacting to<br/>something outside: a key, a cable, a signal"]
    L4["<b>L4 · Together</b><br/>several components, or a whole layer:<br/>interoperation, speed, memory, limits"]
    L5["<b>L5 · User experience</b><br/>the product as the customer uses it"]
    subgraph code["Lives with the component's code"]
        direction BT
        L1 --> L2 --> L3
    end
    subgraph own["Its own test repository"]
        L4
    end
    subgraph product["Outside the codebase"]
        L5
    end
    code --> own --> product
    classDef tool fill:#3d8b5f,stroke:#265a3d,color:#ffffff
    classDef lvl4 fill:#e0a526,stroke:#a3771a,color:#1a1a1a
    classDef person fill:#2e6db4,stroke:#1d4a7a,color:#ffffff
    class L1,L2,L3 tool
    class L4 lvl4
    class L5 person
    style code fill:#3d8b5f2e,stroke:#3d8b5f
    style own fill:#e0a5262e,stroke:#a3771a
    style product fill:#2e6db42e,stroke:#2e6db4
```

Each rung adds more around the component. Take an HDMI-CEC HAL as the example:

| Level | It checks | HDMI-CEC example | Who writes it | When it runs |
| --- | --- | --- | --- | --- |
| L1 | Each function, with valid, invalid and limit values | `open()` with a null handle fails as documented | The component's engineers | Every build that touches the component |
| L2 | The component as a module | Open, add a logical address, send a message, close | The component's engineers | Every build that touches the component |
| L3 | A reaction to an outside stimulus | A TV on the other end of the cable answers a poll; a decoder plays a pre-generated test stream | The component's engineers, driving the stimulus through ut-raft | Every build that touches the component, on a box with the stimulus |
| L4 | Components together | CEC and the display HAL agree on what is connected | The group's or layer's engineers | When a component of the group changes version, and at release |
| L5 | What the customer sees | The TV switches input when the box wakes | Image assembly | At the wall and product gates |

L1 to L3 test one component and assume nothing about any other. L4 is the first level where components meet, so an L4 suite tests more than one repository and lives in its own. The audio and video L4 suites live in [rdkcentral/rdk-halif-test-L4-Vendor](https://github.com/rdkcentral/rdk-halif-test-L4-Vendor).

Media tests at L3 and L4 play pre-generated test streams, so every box plays the same input and the expected frame counts are known in advance. The streams are made by the stream generator in [rdkcentral/rdk-halif-aidl-unified-vts](https://github.com/rdkcentral/rdk-halif-aidl-unified-vts/blob/main/tools/Stream_Generator.py) (`tools/Stream_Generator.py`), which also makes the error streams. Each suite's `streams_config` files name the streams it plays.

## The tools

```mermaid
flowchart LR
    you(["You, CI,<br/>or your AI CLI tool"])
    xts["<b>xts</b><br/>one command runner"]
    tx["test.xts<br/>in the repo"]
    alloc["<b>XTS allocator</b><br/>books a device"]
    host["<b>ut-raft + python_raft</b><br/>on the test host:<br/>console, power, stimulus"]
    box["<b>Suite binary</b><br/>ut-core + ut-control<br/>on the device"]
    res[("Results file<br/>test-results/1")]
    you --> xts
    xts -- reads --> tx
    xts --> alloc
    xts --> host
    host -- drives --> box
    box -- writes --> res
    classDef person fill:#2e6db4,stroke:#1d4a7a,color:#ffffff
    classDef xts fill:#e0a526,stroke:#a3771a,color:#1a1a1a
    classDef card fill:#fdf3dc,stroke:#a3771a,color:#1a1a1a
    classDef tool fill:#3d8b5f,stroke:#265a3d,color:#ffffff
    classDef brick fill:#b5482f,stroke:#7a2e1c,color:#ffffff
    classDef store fill:#5f6b7a,stroke:#3c4550,color:#ffffff
    class you person
    class xts xts
    class tx card
    class alloc,host tool
    class box brick
    class res store
```

| Tool | What it does for you |
| --- | --- |
| [ut-core](https://github.com/rdkcentral/ut-core) | The framework you write tests in: CUnit for C, GoogleTest for C++. You register suites and tests, and check results with `UT_ASSERT_*`. |
| [ut-control](https://github.com/rdkcentral/ut-control) | Lets a test be driven and checked from outside the binary, and reads a device's profile (what this box supports). |
| [ut-raft](https://github.com/rdkcentral/ut-raft) | Drives a suite binary's menu over the box's console, and the stimulus for L3 tests. |
| [python_raft](https://github.com/rdkcentral/python_raft) | Racks, slots, consoles, power, remote control and capture, from one rack config. It is the master runner when a suite runs many times. |
| [xts](https://github.com/rdkcentral/xts_core) | One way to run everything: a repo's `test.xts` names its build and test commands, and `xts <alias> <command>` runs them the same way for people, CI and your AI CLI tool. |
| [XTS allocator](https://github.com/rdkcentral/xts_allocator_server) | Books a test device, and gives it back. |

Every run writes one results file, `test-results/1`, whatever the backend or level, and prints where it is. Read it with `ut-results summary`, not by reading console output. Lands with [PR #283](https://github.com/rdkcentral/ut-core/pull/283) for [Feature: Common results: schema, -r output on both backends, results commands, flaky tests](https://github.com/rdkcentral/ut-core/issues/273).

## xts: one handle for every brick

```mermaid
flowchart TB
    you(["You, CI or your AI CLI tool"]) -- "xts cec test l1" --> xts{{"<b>xts</b><br/>reads the card, runs the command"}}
    xts --> b1["<b>HDMI-CEC brick</b><br/>card test.xts:<br/>build · test l1 · test l2"]
    xts --> b2["<b>Audio brick</b><br/>card test.xts:<br/>build · test l1 · test l3"]
    xts --> b3["<b>Allocator</b><br/>card allocator.xts:<br/>alloc · release_me"]
    class b1,b2,b3 brick
    classDef person fill:#2e6db4,stroke:#1d4a7a,color:#ffffff
    classDef xts fill:#e0a526,stroke:#a3771a,color:#1a1a1a
    class you person
    class xts xts
    classDef brick fill:#b5482f,stroke:#7a2e1c,color:#ffffff
```

Every brick is built and tested its own way: one uses `make`, another a Python script, a third needs a box booked first. Each brick carries a card, its `.xts` file, that names its commands in plain words and says what each one runs. xts reads the card and runs the command. You learn one tool, not one per brick, and you, CI and your AI CLI tool all run a brick the same way.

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

Pick a card up once, under a short name, from a file or a URL:

```bash
xts alias add test.xts --name cec
xts cec              # lists what this brick can do
xts cec build
xts cec test l1
```

xts checks once a day that the cards you hold are still current, and tells you when one has moved on.

## What is expected of you

| Rule | Why |
| --- | --- |
| Tests check the specification, not what the code happens to do | A test copied from the code passes on a bug. The specification says what the interface must do. |
| A change that adds code adds its tests, in the same pull request | Untested code cannot merge. |
| Run the suites your change touches, through xts, before asking for review | The reviewer and CI trust your run; the whole suite runs at a release. |
| A skipped test or a missing tool is a failure | A skip hides a gap as well as a failure does. |
| Tests are repeatable: fixed data, no real network, stand-ins for what the component calls | A test that passes only sometimes proves nothing. |
| A failure found later becomes a test at the lowest level that can catch it | A fault found once is then checked for ever. |
| What a run finds wrong is fixed on your branch | A failing, flaky or skipped test is not left for someone else. |

## From code to test suites

```mermaid
flowchart TD
    A["1 · Spec<br/><i>AI CLI tool drafts it</i>"] --> B{"2 · Review<br/><i>you approve it</i>"}
    B -- changes --> A
    B -- approved --> C["3 · Scaffold<br/><i>xts ut scaffold</i>"]
    C --> D["4 · Fill in the tests<br/><i>AI CLI tool writes, you review</i>"]
    D --> E["5 · Check<br/><i>xts ut spec check</i>"]
    E -- gaps --> D
    E -- complete --> F["6 · Run<br/><i>xts ut test</i>"]
    F -- fails --> D
    F -- passes --> G(["Pull request"])
    classDef ai fill:#7b4fb3,stroke:#4f2f78,color:#ffffff
    classDef person fill:#2e6db4,stroke:#1d4a7a,color:#ffffff
    classDef tool fill:#3d8b5f,stroke:#265a3d,color:#ffffff
    classDef xts fill:#e0a526,stroke:#a3771a,color:#1a1a1a
    class A,D ai
    class B,G person
    class C,E tool
    class F xts
```

| Step | What happens | Done by | Status |
| --- | --- | --- | --- |
| 1. Spec | A test spec (`test-spec.yaml`) lists every behaviour to test, each with an ID, a level and where it came from: the interface documentation, the interface itself, or what the running code was seen to do. | Your AI CLI tool, from the docs, headers and code | **Planned:** [Feature: Test spec: format, generation skill and spec check](https://github.com/rdkcentral/ut-core/issues/285) |
| 2. Review | You read the spec. A behaviour taken only from running code is unapproved until you confirm it is what the specification wants, not a bug being written down as correct. | You | |
| 3. Scaffold | Folders, `test.xts`, empty suites and tests named after the behaviour IDs, and mocks for L1. L4 is written into its own repository. Running it again never overwrites a test you filled in. | A script | **Planned:** [Feature: Scaffold test suites and mocks from a test spec](https://github.com/rdkcentral/ut-core/issues/286) |
| 4. Fill in | Each empty test gets its steps and checks, from the behaviour in the spec. | Your AI CLI tool, then you | |
| 5. Check | Every behaviour has a test at its level, and every test has a behaviour. | A script | **Planned:** [#285](https://github.com/rdkcentral/ut-core/issues/285) |
| 6. Run | Build and run the suites; the results file says what passed. | xts | Available through each repo's `test.xts` |

The spec is the plan. A reviewer reads the spec to see what is tested and why, rather than reading every test.

Until steps 1, 3 and 5 land, start from the [test specification templates](https://github.com/rdkcentral/ut-core/tree/develop/docs/pages) and [`scripts/autogenerate_skeletons.sh`](https://github.com/rdkcentral/ut-core/blob/develop/scripts/autogenerate_skeletons.sh), which makes empty suites from a header.

## Working with your AI CLI tool

```mermaid
sequenceDiagram
    box rgba(46,109,180,0.22) You
    actor You
    end
    box rgba(123,79,179,0.22) Your AI CLI tool
    participant AI as AI CLI tool
    end
    box rgba(224,165,38,0.22) Scripts, through xts
    participant X as xts
    end
    You->>AI: Write the test spec for this module
    AI->>AI: reads docs, headers, code<br/>(the ut-spec skill)
    AI-->>You: test-spec.yaml
    You->>You: review, approve observed behaviours
    You->>X: xts ut scaffold --levels L1-L3
    X-->>You: suites, test.xts, mocks
    You->>AI: Fill in the tests from the spec
    AI-->>You: tests
    You->>X: xts ut spec check, then xts ut test
    X-->>You: gaps, results file
```

Your AI CLI tool does the work that needs judgement: reading what a module is for and writing checks for it. The scripts do the work that must come out the same every time: layout, mocks, checking and running. xts never calls an AI itself, so it works with whichever AI CLI tool you already use, already signed in.

| Your AI CLI tool does | You do |
| --- | --- |
| Drafts the spec from the documentation, headers and code | Approve every behaviour taken from running code |
| Fills in the tests from the spec | Read each test against its behaviour: does it check what the spec says? |
| Runs the suites through xts and reads the results file | Decide whether a failure is the test or the code |
| Explains a failure | Own the pull request |

Your AI CLI tool learns how through skills: short instructions it loads when the task needs them. Install the core set once:

```bash
xts alias add https://raw.githubusercontent.com/rdkcentral/ut-core/develop/skills/core.xts --name core --yes
```

Adding the alias installs the skills; without `--yes` it asks first. With an xts older than [#122](https://github.com/rdkcentral/xts_core/issues/122), run `xts core skills install` after it.

`xts core check` tells you when an installed skill has moved on; `xts core skills update` brings it up to date. The set lives in [ut-core's skills](https://github.com/rdkcentral/ut-core/tree/develop/skills); how to install, update and use your own is on the [core skills page](https://github.com/rdkcentral/xts_core/wiki/xts%E2%80%90core%E2%80%90skills). The ut-core skills are **planned:** [Task: Agent skills: ut-core and rdk-engineering](https://github.com/rdkcentral/ut-core/issues/284).

Ask in plain words, and name the module: "Write the test spec for the HDMI-CEC HAL in this repo", "Fill in the L1 tests for `open` and `close` from the spec", "Run the L1 suite and tell me what failed".

## Stand-ins for what a component calls

```mermaid
flowchart LR
    T["L1 test"] --> C["Component<br/>under test"]
    C --> M["Mock of what it calls<br/>(driver, library, other HAL)"]
    T -. "sets return values,<br/>checks the calls" .-> M
    classDef tool fill:#3d8b5f,stroke:#265a3d,color:#ffffff
    classDef brick fill:#b5482f,stroke:#7a2e1c,color:#ffffff
    classDef mock fill:#e4e7eb,stroke:#5f6b7a,stroke-dasharray:4 3,color:#1a1a1a
    class T tool
    class C brick
    class M mock
```

At L1 a component is tested on its own, so what it calls is replaced by a mock. A mock returns what the test tells it to, and records how it was called, so the test can check the component called it correctly.

| Language | Mocks | Status |
| --- | --- | --- |
| C++ | GoogleMock through [`include/ut_gmock.h`](https://github.com/rdkcentral/ut-core/blob/develop/include/ut_gmock.h); [`scripts/autogenerate_gmock.sh`](https://github.com/rdkcentral/ut-core/blob/develop/scripts/autogenerate_gmock.sh) makes mocks from a header | Available |
| C | Expectation mocks with `UT_MOCK_*` | **Planned:** [Feature: C-path expectation mocking for the CUnit variant (evaluate CMock vs FFF)](https://github.com/rdkcentral/ut-core/issues/257) |

From L2 up the real components are used, so no mocks.

## Words

| Word | Meaning |
| --- | --- |
| Test | One check of one behaviour: set up, act, assert. |
| Suite | A group of tests at one level, built into one binary. |
| Assertion | The line that decides pass or fail: `UT_ASSERT_EQUAL(result, 0)`. |
| Test spec | The plan: every behaviour to test, with its ID, level and source. |
| Mock | A stand-in for something the component calls, controlled by the test. |
| Stimulus | Something outside the box an L3 test needs: a key press, a cable, a signal, a test stream. |
| Test stream | A pre-generated audio or video file with known frame counts, played by L3 and L4 media tests. |
| Profile | A file saying what a particular device supports, read by the tests so one suite works on every device. |
| Coverage | Which lines of the code the tests ran. It shows what no test reached, not whether the tests are right. |
| Brick | A built, versioned component; see [Whitepaper: The Brick Model](https://github.com/rdkcentral/rdk-halif-aidl/wiki/Whitepaper:-The-Brick-Model-%E2%80%94-how-the-RDK-stack-is-built,-versioned,-tested-and-released). |
