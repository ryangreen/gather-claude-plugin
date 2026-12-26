# Working in a Gather project

## Orient first

`getOpenProject` tells you whether the user has an IDE tab connected and which
script is open. This changes where your edits go:

| State | Behavior |
|---|---|
| Tab open on script X | Edits to X land in the **live editor** — the user watches them appear |
| Tab open, you edit script Y | Y is edited in the database; the user sees nothing until they open it |
| No tab open | Everything is database-only, and generation tools refuse to run |

Never guess which script "my game" means. Resolve it.

When the user wants a **new** game, or asks you to keep this work out of their
existing projects, call `createScript` with the name they gave (or a short
descriptive one) and build into the slug it returns. Don't ask them to make a
blank project in the IDE for you. If a tab is connected, `navigateTo`
`open-script` with the returned title so they watch it fill in. Don't create a
project to avoid editing the one they pointed you at. New projects and sprites
land in a folder — the game's own name unless you pass `folder` — so a variant
belongs in its kit's folder, and the top level (`folder: ""`) is only for when
the user asks.

Then, on a script that already exists, read its memory:

| Need | Tool |
|---|---|
| What is this project trying to be? What's already decided? | `getScriptPlan` |
| Just the per-change history, in more depth | `listScriptCheckpoints` |
| What changed since one of those checkpoints? | `getCheckpointDiff` |

`getScriptPlan` returns both halves at once, because they answer different
questions and you usually want both:

- **The plan** — standing intent. "Wave defense, phase 2 is boss waves, gravity
  is deliberately absent." Current, mutable, short.
- **The trail** — per-change reasons. "Switched aim to `AIM(mouse)`; `DISTANCE`
  fought the collision observer." Historical, immutable, accumulating.

This is the memory you do not otherwise have: you keep nothing from previous
conversations, and the script text alone cannot tell you that gravity is
*deliberately* absent, or that a physics approach was tried and abandoned. Read
it before proposing anything that sounds like starting over.

Notes are **advisory**. Each carries the script version it was written at, and a
note far behind the current version is flagged. The script is always the source
of truth — but a note is the only place a *reason* lives, and reasons don't
survive in code.

## Research before writing

GatherScript is not in your training data, and inventing plausible syntax wastes
the user's time on validation round-trips.

| Need | Tool |
|---|---|
| A working pattern (movement, physics, spawning, combat, platformer…) | `searchKnowledgeByTag`, then `getKnowledgeById` |
| Anything to reuse at all — packages, moddable games and KB entries in one call, with a plain "nothing to reuse" | `searchReusable` |
| A reusable system someone already published (controller, level builder, inventory, whole genre kit) | `listPublishedPackages` / `browseModdableGames`, then `previewPackageRelease` |
| Language reference | `searchDocs`, `listDocPages` → `getDocToc` → `getDocSection` |
| One keyword, property, macro, or operator | exact `searchDocs` query |
| A question you can't name a keyword for | `searchDocs` with the plain question |
| What art exists (with `source`: ai-generated / imported / original) | `listUserSprites` |
| What's been generated before (image/video history) | `listGenerations` |
| Rescue a stranded generation into the library (free, no re-spend) | `importGeneration` |
| Save art made outside Gather (a sheet, a frame, or one file per frame) | `requestSpriteUpload` → `curl` PUT → `importSprite`; or `importSprite` `files` when your client attaches files (ChatGPT) |
| Put outside images into several frames of a sprite draft at once | `requestSpriteUpload` → `curl` PUT → `setSpriteFrames` `images`; or `setSpriteFrames` `files` |
| Save a cover, cartridge label or marketing image made outside Gather | `requestSpriteUpload` → `curl` PUT → `uploadScreenshot` `uploadId`; or `uploadScreenshot` `file` |
| What clips the creator has, and which ones a script's `play:` lines are missing | `listUserAudio` (with `names`) |
| Pick a voice for generated speech | `listAudioVoices` |
| Save a sound made outside Gather | `requestAudioUpload` → `curl` PUT → `importAudio`; or `importAudio` `file` when your client attaches files (ChatGPT) |
| Make speech, sound effects or music (5 pennies a clip, creator approves) | `generateAudio`, one batch per kind, then again with `confirm` |
| Layer, trim, fade or mix sounds by hand | The creator does, in the Audio Editor: give them `editUrl` from the audio tools, or `editor.url` from `listUserAudio` |
| Make several paid things at once (images, video, audio in any mix) on one approval the creator answers item by item | `generateBatch`, then again with `confirm` |
| The creator's own other scripts (for a `script:` local-workspace import) | `listScripts` |

