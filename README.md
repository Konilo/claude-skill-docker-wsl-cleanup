# claude-skill-docker-wsl-cleanup

A [Claude Code](https://claude.com/claude-code) skill that reclaims host
disk space taken by Docker Desktop's WSL2 virtual disk on Windows.

## Why

Docker Desktop on WSL2 stores all its containers, images, build cache and
volumes inside one sparse virtual disk (`docker_data.vhdx`). The file grows
as you pull images, but Windows never shrinks it back when you delete them
— even after `docker system prune`. The only way to get the host space
back is to stop Docker Desktop, shut down WSL, and explicitly compact the
vhdx with `Optimize-VHD` (Windows Pro/Enterprise) or `diskpart` (Windows
Home).

This skill walks you through that sequence interactively, with confirmation
before each destructive step.

## What it does

1. Reports the current vhdx size and `docker system df` baseline.
2. Runs `docker system prune` (your choice of `-a --volumes` or milder),
   plus a follow-up `docker volume prune -af` if any reclaimable volumes
   remain (Compose-labeled volumes often slip past the first pass).
3. Shuts down Docker Desktop gracefully via `docker desktop stop` — never
   force-kills, since that leaves orphan AF_UNIX sockets that break the
   next startup.
4. Runs `wsl --shutdown` and verifies all distros are stopped.
5. Prints the exact admin-PowerShell command to compact the vhdx
   (`Optimize-VHD` on Pro/Enterprise, `diskpart /s <script>` on Home) and
   waits for you to run it yourself — the skill does not try to self-elevate.
6. Restarts Docker Desktop and waits for it to come back up.
7. Reports total space freed.

## Requirements

- Windows 10/11 with WSL2.
- Docker Desktop installed and using the WSL2 backend.
- [Claude Code](https://claude.com/claude-code) installed.
- Ability to open a PowerShell prompt as Administrator. The compaction step
  needs admin; the skill never tries to elevate on your behalf.

## Install

```sh
git clone https://github.com/Konilo/claude-skill-docker-wsl-cleanup \
  ~/.claude/skills/docker-wsl-cleanup
```

Claude Code picks up skills from `~/.claude/skills/` automatically — no
further setup.

## Use

In any Claude Code session:

- "Clean up Docker"
- "Docker is taking too much disk space"
- "Compact the Docker vhdx"

…or invoke directly with `/docker-wsl-cleanup`.

## Updating

```sh
cd ~/.claude/skills/docker-wsl-cleanup
git pull
```

## Inspiration

The procedure follows the manual steps documented in Marc Roussy's blog
post: <https://marcroussy.com/2020/12/01/cleaning-up-docker-disk-space-in-wsl2/>.

## License

MIT — see [LICENSE](LICENSE).
