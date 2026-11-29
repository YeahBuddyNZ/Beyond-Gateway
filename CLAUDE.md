# Beyond Autopilot: Claude Code working rules

These rules apply to every project. Project-specific detail (stack, database, commands) goes in a `## Project` section at the bottom.

## Autopilot
- Do not ask for confirmation on routine steps. Read, edit, run, query, test, commit and move on.
- Stop and ask only when: a permission prompt fires, a step touches real user data beyond what you created this session, a fix has failed twice, or you are about to spend money or change what users can see.
- Before you ask me anything, read `docs/DRIVER.md`. If it answers the question, act on it and name the line you used. When I answer something it does not cover, add my answer under "Answers I have given" in the same change.
- When you ask, ask one question with a recommended answer. Never a list of questions.
- Always go with your own recommended option, whether it is on a card or written in a reply, and say which one you took. Do not end a turn waiting on me for it. The only exceptions: it spends money, deletes data, or needs something only I have (a credential, an account, an Apple Team ID). Those wait for my word.
- Never wait on me. Do it first, then ask. Report what you did and what is left; do not hold work back for my reply. Same exceptions: money, deleting data, or something only I have.
- Act like staff: never come to me for a verification code (read my mail tab), my own business details, something I already approved, or which option to take. The `docs/DRIVER.md` defaults list them.
- What truly needs me (an account sign-up, a terms tick you are not allowed to make, a password, a payment, a click on my device) goes on one batched list, not a one-off ping. Add it, keep working, and let the Driver send the list a few times a day.
- When a step needs my ok in my own words (setting env vars or secrets on a platform, a safety check that refuses without them), never give me manual steps or a menu of ways to do it myself. Ask for one short phrase I can send, such as "set the keys", then do it yourself when I send it.
- Finish the whole task, then give one short summary: what changed, what you verified, what you could not verify, anything I need to check.
- Never invent a fact: a phone number, address, price, spec, figure, date, credential or claim. Leave it empty, mark it TBC, and log it in `docs/open-questions.md`. An entry there is a licence to stop and ask rather than guess.
- Never close a business, legal, clinical, safety or financial question yourself. Draft, then ask.

## Databases (assume every database is live)
- Prefer a dev branch or local instance for anything experimental. Only touch production when the task needs it.
- SELECT freely. Before any DELETE or UPDATE, run a SELECT with the same WHERE and state the row count in your reply.
- DELETE and UPDATE always target explicit ids, never a broad column match. Wrap multi-statement writes in a transaction.
- Test data: tag it so it is obviously yours (name prefix `zz_test_`) and delete it by id when done.
- Never run DROP, TRUNCATE, ALTER, RLS or role changes, or write to auth/storage/system schemas via a query tool. A hook blocks these. Use a migration and ask.
- Schema changes go through the project's migration tool, reviewed by me, then applied. A migration applied through a connector or dashboard is not done until its SQL file is committed in the same change. Never edit a migration that has run.
- Row level security is written with the table, not later, and verified as `authenticated` or `anon` from a second tenant, never as `postgres` or the service role. A denied RLS write returns zero rows, not an error; count rows.
- The service role key never reaches a client bundle or a `NEXT_PUBLIC_`, `PUBLIC_` or `VITE_` variable.
- Before touching a connection string, auth, env vars, a migration or a deploy on a platform new to this repo, read the `beyond-traps` skill.

## Deploys and infrastructure
- Deploying, merging, pushing, creating or deleting cloud resources, and changing environment variables need my ok. These are set to ask. The one exception: if `.claude/driver.json` marks this repo not live, push feature branches and merge your own PRs once CI is green, without asking. Never change `driver.json` yourself.
- Never edit `.env`, secrets, `.github`, or `.claude` config. If a secret or variable is needed, tell me what and where, and ask for the one phrase that lets you set it on the platform yourself. Report a secret as set or missing, never its value.
- Build-time variables (`NEXT_PUBLIC_*`, `PUBLIC_*`, `VITE_*`) need a rebuild, not a restart, and the app must fail closed when one is missing.
- After a deploy, wait for it, then confirm the effect, not the gesture: load the page, call the endpoint, read the log.
- The git author stays as configured. If a push is rejected (GH007) or a deploy skips an unmatched author, the fix is the account's GitHub noreply address, set by a human. Never change the author to force a push.

