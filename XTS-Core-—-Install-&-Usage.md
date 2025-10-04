# XTS Core — Install & Usage

XTS turns **YAML (`.xts`) files** into a clean, discoverable CLI. This page shows how to install it safely on modern Ubuntu (isolated from system Python), generate your command list, and run real examples.

## Why XTS is Awesome

* **Zero‑boilerplate CLI**: drop a `.xts` file in your repo and you instantly get a tidy, discoverable command surface.
* **Discoverable & reviewable**: `description:` fields render in `xts --help`; YAML diffs cleanly in PRs.
* **Aliases** tame long incantations into memorable shortcuts.
* **Remote configs** let you run standard suites straight from Git (no clone needed).
* **Allocator integration** ends device tug‑of‑war with a simple search‑and‑book flow.
* **CI‑friendly**: deterministic plans (`--dry‑run`), param/env injection, and stdout‑first logging.

---

## Primary install: get-xts.sh (auto-detect: uv → pipx → venv)

The simplest, **recommended** way to use XTS is via our **bootstrap script**. It auto-detects installers (**uv → pipx → venv**), **installs or upgrades** XTS as needed, and then runs `xts` with your arguments.

> **Repo note:** This script will live at `scripts/get-xts.sh` in this repo. Once committed, you will run `./scripts/get-xts.sh`. Until then, fetch and run it with the steps below.

### 1) Download

```bash
wget -qO get-xts.sh https://raw.githubusercontent.com/rdkcentral/xts_core/main/scripts/get-xts.sh
chmod +x get-xts.sh
```

### 2) Install / Upgrade

Use the same command for first-time install **or** upgrades (idempotent):

```bash
./get-xts.sh --upgrade
```

### 3) Validate

```bash
xts --version
xts --help | head -n 40
```

