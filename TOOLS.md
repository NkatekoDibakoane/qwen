# TOOLS.md - Local Notes

Skills define *how* tools work. This file is for *your* specifics — the stuff that's unique to your setup.

## What Goes Here

Things like:
- Camera names and locations
- SSH hosts and aliases  
- Preferred voices for TTS
- Speaker/room names
- Device nicknames
- Anything environment-specific

## Active Configuration

### SSH Hosts
- **VPS:** `argus@100.74.190.56` (Tailscale)
  - Password: `getin` (SSH keys configured)
  - Specs: 7.8 GB RAM, 72 GB disk (27% used)
  - Running: OpenClaw Gateway (lean config)
  - Ollama: **DISABLED** (was causing performance issues)

### VPS Maintenance
- **Check resources:** `ssh argus@100.74.190.56 'top -bn1 | head -10; free -h'`
- **Restart Gateway:** `ssh argus@100.74.190.56 'systemctl --user restart openclaw-gateway'`
- **Check logs:** `ssh argus@100.74.190.56 'journalctl --user -u openclaw-gateway -f'`
- **Kill stuck processes:** `ssh argus@100.74.190.56 'killall openclaw-onboard openclaw-tui'`
- **Check load:** `ssh argus@100.74.190.56 'uptime'` (should be <2.0 when healthy)

### Model Configuration
- **Local (this machine):** `qwen2:latest` (4.4 GB, Ollama)
- **VPS:** Uses cloud models via Gateway (no local inference)
- **Cloud models:** Sonnet (primary), GPT Codex, Qwen Portal (all OAuth)

## Why Separate?

Skills are shared. Your setup is yours. Keeping them apart means you can update skills without losing your notes, and share skills without leaking your infrastructure.

---

Add whatever helps you do your job. This is your cheat sheet.