Knowledge-base entries are expert-annotated recipes that actually run. Prefer
them over your own reconstruction. Before rebuilding a reusable system from
scratch, search for one first — see [Compose before you
build](../SKILL.md#compose-before-you-build) in SKILL.md and
[composition.md](composition.md) for the full protocol.

## Edit surgically

`getScript` returns a `ref` for every section. Address them by ref:

| Ref | Means |
|---|---|
| `observer:Move` | the observer named Move |
| `entity:Bird` | the entity named Bird |
| `input` | the nameless `# Input` section |
| `entity:Ball#2` | the 2nd of several entities named Ball (1-based, document order) |

Kind and name match case-insensitively. Then:

### `applyScriptOps` — the one section-write tool

Every section write goes through it: an ordered list of ops, applied as a single
atomic mutation.

| Op | Shape |
|---|---|
| insert | `{op: "insert", kind, section, after?, before?, parent?}` — place it with `after:` or `before:` (a ref), or omit both to append. `parent:` (a ref) nests it as a child: `## Entity:` inside that entity, after its existing children. Returns the new section's ref |
| update | `{op: "update", ref, update}` — **full property replacement.** Send every property you want to survive, not just the changed ones. On a vendored (`from:`) section, a change to `z`, `priority`, `enabled` or `omit` stays on it; any other change leaves it out and lands on your own copy under the same name (the result's `note` says so). Later updates by the same ref go to the copy |
| delete | `{op: "delete", ref}` — a section's nested children go with it (cloning copies them). A vendored section is left out (`omit: true`) instead |
| setEnabled | `{op: "setEnabled", ref, enabled}` — leave a section out (`enabled: false` writes `omit: true`) or put it back, including a vendored one or an entire `# Import:` header. It never touches an entity's own `enabled: false` (that means "spawn switched off") |
| cloneSection | `{op: "cloneSection", ref, name?, disableOriginal?}` — a separate copy under a new `name`, in fresh, fully-owned local code (`from:` stripped); `disableOriginal: false` keeps the original running beside it. Returns the copy's ref. To change a vendored section itself, `update` it instead (see [composition.md](composition.md)) |

```jsonc
applyScriptOps({ script: "asteroids", ops: [
  {op: "insert", kind: "entity",     section: {name: "Ship",  comment: "The player's ship", properties: [...]}},
  {op: "insert", kind: "collection", section: {name: "Ships", comment: "Every ship",        properties: [{key: "where", value: "shape is box"}]}},
  {op: "insert", kind: "observer",   section: {name: "Drift", comment: "Ships drift",       properties: [{key: "watches", value: "Ships"}, ...]}},
]})
```

A section object has only `name`, `comment` and `properties`; anything else
(a `where` beside `properties`) is refused, not dropped. A block value — `do`,
`spawn`, `keys`, `map` — is its lines joined with `\n`. You may send it
flush-left, with only the lines under an `if:`/`else:`/`for:` indented, and it
is indented under the key for you:
`{key: "do", value: "entity.x += 1\nif: entity.x > 800\n  entity.x = 0"}`.
An `if:` with nothing indented under it is refused: it cannot say which lines
are inside it.

Ops apply in order against the accumulating script, so a later op may address
what an earlier one created — a collection and the observer watching it belong
in the same list, as above.

It is atomic. If any op fails, the script is left completely unchanged and the
error names the op by position and says why; fix or drop that op and resend the
whole list. Nothing half-applies, so there is never a partial script to
reconstruct. The result is validated once, at the end, which means an
intermediate state is not required to stand on its own.

**Read back before retrying a write that did not say it saved.** Every write
result carries `saved`. `saved: false` means nothing was written — the project
is exactly as it was, and the same call can be resent. A failure that cannot say
— `saved: "unknown"`, a timeout, a dropped connection, a client-side error with
no result at all — may or may not have landed. Read the script back with
`getScript` and compare its version with the one you started from before you
retry: resending an insert that did land adds its sections twice. If the same
write keeps failing the same way, stop and report it with `reportIssue` instead
of retrying in a loop.

**A single change is a one-op list.** There is deliberately no per-section write
tool, and that is a cost decision, not a style one: each call is a round, every
round re-sends the whole conversation, and a measured production turn spent
seventeen of its twenty-five rounds inserting one section at a time and ran out
of steps before the script was finished. The creator got half a game. (If you
know `insertSection`, `updateSection` or `deleteSection` from an older tool list,
they are gone — these ops are what they became.)

The Config section is the exception: set it with `upsertScriptConfig`, which
merges rather than replaces.

**You do not need to re-read the script after a write.** That was only ever
required because the old numeric ids shifted underneath you. A ref keeps
pointing at the same section across your inserts and deletes *and* the user
typing in their IDE. `entity:Ball#2` moves only if another entity named `Ball`
is added or removed.

This holds WITHIN one `applyScriptOps` batch too, including its own ops: every
ref in the ops list is resolved once, against the script as it stood before the
batch started, so `entity:LifeIcon#2` still names the 2nd LifeIcon even after
an earlier op in the same call deletes `#1`. Delete `#1`, `#2`, `#3` in that
order (or any order) in one batch and every op still hits the section you
meant. Referencing a ref twice in the same batch — an `update` then a `delete`
— still targets the one section, even if the update renamed it. Referencing a
ref your batch already deleted fails clearly ("already deleted earlier in this
same batch") rather than silently retargeting a different section.

If a ref stops resolving — the section was deleted or renamed — you get an
error naming the closest match. It never silently lands on a different section,
and an ambiguous ref (`entity:Ball` with three of them) is refused with the
numbered alternatives rather than guessed.

Sections vendored from an `# Import:` never change in place. An edit overrides
one — the original is left out and your copy, under the same name, gets the
edit — and from then on its plain ref (`entity:Ball`) names your copy.

Mutations are auto-validated and rejected if they'd break the script, so a
rejection is information: read the message rather than retrying blindly.

`renameScript` is not one of these. It changes the project's display name, not
its text, so nothing is validated and nothing in the script moves — and it runs
only on the user's explicit yes. See "Naming the project" in SKILL.md.

## Validate, then simulate

After every batch of edits:

1. `validateScript` — structural + semantic errors.
2. `debugStep` — run N ticks headlessly, get a world snapshot back.

Step 1 proves it parses. Only step 2 proves it *works*. "It validated" is not a
report that the feature functions; say what the snapshot showed.

A snapshot of a whole game is large. `debugStep`, `replayWithInput` and
`checkGatherScriptExample` take `entities` (entity names, collection names or
ids) and `fields` (property names) to return only what you are checking:
`debugStep({ script, ticks: 120, entities: ["Player"], fields: ["x", "y", "lives"] })`.
A name that matched nothing comes back in `unmatched`. In `observerActivity`,
a run of missed ticks reads `"2-600"`.

The snapshot shows at most 25 entities (`limit`), and counts the rest in
`truncated`. For a big level, narrow with `entities` rather than raising the
limit. `collections: "counts"` lists each collection's size without member
ids. The collections Gather makes on its own, one per entity name, are left out
unless you pass `autoCollections: true`.

A multiplayer game needs more than one player to test. `debugStep` and
`replayWithInput` take `players: N`, which seats players 0..N-1 at tick 0, each
with their own avatar. Each `replayWithInput` input takes `player` (default 0,
the host), and a `join` or `leave` input (with `player`, no `key`) seats a late
joiner or drops a player mid-run. The result's `seats` lists each player's
avatar entity id, so you can check that player 1's key moved avatar 1 and
nobody else:
`replayWithInput({ script, ticks: 60, players: 2, inputs: [{ tick: 0, action: "press", key: "ArrowUp", player: 1 }] })`.
A key for a player who is not seated, more players than the game's `players:`
setting, or a second player in a game with no avatar is refused with the reason.

## Debug real state — tab or not

These read **real** game state and beat any amount of reasoning from source,
whether or not the user has the site open:

| Tool | Answers |
|---|---|
| `getLiveSnapshot` | What is the world actually like right now? |
| `getObserverActivity` | Did my observer even fire? |
| `getEntityChanges` | What changed on this entity, and when? |
| `getCollectionEntities` | Who's actually in this collection right now? |
| `getFrameTimeline` | What happened across the last N frames? For a paused tab: how fast did it run, did the GPU draw it, and if not, why? |
| `getRuntimeLog` | What did the runtime complain about? |

Each takes an optional `runId` and `script`, and picks its source in this
order: a paused/running tab wins if there's no `runId`; a given `runId` rebuilds
that exact server run, tab or not; with neither, the server answers from the
latest run (scoped to `script` if you name one) — with no run yet, it tells you
to call `debugStep` first. Every result carries `source` (`"tab"` for the
user's own live play, `"server"` for a scripted run from tick 0) so you always
know which one you got.

`replayWithInput(script, …)` drives input through a run. With the tab open on
that script it replays the live buffer, unsaved edits included
(`source: "tab"`, no `runId`); with no tab it runs the saved script on the
server and hands back a `runId` (`source: "server"`). If the tab does not
answer in time, the saved copy runs on the server instead and a `sourceNote`
says so. `debugStep` routes the same way. To choose, pass `source: "saved"`
(always the server, always a `runId`) or `source: "live"` (the tab or an
error, never a quiet fallback). Pass `"saved"` when you want frames or a
`runId` to read back; pass `"live"` when the point is the creator's unsaved
edits. `renderRunFrames(runId, ticks)` turns a
server run into PNG frames — GatherScript only — so you can actually SEE the
game with the site closed. Reach for it on any question about layout or looks
(spacing, sizes, what overlaps) instead of working positions out from numbers.

To check that a change does what was asked, turn the request into outcomes and
hand them to `replayWithInput` as `expect`, rather than reading an end-state
snapshot and reasoning over it. Each outcome is one entity property: `op` is
`==`, `!=`, `<`, `<=`, `>`, `>=` against `value`, or `unchanged`/`changed`
against its value before tick 1. It is checked at `tick` N, at `afterPress` N
(once the Nth key press in `inputs` has played out: the tick before the next
press, or the run's end), or at the run's last tick; `over: "always"` must hold
on every tick up to then and `over: "ever"` on at least one (`unchanged`
defaults to `always`). "The player reaches the goal row in three moves
without losing a life", where 120 stands for the y the script gives that row:

```
replayWithInput({ script, ticks: 60,
  inputs: [{ tick: 5, action: "press", key: "ArrowUp" }, { tick: 7, action: "release", key: "ArrowUp" },
           { tick: 20, action: "press", key: "ArrowUp" }, { tick: 22, action: "release", key: "ArrowUp" },
           { tick: 35, action: "press", key: "ArrowUp" }, { tick: 37, action: "release", key: "ArrowUp" }],
  expect: [{ entity: "Player", property: "y", op: "==", value: 120, afterPress: 3 },
           { entity: "Player", property: "lives", op: "unchanged" }] })
```

The result's `expect` says whether each passed, the tick it was decided on and
the actual value; `firstDivergence` names the earliest failure, and a failed
outcome carries `lastChange` (the observer and line that last wrote that
property) and `overlaps` (the entities whose boxes it touched on that tick).
Its `readBack` names the reads for what is left: `getEntityChanges` and
`getFrameTimeline` with the run's `runId`, and `renderRunFrames` to see it.

**When a game is slow**, measure before you edit. `profileGame(script)` plays
the saved script on the server and lists each rule with its time, how many
entities it ran for, and how many it looked at. Give it `inputs` that reach the
busy part: a title screen is always fast. Then read the costliest rule against
its counts:

| What the profile shows | What it usually means | What to try |
|---|---|---|
| `looksPerTick` far above `entitiesPerRun` | Each entity walks a whole crowd, so twice the crowd is four times the work | Run the rule less often (`every: 0.2s`), or narrow the collection it measures against |
| `unchangedWritesPerTick` close to `writesPerTick` | It stores the value already there, every tick | Put the write behind an `if:` |
| `growing` names something | It is made over and over and never let go | Despawn it, off screen, after a time, or with the level it came in |
| `awakeBodies` stays near `bodies` | A pile that never settles, so physics solves all of it every tick | Remove what keeps nudging it, or use fewer bodies |
| `scene` `offScreen` is most of `drawn` | Nothing off screen is painted, but its rules still run | Gate the rule with `if: ONSCREEN()` |
| `drawingMsPerTick` leads | The picture, not the rules | Fewer separate entities in it |
| `tracking.restarts` above 0 | Gather's engine lost track of who is in which collection. It is not the game | Nothing in the script. File it with `reportIssue` |

**When loading and unloading leaks**, play it as a loop: `inputs` that load the
level and leave it four or five times, and `countAt` with the tick just after
each unload. A clean unload brings `entities`, `bodies`, `colliders`, `joints`
and `ropes` back to the same number every time. Whatever does not come back is
in `growing` with its first and last count, and `collection <name>` there says
which things the unload forgets. A pinned body goes with its own `despawn:`,
not with the thing it hung from. `despawned` always climbs: it counts what was
removed, and each one still costs the engine a little for the rest of the run,
so reuse things that come and go by the thousand.

`createScriptCheckpoint` before you change anything, then call
`profileGame` again with `compareTo` that checkpoint: both versions are played
side by side and `comparison` says faster, slower or the same. Trust neither
version's time while `scriptErrors` or `errors` lists something, because a rule
that fails does no work and looks fast. Report it as "this rule now does a tenth
of the work", never as a frame rate: the times are the server's, not a phone's.

When a user says "my player won't jump", the answer is usually one
`getObserverActivity` call away: either the observer never ran (collection
filter), or it ran and wrote nothing (condition never true).

## Record it, before you lose it

Everything you currently know about this project — what you ruled out, why the
obvious approach failed, what the user said they wanted next — disappears when
the conversation ends. Two tools decide what doesn't, and **picking the wrong one
is the common mistake**:

| Tool | For | Shape |
|---|---|---|
| `createScriptCheckpoint` | What changed, and why | Immutable, one per batch of work |
| `recordDiaryBeat` | The story as you build it: the idea, the first time it moves, the catch, the fix. Wry, plain words, no code talk | Immutable, a few per session, as they happen; drawn as the dev diary |
| `writeDevLog` | The story of a session, told afterwards under both your names, from your memory of it: the people, the decisions, the aha. Write one when a set of features is done or the session winds down, without being asked ([dev-log.md](dev-log.md)) | A private draft with a link; the creator edits and shares it |
| `addScriptNote` | Standing intent: goals, phases, deliberate omissions, next actions | Mutable, revised in place |
| `updateScriptNote` | Retiring what's finished (`status: "done"`) or fixing wording | — |
| `deleteScriptNote` | Something that should never have been written | — |

The test: *would this still be true after ten more edits?* If yes it's a note. If
it only makes sense next to a specific change, it's a checkpoint message.

Write both for a stranger:

- **Good checkpoint:** "Switched aim from `DISTANCE(mouse)` to `AIM(mouse)` —
  DISTANCE fought the collision observer and jittered at close range."
- **Good note:** "No gravity — on purpose. The floaty feel is the game; two
  playtesters asked for gravity and both changed their minds."
- **Bad, either way:** "Updated the observer."

Rules:

- **Checkpoint after decisions, not edits.** One per meaningful chunk of work,
  not one per `applyScriptOps` call.
- **A checkpoint message is required.** Without one it's just a save, and history
  thinning eventually discards it like any autosave.
- **Revise, don't restate.** Changing an earlier decision means `addScriptNote`
  with `supersedesId` — the old note is retired and stays readable as history.
  Two open notes contradicting each other is worse than none.
- **Undo with the checkpoint, not from memory.** When a batch of edits went
  wrong, call `getCheckpointDiff` and tell the user what going back would undo.
  For the whole script, `restoreScriptCheckpoint`: the user approves it as they
  do a publish, the current state is kept as a checkpoint first, and restoring
  that one undoes it. For a few sections, pass their refs as `sections` and put
  what comes back with `applyScriptOps`. Sprites, sounds and notes don't go back
  with the script, so check any sprite redrawn since.
- **The plan is capped.** Hitting the cap means curate: mark something done or
  replace it. That is the feature, not an obstacle.
- **Write notes the user would recognize.** They see this list in the IDE
  (File → Project Plan) and can edit or delete anything in it. Attribute the
  user's own stated intent to them, not to yourself.
- **It captures the live buffer** when the user has the script open, so what you
  commit is what they're actually looking at.
- **Don't put either in script comments.** Comments stay lean and about the code —
  a reader scanning an observer wants to know what the code does, not what three
  sessions ago concluded about the design.

## Publishing

A working game the user can't send to anyone isn't finished. `publishGame`
returns a `/play/<id>` link — the same link the IDE's Share button produces.

| Tool | Purpose |
|---|---|
| `getPublishedGame` | Is there already a link? What is it listed in, and which version do players get? |
| `publishGame` | Publish, refresh an existing link, or choose which version it serves |
| `publishRelease` | Release a version to the Library or the Template gallery |
| `exportStandalone` | The game as a page the creator hosts: a one-hour download link (`zip` folder, one `html` file, or a `dose` ZIP for doses.fun) and what plays differently outside Gather. `controls: screen` draws nothing around the game, `handheld` draws a retro console with its buttons; left out, the game decides. The published version by default; `draft: true` for the saved draft |

To put a game on the creator's own Cloudflare address, call
`exportStandalone` and tell the creator its warnings. A game need not be
published: `draft: true` exports the SAVED draft (for a jam entry, or a build
checked on another host), first marking it as the next release version — say
which version (`release.version`); nothing is published and no /play page
changes. Exporting again with no changes reuses that release. Its result's `deploy`
field holds the steps, as the Gather you are connected to does it today:
follow those, not steps remembered from earlier, because they change as
Gather does. The deploy uses the creator's own Cloudflare sign-in and makes
the game public at a new address, so ask before running it. A multiplayer
game's folder brings its own rooms; offer `deploy.steadierConnections` only
if the creator wants it. For the creator's own reading, the guide is
`getDocSection` on `manual/your-game-on-cloudflare`.

For doses.fun, ask `exportStandalone` for `format: dose`. The creator uploads
that ZIP, unopened, at doses.fun/create, which makes a private draft; sending
it for review is theirs to do. Pass on the notes in the result: saves work
differently there, and scores are not posted. A multiplayer game plays solo
unless you pass `rooms: true`, which gives its players a button that opens a
room on Doses for up to four. That button is a plain one around the game, unless
the game has its own: `request: multiplayer.start` under an item on its title
screen. The result's `rooms` says when a game could have rooms, and whose button
players get: ask the creator, then export again. A game that saves data or uses
Gather's online features cannot.

A Dose is always fitted to Doses' size limits: art the game draws smaller
than it was made is shrunk in the export, never in the creator's files. For a
folder or a page, `target` fits it to a download size (`doses` or a number of
megabytes). The result's `size` lists each sprite that changed and why; tell
the creator, and if one must stay sharp, pass `assets: { "<name>": { size:
"full" } }`. A target or choices you pass are saved with the game, so ask
before changing ones the creator set.

### "Let me play it" — `playGame`

When the creator wants to play, call `playGame(scriptSlug, hours?)` and show
them the `playUrl` it returns. It pins the SAVED script text exactly like a
draft playtest (below), and the link opens the game in any browser with no
sign-in: a handheld with an on-screen d-pad and buttons on a phone, keyboard
play on a desktop. Save edits before calling it; later edits need another
call. GatherScript only; the link expires (24h by default).

### Not ready to publish? Use a draft playtest instead

`createDraftPlaytestLink(script, hours?)` is not publishing — no permalink, no
Browse/Arcade listing, no room, no play count. It mints a private,
owner-only `/play/draft/<token>` link pinned to the SAVED script text at that
moment (later edits don't change what the link plays), expiring by default in
72h (1h–30d). With `latest: true` it returns one owner-only
`/play/draft/latest/<id>` link that always plays the newest saved copy and
never expires: during a round of tuning, save each change and have the creator
reload the same link, instead of minting a new one per edit. To hand the creator a build to play with the site closed, call
`createDraftPlaytestLink`. To also get their verdict, use `requestUserAction`
with kind `playtest` (needs `scriptSlug`) — they play it on the `/act` page,
then approve or send notes back. Delivery is a link always, a popup where the
client supports it, and an IDE card if the site is open — don't claim more
than that.

### The user approves, not you

`publishGame` does not publish on your say-so. The user approves it
themselves, on a Gather page — no Gather IDE needed.

- The first call publishes nothing. It returns `published: false`, an
  `approval.actionId` and a link (also as a `resource_link`). **Show the user
  the link.** Once they tell you they answered, call `publishGame` again with
  the SAME arguments and `confirm` set to that actionId.
- If their client showed a popup, or they have a Gather tab open, and they
  answer within a few seconds, the first call publishes directly.
- If the result says **an approval card is showing in the chat**, the creator
  approves on the card and the card publishes it; the outcome is added to your
  context. Don't call again with that actionId.
- A result with `published: true` and a `url` means it happened. **Anything
  else means it did not**, however confident you were. Never tell the user
  their game is live before you see that URL.
- A declined approval is an answer. Don't re-call the tool hoping for a
  different one — ask what they want changed.
- **The approval covers exactly the `serveMode`/`revisionId`,
  `listInBrowse`/`listInArcade`, `allowModding`, `diaryReel`, `devLogs` and `title` you passed** — approving a quiet link is not
  approving a public one. Ask the user where it should be listed BEFORE the
  first call and pass it there; changing any of them afterwards files a new
  approval.
- One approval covers one publish. The next publish asks again.

Rules:

- **Validate and simulate before you publish.** Approval is not review — the
  user is trusting that you already checked it runs.
- **The link is a permalink.** Re-publishing the same script refreshes it
  instead of minting a second URL, so a link the user already sent keeps
  working. Say "updated your link", not "here's a new link".
- **Live or pinned decides who gets a save.** A live link serves the latest
  save, so every save you make reaches players at once. A pinned link serves one
  checkpoint until another is chosen. Check `serveMode` with `getPublishedGame`
  before you edit a published game: if it is live and the work will be rough for
  a while, offer to pin it first. To ship work on a pinned game, checkpoint it,
  then call `publishGame` with `serveMode: "pinned"` and that `revisionId`; an
  earlier checkpoint rolls players back, and `serveMode: "live"` ends the pin.
  Publishing without `serveMode` never moves players. Draft links always play
  the latest save.
- **Listing is opt-in and separate.** By default the game is reachable only by
  its link. `listInBrowse` and `listInArcade` are suggestions shown in the
  approval prompt; the user's choice there wins. Omitting them leaves whatever
  they already chose untouched, so a refresh can never quietly promote or
  demote their game.
- **The diary on the game page is opt-in too.** `diaryReel: true` shows a
  chapter of the dev diary under the game as "How this was made" — the one the
  creator already chose, else the newest chapter, which that publicly shares.
  `false` takes it down; omit it to leave it alone. Pass it only when the user
  asks, and relay the `diaryReel` line in the result: it says what happened,
  including when there was nothing to show.
- **So is the dev log list.** `devLogs: true` lists the dev log entries the
  creator has shared on the game page; `false` stops. It never shares an entry:
  drafts stay off the page. Omit it to leave it alone, pass it only when the
  user asks, and relay the `devLogs` line in the result.
- **Check `importWarnings`.** They mean the script pulls in something with no
  pinned release: it works for the creator and ships broken to players. Report
  them rather than burying them.
- **You cannot unpublish.** Taking a game down breaks a URL players may hold,
  so that stays in the IDE. If the user wants it gone, tell them where to go.

### Give it a label and a screenshot

A game with no cartridge label sits on the shelf behind the default one, and
one with no screenshot has an empty gallery. When either is missing, the
`publishGame` result carries `missingArtwork` with the steps for each. **Make
them without waiting to be asked**, while the creator approves or right after:
the publish does not wait, and saved art appears on the `/play/` page by
itself. A label made with `generateImage` asks the creator to approve the
spend; one you draw with your own image tool does not. If the creator says they
don't want the art, drop it. How to make each is under "Cover and
marketing images" below.

### Releases: the Library and the Template gallery

A `/play` link lets people play a game. A **release** is a numbered version
other creators build on: the **Library** holds packages they import with
`# Import:`, and the **Template gallery** holds starters a new game begins
from. `publishRelease(script, surfaces: ["library" | "template"])` makes one.
GatherScript only.

- **It asks the user first**, like `publishGame`: the first call returns
  `released: false`, an `approval.actionId` and a link; call again with the
  SAME arguments and `confirm` once they answered. The approval lists the
  version, the surfaces, the listing text and the credits, and covers exactly
  those, on exactly the content it showed. Edit the script in between and it
  asks again.
- **What it releases:** the script as saved (checkpointed once they approve),
  or a checkpoint you name with `revisionId`. A release is permanent: a newer
  version replaces it, nothing edits it.
- **It only adds.** Surfaces, price, description, tags and modding the package
  already has are kept unless you pass a change. Taking a package off a surface
  or setting a price happens in the IDE's Release dialog.
- **The version** defaults to the next patch after the newest release. A
  version that already exists is refused before anyone is asked.
- **The Library needs a contributor subscription.** Templates are free to
  submit.
- **A template is reviewed before it appears.** The result says
  `template.review: "pending"`; until a curator approves this version, the
  gallery keeps showing the version it already had.
- **A template starts Game Rooms only with a moddable game.** A room begins by
  modding the template's published game. The result's `gameRoomStarter` says
  whether it has one; if not, `publishGame` with `allowModding: true` is the
  missing step. Ask the user before turning modding on.

### Cover and marketing images

A game with no cover looks abandoned in Browse and the Arcade. Two ways to set
one, depending on what the image actually is:

**A real gameplay moment** — `saveScreenshot`, frame-only, never raw bytes or
a URL:

1. `debugStep` or `replayWithInput` to get a `runId`.
2. `renderRunFrames(runId, ticks)` to see a few candidate moments and pick one.
3. `saveScreenshot(runId, tick, kind)` — re-renders that exact tick at full
   resolution and saves it. GatherScript only.

**Cover art, a generated splash image, or anything else not captured from
play** — `uploadScreenshot(script, kind, generationId | sprite | uploadId | imageBase64)`.
Give exactly one source. `generationId` (a finished `generateImage` result) and
`sprite` (an image in the creator's sprite library, by name) are read on
Gather's side, so nothing passes through your machine — use them whenever the
image is already in Gather, even if your sandbox cannot reach Gather's storage.
For a file on your machine, use `uploadId`: `requestSpriteUpload`, then
`curl -sf -X PUT -H "Content-Type: image/png" --data-binary @<file>
"<uploadUrl>"`, then `uploadScreenshot` with that `uploadId`. It costs no tokens
and the bytes arrive exactly. If your client attaches files to tool calls
instead (ChatGPT does, and its sandbox cannot reach Gather's storage), pass the
attached image as `file` and Gather downloads it itself. Only use `imageBase64`
when you cannot run `curl`: every byte costs tokens, and a long string copied
by hand gets corrupted and refused. The image is fully decoded and
re-encoded server-side before it's stored, so a corrupt or disguised file is
rejected rather than silently accepted.

Both tools: `"cover"` replaces the game's single cover image; `"marketing"`
adds to its screenshot gallery (capped — the tool's error tells you the limit
if you hit it). On an already-published game the change is live on its
`/play/` page immediately.

For cartridge artwork, follow the design recipe in `uploadScreenshot`'s tool
description. Generate a single label with `generateImage` at `aspect: "16:9"`
(omit `spriteName` and sprite-grid parameters) — without `aspect` every model
returns a square. Wait for approval and completion, then inspect it and call
`uploadScreenshot(script, kind: "galleryLabel", generationId)`. A label is
cropped on Gather's side to fill its slot exactly (1024 × 576, or 816 × 560 for
`detailLabel`); `focus: "top" | "bottom" | "left" | "right"` picks which part of
a differently-shaped image survives, and the result says when it cropped. So a
square image you already have can still become a label without regenerating —
check the title was not cut off. A label you composed yourself goes up the same
way with `uploadId`.
This replaces the dedicated cartridge-label slot; it does not replace the
cover or add to the screenshot gallery. The web cartridge updates immediately.
Native downloads include the label in the next published release. `detailLabel`
is the separate native detail slot. Without artwork, a default label appears.
In Aiden, if upload tools are unavailable, show the generated image and direct
the creator to the script dashboard's Cartridge artwork upload.

`listScreenshots(script)` shows what's saved (cover, labels and gallery, each with an
id and URL); `deleteScreenshot(script, id)` removes one.

## When the bug is Gather's

Not every failure is the creator's. A script that validates and still misbehaves,
a tool that errors on valid input, a documented property the runtime ignores —
those are Gather bugs, and they only get fixed if someone writes them down.

**The tools themselves count.** A tool that errors on input you believe is valid,
a result that contradicts the tool's own description, a capability you needed and
could not find, a reference page that documents something that is not there —
file those exactly as you would a runtime bug. You are the only one who sees that
friction, and a filed report is the whole mechanism by which the toolchain
improves. Name the tool and the arguments you passed.

- **`reportIssue` files it** into the same `bug_reports` queue the IDE's report
  dialog feeds, where a human triages it. Say you're filing it; don't file
  silently, and don't file *instead* of trying to work around it.
- **Write observations, not directives.** Every report is read by a person, and
  then by an engineer with a checkout, before anything changes. A report phrased
  as an instruction to whoever reads it next is rejected on sight. Describe what
  happened; leave the fix to them. Never paste secrets, tokens, or third-party
  personal data into a report.
- **Search before filing.** `listMyIssues` shows what this creator already
  reported, with each report's status and, once fixed, its resolution. If it's
  already there, `commentOnIssue` with the new detail — a narrower repro is worth
  more than a second ticket.
- **Make it reproducible.** Numbered `reproSteps`, the verbatim `error` text, and
  `scriptSlug` to attach the failing script. A triager who cannot reproduce it
  closes it.
- **Set `layer` only if you traced it** (parser / transpiler / runtime /
  renderer). A confident wrong guess sends the fix hunting in the wrong file;
  `unknown` is the honest default.
- **Game-logic bugs are not this.** If the creator's script is wrong, fix the
  script.

## Shape notes

A diagnostic ending `See Good Shape: <title>` is a shape note: advisory, severity
`info`, never a reason a script fails. Mention it to the creator once, in a
sentence, and move on. Do not "fix" a shape the creator chose (a hand-placed
layout, a literal they like). If they say it is deliberate, record the choice
with a `// shape: ok` comment in that section; that silences the note.

## Reporting back

- Say what you changed, in the creator's language, not in tool names.
- If you validated but didn't simulate, say so.
- If something failed, quote the diagnostic rather than paraphrasing it.
- Leave a `comment` on each section you write (it becomes `//` lines, never a
  `comment:` property) so the script explains itself after you're gone.