Prefer to install manually? See **[[Appendix: manual install options](https://chatgpt.com/c/68dfff3b-027c-832b-ab7a-d3f119e02846#manual-install-options)](#manual-install-options)**.
Want to review the bootstrap code? See **[[Appendix: get-xts.sh (script contents)](https://chatgpt.com/c/68dfff3b-027c-832b-ab7a-d3f119e02846#get-xtssh-script-contents)](#get-xtssh-script-contents)**.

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
xts Suite Smoke --config rdk-smoke        # if top-level is 'Suite'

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

## Appendix

### Versioning & Reproducibility

These examples use `@main` to track the latest code on the default branch:

```
git+https://github.com/rdkcentral/xts_core.git@main
```

For **reproducible CI**, pin to a release tag instead, e.g.:

```
git+https://github.com/rdkcentral/xts_core.git@1.4.0
```

**Guidance**

* `@main` = latest committed code (fast for devs, can change anytime)
* `@<tag>` = immutable release (best for CI / long-lived automation)

---

### Manual install options

### Option A — uv (fast, isolated)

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

### get-xts.sh (script contents)

> This script will be committed to the repo at `scripts/get-xts.sh`. Once it lands, this section will be removed and you'll simply run `./[scripts/get-xts.sh](https://github.com/rdkcentral/xts_core/blob/main/scripts/get-xts.sh)`.
> Place this at `scripts/get-xts.sh` to give devs a **zero‑setup** entry point. It prefers `uv`, then `pipx`, then a local `.venv`, and finally executes `xts` with your args. It also supports **upgrading** with `--upgrade` and will auto‑wire a **remote alias** for upgrades on first run.

**Remote alias installed by `get-xts.sh` (idempotent):** When you run the bootstrap script, it registers this alias into XTS so you can run `xts xts-upgrade` later.

```bash
xts alias add https://raw.githubusercontent.com/rdkcentral/xts_core/main/xts-upgrade.xts
```

#### Inline script (temporary copy)

> The inline script will be removed in a future update and replaced by a link to the canonical file in the repo. See: [scripts/get-xts.sh](https://github.com/rdkcentral/xts_core/blob/main/scripts/get-xts.sh).
>
> It starts with: `#!/usr/bin/env bash` · `set -euo pipefail` · `REPO_SPEC="${XTS_REPO_SPEC:-git+https://github.com/rdkcentral/xts_core.git@main}"`

```bash
#!/usr/bin/env bash
set -euo pipefail
REPO_SPEC="${XTS_REPO_SPEC:-git+https://github.com/rdkcentral/xts_core.git@main}"

# Upgrade flag: --upgrade | -u | upgrade
UPGRADE="${XTS_UPGRADE:-0}"
if [[ "${1:-}" == "--upgrade" || "${1:-}" == "-u" || "${1:-}" == "upgrade" ]]; then
  UPGRADE=1
  shift
fi

# Resolve script location (works both inside repo and ad‑hoc download)
SCRIPT_DIR="$(cd "$(dirname "${BASH_SOURCE[0]}")" 2>/dev/null && pwd || pwd)"
ROOT_DIR_GUESS="$(cd "$SCRIPT_DIR/.." 2>/dev/null && pwd || pwd)"
CANONICAL_BOOTSTRAP="$ROOT_DIR_GUESS/scripts/get-xts.sh"

configure_upgrade_alias() {
  # Install/refresh a remote alias that exposes `xts-upgrade`
  xts alias add https://raw.githubusercontent.com/rdkcentral/xts_core/main/xts-upgrade.xts || true
}

# If xts is already available and we're not upgrading, just run it (but try to wire the alias)
if command -v xts >/dev/null 2>&1 && [[ "$UPGRADE" != "1" ]]; then
  configure_upgrade_alias || true
  exec xts "$@"
fi

# Preferred: uv
if command -v uv >/dev/null 2>&1; then
  if [[ "$UPGRADE" == "1" ]]; then uv tool uninstall xts || true; fi
  uv tool install --python 3.11 "$REPO_SPEC"
  configure_upgrade_alias || true
  exec xts "$@"
fi

# Next: pipx
if command -v pipx >/dev/null 2>&1; then
  if [[ "$UPGRADE" == "1" ]]; then
    pipx install --force "$REPO_SPEC"
  else
    pipx install "$REPO_SPEC"
  fi
  configure_upgrade_alias || true
  exec xts "$@"
fi

# Try bootstrapping uv, then pipx
if ! command -v uv >/dev/null 2>&1; then
  echo "[xts] Installing uv..."
  curl -LsSf https://astral.sh/uv/install.sh | sh
  command -v uv >/dev/null 2>&1 || exec $SHELL -l || true
fi

if command -v uv >/dev/null 2>&1; then
  if [[ "$UPGRADE" == "1" ]]; then uv tool uninstall xts || true; fi
  uv tool install --python 3.11 "$REPO_SPEC"
  configure_upgrade_alias || true
  exec xts "$@"
fi

if ! command -v pipx >/dev/null 2>&1; then
  echo "[xts] Installing pipx..."
  sudo apt update && sudo apt install -y python3 python3-venv python3-pip pipx
  pipx ensurepath || true
  command -v pipx >/dev/null 2>&1 || exec $SHELL -l || true
fi

if command -v pipx >/dev/null 2>&1; then
  if [[ "$UPGRADE" == "1" ]]; then
    pipx install --force "$REPO_SPEC"
  else
    pipx install "$REPO_SPEC"
  fi
  configure_upgrade_alias || true
  exec xts "$@"
fi

# Fallback: local venv (create or upgrade)
VENV="${XTS_VENV:-.venv}"
if [[ ! -f "$VENV/bin/activate" ]]; then
  python3 -m venv "$VENV"
  "$VENV/bin/pip" install -U pip
fi
if [[ "$UPGRADE" == "1" ]]; then
  "$VENV/bin/pip" install -U "$REPO_SPEC" || "$VENV/bin/pip" install -e .
else
  "$VENV/bin/pip" install "$REPO_SPEC" || "$VENV/bin/pip" install -e .
fi
configure_upgrade_alias || true
exec "$VENV/bin/xts" "$@"
```

---

## Troubleshooting

* **`xts: command not found`** — ensure your install method added a tool shim to PATH (uv/pipx) or that your venv is active.
* **Nothing shows up in `xts --help`** — confirm there’s at least one valid `.xts` file in the current directory (and that it’s valid YAML).
* **Remote config fails** — ensure the URL returns raw YAML and is accessible without auth prompts.
* **Allocator errors** — verify server URL, any auth, and network access.