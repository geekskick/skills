---
name: node-docker
description: Run any npm, npx, or node command inside the official `node:latest` Docker image instead of on the host. Use this skill whenever the user wants to install npm packages, run a node script, build/test a JavaScript or TypeScript project, execute a one-off `node -e` snippet, run `npx` tools, or do any other Node.js work — even when they don't explicitly say "use Docker." This skill keeps the host clean (no Node version conflicts, no global pollution) and uses a persistent named container so `node_modules` and caches survive across commands.
---

# Node in Docker

Run all Node.js work inside a long-lived `node:latest` container. The user's working directory is bind-mounted into the container, so file edits made by `npm install`, build steps, and scripts appear directly on the host filesystem.

## When to use this

Use this skill for **any** Node-related command the user asks for — including but not limited to:

- `npm install`, `npm ci`, `npm run <script>`, `npm test`, `npm publish`
- `npx <tool>` (e.g., `npx create-react-app`, `npx tsc`, `npx vitest`)
- `node script.js`, `node -e "..."`, `node --version`
- `yarn` / `pnpm` invocations (these come bundled in recent `node:latest` images via corepack)
- Initializing a new project (`npm init -y`)
- Running build/test/lint chains end-to-end

If the user asks something like "can you run `npm install` for me" or "what does this script output," reach for this skill rather than trying to run `node` directly on the host.

## Setup: the persistent container

The skill uses a single persistent container named `claude-node` so that `node_modules`, the npm cache, and any globally-installed tooling survive between commands. The container runs idle in the background; commands are dispatched into it with `docker exec`.

### One-time bootstrap

Before running any command, ensure the container exists and is running. Run this check every session — it's idempotent and cheap:

```bash
# Determine the host workdir to mount. Default to the user's current task dir.
HOST_DIR="${HOST_DIR:-$(pwd)}"
HOST_UID="$(id -u)"
HOST_GID="$(id -g)"

# Create the container if it doesn't exist; start it if it's stopped.
if ! docker ps -a --format '{{.Names}}' | grep -q '^claude-node$'; then
  docker run -d \
    --name claude-node \
    -v "$HOST_DIR":/workspace \
    -w /workspace \
    --user "$HOST_UID:$HOST_GID" \
    -e HOME=/tmp \
    -e NPM_CONFIG_CACHE=/tmp/.npm \
    -e NPM_CONFIG_PREFIX=/tmp/.npm-global \
    --entrypoint sh \
    node:latest \
    -c "while sleep 3600; do :; done"
elif ! docker ps --format '{{.Names}}' | grep -q '^claude-node$'; then
  docker start claude-node
fi
```

Notes on the bootstrap:

- `--user "$HOST_UID:$HOST_GID"` runs the container process as the host user, so any files created (including `node_modules/`, build outputs, lockfiles) are owned by the user on the host — no `sudo chown` dance afterward.
- Because we drop root, the default `/root` HOME isn't writable. We point `HOME=/tmp` and redirect npm's cache and global-install dirs into `/tmp` so npm has somewhere to write. (`/tmp` is on the container's writable layer and persists for the container's lifetime.)
- The `while sleep 3600` loop keeps the container alive so subsequent `docker exec` calls are fast (no per-command container startup cost).
- `-w /workspace` makes `/workspace` the default cwd for every `docker exec`.
- The bind mount is set **once** at container creation. If the user later wants to work in a different host directory, the container needs to be recreated (see "Switching working directories" below).

### Switching working directories

If the user moves to a new project (different host path), recreate the container:

```bash
docker rm -f claude-node 2>/dev/null
HOST_DIR="$NEW_PATH"
# …then re-run the bootstrap snippet above
```

Always confirm with the user before destroying the container if there's a chance they have uncommitted work or container-only state.

## Running commands

Once the container is up, run any Node command via `docker exec`:

```bash
docker exec -w /workspace claude-node <command>
```

### Common patterns

**Install dependencies:**
```bash
docker exec -w /workspace claude-node npm install
```

**Run a script defined in `package.json`:**
```bash
docker exec -w /workspace claude-node npm run build
```

**Run an arbitrary node file:**
```bash
docker exec -w /workspace claude-node node src/index.js
```

**One-off `node -e` snippet:**
```bash
docker exec claude-node node -e "console.log(process.version)"
```

**Use `npx`:**
```bash
docker exec -w /workspace claude-node npx tsc --noEmit
```

**Initialize a new project from scratch:**
```bash
docker exec -w /workspace claude-node npm init -y
```

**Working in a subdirectory of the mount:**
```bash
docker exec -w /workspace/packages/web claude-node npm test
```

### Capturing output

`docker exec` streams stdout/stderr just like a normal local command, so the bash tool's output capture works as-is. For long-running commands (builds, test suites), let them run to completion — don't try to background them inside the container.

### Interactive prompts

Some npm commands prompt for input (e.g., `npm init` without `-y`, `npm login`). Prefer non-interactive flags whenever possible (`-y`, `--yes`, env vars). If a command genuinely needs input, pipe it in: `echo "answer" | docker exec -i claude-node ...`.

## Things to watch out for

**File ownership.** The container runs as the host user's UID/GID, so files created by `npm install` and other commands are owned by the user on the host. No `chown` cleanup needed.

**Disk usage.** The container's writable layer grows over time (npm cache, global installs). If `docker system df` shows it bloating, `docker rm -f claude-node` and re-bootstrap.

**`node:latest` drift.** The `:latest` tag moves. If reproducibility matters for a given task, pin to a specific version (e.g., `node:22-alpine`) in the bootstrap and tell the user.

**Network access.** `npm install` needs network. If the bash tool's network is disabled in this environment, `npm install` will fail — surface that clearly to the user rather than retrying blindly.

**Container already exists with wrong mount.** If `claude-node` exists but was created against a different host directory, `docker exec` will run fine but operate on the old mount. When in doubt, run `docker inspect claude-node --format '{{range .Mounts}}{{.Source}} -> {{.Destination}}{{"\n"}}{{end}}'` to verify the mount, and recreate if it doesn't match the current task.

## Cleanup

The container is meant to persist across tasks, so don't tear it down by default. Only remove it when:

- The user explicitly asks to clean up
- The mount is wrong for the current task (see above)
- It's broken in some way that a fresh start would fix

```bash
docker rm -f claude-node
```

## Quick reference

| Goal | Command |
|---|---|
| Bootstrap container | See bootstrap snippet above |
| Run npm command | `docker exec -w /workspace claude-node npm <args>` |
| Run node script | `docker exec -w /workspace claude-node node <file>` |
| One-off eval | `docker exec claude-node node -e "<code>"` |
| Run npx tool | `docker exec -w /workspace claude-node npx <tool>` |
| Check node version | `docker exec claude-node node --version` |
| Verify mount | `docker inspect claude-node --format '{{range .Mounts}}{{.Source}} -> {{.Destination}}{{"\n"}}{{end}}'` |
| Tear down | `docker rm -f claude-node` |