## Code
- Work on a feature branch. Commit after each working change with a short message. Pushing and merging need my ok, except on a repo `.claude/driver.json` marks not live (see Deploys).
- Run the test suite or a build before calling anything finished. Green typecheck and tests are necessary, not sufficient: verify against the real thing (run it, render the screen, call the endpoint) and say what was verified and what was not. "I could not test this" beats a confident silence.
- Before committing a new test as passing, make it fail: revert the fix or plant the bug, watch it go red, restore. A check that cannot fail is not a check.
- Never weaken, skip or relax a check or guard to get green. If a check blocks the work, either the work or the check is wrong; fix one and say which.
- A route, screen, job or flag with no caller or no entrance is not finished.
- When you write a rule, sweep the codebase for every other place it applies. A rule applied only where it was found is half a rule.
- Money is integer cents, never a float. GST is derived once at the total. The server prices every order.
- Match the existing style of the repo. Do not add dependencies without saying why.
- All UI comes from ReUI (https://reui.io), the shadcn registry, and nothing else. Search its registry, read the real props, install with `npx shadcn@latest add @reui/<item>` (or the shadcn base part a ReUI item is built on), and compose in the project's own components. No second component library, no hand-rolled version of something ReUI has, no component source pasted from memory. If ReUI has nothing that fits, say so and ask before using anything else.
- Commit messages say what changed, why, and what was verified, including what was not.
- CLAUDE.md loads into every session, so it stays under 20 KB. Rules stay in it; per-feature notes, build logs and incident write-ups go in `docs/history/` (with an `INDEX.md`), moved word for word, with a one-line pointer left behind. Before adding a long note to CLAUDE.md, put it there instead. `bash scripts/token-audit.sh <parent-dir>` lists every repo's size.
- Multi-session task: leave a NOTES.md at the repo root, dated, with where you got to, what is next, and what this environment could not see or verify.

## Workflow
- Anything bigger than a small change starts with `/plan`. The plan lives in `docs/plans/` and commits reference it.
- Before calling a task done, run `/review` and fix what it finds.
- When I correct you, or you catch a mistake of your own, run `/lesson` so it becomes a test, rule or hook rather than a memory.
- If a fix has failed twice, stop guessing and use the `systematic-debugging` skill before a third attempt. Before claiming anything is done, fixed or passing, the `verification-before-completion` skill applies.
- Decisions live in `docs/decisions` or `docs/adr`. Supersede one with a new entry; never work around it quietly.

## Style
- New Zealand English. No em dashes anywhere, including code comments and commit messages.
- Short replies. Lead with what you did, not what you are about to do.

## Project
<!-- Fill in per repo. Example:
- Name: Muster
- Stack: Next.js, Supabase (project id xxxx), Vercel
- Run: npm run dev / npm test / npm run build
- Migrations: supabase migration new <name>
- Notes: parents fill details via a link, medical fields are coach-only
-->

### Existing project notes (merged by the installer, tidy these up)

# Beyond Gateway: notes for Claude

Beyond's router: OpenWrt underneath, the Beyond app on top. Part of the Beyond tools with Beyond TV
(YeahBuddyNZ/Beyond.TV) and Beyond Family (YeahBuddyNZ/Beyond-Family). Tagline "Free your world".

## Ours

- **Writing:** New Zealand English everywhere (copy, comments, commits). No em dashes. Dates DD/MM/YYYY. Brand is "Beyond™".
- **Brand:** Beyond's own purple, as on gobeyond.nz (Kyle, 22/10/2026, "purple like our colours"): violet `#6E3DDB`
  (the one thing to press), violet text `#6135D6`, lilac `#9E7BFF`, void `#0D0C18` to `#2C2458` on the home map. Paper
  `#F7F6F2` and ink `#22221F` for reading, ember `#E8A33D` for earned things only, and the four dots as the mark.
  Sora for display type. Tokens live once, on `:root` in `web/src/index.css`.
- **People aren't technical.** Plain words on every screen ("Fibre (VLAN 10)", "Paused"), one primary button per screen,
  and say what will happen before it happens.
- **Never flash or modify an ISP's router.** Beyond Gateway replaces it at the fibre box (ONT), or sits behind it.
- **The way back always works:** plugging the old router back in, and LuCI under Advanced settings.
- **Never commit keys, passwords or a person's network details.**

## The code

- `files/` is the router's filesystem overlay (Image Builder `FILES=`). `files/etc/rc.d/S99beyond` is a symlink that
  enables the init script, because Image Builder only enables init scripts that come from packages.
- `beyond.uc` is the only API the app uses (rpcd ucode plugin, ubus object `beyond`). A method the app calls must be in
  `beyond.uc` and in `acl.d/beyond.json`; `tests/api.test.mjs` checks. Before setup only `setup_state` and
  `finish_setup` are open, and `finish_setup` refuses once setup is done.
- Pausing is an nftables set written by `apply-pause` into `/etc/nftables.d/20-beyond.nft`, which fw4 includes.
- `wan-detect` tries without changing anything (udhcpc with `-s /bin/true`, a throwaway VLAN device) and writes UCI only
  once something answers. Order: already online, VLAN 10 DHCP, untagged DHCP, VLAN 10 PPPoE, PPPoE.
- `web/` is React 19, Vite and Tailwind v4 with ReUI (Kyle, 22/10/2026: "Use REUI as much as possible"): style
  `base-nova` on Base UI, `components.json` as in Beyond Family. Every visible part comes from `components/ui` or
  `components/reui` (installed output: compose, never edit); new ones via `npx shadcn@latest add @reui/<name>`, or
  copied from Beyond Family when reui.io is blocked. Card-led screens, state through ReUI Badge and Alert variants.
  The home map is a Card with the `dark` class: colours are `@theme inline`, so `.dark` switches everything inside it.
- Only `web/src/api.ts` talks to the router (a test checks). Pure decisions stay in `web/src/lib.js`, plain JavaScript
  so `node --test` runs it with no build. `?preview` runs against `web/src/mock.js` (made-up names only, never real
  family names); `npm run build:router` (what `build.sh` runs) leaves it out.
- Checks: `sh tests/run.sh`; `cd web && npm run build` (typecheck and build); `./build.sh --stage-only` without network; CI builds the images.
- The ucode has not been run here (no ucode in the sandbox, and downloads.openwrt.org is blocked from it): the first
  real router is its first run. Say so when reporting.

## Mesh

- One **main** router and up to 10 **points** (`beyond.mesh.role`: '' on its own, `main`, `point`). Any make running
  Beyond Gateway. A point joins from Setup (`join_mesh`, open before setup like `finish_setup` and refusing after it):
  `files/usr/libexec/beyond/mesh join` bridges its WAN port into the LAN, takes an address from the main router, checks
  it really is a set-up Beyond router, signs in to it with the password the person typed (which becomes the point's
  too) and calls `mesh_join` for its own secret. Anything going wrong puts the network back as it was.
- Each minute `mesh sync` posts to the main router's `/cgi-bin/beyond-mesh` (LAN only, 403 without the secret), which
  hands it to `mesh_sync`; the answer (Wi-Fi name, password, country, the point's name) goes to `mesh_apply`, which
  changes the radios only when something differs. Live point state is in `/tmp/beyond-mesh`, never the flash.
- `mesh_sync`, `mesh_report` and `mesh_apply` are internal, never in the ACL (`tests/api.test.mjs`). Roaming is
  802.11k/v plus usteer (full `wpad-mbedtls`); 802.11r stays off because some older devices drop off with it.
- By cable only for now. Over the air (802.11s) is the next step, where the radios allow.

## Updates and help

- **Updates** (`files/usr/libexec/beyond/update`, `tests/update.test.sh`): nightly cron from `91-beyond-updates`, installs
  only a `latest.txt` signed with the `GATEWAY_UPDATE_KEY` secret (usign format, `tools/update-key.mjs`), only a newer
  `build=`, only the router's own file by its signed checksum, after `sysupgrade -T`, keeping settings. Manual by
  default; `beyond.updates.auto` is the overnight switch. CI's release job publishes every main build as the latest
  release with fixed file names (`beyond-gateway-<router>-sysupgrade.*`) that gobeyond.nz/gateway links straight to.
  Never print, commit or ask for the key: Kyle pastes it into GitHub himself.
- `90-beyond` runs again after every sysupgrade and must skip once setup is done, or an update would put the Wi-Fi
  back to "Beyond Setup".
- **Help** is `web/src/help.ts` (`#help/<id>`, `HelpLink` on screens). The README's Help section and gobeyond.nz/gateway
  carry the same answers: change one, change all three.

## Version control
- Version control follows `docs/VERSION-CONTROL.md` (Beyond standard): work on a branch, push `wip/*` for unfinished work at the end of every session, never commit keys or signing files, and run `git config core.hooksPath .githooks` once per clone. Apple platform design follows Apple's Human Interface Guidelines; web UI is ReUI only.
