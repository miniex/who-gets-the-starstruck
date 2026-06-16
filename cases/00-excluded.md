# Excluded candidates

Two candidates surfaced during discovery but did not meet the bar. They are listed here for honesty.

## carllerche, rust-lang/cargo (the credited repo is not one he created)

`carllerche` did create an org repo: `tokio-rs/tokio` (`CreateEvent` 2016-08-03 17:06:12, in the org). But his
Starstruck achievement-detail page surfaces `rust-lang/cargo`, which `brson` created (`CreateEvent`
2014-03-04), not carllerche. So the repo credited to his badge is not one he created, and the org repo he did
create (`tokio`) is not the one shown. That breaks the clean "creator equals credited repo" chain, so it is not
counted. It remains consistent with the broader finding, since `rust-lang/cargo` is org-owned, but the
attribution here is ambiguous, so the case does not lean on it.

## juliusmarminge, t3-oss/create-t3-turbo (no org-birth, so it was transferred)

His Starstruck surfaces `t3-oss/create-t3-turbo` (an org repo), and he did create `t3-oss/create-t3-app` in the
org. But `t3-oss/create-t3-turbo` has no `CreateEvent (ref_type=repository)` under the org name in GH Archive,
the signature of a repo created on a personal account and then transferred into the org. Without an org birth
it does not meet the "created directly in the org" bar, so it is excluded.

## ry and tomchristie (could not verify)

`denoland/deno` (ry) and `encode/starlette` (tomchristie) are both org-born by their creators, confirmed by
`CreateEvent`s, but those users' achievement pages were hidden or did not load, so the attribution step could
not be confirmed. Neither refuted nor counted.
