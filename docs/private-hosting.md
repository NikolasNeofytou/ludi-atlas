# Private hosting: Cloudflare Pages behind Cloudflare Access

Until 30 Dec 2026 this repo was public and GitHub Pages served the atlas at
`atlas.ludi.football`. Anyone could read `venues.json`: 56 venues with their
pipeline stage, next action and 71 log notes on competitors and deals. On a
free GitHub account a private repo cannot publish Pages, so the page moves to
Cloudflare Pages, and Cloudflare Access puts an email sign-in in front of it.
Both are free at this size (Access is free up to 50 users).

The order matters: the new page is up and locked **before** the old one goes
away, so the crew is never without it and the data is never open in two
places longer than it has to be.

## One-time move (about 20 minutes, all in the browser)

1. **Cloudflare account.** Sign in at `dash.cloudflare.com` (create a free
   account if there is none) and turn on two-factor sign-in with a passkey or
   an authenticator app, not SMS.
2. **Create the Pages project.** Workers & Pages → Create → Pages → Connect
   to Git → GitHub → install the Cloudflare app on **only** the `ludi-atlas`
   repo → select it.
   - Project name: `ludi-atlas` (the address becomes `ludi-atlas.pages.dev`;
     if the name is taken, Cloudflare adds a suffix, so use the address it
     shows you in the steps below).
   - Production branch: `main`. Framework preset: None. Build command:
     empty. Build output directory: `/`.
   - Save and Deploy. Do not share the address yet: it is public until
     step 4.
3. **Turn on Zero Trust.** In the dashboard open Zero Trust, pick a team name
   (for example `ludi`) and the Free plan. Under Settings → Authentication →
   Login methods, check that **One-time PIN** is listed.
4. **Lock the page.** Zero Trust → Access controls → Applications → Create
   new application → Self-hosted (Cloudflare renames these menus now and
   then; the names here are from its docs in December 2026).
   - Name: `Ludi atlas`. Session duration: 1 month (the crew opens it on
     their phones in the field).
   - Add two public hostnames: domain `ludi-atlas.pages.dev` with the
     subdomain empty, and the same domain with subdomain `*`. The first is
     the page; the second covers the per-deploy preview addresses, which
     otherwise stay public forever.
   - Policy: name `Readers`, action **Allow**, include → Emails → your
     address, Louka's and Theophanis's.
   - Login methods: One-time PIN only.
5. **Test it.** Open `https://ludi-atlas.pages.dev` in a private window. It
   must show Cloudflare's sign-in page, not the map. Enter your email, type
   the code, and check the map and a venue's log load. Then try an address
   that is not on the list: no code arrives. Also open
   `https://ludi-atlas.pages.dev/venues.json` in a fresh private window: it
   must ask for sign-in too.
6. **Make the repo private.** GitHub → `ludi-atlas` → Settings → General →
   Danger Zone → Change visibility → Private. GitHub unpublishes the old
   Pages site with it. Check `https://atlas.ludi.football/venues.json` no
   longer answers (allow ten minutes for the cache).
7. **Remove the old address.** In the DNS panel for `ludi.football`, delete
   the `atlas` CNAME record that points at `nikolasneofytou.github.io`. A
   record left pointing at a GitHub Pages site that no longer exists can be
   claimed by someone else's repo. Then delete the `CNAME` file from this
   repo.
8. **Tell the crew.** Send Louka and Theophanis the new address. The first
   time, they type their email and the six-digit code from their inbox; after
   that the phone stays signed in for a month.

## Keeping `atlas.ludi.football` (optional, later)

Access can only guard a hostname whose DNS zone is on Cloudflare. If
`ludi.football`'s nameservers move to Cloudflare one day: add
`atlas.ludi.football` as a custom domain on the Pages project, then add it as
a third hostname on the same Access application **before** sharing it. Until
then the `pages.dev` address is the one to use.

## Day to day

- **Publish:** unchanged. Export JSON, replace `venues.json`, push to `main`.
  Cloudflare redeploys in about a minute.
- **Add or remove a reader:** Zero Trust → Access controls → Applications → Ludi atlas
  → Policies → Readers → edit the email list. Removing an address takes
  effect at once if you also press Revoke on their session (Zero Trust → My
  team → Users).
- **Who looked:** Zero Trust → Logs → Access shows every sign-in.

## What this does not undo

The repo was public from its first commit, and so was the page. Assume the
notes published before the move have been read or copied: making the repo
private stops new readers, it does not recall old copies. Nothing secret
(no keys, no passwords) was ever in the repo: all 26 commits were scanned
with gitleaks on 26 Dec 2026.
