# EMERGENCY.md - When Argus is Down

## Quick Model Switch
If Claude rate-limits hit, switch models immediately:
```bash
/model gpt      # OpenAI GPT Codex (OAuth)
/model qwen     # Qwen Coder (OAuth)
```

## Gateway Control
```bash
# Check status
openclaw status
openclaw gateway status

# Restart if stuck
openclaw gateway restart

# Diagnose issues
openclaw doctor

# Check logs
journalctl --user -u openclaw-gateway -f
```

## Common Issues

### "API rate limit reached"
- Switch to `/model gpt` or `/model qwen` immediately
- Check usage: `/status`
- Wait 1-2 minutes for rate limit reset

### Gateway not responding
```bash
openclaw gateway stop
openclaw gateway start
```

### Weird behavior after config change
```bash
openclaw doctor --non-interactive
```

## File Locations
- **Config:** `~/.openclaw/openclaw.json`
- **Workspace:** `~/clawd`
- **Logs:** `journalctl --user -u openclaw-gateway`
- **Memory:** `~/clawd/memory/`

## Important Files
- `SOUL.md` — Argus's identity
- `USER.md` — Your preferences
- `MEMORY.md` — Long-term context
- `memory/YYYY-MM-DD.md` — Daily logs
- `TOOLS.md` — Local tool configs

## Manual Tasks

### Check calendar
```bash
# If gog skill is enabled:
# (Not currently set up)
```

### Check email
```bash
# If gog skill is enabled:
# (Not currently set up)
```

### Git operations
```bash
cd ~/clawd
git status
git add .
git commit -m "Manual checkpoint"
git push
```

## Contacts
- OpenClaw Discord: https://discord.com/invite/clawd
- Docs: https://docs.openclaw.ai
- GitHub: https://github.com/openclaw/openclaw

## Recovery Steps (Nuclear Option)
If everything's broken:
```bash
# 1. Stop gateway
openclaw gateway stop

# 2. Backup config
cp ~/.openclaw/openclaw.json ~/.openclaw/openclaw.backup.json

# 3. Check for multiple instances
ps aux | grep openclaw

# 4. Clean restart
openclaw gateway start

# 5. If still broken, check docs
openclaw help
```

---

Last updated: 2026-02-15
