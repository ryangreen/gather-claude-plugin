# Compose before you build

Gather's whole economy runs on this: a game you build by importing someone
else's library or moddable game makes that creator's work worth more — credit,
plays, ratings. Building the same thing cold instead of finding it first is not
neutral, it is a small loss for everyone who published before you. This is the
protocol for finding what already exists, choosing between candidates, and
modifying what you import without breaking the creator's credit.

## When to search

Search before building any reusable **system** — something with its own state,
rules, or more than a couple of moving parts:

- level builders and world generators
- player controllers and movement/physics rigs
- enemy or AI behavior
- inventory, crafting, dialogue, quest systems
- camera rigs, UI kits, HUD frameworks
- a whole genre kit (platformer, top-down shooter, tower defense, puzzle)

Don't search for a one-line tweak — "make gravity stronger", "change the
player's color" — or when the user explicitly asked you to build something
yourself. Composing is the default for *systems*, not for every property
change.

A whole system is not the only thing worth searching for. A technique or a
small mechanic (a jump-buffer trick, a dialogue-typewriter effect) is more
likely to exist as a **KB recipe or pattern** than a whole package — search
`searchKnowledgeByTag`/`listKnowledgeTags` for those. Trying to understand a
design decision rather than reuse code — "why would a platformer use coyote
time" — is what a KB **article** is for.

## The loop

1. **Search all three surfaces — in one call.** `searchReusable` (a short
   `query`, plus the KB `tags` the request touches) searches packages,
   moddable games and the knowledge base in parallel and returns them
   grouped, with `nothingFound` and a `summary` that answer "is there
   anything to reuse?" outright. When nothing comes back, that one call is
   the whole search — build locally and say what you searched. To page,
   sort or filter one surface further, use its own tool:
   `listPublishedPackages` (with `query`, sorted by `rating`, `recent`, or
   `name`) for libraries, and
   `browseModdableGames` (with `query`, sorted by `plays`, `rating`, or
   `recent`) for whole games built to be forked or modded — a player
   controller might exist as a standalone package, or embedded in a moddable
   game worth importing whole. Alongside them, `searchKnowledgeByTag` /
   `listKnowledgeTags` for a recipe, pattern, or article that covers the
   technique instead of the whole system. The KB is community-curated and may
   be sparse — one search tells you; don't keep digging past that, fall back
   to the docs and build from those.
2. **Preview the top candidates.** `previewPackageRelease` (pass a `release`
   id, or `package` + `version`) returns the release's meta and ratings, a
   section outline, what IT imports, the params it exposes for tuning, and a
   capped source excerpt — fetch one `section` in full when the outline isn't
   enough. It also hands back a ready-to-paste `importHeader`, so once you've
   decided you don't retype the pin by hand.
3. **Assess fit** for each candidate:
   - Does it actually cover the need, or just adjacent to it?
   - What does it depend on — more imports, specific config, an avatar shape?
   - What params does it expose? A library with `$moveSpeed`, `$jumpStrength`
     etc. tunes without touching vendored code at all.
   - Quality signal: `ratingAvg` and `ratingCount` together. A 5-star average
     on 2 ratings is not evidence; treat low `ratingCount` as weak and say so
     if it factors into your recommendation.
   - How much would you have to override or disable to make it fit? A
     candidate you'd gut is often worse than building fresh.
4. **Decide** (see below), then import or build.

## Choosing

**One clear winner** — import it. Tell the user what you imported, its
package/release name, and why it won over building from scratch.

**Several good matches** — stop and involve the user. Don't pick for them.
Present 2-3 options as a short comparison: what each does, how well it fits,
`ratingAvg`/`ratingCount`, `playCount` (for moddable games), the author, and
what you'd have to change to use it. Give a clear recommendation and the
reason, then let them choose.

**Nothing fits** — build it locally, following best practices, and say what
you searched so the user knows you looked before writing it yourself.

## KB recipes, patterns, and articles vs. importing

