# Case 01: gorillamoe → mistweaverco/kulala.nvim

**Class:** pristine (twin absent: 0 events, 404)

**Verdict:** Marco Kellershoff (`gorillamoe`) created `kulala.nvim` directly inside the `mistweaverco`
organization. `gorillamoe/kulala.nvim` never existed, and the 16, 128, and 512 tiers were all crossed while the
org owned the repo.

## Evidence

### 1. Org-birth (the cleanest proof in the set)

`CreateEvent` = `2024-06-24 19:56:22  mistweaverco/kulala.nvim  CreateEvent  gorillamoe`. It matches the REST
`created_at` (2024-06-24T19:56:21Z) to the second, so the repo was born in the org.

### 2. Personal-name twin

`gorillamoe/kulala.nvim`: 0 events ever in GH Archive, 404 live (0 redirects), never archived.

### 3. In-org tier crossings (first 8 days, event log)

Every event from creation onward carries `mistweaverco/kulala.nvim`:

```
2024-06-24 19:56  CreateEvent  gorillamoe   (birth, in org)
2024-06-26 01:43  WatchEvent   yutkat       (first star, in org)
2024-06-26 18:41  WatchEvent   willothy
2024-06-27 01:59  WatchEvent   tosaka07
```

Daily stars under the org name: 4 on 06-26, 8 on 06-27, 84 on 06-28, and 24 on 06-29, reaching about 158★ by
day 8.

### 4. Tier-crossing verification

Exact crossings, the Nth star in GH Archive, every one recorded under `mistweaverco/kulala.nvim`:

| Tier | Crossed (UTC)                        |
| ---- | ------------------------------------ |
| 16   | 2024-06-28 00:40:45                  |
| 128  | 2024-06-30 16:33:07                  |
| 512  | 2024-08-23 22:29:46                  |
| 4096 | not reached (top tier: silver / 512) |

GH Archive recorded 1,579 WatchEvents (displayed count about 2.1k; the gap is ingestion plus the absence of
un-star events). Catch-all: across every GitHub repo named `*/kulala.nvim`, the only one to ever reach 16 stars
is `mistweaverco/kulala.nvim`, so no personal or other copy ever earned a tier.

### 5. Starstruck attribution

Credited to `mistweaverco/kulala.nvim` for the 16, 128, and 512 tiers. Gold comes from its sibling `bananas`
(see Case 02).

### 6. Transfer-trace

`gorillamoe/kulala.nvim` returns 404 with 0 redirects. As a control, decade-old transfers
(`GoogleCloudPlatform/kubernetes`, `joyent/node`) still redirect, so a transfer would have left a trace.

## Owner

`mistweaverco` is a `"type": "Organization"`.
