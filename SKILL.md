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

After the prune, re-run `docker system df`. Compose-labeled volumes are
sometimes skipped on the first pass even with `--volumes` (Docker considers
them "in use by a project" until the project's containers are gone). If the
`Local Volumes` row still shows non-zero `RECLAIMABLE`, run a follow-up:

```powershell
docker volume prune -af
```

Report the additional space reclaimed.

### 3. Stop Docker Desktop gracefully

Run Docker Desktop's own shutdown command — it closes the AF_UNIX sockets
cleanly:

```powershell
docker desktop stop
```

This is the equivalent of right-clicking the tray icon and choosing "Quit
Docker Desktop". The command returns when Docker is fully down.

**Do not** use `Stop-Process -Force` on Docker processes. Force-killing
leaves orphan AF_UNIX socket reparse points in `%LOCALAPPDATA%\Docker\run\`
and `%LOCALAPPDATA%\docker-secrets-engine\` that Windows then refuses to
access ("file cannot be accessed by the system"), and the next Docker start
fails with `initializing Inference manager: ...` or
`initializing Secrets Engine: ...`. Recovery requires renaming the affected
parent directories or rebooting — `docker desktop stop` avoids the whole
class of problem.

If `docker desktop stop` is unavailable (very old Docker Desktop, pre-26.x),
ask the user to right-click the Docker tray icon → "Quit Docker Desktop"
and wait for the tray icon to disappear.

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
isn't shipped or installable on Home), give them the `diskpart` equivalent.
**Do not** pipe the diskpart commands via stdin (`@'…'@ | diskpart`) — when
the calling shell isn't already elevated, UAC spawns a new console for
diskpart and the stdin pipe is lost; the new console opens at the
interactive `DISKPART>` prompt instead of running the script. Use a script
file with `diskpart /s` instead, with **ASCII** encoding (PowerShell 5.1
defaults to UTF-16 LE which diskpart can't read):

```powershell
$f="$env:TEMP\compact_docker.txt"; @'
select vdisk file="<DETECTED_VHDX_PATH>"
attach vdisk readonly
compact vdisk
detach vdisk
'@ | Set-Content $f -Encoding Ascii; diskpart /s $f; Remove-Item $f
```

Substitute the actual vhdx path you detected in step 1. Then tell the user,
verbatim:

> Open a new **PowerShell as Administrator** (right-click Start → Terminal
> (Admin) or PowerShell (Admin)), paste the command above, hit Enter, and
> wait for it to finish. It can take several minutes for a large vhdx.
> Reply "done" when it's finished, or paste any error you see.

If you want to verify the user actually got an admin shell before they
paste, give them this check — locale-independent:

```powershell
([Security.Principal.WindowsPrincipal][Security.Principal.WindowsIdentity]::GetCurrent()).IsInRole([Security.Principal.WindowsBuiltinRole]::Administrator)
```

Should print `True`. Don't use the string form `IsInRole('Administrator')` —
it's locale-dependent and returns `False` on French/non-English Windows
even when the shell is genuinely elevated.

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

- Don't `Stop-Process -Force` Docker processes. Use `docker desktop stop`
  (or ask the user to "Quit Docker Desktop" from the tray). Force-killing
  leaves orphan AF_UNIX socket reparse points that block the next startup.
- Don't run `Optimize-VHD` or `diskpart compact vdisk` from a non-admin
  shell — both fail with permission errors that confuse the user.
- Don't pipe diskpart commands via stdin (`@'…'@ | diskpart`). Use
  `diskpart /s <scriptfile>` instead — see step 5.
- Don't use `Start-Process -Verb RunAs` to self-elevate. Always defer
  elevation to the user's own terminal.
- Don't suggest Docker Desktop's "Troubleshoot → Clean / Purge data" button
  unless the user explicitly asks for the nuclear option — it deletes all
  images and containers, not just unused ones.
- Don't try to compact while Docker is still running. The vhdx will be
  locked and the operation will silently no-op or error.

## Recovery if something goes wrong

- **Docker won't restart, error mentions "Inference manager", "Secrets
  Engine", or "file cannot be accessed by the system":** orphan AF_UNIX
  socket reparse points from a previous force-kill. Stop any Docker
  processes, then rename the offending parent directories (Docker
  recreates them on next start):

  ```powershell
  $ts = Get-Date -Format 'yyyyMMdd-HHmmss'
  Get-ChildItem -LiteralPath "$env:LOCALAPPDATA" -Recurse -Force `
    -ErrorAction SilentlyContinue -Depth 4 |
    Where-Object {
      $_.Attributes -band [System.IO.FileAttributes]::ReparsePoint -and
      -not $_.PSIsContainer -and
      ($_.FullName -like '*\Docker\*' -or $_.FullName -like '*docker*')
    } | Group-Object DirectoryName | ForEach-Object {
      Rename-Item -LiteralPath $_.Name -NewName "$(Split-Path $_.Name -Leaf).broken-$ts"
    }
  ```

  Once renamed, restart Docker; it starts cleanly with fresh sockets.

  **The `*.broken-*` directories are permanent.** The orphan reparse-point
  socket files inside them survive reboots and resist `Remove-Item`,
  `.NET File.Delete`, `fsutil reparsepoint delete`, and even `chkdsk /f`
  with the kernel-level error 1920 ("file cannot be accessed by the
  system"). They are 0-byte directory entries with no actual data, do not
  affect Docker, and do not affect anything else — just cosmetic clutter
  in `%LOCALAPPDATA%`. Tell the user this, and tell them not to spend
  time trying to delete them. Prevention (always use `docker desktop stop`
  in step 3) is the real fix.

- **Docker won't restart, no socket errors:** check `wsl -l -v`. If a distro
  is in a weird state, `wsl --shutdown` again, then start Docker.

- **vhdx appears corrupt** (very rare): the recovery path is Docker
  Desktop → Troubleshoot → "Reset to factory defaults". That rebuilds a
  fresh vhdx but loses all images/containers.

- **Never** delete the vhdx file by hand to "fix" things — Docker Desktop's
  reset is the safe path.