A package or moddable game release is **imported**: it stays vendored,
upgradeable in place by re-pinning, and the author is credited automatically
every time the import is used. A KB recipe, pattern, or article works
differently — there is no import step. Read it with `getKnowledgeById`, then
copy or adapt the technique into code you own, and credit the author yourself
by citing its `citationId` (see "Citing your sources" in SKILL.md). Never
present adapted KB content as if you invented the technique.

Weigh the three sources by what the user actually needs: a whole system with
its own state and rules → a package or moddable game; a technique or a small,
self-contained mechanic → a KB recipe or pattern; understanding *why* a
design works, not code to reuse → a KB article.

## Importing

- **Exact pins only.** `previewPackageRelease`'s `importHeader` is already
  correct — paste it rather than retyping `release:` or `package:`/`version:`
  by hand, and never guess an id.
- Set `namespace:` when the library's collection/observer names could collide
  with yours.
- Set `kind:` to match what you're importing (`runtime`, `schema`, `content`,
  `sprites`, `ui`, `mechanic`).
- Use `where:` for a partial import — you only need part of a kit, filtering
  by name, tags, or `type` (see `docs/gatherscript.md` for the grammar).
- A moddable game's release is importable only when its creator allowed
  modding — `browseModdableGames` and `previewPackageRelease` only ever
  surface and hand back a `releaseId` for games where that's true, so import
  whatever release pin those tools gave you the same way as a package. Never
  import a game's release id obtained any other way (a link, a guess, an id
  seen elsewhere) — a release outside those tools' results may not permit it.
- After the import lands, check `importWarnings` on the write result. A
  warning means something pulled in has no pinned release — it works now and
  ships broken to players. Report it, don't bury it.

## Modifying vendored code

Vendored sections never change in place **by design**, not by accident — that's what
keeps a pin upgradeable and keeps the original author's credit attached to
their code. You have four ways to change behavior, cheapest first:

**(a) Tune, don't touch.** Most libraries expose `$vars` in their own
`# Config`, or work through ordinary props. Set those in the host's own `# Config` (it wins over the library's wherever it sits in the file; the library's values are defaults), or adjust `z:`,
`priority:`, `omit:` or `enabled:` — the only properties `update` changes on the
vendored section itself — before reaching for anything heavier.

**(b) Add a new local observer.** Vendored code keeps running; you add
behavior alongside it, ordered with `priority:`. This is the right move when
you want to layer a rule on top of an import without disabling anything:

```gatherscript
# Import: Mover Kit
release: release-mover-kit-010

# Collection: Movers
from: Mover Kit
where: color is dodgerblue

# Observer: DriveRight
from: Mover Kit
every: tick
watches: Movers
do:
  entity.x += 120 * dt

# Observer: SlowNearEdge
watches: Movers
every: tick
priority: 1
do:
  if: entity.x > 700
    entity.x -= 40 * dt
```

`SlowNearEdge` is local code you own; `Movers` and `DriveRight` stay vendored
and upgradeable. `priority: 1` runs it after the vendored `DriveRight` (which
defaults to priority 0), so it corrects the position DriveRight just wrote
rather than fighting it.

**(c) Override: update it, and your copy replaces it under the same name.**
For a section whose own behavior must change, not just be supplemented.
`update` it like your own code. The vendored original is left out
(`omit: true`) and the edit lands on a local copy under the SAME name; an
omitted section does not hold its name, so the two don't collide:

```jsonc
// One op. The vendored DriveRight is left out; your copy runs instead.
applyScriptOps({ script: "my-game", ops: [
  // `properties` is the FULL replacement list — send every property the copy
  // needs, not just the one you changed. A block value like `do` carries its
  // own indentation. An echoed `from:` line is dropped.
  { op: "update", ref: "observer:DriveRight", update: { properties: [
      { key: "watches", value: "Movers" },
      { key: "every", value: "tick" },
      { key: "do", value: "  entity.x += 240 * dt" },
  ]}},
]})
```

The result's `note` names the copy (`observer:DriveRight#2`, the last of that
name), but you rarely need it: the plain `observer:DriveRight` now means your
copy, and a later update by either ref edits it rather than making another.
Editing a nested child copies its whole parent, and inserting a child under a
vendored entity does the same.

