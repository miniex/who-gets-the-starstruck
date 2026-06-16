# Who gets the Starstruck? Reverse-engineering an undocumented GitHub rule from the public event log

> Written 2026-06-16. The evidence comes from GitHub profiles and the REST API, the Wayback Machine, and the
> GH Archive public event log (the ClickHouse `github_events` dataset).

<p align="center">🇺🇸 <b>English (US)</b> / 🇰🇷 <a href="README.ko_KR.md">한국어</a></p>

## The question

GitHub's Starstruck achievement is for "a repository you created" that crosses 16, 128, 512, or 4096 stars
(default, bronze, silver, gold). But when the repository lives under an **organization** rather than your
personal account, who gets the badge, and does it count at all? GitHub has never documented this, and most
guides repeat the same assumption: only your personal repos count.

That assumption is wrong. The badge follows whoever **created** the repository, even when it sits inside an org
the creator does not personally own. Here is how I ran into it, and how I proved it from the public record.

## How I noticed

I had always believed Starstruck only came from personal repositories. Then I opened a pull request against
one of gorillamoe's projects, and while I was on his profile I saw his Starstruck badge pointing at that very
repository, which lives under the `mistweaverco` organization, not his personal account. That contradicted
everything I thought I knew about the badge, so I went looking for the actual rule. That is why gorillamoe is
Case 01 and 02: his profile is where the question started.

## The answer

The trigger is being the repository's creator, not being an org owner or member.

- Create a repository, even directly inside an organization you do not personally own, and when it crosses the
  thresholds while the org owns it, the badge lands on your personal profile.
- Join an org as owner or member without creating the popular repo, and you get nothing. That gap is the
  subject of long-standing, still-unanswered GitHub feature requests.
- The badge is keyed to the creator. Once earned, it stays on that person's profile even if the repository is
  later transferred.

## How I proved it

