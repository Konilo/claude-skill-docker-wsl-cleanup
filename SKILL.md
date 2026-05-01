---
name: docker-wsl-cleanup
description: Reclaim host disk space taken by Docker Desktop's WSL2 virtual disk on Windows. Walks the user through `docker system prune`, stopping Docker Desktop and WSL, compacting the docker_data.vhdx in admin PowerShell, then restarting Docker. Use when the user says "docker is taking too much space", "clean up docker", "compact docker vhdx", "wsl docker disk full", "shrink docker disk", or similar.
---

# Docker WSL2 cleanup

Helps the user reclaim host disk space that Docker Desktop's WSL2 backend has
reserved but no longer uses. Docker keeps everything in a sparse virtual disk
(`docker_data.vhdx`) that grows but never shrinks on its own — pulling and
deleting images frees space *inside* the vhdx but Windows still sees the
file as fully allocated. This skill walks through the standard manual fix:
prune, stop Docker, compact the vhdx, restart Docker.

## Prerequisites

- Windows host. If not Windows, refuse and stop.
- Docker Desktop installed and using the WSL2 backend.
- The user must be willing to open an **elevated PowerShell** themselves —
  the compaction command needs admin. Do **not** try to self-elevate.

## Procedure

This is an interactive procedure. Confirm with the user before every step
that prunes, stops, or modifies anything. Show real numbers (GB before /
after) — that's the payoff.

### 1. Snapshot the starting state

- Confirm the platform is Windows. If not, stop and tell the user this skill
  only applies to Docker Desktop on Windows + WSL2.
- Locate the vhdx. Try in order:
  - `$env:LOCALAPPDATA\Docker\wsl\disk\docker_data.vhdx` (modern Docker
    Desktop)
  - `$env:LOCALAPPDATA\Docker\wsl\data\ext4.vhdx` (older layout)

  Use whichever exists. If neither does, ask the user where Docker Desktop
  stores its WSL data and stop until they answer.
- Print the vhdx path and current size in GB (2 decimals). Save this number
  — you'll need it for the savings report at the end.
- If Docker is currently running, also print `docker system df` output —
  that's the "before" inventory of containers / images / volumes / build
  cache.

### 2. Prune Docker (destructive — confirm)

Ask the user which prune mode they want:

- `docker system prune -a --volumes` — most aggressive. Deletes ALL unused
  images (not just dangling) AND volumes. Use when the goal is reclaiming
  maximum space and the user doesn't have named volumes they care about.
- `docker system prune` — milder. Dangling images only, leaves volumes
  alone.

Show what each will delete before the user picks. Run the chosen command
non-interactively (`-f` to skip the y/N prompt) and report the
"Total reclaimed space" line.

### 3. Stop Docker Desktop (confirm)

The compaction in step 5 only works while Docker Desktop and all its helpers
have released the vhdx. Stop these processes if they're running:

- `Docker Desktop` (the tray app)
- `com.docker.backend`
- `com.docker.build`
- `com.docker.dev-envs`
- `com.docker.extensions`
- `dockerd`
- `vpnkit`

In PowerShell:

```powershell
Get-Process "Docker Desktop","com.docker.backend","com.docker.build",`
            "com.docker.dev-envs","com.docker.extensions","dockerd",`
            "vpnkit" -ErrorAction SilentlyContinue |
  Stop-Process -Force
```

Then poll until `Get-Process "Docker Desktop" -ErrorAction SilentlyContinue`
returns nothing (or after a 30 s timeout, warn but continue).

### 4. Shut down WSL

```powershell
wsl --shutdown
```

Verify with `wsl -l -v` — every distro should show `Stopped`. If anything
still shows `Running`, wait 5 s and re-check. If it stays `Running`, abort
and tell the user which distro is stuck.

### 5. Compact the vhdx — the user runs this in admin PowerShell

**Do not try to run this from the skill's shell.** PowerShell-tool sessions
are non-elevated, and `Start-Process -Verb RunAs` produces an opaque UAC
dialog the user can't see or interact with through Claude.

Detect which compaction tool is available — check whether the Hyper-V
PowerShell module ships `Optimize-VHD`:

```powershell
Get-Command Optimize-VHD -ErrorAction SilentlyContinue
```

**If `Optimize-VHD` is available** (Windows Pro / Enterprise with the
Hyper-V module installed), give the user:

```powershell
Optimize-VHD -Path "<DETECTED_VHDX_PATH>" -Mode Full
```

**If `Optimize-VHD` is not available** (Windows Home — the Hyper-V module
isn't shipped or installable on Home), give them the `diskpart` equivalent
instead:

```powershell
@"
select vdisk file=`"<DETECTED_VHDX_PATH>`"
attach vdisk readonly
compact vdisk
detach vdisk
"@ | diskpart
```

Substitute the actual vhdx path you detected in step 1. Then tell the user,
verbatim:

> Open a new **PowerShell as Administrator** (right-click Start → Terminal
> (Admin) or PowerShell (Admin)), paste the command above, hit Enter, and
> wait for it to finish. It can take several minutes for a large vhdx.
> Reply "done" when it's finished, or paste any error you see.

Wait for the user to confirm. Do not move on until they do.

### 6. Restart Docker Desktop

Find the executable. Try in order:

- `$env:ProgramFiles\Docker\Docker\Docker Desktop.exe`
- `$env:ProgramW6432\Docker\Docker\Docker Desktop.exe`

Then:

```powershell
Start-Process "<DETECTED_PATH>"
```

Poll `docker info` (in a normal, non-admin shell) every 3 seconds for up to
60 seconds, until it returns exit code 0. Report when Docker is back up.

### 7. Report savings

- Re-stat the vhdx → new size in GB.
- Print: before, after, freed (GB and %).
- Run `docker system df` again and show the new inventory.

## Things to refuse or never do

- Don't run `Optimize-VHD` or `diskpart compact vdisk` from a non-admin
  shell — both will fail with permission errors that confuse the user.
- Don't use `Start-Process -Verb RunAs` to self-elevate. Always defer
  elevation to the user's own terminal.
- Don't suggest Docker Desktop's "Troubleshoot → Clean / Purge data" button
  unless the user explicitly asks for the nuclear option — it deletes all
  images and containers, not just unused ones.
- Don't try to compact while Docker is still running. The vhdx will be
  locked and the operation will silently no-op or error.

## Recovery if something goes wrong

- **Docker won't restart after compaction:** check `wsl -l -v`. If a distro
  is in a weird state, `wsl --shutdown` again, then start Docker.
- **vhdx appears corrupt** (very rare): the recovery path is Docker
  Desktop → Troubleshoot → "Reset to factory defaults". That rebuilds a
  fresh vhdx but loses all images/containers.
- **Never** delete the vhdx file by hand to "fix" things — Docker Desktop's
  reset is the safe path.
