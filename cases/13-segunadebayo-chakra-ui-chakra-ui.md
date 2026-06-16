# Case 13: segunadebayo → chakra-ui/chakra-ui

**Class:** separate-twin, resolved (org won every tier race)

**Verdict:** Segun Adebayo (`segunadebayo`) created `chakra-ui/chakra-ui` in the `chakra-ui` org, and it earned
its tiers in a September 2019 star explosion while the org owned it. A separate, earlier personal repo
`segunadebayo/chakra-ui` (created 2019-06-06, 581★, an original rather than a fork) also exists, which is what
made this case need extra scrutiny. The investigation resolves it cleanly: the org repo crossed all four tiers
before the personal repo crossed even the first, and GitHub's achievement detail credits only the org repo.

## Evidence

### 1. Org-birth

`CreateEvent` = `2019-08-17 14:27:54  chakra-ui/chakra-ui  CreateEvent  segunadebayo`.

### 2. The coexisting personal repo (the wrinkle, and why it does not matter)

`segunadebayo/chakra-ui`: created 2019-06-06, about two months before the org repo; `fork: false`, so an
original repo (the early Chakra UI); 581★ at its peak (483 displayed today); 200 live; not archived; no parent
or source. A genuine separate repo with real stars, but not a fork and not a redirect of the org repo.

### 3. The tier race: the org repo won every milestone

The 16-star crossings (GH Archive, Nth star):

- org `chakra-ui/chakra-ui`: 2019-09-04 14:33:55
- personal `segunadebayo/chakra-ui`: 2019-09-05 09:52:43, about 19 hours later

The daily star race in early September 2019:

| Date       | org `chakra-ui/chakra-ui` | personal `segunadebayo/chakra-ui` |
| ---------- | ------------------------- | --------------------------------- |
| 2019-09-04 | 216                       | 5                                 |
| 2019-09-05 | 497                       | 24                                |
| 2019-09-06 | 292                       | 8                                 |

The org repo exploded (216 on day one) and crossed 16 on Sept 4; the personal repo trickled and crossed 16 only
on Sept 5. The same ordering holds for every higher tier:

| Tier | org crossed | personal crossed |
| ---- | ----------- | ---------------- |
| 16   | 2019-09-04  | 2019-09-05       |
| 128  | 2019-09-04  | 2020-02-16       |
| 512  | 2019-09-05  | 2022-02-21       |
| 4096 | 2020-01-13  | never (max 581★) |

So the org repo reached 16, 128, 512, and 4096 first in every case, and the personal repo never held a tier
slot.

### 4. Attribution: only the org repo is credited

`segunadebayo`'s Starstruck achievement-detail page lists only `chakra-ui/chakra-ui` across all four tiers (16,
128, 512, and 4096 gold). `segunadebayo/chakra-ui` does not appear at all.

### 5. Catch-all (resolved)

For basename `chakra-ui`, two repos exceeded 16 stars: `chakra-ui/chakra-ui` (42,908) and
`segunadebayo/chakra-ui` (581). Sections 3 and 4 resolve the ambiguity: the org repo crossed every tier first
and is the only repo credited, so the 581-star personal original never earned a tier.

### 6. Transfer-trace

`segunadebayo/chakra-ui` returns 200 as its own non-fork repo, with no redirect to the org, and the org repo
has its own `CreateEvent`. They coexist; neither is a transfer of the other.

## Owner

`chakra-ui` is a `"type": "Organization"`.