The hard part is separating "created in the org" from "created personally, then transferred in," and showing a
repo was org-owned at the exact moment it crossed a threshold. Three sources, used together, settle it. This is
the same GH Archive forensics that the
["Six Million (Suspected) Fake Stars on GitHub"](https://arxiv.org/abs/2412.13459) researchers (ICSE 2026) and
[Dagster's fake-star detector](https://github.com/dagster-io/fake-star-detector) use, here aimed at a different
question.

1. Live HTTP redirect check. GitHub keeps a permanent 301 redirect at a repo's old path after a transfer, so
   if `user/repo` returns 404 with no redirect, the repo was almost certainly never there. As a control,
   ten-year-old transfers like `GoogleCloudPlatform/kubernetes` and `joyent/node` still redirect today, which
   shows the redirects are durable.
2. Wayback Machine. A snapshot proves a page was live at a given URL and time, so it is strong positive
   evidence. It is weak as negative evidence, since coverage is incomplete. Used to read historical star counts
   at the org URL.
3. GH Archive event log, the decisive one. Every public event (`WatchEvent` for a star, `CreateEvent` for repo
   creation, and so on) is recorded append-only with the repo's name as it stood at that moment, and transfers
   never rewrite past events. A `CreateEvent (ref_type=repository)` shows where and by whom a repo was first
   created, and each star carries the name the repo had when that star was given.

### The proof that closes the loophole

The obvious objection: maybe the creator briefly transferred the repo to a personal account, let it cross the
threshold there, and transferred it back, so the badge was really earned personally. The event log rules this
out. Take `mistweaverco/bananas`, which crossed 4096 stars (gold). Across the crossing window, every single
day's stars are recorded under `mistweaverco/bananas`:

```
02-24: 104   02-25: 93   02-26: 163   02-27: 111
02-28: 45    03-01: 21   03-02: 28    03-03: 76
```

`gorillamoe/bananas` has zero events in the entire archive, and the only `*/bananas` repo to receive any stars
in that window was the org one. For the transfer story to hold, the roughly 100 stars a day that did the
crossing would have to appear under a personal name, and none do.

A second example is sharper. Chakra UI existed as two same-named repos at once: the personal
`segunadebayo/chakra-ui` (created first) and the org `chakra-ui/chakra-ui`. The org repo crossed 16 stars on
2019-09-04 at 14:33; the personal one crossed 16 on 2019-09-05 at 09:52, about 19 hours later. The achievement
goes to whichever repo reaches a milestone first, so the org repo took the badge by a 19-hour margin, and
GitHub's achievement-detail page credits only the org repo.

## The cases

Fourteen repositories across thirteen people, each created directly inside an organization, each earning its
creator a Starstruck tier while the org owned it. The full dossiers, with exact tier-crossing timestamps and
per-repo checks, are in [`cases/`](cases/README.md). Each one passes the same five tests: an org-birth
`CreateEvent`, a personal-name twin that is absent or too small to hold a tier, every tier crossing recorded
under the org name, a per-basename catch-all, and a GitHub achievement-detail page that credits the org repo.

| #   | Creator         | Org repo                        | Stars | Top tier |
| --- | --------------- | ------------------------------- | ----- | -------- |
| 01  | gorillamoe      | mistweaverco/kulala.nvim        | 2.1k  | silver   |
| 02  | gorillamoe      | mistweaverco/bananas            | 6.2k  | gold     |
| 03  | jmikrut         | payloadcms/payload              | 43k   | gold     |
| 04  | timothycarambat | Mintplex-Labs/anything-llm      | 62k   | gold     |
| 05  | rubenfiszel     | windmill-labs/windmill          | 17k   | gold     |
| 06  | Pocco81         | catppuccin/catppuccin           | 19k   | gold     |
| 07  | cart            | bevyengine/bevy                 | 47k   | gold     |
| 08  | Fenny           | gofiber/fiber                   | 40k   | gold     |
| 09  | ishaan-jaff     | BerriAI/litellm                 | 51k   | gold     |
| 10  | vigoux          | nvim-treesitter/nvim-treesitter | 14k   | gold     |
| 11  | danielhanchen   | unslothai/unsloth               | 67k   | gold     |
| 12  | eldadfux        | appwrite/appwrite               | 56k   | gold     |
| 13  | segunadebayo    | chakra-ui/chakra-ui             | 40k   | gold     |
| 14  | Rich-Harris     | gobblejs/gobble                 | 330   | bronze   |

The cases span 2014 to 2024 across Rust, JavaScript/TypeScript, Go, Python, and Neovim plugins, so the pattern
reproduces independently rather than resting on one example.

### Excluded candidates and counter-examples

Two candidates did not pass and are written up in [`cases/00-excluded.md`](cases/00-excluded.md): `carllerche`,
whose badge surfaces `rust-lang/cargo` (a repo he did not create), and `juliusmarminge`, whose
`t3-oss/create-t3-turbo` has no org-birth event and so was transferred in.

Many well-known org repos returned no org `CreateEvent` at all, meaning they were created on a personal account
and transferred into the org, a different path: `oven-sh/bun`, `ollama/ollama`, `withastro/astro`,
`biomejs/biome`, `zed-industries/zed`, `vitejs/vite`, and `langchain-ai/langchain` (formerly
`hwchase17/langchain`), among others.

## Do it yourself

The same recipe works on any user or repo. Point the first command at a person to see which repos their badge
credits, then point the rest at a repo to see where it was born and the name it carried at each star.

```bash
# Which repos does a user's Starstruck credit? An org owner in the output means an org-credited badge.
curl -s -H "Turbo-Frame: achievement-detail" -H "X-Requested-With: XMLHttpRequest" \
  "https://github.com/users/<USER>/achievements/starstruck/detail?hovercard=1" \
  | grep -oE '[A-Za-z0-9._-]+/[A-Za-z0-9._-]+'
```

```bash
ch() { curl -s 'https://play.clickhouse.com/?user=play&default_format=TabSeparatedWithNames' --data-binary "$1"; }

# Where and by whom was a repo first created? The owner in repo_name is where; actor is the creator.
ch "SELECT created_at, repo_name, actor_login
    FROM github_events
    WHERE event_type='CreateEvent' AND ref_type='repository' AND repo_name='<ORG>/<REPO>'"

# Did a personal copy ever exist or get stars?
ch "SELECT count() FROM github_events WHERE repo_name='<USER>/<REPO>'"

# Daily stars and the name they were recorded under, across a window.
ch "SELECT toDate(created_at) AS d, countIf(event_type='WatchEvent') AS stars
    FROM github_events
    WHERE repo_name='<ORG>/<REPO>' AND created_at BETWEEN '<from>' AND '<to>'
    GROUP BY d ORDER BY d"
```

```bash
# Transfer trace: 404 with 0 redirects means the repo never lived at that path.
curl -s -L -o /dev/null -w "code=%{http_code} redirects=%{num_redirects}\n" "https://github.com/<USER>/<REPO>"
```

## Limitations

- GitHub does not document the rule. "The creator gets it" is reconstructed from behavior, not from a spec, so
  GitHub could change it.
- The achievement-detail page shows only the first repo to reach each tier, so a creator's flagship org repo
  can be missing if older repos already filled those slots. Rich Harris is the clearest case: he created
  `sveltejs/svelte` in an org, but his badge surfaces older repos.
- A missing Wayback snapshot proves nothing. Every decisive claim here rests on GH Archive event records and
  GitHub's own creation and badge data.

## License

This work is licensed under [CC BY 4.0](LICENSE).

© 2026 Han Damin ([@miniex](https://github.com/miniex))
