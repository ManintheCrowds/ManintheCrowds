# Banner registry — ManintheCrowds profile

Static SSOT for GitHub profile README hero blocks. **Do not** edit README banner inline — update artifact here, then copy to [README.md](../../README.md).

Profile README uses shields.io + GitHub Actions `badge.svg` for Stack and CI sections — do not replace with plain links without explicit operator approval.

## Schema

Each banner pair:

| File | Role |
|------|------|
| `<slug>-tier-a.txt` or `<slug>-tier-b.txt` | Banner body (paste into fenced code block) |
| `<slug>-tier-a.yaml` | Metadata sidecar |

Sidecar fields: `id`, `tier` (A|B), `text`, `artifact`, `source`, `generator`, `date`, `human_approved_by`, `github_preview_checked`, `notes`, `max_width`.

## Artifacts

| ID | Tier | Status | Notes |
|----|------|--------|-------|
| `andre-schu-tier-a` | A | **fallback** | figlet ANSI Shadow — legible ANDRE + SCHU |
| `andre-schu-tier-b` | B | **active** | blocklet `standard_shadow` — operator-approved 2026-07-08 |
| `scp-mycelium-tier-a` | A | **external SSOT** | Lives in [scp-mycelium-registry/assets/banners](https://github.com/ManintheCrowds/scp-mycelium-registry/tree/main/assets/banners) — do not duplicate here |

## Workflow

See [shaded-unicode-banner SKILL](https://github.com/ManintheCrowds/MiscRepos/blob/main/.cursor/skills/shaded-unicode-banner/SKILL.md) in MiscRepos.

```bash
# Generate Tier A
node path/to/T3MP3ST_BLU3H4T/scripts/shaded-banner/generate-tier-a.mjs "ANDRE" --font "ANSI Shadow"
node path/to/T3MP3ST_BLU3H4T/scripts/shaded-banner/validate-banner.mjs assets/banners/andre-schu-tier-a.txt --expected "ANDRE SCHU"
```

## Archive

Fragment-graft experiment (texture, not name): [MiscRepos examples](https://github.com/ManintheCrowds/MiscRepos/blob/main/.cursor/skills/shaded-unicode-banner/examples/2026-07-08-andre-schu-fragment-graft.md)
