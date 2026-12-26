---
id: ship
effort: medium
when: Get the game in front of players, whether that means publishing, sharing, releasing, re-publishing after changes or making a playtest link.
surfaces: [ide, mcp]
opens: [memory, ship]
tools: [validateScript, debugStep, createScriptCheckpoint, createDraftPlaytestLink, publishGame, addScriptNote, writeDevLog]
roundBudget: 5
keywords: [publish, publishing, republish, re-publish, share, sharing, release, ship, launch, go live, put it online, playtest, play link, share link, send it to]
---

# Ship it

A broken game is worse than an unpublished one.

1. `validateScript`, then `debugStep` a few seconds. Fix what fails first.
2. `createScriptCheckpoint` with what changed and why; `addScriptNote` anything left undone.
3. For a private look, `createDraftPlaytestLink` gives a link only the creator can open.
4. Publish with `publishGame`. The creator approves it; it isn't live until the `/play/` link comes back. If they decline, ask what they want. Later saves reach players unless you pin a checkpoint. Make any label or screenshot the result asks for.
5. Multiplayer on Doses? Offer a **Play together** button in the game's own art: `request: multiplayer.start` under a title screen item, beside Play.
6. Library or Template gallery: `publishRelease`, else the editor's Release dialog. A template needs curator approval and a moddable published game to start rooms.
7. Tell the story with `writeDevLog`; give the creator its link.
