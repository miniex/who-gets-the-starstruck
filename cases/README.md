# Per-case dossiers

Each file investigates one person who earned GitHub Starstruck from an organization-owned repository they
created. Every case is checked the same way:

1. Org-birth. A `CreateEvent (ref_type='repository')` in GH Archive shows the repo was created directly under
   the org by that person. Where the create event is missing (an archive gap), the repo's earliest recorded
   events are all under the org name by that person instead.
2. Personal-name twin. `creator/repo` is checked in GH Archive and live. It is either absent (0 events, 404) or
   a maintainer fork or prototype that never reached 16 stars, so it cannot account for any tier.
3. In-org tier crossings. Because the repo is org-born and the twin never crossed 16 stars, every tier (16,
   128, 512, 4096) was necessarily crossed while the org owned it, and the star events carry the org name.
4. Attribution. GitHub's achievement-detail endpoint credits the person's Starstruck to the org repo.
5. Org confirmation. The owner is a `"type": "Organization"` in the REST API.

Classes: pristine (twin absent), fork-twin (twin exists but stayed under 16 stars), and separate-twin (a
distinct same-named personal repo exists, while the org repo still earns and is credited).

Each org repo below links to its full dossier.

| #   | Person                     | Org repo                                         | Stars | Class                                             |
| --- | -------------------------- | ------------------------------------------------ | ----- | ------------------------------------------------- |
| 01  | gorillamoe                 | [mistweaverco/kulala.nvim][c01]                  | 2.1k  | pristine                                          |
| 02  | gorillamoe                 | [mistweaverco/bananas][c02]                      | 6.2k  | pristine                                          |
| 03  | jmikrut                    | [payloadcms/payload][c03]                        | 43k   | pristine                                          |
| 04  | timothycarambat            | [Mintplex-Labs/anything-llm][c04]                | 62k   | pristine                                          |
| 05  | rubenfiszel                | [windmill-labs/windmill][c05]                    | 17k   | pristine                                          |
| 06  | Pocco81                    | [catppuccin/catppuccin][c06]                     | 19k   | pristine                                          |
| 07  | cart                       | [bevyengine/bevy][c07]                           | 47k   | fork-twin (37★ fork)                              |
| 08  | Fenny                      | [gofiber/fiber][c08]                             | 40k   | fork-twin (8★ fork)                               |
| 09  | ishaan-jaff                | [BerriAI/litellm][c09]                           | 51k   | fork-twin (2★ fork)                               |
| 10  | vigoux                     | [nvim-treesitter/nvim-treesitter][c10]           | 14k   | fork-twin (0★ fork)                               |
| 11  | danielhanchen              | [unslothai/unsloth][c11]                         | 67k   | fork-twin (0★, deleted)                           |
| 12  | eldadfux                   | [appwrite/appwrite][c12]                         | 56k   | fork-twin (3★)                                    |
| 13  | segunadebayo               | [chakra-ui/chakra-ui][c13]                       | 40k   | separate-twin, resolved (org won every tier race) |
| 14  | Rich-Harris                | [gobblejs/gobble][c14]                           | 330   | small org repo (low tiers)                        |
| 00  | [excluded](00-excluded.md) | carllerche/cargo, juliusmarminge/create-t3-turbo |       | did not meet the bar                              |

Cases 01 and 02 are the same person (gorillamoe), split by repository: `kulala.nvim` carries the 16, 128, and
512 tiers, and `bananas` carries 4096 (gold).

## Tier-crossing matrix

The date the Nth star landed in GH Archive (16, 128, 512, 4096), all under the org repo name. The per-basename
catch-all confirms that no same-project personal or other copy ever reached 16 stars. Case 13 is the only one
with a same-named original personal repo that crossed 16 at all, at 581 stars, but the org repo crossed every
tier more than 19 hours earlier and is the sole repo GitHub credits, so it is fully resolved (see its file).

| #   | Org repo                        | t16        | t128       | t512        | t4096                 |
| --- | ------------------------------- | ---------- | ---------- | ----------- | --------------------- |
| 01  | mistweaverco/kulala.nvim        | 2024-06-28 | 2024-06-30 | 2024-08-23  | not reached           |
| 02  | mistweaverco/bananas            | 2024-11-28 | 2024-11-28 | 2024-11-29  | 2025-05-21 (see note) |
| 03  | payloadcms/payload              | 2021-01-13 | 2021-02-24 | 2022-01-05  | 2022-06-13            |
| 04  | Mintplex-Labs/anything-llm      | 2023-06-08 | 2023-06-08 | 2023-06-10  | 2023-12-14            |
| 05  | windmill-labs/windmill          | 2022-05-05 | 2022-05-05 | 2022-05-12  | 2023-05-19            |
| 06  | catppuccin/catppuccin           | 2021-12-05 | 2021-12-09 | 2022-01-27  | 2022-11-17            |
| 07  | bevyengine/bevy                 | 2020-08-10 | 2020-08-10 | 2020-08-11  | 2020-09-27            |
| 08  | gofiber/fiber                   | 2020-01-20 | 2020-02-04 | 2020-02-07  | 2020-04-14            |
| 09  | BerriAI/litellm                 | 2023-07-27 | 2023-07-30 | 2023-08-16  | 2024-01-10            |
| 10  | nvim-treesitter/nvim-treesitter | 2020-04-24 | 2020-07-04 | 2020-10-28  | 2022-06-15            |
| 11  | unslothai/unsloth               | 2023-12-01 | 2023-12-01 | 2023-12-02  | 2024-03-20            |
| 12  | appwrite/appwrite               | 2019-08-26 | 2019-09-02 | 2019-09-10  | 2021-01-10            |
| 13  | chakra-ui/chakra-ui             | 2019-09-04 | 2019-09-04 | 2019-09-05  | 2020-01-13            |
| 14  | gobblejs/gobble                 | 2014-08-30 | 2015-02-09 | not reached | not reached           |

Note on case 02: the recorded 4096 date is the event-log date. The displayed-count crossing was earlier,
around late February to early March 2025 (Wayback-confirmed), and both fall in the org era. The recorded date
lags because GH Archive's event total runs slightly below the displayed star count (append-only, with
occasional ingestion gaps).

Star counts: the left column is GitHub's displayed count (REST API, 2026-06-16). GH Archive `WatchEvent` totals
run slightly lower (append-only, no un-star events, occasional gaps).

See the parent [`../README.en_US.md`](../README.en_US.md) for the methodology, the transfer-hypothesis disproof,
and reproduction commands.

[c01]: 01-gorillamoe-mistweaverco-kulala-nvim.md
[c02]: 02-gorillamoe-mistweaverco-bananas.md
[c03]: 03-jmikrut-payloadcms-payload.md
[c04]: 04-timothycarambat-mintplex-labs-anything-llm.md
[c05]: 05-rubenfiszel-windmill-labs-windmill.md
[c06]: 06-pocco81-catppuccin-catppuccin.md
[c07]: 07-cart-bevyengine-bevy.md
[c08]: 08-fenny-gofiber-fiber.md
[c09]: 09-ishaan-jaff-berriai-litellm.md
[c10]: 10-vigoux-nvim-treesitter-nvim-treesitter.md
[c11]: 11-danielhanchen-unslothai-unsloth.md
[c12]: 12-eldadfux-appwrite-appwrite.md
[c13]: 13-segunadebayo-chakra-ui-chakra-ui.md
[c14]: 14-rich-harris-gobblejs-gobble.md
