# mistral-vibe-cli-dockerized

> An easy to use, privacy focused install script for Linux using docker to isolate Mistral Vibe CLI from the system and only grants access to the folder it was started in.

Run the **Mistral Vibe CLI inside Docker — one isolated container per project, with the Ultracode multi-subagent workflow built in** — using a single installer script: [`install-mistral.sh`](install-mistral.sh).

Each project directory gets its own container with its own home, cache and build state. The host only needs Docker; everything else (Vibe CLI, tools, your API key) lives inside the image and the per-project volumes. The installer also seeds the **Ultracode** agent setup (orchestrator, subagents, guard hooks, `AGENTS.md`) as the shared global `.vibe`, so every project container runs it out of the box.

## Ultracode workflow

This installer directly sets up the **Ultracode** workflow together with the container isolation — no separate setup needed. The shared global `.vibe/` it seeds contains the Ultracode orchestrator agent, its subagents (`research`, `planner`, `implement`, `redteam`, `verifier`), the base default agent, the dangerous-command guard hook, and the matching `AGENTS.md`; every project bind-mounts it at `/workspace/.vibe` (unless the project has its own non-empty `.vibe`). Inside a session, `/agent ultracode` switches to the workflow.

> Tested in practice: a GNOME GTK4 app (UI + backend) was built in a single pass, without errors in the end, and with full GNOME UI guideline compatibility. In the same test scenario, Claude Opus 5.5 High Ultracode needed a second round just for the Flatpak to compile.

The companion repo **[mistral-ultracode](https://github.com/zwarf12/mistral-vibe-cli-ultracode)** contains the same Ultracode workflow setup and is **standalone**: without any installer, just copy its `.vibe/` and `AGENTS.md` into a project (or into `~/.vibe`) and Vibe picks it up. Use this repo when you want the Docker isolation; use the other when you don't.

## Requirements

- Docker (running) on an Ubuntu-like host
- A Mistral API key from the web app: <https://chat.mistral.ai/code/extensions> (Code → Vibe CLI)
- Bash

## Usage

```bash
bash install-mistral.sh            # install: prompts for API key, memory/CPU limits, builds the base image
bash install-mistral.sh --update   # rewrite launcher + base Dockerfile; preserve limits, existing env values and AGENTS.md; append auth default if absent and last key is non-blank
bash install-mistral.sh --check    # re-check that containers reach the Mistral API with the key
```

Then, per project:

```bash
cd /path/to/your/project
mistral-run          # new session (mistral-run -c continues the last one)
```

- Detach from a running session: `Ctrl-Q Ctrl-Q` (or just close the terminal)
- Reattach: run `mistral-run` again from the same directory
- Update Vibe: raise `VIBE_VERSION` in `install-mistral.sh`, run it with `--update`, then `mistral-run --rebuild-base`
- The global `.vibe` reaches the project as a bind mount at `/workspace/.vibe`, so projects work on any filesystem (exFAT/FAT32 external drives included — no host symlink needed). The project dir only gets an empty `.vibe` mount-point directory; a project's own non-empty `.vibe` always wins

## What the installer sets up

```
~/.config/mistral-container/
├── Dockerfile                  ← base image definition (applied via mistral-run --rebuild-base)
├── mistral/
│   ├── AGENTS.md               ← global Vibe instructions, mounted read-only as ~/.vibe/AGENTS.md
│   ├── mistral.env             ← MISTRAL_API_KEY + VIBE_DEFAULT_AGENT=base + VIBE_AUTH_MECHANISM=api_key (docker --env-file, umask 077)
│   └── vibe/                   ← seeded shared global .vibe: Ultracode agents, hooks, config;
│                                 mounted at /workspace/.vibe in each project without its own .vibe
└── projects/<name>-<hash>/     ← per-project container state
    ├── build/Dockerfile        ← per-project packages (mounted as /workspace/.container/Dockerfile)
    ├── cache/                  ← persistent ~/.cache
    └── home/                   ← persistent per-project home
~/.local/bin/mistral-run       ← the launcher (MEM_LIMIT / CPU_LIMIT are written into its source)
```

- **Base image**: `mistral-base` is built from a generated Dockerfile (devcontainers Ubuntu 24.04) with the Vibe CLI pinned to a known version (`VIBE_VERSION`), so the launcher's attach behaviour always matches the CLI.
- **Resource limits**: you choose a memory limit (default `8g`) and CPU limit (default `4`); they are validated and baked into the launcher.
- **Key handling**: the API key is stored once in `mistral.env` (mode 600) and passed to every new project container via `docker --env-file` — it stays out of the writable per-project `~/.vibe`. `--check` verifies the key against `https://api.mistral.ai/v1/models` (expects HTTP 200).
- **Authentication default**: fresh env files include `VIBE_AUTH_MECHANISM=api_key`, which overrides persisted interactive OIDC without deleting that state. On install or `--update`, an existing env file gets that default only when no auth assignment exists and the last `MISTRAL_API_KEY` assignment in `mistral.env` is non-blank; keyless and effectively empty-key files are left unchanged. The parser handles BOM/CRLF, leading spaces/tabs, comments, missing final newlines, and duplicate keys using the last value. Existing auth assignments, including empty or unknown values, are preserved. Opt out by setting `VIBE_AUTH_MECHANISM=` (empty), which is preserved on subsequent runs. Deleting or commenting out the line does not permanently opt out when the last key is non-blank: the next install or `--update` re-appends the default. A non-ASCII leading/key-name byte after ASCII whitespace stripping (such as an NBSP-prefixed setting) causes a loud stop and leaves `mistral.env` unchanged; non-ASCII values are allowed. Recreate the project container for the change to take effect.
- **Authentication migration scope**: only keys in `mistral.env` are detected. Keys stored only in a VIBE_HOME `.env` file or a keyring are not migrated; copy the key into `mistral.env` or add `VIBE_AUTH_MECHANISM=api_key` manually.
- **Global instructions**: `AGENTS.md` is mounted read-only into every container; it is only created when missing, never overwritten. Edit it on the host to change global Vibe behaviour for all projects.

## Customising a project container

To add system packages for one project, edit `/workspace/.container/Dockerfile` *inside the session* (between `USER root` and `USER vscode`), then exit Vibe and restart the container — the image is rebuilt on start. The installer tells you the same when it finishes.

## Files

| File | Purpose |
|---|---|
| `install-mistral.sh` | The installer: base image, launcher, env file, global AGENTS.md + seeded Ultracode `.vibe`, API check |
