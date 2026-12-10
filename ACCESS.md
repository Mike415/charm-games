# Access & freshness

## The live space

- **Name:** Charm Games
- **Slug:** `charm-games`
- **Kind:** Muse Space (static web artifact), 21 games behind one launcher.
- **Where the work lives:** the "Games" side chat in Muse owns this space's builds and edits.

## Opening it on the Charm

Voice-opening does not work: asking Muse on the Charm to open the space neither opens it nor adds it to the tray rail. What works:

1. Ask Muse (in chat) for the Charm Games link/card.
2. The card appears in the Charm's dropdown — tap it, and the space opens.

A sidebar pin does **not** surface in the Charm tray, so the card/link route is the reliable one.

## This repo's snapshot — keep it fresh

`charm-games.html` in this repo is a self-contained export of the live space (all assets inlined; it plays in any browser). It is a snapshot, not a live view — it goes stale the moment the space changes.

**Freshness rule:** after *any* edit to the live space —

1. Re-export the space (`artifact.export`, slug `charm-games`).
2. Replace `charm-games.html` in this repo with the new export.
3. Update `README.md`'s game table and `AGENTS.md` if the change added a game or taught a new platform lesson.
4. Push, and confirm the pushed files read back correctly.

Whoever edits the space owns the refresh. If you're reading this repo and the snapshot's game count doesn't match the live launcher, the snapshot is stale — re-export before relying on it.
