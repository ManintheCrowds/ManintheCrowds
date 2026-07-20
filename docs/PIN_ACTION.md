# GitHub profile pin — sixth slot (human action)

**Status:** not applied — requires operator action in GitHub UI or GraphQL.  
**Branch context:** [feat/profile-copy-simplify](../README.md) profile README already documents the planned pin.

## Action

**APPROVAL_NEEDED: pin [scp-mycelium-registry](https://github.com/ManintheCrowds/scp-mycelium-registry) as 6th GitHub profile pin**

| Field | Value |
|-------|-------|
| Repo | `ManintheCrowds/scp-mycelium-registry` |
| Slot | **6th pin** (add; **no pin removal required**) |
| Current live pins (5) | OpenHarness · moltbook_watchtower · media-ops-platform · OpenGrimoire · SCP |

## Why

The 2026-07-18 fourteen-repo portfolio audit ([PUBLIC_REPO_AUDIT_RESULTS §8](https://github.com/ManintheCrowds/media-ops-platform/blob/main/docs/portfolio/PUBLIC_REPO_AUDIT_RESULTS.md)) lists mycelium registry discoverability under **SCP-MYC-PORT-1** and recommends pinning the registry so the Guard–Guide–Defend–Build narrative matches GitHub UI proof-set.

## How (pick one)

### GitHub UI

1. Open [github.com/ManintheCrowds](https://github.com/ManintheCrowds) → **Customize your pins**.
2. Add **scp-mycelium-registry** without removing existing pins.
3. Save; confirm six pins visible on profile.

### GraphQL (advanced)

Use a personal access token with `repo` scope and the `updatePinnedItems` mutation (or equivalent profile-pin API your client exposes). Pin order should keep the five existing repos and append mycelium as sixth.

## Do not assume

- The pin is **not** applied until the operator confirms six pins on the live profile.
- README copy on `feat/profile-copy-simplify` describes intent only; UI state is SSOT.

## Related tasks

- **SCP-MYC-PORT-1** — topics + homepage on registry repo (separate from pin).
- **PF-REPO-4** — closed on 2026-07-18 §8 audit evidence; pin closes remaining profile/UI drift item from that pass.
