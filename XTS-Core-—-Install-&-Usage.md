# XTS Core — Install & Usage

XTS turns **YAML (`.xts`) files** into a clean, discoverable CLI. This page shows how to install it safely on modern Ubuntu (isolated from system Python), generate your command list, and run real examples.

Instructions tested via (Ubuntu 22.04/24.04+)

---

## Versioning & Reproducibility

These examples use `@main` to track the latest code on the default branch:

```
git+https://github.com/rdkcentral/xts_core.git@main
```

For **reproducible CI**, pin to a release tag instead, e.g.:

```
git+https://github.com/rdkcentral/xts_core.git@1.4.0
```

Docs: [[uv](https://docs.astral.sh/uv/)](https://docs.astral.sh/uv/) · [[pipx](https://pypa.github.io/pipx/)](https://pypa.github.io/pipx/) · [[venv](https://docs.python.org/3/library/venv.html)](https://docs.python.org/3/library/venv.html)

---

## Install (choose one)

### Option A — uv (fast, isolated, **recommended**)

#### Install (with pre‑check)

```bash
# If 'uv' isn't installed, install it; otherwise skip
if ! command -v uv >/dev/null 2>&1; then
  echo "[xts] uv not found; installing..."
  curl -LsSf https://astral.sh/uv/install.sh | sh
  # refresh PATH for current shell if needed
  command -v uv >/dev/null 2>&1 || exec $SHELL -l
fi

# Install XTS as an isolated tool (track main)
uv tool install --python 3.11 "git+https://github.com/rdkcentral/xts_core.git@main"

# Check
xts --version
xts --help
```

#### Uninstall

```bash
uv tool uninstall xts
```

**Ephemeral run (no install):**

```bash
uvx --from "git+https://github.com/rdkcentral/xts_core.git@main" xts --help
```

---

### Option B — pipx

#### Install (with pre‑check)

```bash
if ! command -v pipx >/dev/null 2>&1; then
  sudo apt update
  sudo apt install -y python3 python3-venv python3-pip pipx
  pipx ensurepath    # adds ~/.local/bin to PATH
  command -v pipx >/dev/null 2>&1 || exec $SHELL -l
fi

# Install XTS from Git (track main)
pipx install "git+https://github.com/rdkcentral/xts_core.git@main"

# Or install from a local clone (run in repo root)
# pipx install .

# Sanity check
xts --version
xts --help
```

#### Upgrade (reinstall in place)

```bash
pipx install --force "git+https://github.com/rdkcentral/xts_core.git@main"
```

#### Uninstall

```bash
pipx uninstall xts
```

**Ephemeral run (no install):**

```bash
pipx run --spec "git+https://github.com/rdkcentral/xts_core.git@main" xts --help
```

---

### Option C — Classic venv (repo‑local)

#### Install

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -U pip
# From repo root (editable) or install from Git spec
pip install -e .  # OR: pip install "git+https://github.com/rdkcentral/xts_core.git@main"
xts --help
```

#### Uninstall

```bash
# If using a project-local venv, just remove it
deactivate 2>/dev/null || true
rm -rf .venv

# If you installed into a shared venv instead, uninstall there
# pip uninstall xts
```

> Tip: Prefer **uv** (or **pipx**) on Ubuntu to avoid mixing app tooling with system packages.

---

## Optional: Auto‑detect installer & run (uv → pipx → venv)

Place this at `scripts/get-xts.sh` to give devs a **zero‑setup** entry point. It prefers `uv`, then `pipx`, then a local `.venv`, and finally executes `xts` with your args.

```bash
#!/usr/bin/env bash
set -euo pipefail
REPO_SPEC="${XTS_REPO_SPEC:-git+https://github.com/rdkcentral/xts_core.git@main}"

if command -v xts >/dev/null 2>&1; then
  exec xts "$@"
fi

if command -v uv >/dev/null 2>&1; then
  uv tool install --python 3.11 "$REPO_SPEC"
  exec xts "$@"
fi

if command -v pipx >/dev/null 2>&1; then
  pipx install "$REPO_SPEC"
  exec xts "$@"
fi

# Try bootstrapping uv, then pipx
if ! command -v uv >/dev/null 2>&1; then
  echo "[xts] Installing uv..."
  curl -LsSf https://astral.sh/uv/install.sh | sh
  command -v uv >/dev/null 2>&1 || exec $SHELL -l || true
fi

if command -v uv >/dev/null 2>&1; then
  uv tool install --python 3.11 "$REPO_SPEC"
  exec xts "$@"
fi

if ! command -v pipx >/dev/null 2>&1; then
  echo "[xts] Installing pipx..."
  sudo apt update && sudo apt install -y python3 python3-venv python3-pip pipx
  pipx ensurepath || true
  command -v pipx >/dev/null 2>&1 || exec $SHELL -l || true
fi

if command -v pipx >/dev/null 2>&1; then
  pipx install "$REPO_SPEC"
  exec xts "$@"
fi

# Fallback: local venv
VENV="${XTS_VENV:-.venv}"
python3 -m venv "$VENV"
"$VENV/bin/pip" install -U pip
"$VENV/bin/pip" install "$REPO_SPEC" || "$VENV/bin/pip" install -e .
exec "$VENV/bin/xts" "$@"
```

```bash
chmod +x scripts/get-xts.sh
scripts/get-xts.sh --help
```

---

## Get your command list first

Before diving into individual commands, generate help from your current `.xts` files and aliases. Help output is derived from your YAML `description:` fields and any installed aliases.

```bash
# Top-level help (shows top keys from your .xts + any aliases)
xts --help

# Help for a specific top-level key (e.g., 'run' if your YAML has 'run:')
xts run --help

# Help for a nested path (lists children / flags under that branch)
xts run Suite --help
```

> If your top-level key is not `run`, substitute accordingly: e.g., `xts Suite --help`.

---

## Anatomy of an `.xts` file

A `.xts` file is YAML. **Top-level keys become your first CLI token**. In this example the top key is `run`, so you invoke paths as `xts run <Nested.Path>`.

```yaml
# examples/hello_world.xts
run:
  Hello:
    World:
      - echo: "Hello, world!"

  Suite:
    Smoke:
      steps:
        - echo: "Run smoke #1"
        - echo: "Run smoke #2"
```

```bash
xts run Hello.World          # Runs the single step under run → Hello → World
xts run Suite.Smoke          # Runs the 'Smoke' suite from this same file
```

---

## Aliases

Create human-friendly shortcuts that behave like **first‑class top‑level commands**.

```bash
# Create
xts alias add smoke run Suite.Smoke --repeat 2

# Use it like a built-in command
xts smoke
xts smoke --env LOG_LEVEL=debug   # extra args pass through

# Inspect & remove
xts alias list
xts alias remove smoke
```

---

## Commands (reference)

### Executing commands (YAML path)

XTS turns keys in your `.xts` file into CLI path segments. The first token after `xts` is the **top‑level key** from your config.

```bash
# If your top-level key is 'run'
xts run Hello.World
xts run Suite.Smoke --repeat 3 --param RETRIES=2 --env LOG_LEVEL=debug

# If your top-level key is 'Suite'
xts Suite Smoke --repeat 3
```

### `list`

List runnable items derived from your `.xts` definitions.

```bash
xts list           # list everything
xts run --help     # help under a specific branch (example with 'run')
```

### `start`

Discover/refresh tests for supported projects.

```bash
xts start
```

### Remote configs — `add config` and running from URLs

Register and consume remote `.xts` files. **You still supply the YAML path**, starting with that file’s top-level key.

```bash
# Register a remote config under a friendly name
xts add config rdk-smoke https://raw.githubusercontent.com/<org>/<repo>/master/ci/rdk_smoke.xts

# Use it (top-level key may vary)
xts run Suite.Smoke --config rdk-smoke    # if top-level is 'run'
# or
oxts Suite Smoke --config rdk-smoke        # if top-level is 'Suite'

# Or run directly from a URL (no registration)
xts run Suite.Smoke --file https://raw.githubusercontent.com/<org>/<repo>/path/to/file.xts
```

### Device allocator — `allocate`

Integrates with the **XTS Allocator Server** to find and book shared test hardware.

```bash
# One-time setup
xts allocate --add_server "desk_allocator" https://<allocator-host>:9000

# Search for a device for the next 24 hours
xts allocate --search "device42" --period 24h
```

---

## Troubleshooting

* **`xts: command not found`** — ensure your install method added a tool shim to PATH (uv/pipx) or that your venv is active.
* **Nothing shows up in `xts --help`** — confirm there’s at least one valid `.xts` file in the current directory (and that it’s valid YAML).
* **Remote config fails** — ensure the URL returns raw YAML and is accessible without auth prompts.
* **Allocator errors** — verify server URL, any auth, and network access.

---

## Why XTS is Awesome (aka the Rave Section 🎉)

* **Zero-boilerplate CLI**: drop YAML, get commands.
* **Discoverable & reviewable**: `description:` shows in help; YAML diffs clean in PRs.
* **Aliases** tame long incantations into simple verbs.
* **Remote configs** let you run standard suites straight from Git.
* **Allocator integration** ends device tug-of-war.
* **CI-friendly**: deterministic plans (`--dry-run`), param/env injection, stdout-first logging.