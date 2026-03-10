# Google Workspace — Amuse Agency

## Drive Access

**Primary:** Desktop app mount at `~/Library/CloudStorage/GoogleDrive-k@amuse.us/Shared drives/`
**Fallback:** gws CLI v0.8.0 (needs re-auth — run `gws auth login`)

Use filesystem `cp`/`cat`/`head` for reads and writes. Use gws CLI for metadata ops (permissions, search, automation).

## Shared Drive Paths

| Drive | Mount Path | ID | Purpose |
|-------|------------|----|---------|
| AGENCY-OPS | `.../Shared drives/AGENCY-OPS/` | `0AObUweCOPghDUk9PVA` | Internal ops, standards, templates |
| Amuse | `.../Shared drives/Amuse/` | `0AKfuP60x8zOgUk9PVA` | Active client work |
| ARCHIVE | `.../Shared drives/ARCHIVE/` | `0AG70f1pSD-p0Uk9PVA` | Completed/off-boarded work |

## Key Files on Drive

### AGENCY-OPS drive
| File | Path | File ID |
|------|------|---------|
| CLAUDE.md | `AGENCY-OPS/CLAUDE.md` | (plain-text .md — new) |
| CLAUDE.md.gdoc | `AGENCY-OPS/CLAUDE.md` | `1pdeJj3CzoeTF9PoEnUODlNuSHHMohEVXxvWRN3lAKJU` (legacy — broken formatting) |
| agency-memory.md | `AGENCY-OPS/agency-memory.md` | `17xb0LIH87G28oaYg8qmbd-i0SvsI6jai` |

### Amuse drive (active client)
| File | Path | File ID |
|------|------|---------|
| CLIENT.md | `Amuse/CLIENT.md` | `10LmmscVvF_WFGwUvdWj757_CV63x2_Zv` |
| client-memory.md | `Amuse/client-memory.md` | `1bVv7CHJ654f4Ojwg_FhsOTkDlrxOnqid` |
| TASKS.md | `Amuse/TASKS.md` | `1oRoMfTJYFWxVALaJfXf6DhEJrluH59uU` |
| DECISIONS.md | `Amuse/DECISIONS.md` | `1T_gtPz0vLXoDjmNpcNwOl-GQeVvlXwgj` |

## Tool Routing

| Tool | Use for | Writes back to |
|------|---------|----------------|
| Claude Cowork | Cross-app coordination, research, writing, Drive/Gmail/Calendar | Shared Drive files via connectors |
| Claude Code | Local file ops, repo work, automation, scripting | Local files, then push to Drive via cp or gws |
| gws CLI | Google Workspace automation — file metadata, permissions, email | Google Workspace directly |
| Obsidian | Personal notes, brainstorming, private context | Local vault only |
| Git/GitHub | Code, automation scripts, parallel agent work via worktrees | Repos, then deploy or reference from shared docs |

## Google Groups

| Group | Email | Purpose |
|-------|-------|---------|
| Agency All | agency-all@amuse.us | All team members — Drive permissions, comms |
| Agency Leads | agency-leads@amuse.us | Leadership — sensitive access, escalations |

## Team

| Who | Email | Role |
|-----|-------|------|
| Kamran Kafi (Kam) | k@amuse.us | Systems lead / admin |
| Jeehye Jung (Jee) | jee@amuse.us | Strategy / creative lead |
| Amuse Me (admin) | canyou@amuse.us | Admin service account / group owner |

## gws CLI Quick Reference

Auth: `gws auth login` (OAuth via `~/.config/gws/client_secret.json`)
GCP Project: `deft-velocity-488015-d4`

```bash
# List shared drives
gws drive drives list

# List files in a drive
gws drive files list --params '{"driveId": "DRIVE_ID", "corpora": "drive", "includeItemsFromAllDrives": true, "supportsAllDrives": true}'

# Download a file
gws drive files get --params '{"fileId": "FILE_ID", "alt": "media"}' --output /path/to/file

# Upload a file
gws drive files create --params '{"parents": ["FOLDER_ID"], "supportsAllDrives": true}' --upload /path/to/file

# Search for files
gws drive files list --params '{"q": "name contains \"search-term\"", "corpora": "allDrives", "includeItemsFromAllDrives": true, "supportsAllDrives": true}'
```
