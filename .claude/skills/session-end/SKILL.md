---
name: session-end
description: Write back to shared Drive files before ending a session. Updates TASKS.md, DECISIONS.md, or client-memory.md on the Amuse drive and writes a handoff note.
user_invocable: true
---

# Session End — Write Back to Shared Drives

Before ending any session, update at least one shared file on Drive and produce a handoff note.

## Drive Mount Base

```
~/Library/CloudStorage/GoogleDrive-k@amuse.us/Shared drives/
```

## Files to Update

Pick at least one, based on what happened this session:

| File | Drive Path | When to Update |
|------|-----------|----------------|
| TASKS.md | `Amuse/TASKS.md` | Tasks completed, added, or blocked |
| DECISIONS.md | `Amuse/DECISIONS.md` | Any decisions made during session |
| client-memory.md | `Amuse/client-memory.md` | Active context changed, new questions, history |
| agency-memory.md | `AGENCY-OPS/agency-memory.md` | Agency-level changes (tools, standards, team) |

## Steps

1. Read the current version of the file(s) from the Drive mount.
2. Apply updates using the Edit tool (preserve existing content, append or modify in-place).
3. Write the updated file back to the Drive mount path using the Write tool.
4. Produce a handoff note with:
   - What was done
   - What remains
   - Files touched (with Drive paths)
   - Risks or watchouts
   - Who/what should pick this up next
5. Save the handoff note to project-memory using `memory_save` with tags `["handoff", "session-end"]`.

## Fallback (gws CLI)

If the Drive mount is unavailable:
```bash
gws drive files update --params '{"fileId": "FILE_ID", "supportsAllDrives": true}' --upload /path/to/updated-file
```