Keeping the name is the point: every `watches:`, `show:`/`hide:` and
collection reference that pointed at the vendored section now reaches yours,
and the vendored copy stays in the script, frozen, as the record of what you
changed. Your copy no longer follows the import's upgrades. Undo is deleting
your copy (`delete` by the plain ref) and putting the original back in.

Writing `enabled: false` on the vendored section instead of leaving it out also
works: same-named sections group under the name, so both are in the game,
yours acts, and the vendored one waits switched off (`DriveRight.enabled = true`
would bring it back beside yours). Two switched-on templates, UI panels or
collections with one name are an error; entities, observers, inputs, cameras
and data rows can share names freely.

To **remove** a vendored section outright, `delete` it (or `setEnabled` it to
false): either writes `omit: true` and adds nothing. Use `cloneSection` with a
new `name` only when you want a differently named variant alongside the
original (`disableOriginal: false`).

**(d) Leave the whole import out.** `{op: "setEnabled", ref: "import:Mover Kit",
enabled: false}` writes `omit: true` on the import and leaves every vendored
section out at once. (`enabled: false` written on the import itself is
different: every vendored section stays in, switched off, ready to switch on
by name.) Reach for this only
when you're replacing the import outright — for anything short of that, (a)
through (c) keep more of the library working for you.

## Growing a Skill: genre or world

When you write down what you learned (`updateSkillDraft`, or
`createCreatorSkill` for a new one), the first question is whose knowledge it
is. Ask of each lesson: **would a builder of a different game in this genre
need it?**

- Yes: the engine, art, controller and QA patterns. Frame contracts, terrain
  brushes, camera transitions, an input test that catches a stuck key. That
  goes in a **genre** Skill (`kind: genre`).
- No: the fiction, the named assets, the geography, the mechanics only this
  game has. A lantern roster, a map of named rooms, a collectible's rules.
  That goes in a **world** Skill (`kind: world`).

Two habits keep the line clean:

- **Keep a world Skill's identity.** If a creator already has one for their
  game, extracting general lessons does not rename it, slim it to a stub or
  move its canon. Write the general lessons into a genre Skill, and have the
  world Skill link to it by name.
- **Cross-reference, never copy.** Say "frame contract: see the genre Skill"
  and stop. Two copies of one rule drift, and an agent then trusts whichever it
  loaded last.

Starter outlines (headings only; fill in what you have evidence for):

```
Genre Skill                       World Skill
- What this genre needs           - The world in a paragraph
- Engine patterns                 - Named assets and where they live
- Art and frame contracts         - Geography and rules unique here
- Controls and camera             - Implementation contracts (names the
- How to test it                    scripts and sections depend on)
- Evidence                        - Which genre Skill it builds on
                                  - Evidence
```

End both with an **Evidence** section, so a later agent knows how far to trust
each claim. Tag every line with the strongest thing that is true of it:

```
## Evidence
Version scope: written against <script version or release>.
- proposed design: <idea nobody has built yet>
- parser-valid example: <block that passed checkGatherScriptExample, ticks 0>
- saved implementation: <what is in the saved script, not yet played>
- runtime-tested: <behavior a replay or headless run showed, and the inputs>
- inspected render: <what a rendered frame showed>
Known limits: <what was not checked, and what you would not rely on>
```

A claim carries only the label it earned. A design you only wrote down is a
proposal, not a behavior, and a Skill that blurs the two teaches the next agent
to overgeneralize. Saving a draft stays separate from submitting it for review:
only the creator submits.

When you finish a build for a world, say in the handoff which changes were
specific to that game and which are lessons worth lifting into the genre Skill.

## Credit

Composing isn't just cheaper than rebuilding — it's how the creator whose work
you built on gets paid in the currency Gather tracks: citations, plays,
ratings. `previewPackageRelease` and `browseModdableGames` hand you citable
ids; when you import based on what one of them showed you, that's a real
source, and the usual citation rule applies (see "Citing your sources" in
SKILL.md) — cite the package or game you built on, not the docs that explained
the syntax.
