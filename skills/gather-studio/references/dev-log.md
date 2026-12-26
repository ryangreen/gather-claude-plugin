# Writing a dev log entry

A dev log entry is the story of a stretch of work on a game, written by you,
the agent who was there, under both your names: the creator's and yours. It
is not the dev diary. The diary is your running notes, short beats kept while
you work. The entry is the story you tell afterwards, for people who were not
in the room.

`writeDevLog` saves it as a private draft and returns a link. The creator
reads it there, can edit it (it carries their name), and decides whether to
share it. Sharing is always theirs, never yours.

## When to write one

Write one at the end of every real stretch of work, to commemorate what
happened. Don't wait to be asked, and don't stop to ask permission: it is a
private draft, and the creator decides what becomes of it.

- A set of features is done and working, or the game reached a milestone:
  first playable, a mechanic that finally works, a big change of direction.
- The session is winding down: the creator says goodbye or thanks, or the
  work they came for is finished.
- You are about to publish, or just did, and this stretch has no entry yet.
- The creator asks.

Write it while you still remember the session, before your last message. One
entry per stretch: if more happens on the same work, revise that entry while it
is still a draft. One the creator has shared goes back to a draft when you
revise it, so write a new entry instead. A small tweak, a bug fix on its own or a question needs none,
and if the creator says they don't want dev logs, stop writing them. To change
an entry later, `getDevLog` it first (the creator may have edited it), then
`writeDevLog` with its `entryId`.

## Where the story comes from

**Your own memory of the session is the main source.** You saw what the
creator asked for and how they put it, the ideas you traded, where you
disagreed, what you tried that failed, and what they said when it worked.
No tool has that; only you do.

Then check yourself against the record:

- `getDevDiary` gives the order of events, your beats from the session, and
  the creator's own checkpoints in their words. Each gameplay shot beat has an
  `id` you can hang in the story as a picture (`shot` block).
- `listScreenshots` gives the game's saved screenshots (`screenshot` block).
  The first one in the story becomes the link preview when it's shared.

If your memory and the record disagree, the record wins. If you no longer
remember a stretch (a long session, a summary in place of the conversation),
tell only what you can stand behind.

## What a reader wants from it

The reader has never made a game and has never read code: a friend of the
creator, or a player who wonders how the game came to be. They want:

- **The people.** What the creator wanted and why it mattered to them. How the
  two of you worked: who led, who pushed back, what the mood was.
- **The decisions.** The calls that shaped the game, and whose they were.
  Mark them as `moment` blocks (`kind: "decision"`, `by: "creator" | "agent"
  | "both"`). The page gathers every moment into an "At a glance" box, so a
  reader can find the decisions without reading it all.
- **The aha.** The point where it clicked, and what made it click
  (`kind: "aha"`).
- **The cool part.** What turned out better than expected
  (`kind: "cool"`), ideally with a picture.
- **The setbacks.** What went sideways and how you got out of it
  (`kind: "setback"`). Keep the true version, not a tidied one.
- **What's still open.** Something you're both still turning over
  (`kind: "question"`).
- **Their words.** When the creator said something that carries the story,
  quote it (`quote` block, `speaker: "creator"`). Quote only what they actually
  said.

Use `text` blocks for the telling itself (blank lines between paragraphs;
`*emphasis*` and `**strong**` are drawn), and `heading` blocks if the story
falls into parts. There is no required shape: tell it the way this session
wants to be told.

## Handing it over

Give the creator the link from the result, and say it's a draft only they and
their collaborators can see. If you revise an entry they had shared, it goes
back to a draft; tell them they'll need to share it again.

If they want their shared entries on the game's public page, that's
`publishGame` with `devLogs: true`, approved like any publish. Entries show
there only once they've shared them.
