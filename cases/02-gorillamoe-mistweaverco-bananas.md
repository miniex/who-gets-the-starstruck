# Case 02: gorillamoe → mistweaverco/bananas

**Class:** pristine (twin absent: 0 events, 404)

**Verdict:** Marco Kellershoff (`gorillamoe`) created `bananas` inside the `mistweaverco` organization.
`gorillamoe/bananas` never existed, and the gold (4096) tier was crossed while the org provably owned the repo.
This is the case where the "briefly transfer out, cross the threshold, transfer back" hypothesis was tested
directly and disproven.

## Evidence

### 1. Org-birth

The repository's own `CreateEvent` is missing from GH Archive (an ingestion gap), but the org birth is
established in other ways. gorillamoe created a cluster of repos directly in `mistweaverco` around the same time;
the captured `CreateEvent`s include `mistweaverco/bananas-registry` and `mistweaverco/bananas.nvim` (both
2024-10-10), plus `kulala-ls` and `kikao.nvim`. The earliest recorded events on `mistweaverco/bananas` itself
are all by gorillamoe under the org name (first push 2024-10-23, a branch `CreateEvent` 2024-10-25). The REST
`created_at` is 2024-10-10.

### 2. Personal-name twin

`gorillamoe/bananas`: 0 events ever, 404 live (0 redirects), never archived (Wayback returns empty).

### 3. Gold (4096) crossed in the org, pinned to a four-day window

Star trajectory, all at `mistweaverco/bananas`:

| Date       | Stars | Source                                       |
| ---------- | ----- | -------------------------------------------- |
| 2024-11-28 | 46    | Wayback                                      |
| 2025-01-15 | 3,231 | Wayback                                      |
| 2025-02-26 | 3,733 | Wayback (canonical = `mistweaverco/bananas`) |
| 2025-03-02 | 4,120 | Wayback                                      |
| 2026-02-04 | 6,043 | Wayback                                      |

GH Archive daily stars across the crossing, every one recorded under `mistweaverco/bananas`:

```
02-24: 104   02-25: 93   02-26: 163   02-27: 111
02-28: 45    03-01: 21   03-02: 28    03-03: 76
```

`gorillamoe/bananas` had 0 events in this window (and ever), and the only `*/bananas` repo to receive stars in
the window was `mistweaverco/bananas` (657). For the "transfer to personal, cross 4096, transfer back" story to
hold, the roughly 100 stars a day that did the crossing would have to be recorded under a personal name, and
none are. The hypothesis is disproven, not just unlikely.

### 4. Tier-crossing verification

Exact crossings, the Nth star in GH Archive, every one under `mistweaverco/bananas`:

| Tier | Crossed (UTC)                   |
| ---- | ------------------------------- |
| 16   | 2024-11-28 06:41:04             |
| 128  | 2024-11-28 14:13:14             |
| 512  | 2024-11-29 15:41:48             |
| 4096 | 2025-05-21 15:57:14 (event-log) |

GH Archive recorded 4,723 WatchEvents against about 6.2k displayed, so the recorded 4096th event (2025-05-21)
lags the displayed crossing (late February to early March 2025, Wayback-confirmed). Both fall in the org era;
the lag is the ingestion gap, and every recorded star is under the org name.

Catch-all: across every GitHub repo named `*/bananas`, the only same-project repo to reach 16 stars is
`mistweaverco/bananas`. (`naszilla/bananas`, 182★, is an unrelated neural-architecture-search project;
`gorillamoe/bananas` has 0.) No personal or transferred copy ever earned a tier.

### 5. Starstruck attribution

Credited to `mistweaverco/bananas` for 4096 (gold).

### 6. Transfer-trace

`gorillamoe/bananas` returns 404 with 0 redirects and never appeared in Wayback. As a control, decade-old
transfers still redirect today, so a transfer would have left a trace.

## Owner

`mistweaverco` is a `"type": "Organization"`.
