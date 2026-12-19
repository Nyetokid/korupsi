# Plan

The single list of work for this repository: what is done, what is next, and what is
waiting. There is no other todo file, issue board or spec. Design reasons live in
`docs/design/game-design.md`, server details in `docs/deploy.md`; this file only tracks
work and points at them.

Last updated: 2026-12-19 · Last tagged release: `v0.9.1`. What is live is the latest
published release that deployed: check `gh run list --workflow deploy.yml`, not this line.

## Rules for whoever updates this file

1. **Read it before starting, update it in the same commit as the work.** A commit that
   finishes or starts an item changes its line here. Work outside the repository (server,
   GitHub settings) gets its line updated in the next commit, with the date.
2. **Done means evidence.** Tick `[x]` only with a PR number, a commit, or a dated note of
   what was checked. No evidence, no tick.
3. **The code wins.** If this file and the repository disagree, the repository is right:
   check (`git log`, the code, `gh pr list`) and correct this file. Never act on a line
   here without confirming it is still true.
4. **Keep items small and stable.** IDs never change or get reused. Split an item by
   adding new IDs; drop one by moving it to *Dropped* with the reason.
5. **No secrets and no weaknesses in detail.** The repository is public. Write "harden
   SSH", not what is currently open, and never a host, user, path to a credential or a
   password.
6. **Keep it short.** Done items older than one release collapse into one line per
   release.
7. **Order is urgency.** Within a section, the first open item is the next one to do.

Status: `[ ]` to do · `[~]` in progress (name the last commit) · `[x]` done · `[!]` blocked
(say on what)

## Now

- [ ] **T10 — Recheck the Kelurahan after v0.8.0.** Read the 7-day Kelurahan JSON export
  from 2026-11-23 for a full window after the tuning (`docs/telemetry.md`).
- [ ] **T11 — Read the first Kecamatan numbers.** From 2026-11-26, check the Kecamatan
  export for progress through the two machines and catches by the copier. If the sample
  is small, treat the numbers as hints.
- [ ] **P6 — Try Bagikan hasil in Chrome on an Android phone.** Check the share sheet
  and the picture fallback on a real device. Not a blocker for Kecamatan.
- [ ] **T8 — Renew the GeoIP file every month**, next in early December 2026: DB-IP
  publishes a new one monthly (`docs/deploy.md`, The GeoIP file). An old file keeps
  working, only less accurately. Waiting on the maintainer, or on an agent asked to.

## Later

- [ ] **P4 — Floors 03 to 05:** Dinas, Kementerian, the roof and the way out.
- [ ] **P5 — A mode without checkpoints**, once the tower is whole.
- [!] **C1 — Remove the service worker kill switch** after 2027-02: delete `public/sw.js`,
  its nginx location, the smoke test line in `ci.yml`, and `tests/sw.test.mjs`. Blocked
  on the date: old installs need the switch until then.

## Done

- [x] **Workflow** — 2026-12-19: the maintainer pushes straight to `main` (`bbb1f01`). Two
  rulesets replace the classic branch protection: pull requests from others still need the
  four checks, no longer up to date with `main`, and nobody can force-push, delete or
  merge-commit `main`. The dev-tools group update (#66) was merged once its checks passed.
- [x] **v0.9.1** — released and deployed 2026-11-29 (release run 46227335527, deploy run
  46227475495): live as `0.9.1+f2609da`, `/api/health` 404, `/panel/` 401. Maintenance
  only, nothing changed for players: built with Node 26 LTS (#63), and the collector unit
  and the deploy's Node check use Node from `/opt/node-v26` (#64). The server's unit was
  replaced by hand to match #64 before the release.
- [x] **v0.9.0** — 2026-11-19: floor 02, the Kecamatan, with promotion, unlocks from
  existing records, floor selection and separate statistics (P3, #57, #58) and its own
  lift, atrium, archive and pengesahan route (P7, #59 to #61).
- [x] **v0.8.0** — 2026-11-16: Kelurahan eased at three spots and a dash hint added
  (P2, #54, accepted in hands-on play on 2026-11-19); runs report when hidden and count
  finishes after returning separately (T9, #55).
- [x] **v0.7.2** — 2026-11-14: much richer telemetry, still without any identifier: how a
  run is played, the browser and device, the province and town, where visits come from
  and where they leave, speed and sound (T2–T6, #47 to #51); the GeoIP pieces installed
  on the server (T7).
- [x] **v0.7.1** — 2026-11-14: only errors thrown by the game's own code are reported, and
  the collector drops "Script error." (#45); the panel can be refreshed without hitting
  its rate limit (#44, nginx, installed by hand).
- [x] **v0.7.0** — 2026-11-11: finished runs earn one of ten titles, shared as a surat
  keputusan (#39); a panel that can be read (D6, #40); telemetry on what catches players
  and where they leave (T1, #42); the credit to nyetok.id (D7, #41).
- [x] **v0.6.1** — 2026-11-11: the share sheet gets the picture alone, so apps that only
  take pictures stay in it; a phone that refuses it shows the picture instead (#37).
- [x] **v0.6.0** — 2026-11-11: the four notes from the first session on a phone. No
  double-tap zoom in Safari (#32), the game fills a phone's screen (#33), the result
  shared as a story-sized picture (#34), a tune and louder effects (#35).
- [x] **v0.5.0** — 2026-11-10: the game rebuilt as a pixel-art platformer with its first
  floor, the Kelurahan (P1, #28); the one-tap climb retired.
- [x] **v0.4.0** — 2026-11-10: the audit band retuned from real play and the first run
  taught on the ready card (B1 #25, B2 #26, simulator #24, #22, #23).
- [x] **v0.3.1** — 2026-11-10: releases made by tag, draft and publish, like Havus (D5,
  #20), replacing deploy-on-push (D4, #19).
- [x] **v0.3.0** — 2026-11-10 (#16): seeded runs, browser smoke tests as a required check,
  the `core`/`platform`/`view`/`ui` split, lint and the size budget in CI, telemetry
  redaction; `/api/health` answers 404 publicly (H3).
- [x] **v0.2.0** — telemetry collector and private panel.
- [x] **v0.1.0** — first playable release.

## Dropped

- **V3 — Loading screen.** It was for sprite sheets of 0.5 to 1 MB. The art is drawn in
  code (P1), so there is nothing to load.
- **The one-tap endless climb** (v0.1.0 to v0.4.0), with its seeds, its audit band and
  `scripts/simulate.mjs`. Replaced by P1; the reasoning is in
  `docs/design/game-design.md`, Decisions.
- **H1 — Harden the server.** The maintainer decided (2026-11-10): no changes to SSH or
  the server beyond what Korupsi's own deploy needs.
- **release-please (R1).** The Nyetokid organisation forbids Actions from opening pull
  requests, so its release PR had to be opened by hand. D5 tags by hand instead, like
  Havus.
- **Deploy on every push to `main` (D4).** For an open source project, a push or a
  merged pull request should not go live by itself; D5 makes shipping a deliberate step.

- **PWA / offline play.** It served stale builds and cached the private panel; removed in
  #2. Reasoning in `docs/design/game-design.md`, Decisions.

## Open questions

- Ask GitHub Support to purge cached views of pre-rewrite commits? Optional; the address
  is public through DNS anyway. Owner: the maintainer.
