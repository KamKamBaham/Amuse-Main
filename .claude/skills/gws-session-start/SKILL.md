---
name: gws-session-start
description: Load shared context from Google Shared Drives at session start. Reads CLAUDE.md and agency-memory.md from AGENCY-OPS, optionally client files from the Amuse drive.
user_invocable: true
---

# Session Start — Load Shared Context

Read shared files from the Google Drive desktop app mount. This loads the agency's authoritative context into the session.

## Drive Mount Base

```
~/Library/CloudStorage/GoogleDrive-k@amuse.us/Shared drives/
```

## Always Read (agency context)

1. `AGENCY-OPS/CLAUDE.md` — agent operating rules
2. `AGENCY-OPS/agency-memory.md` — agency history, standards, infrastructure

## Read If Doing Client Work

3. `Amuse/CLIENT.md` — client overview and priorities
4. `Amuse/client-memory.md` — active context, open questions, history
5. `Amuse/TASKS.md` — current task list
6. `Amuse/DECISIONS.md` — decision log

## Steps

1. Read files 1-2 from the Drive mount using the Read tool.
2. If the user's request involves client work (Submersive, proposals, deliverables), also read files 3-6.
3. Summarize what you loaded: which files were read, any notable updates or blockers found.
4. If the Drive mount is unavailable, report the error. Fallback: use gws CLI (`gws auth login` first if needed).

## Fallback (gws CLI)

```bash
gws drive files get --params '{"fileId": "17xb0LIH87G28oaYg8qmbd-i0SvsI6jai", "alt": "media"}' --output /tmp/agency-memory.md
gws drive files get --params '{"fileId": "10LmmscVvF_WFGwUvdWj757_CV63x2_Zv", "alt": "media"}' --output /tmp/CLIENT.md
```
