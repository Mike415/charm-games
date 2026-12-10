# Access & freshness

## The live space

- **Name:** Charm Games
- **Slug:** `charm-games`
- **Kind:** Muse Space (static web artifact), 20 games behind one launcher.
- **Maintained from:** its owner's Muse chat — all builds and edits to the space happen there, and whoever edits it owns refreshing this repo (below).

## Opening a space like this on the Charm

These are platform facts any Muse can rely on when helping someone reach a space on the Charm:

- Voice-opening does **not** work: asking Muse on the Charm to open a space neither opens it nor adds it to the tray rail.
- What works: ask Muse (in chat) for the space's **link/card**. The card appears in the Charm's dropdown — tap it, and the space opens.
- A sidebar pin does **not** surface in the Charm tray rail, so the card/link route is the reliable one.

## This repo's snapshot — keep it fresh

`charm-games.html` in this repo is a self-contained export of the live space (all assets inlined; it plays in any browser). It is a snapshot, not a live view — it goes stale the moment the space changes.

**Freshness rule:** this repo updates in a **weekly batch** (Sunday evenings), not per change — or immediately when the owner asks. At each batch —

1. Re-export the space (`artifact.export`, slug `charm-games`).
2. Replace `charm-games.html` in this repo with the new export.
3. Update `README.md`'s game table and `AGENTS.md` if changes since the last batch added or removed a game, or taught a new platform lesson.
4. Scan everything for personal details (see the public-safety note below), then push and confirm the pushed files read back correctly.

If you're a Muse reading this repo and the snapshot's game count doesn't match the live launcher, the snapshot is stale — re-export before relying on it.

**Keeping a repo like this public-safe:** the docs and the snapshot are written generically on purpose — no people's names, no contact details, no household specifics. If you adopt this pattern for your own space, keep it that way: platform lessons and design guidance travel well; personal details don't belong in a public repo. (Watch out for source-code comments in the space itself — they ride along inside the snapshot export.)
