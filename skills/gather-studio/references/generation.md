# Generating images and video

`generateImage`, `generateVideo`, `generateAudio` and `generateBatch` are the
**only** tools that can cost the user money. They spend GatherScript Pennies, which are real currency the user
bought or earned.

## Seeing what's already been generated

`getGenerationResult` polls a **single** request you already hold the
`requestId` for — it cannot browse history. To answer "which images/videos have
we generated?", call **`listGenerations`**. It returns the account's past
AtlasCloud jobs newest-first — the same history as the IDE's **File ▸ Generated
Images** queue — each with its op (image/video), model, status, prompt, cost,
`outputUrl`, and the sprite-library name it was imported under (`spriteName`, if
any). Pass `type: "image"` / `type: "video"` to narrow, and `limit` to page.

Related: `listUserSprites` now returns a `source` on every sprite —
`ai-generated`, `ai-remixed`, `imported`, or `original` — so you can tell which
library sprites came from AI without guessing from their names. And if the user
just wants to look rather than have you read the list, `navigateTo` opens the
Generated Images queue in their IDE.

## Frame size — say what size the game draws it

Image models return large images (often 1024×1024) whatever the prompt asks
for. Pass the size each frame should be saved at, and the result is brought to
it on import:

- `generateImage({ …, spriteName, frameWidth: 64, frameHeight: 64 })` — a
  1024×1024 result saves as a 64×64 sprite. For a sheet, it is the size of
  **one frame**, with `spriteCols`/`spriteRows` as usual.
- `resample: "pixel-art"` (the default) keeps each block's most common colour
  with hard edges, which is right for pixel art — including generated pixel
  art, whose "pixels" are soft blobs a plain shrink would break up.
  `resample: "smooth"` averages, for painted or rendered art.
- Art keeps its shape: a frame that is not the target's shape is scaled to fit
  and padded with transparency, never stretched.
- A paint-over (`fromSprite`) keeps the source sprite's frame size unless you
  give one.

Leave the size out and frames keep whatever size the model returned.

## A character with no background box — `chroma: green`

Image models paint a background behind every subject, and in a game that
background is a box around the character. Ask for the subject "on a flat green
background", then give its entity `chroma: green`: screen green turns
see-through, and its tint is cleaned off the edges. A darker green left in a
shadow goes on the list (`chroma: green, #006600`), and `chroma.tolerance:`
(1 to 100, 30 to start) widens or narrows what goes. Nothing is repainted, so
it costs nothing, and the creator can retune it with the Chroma key button on
the canvas toolbar.

## A video on screen — `video:`

A video in the creator's library plays on an entity by its name: `video: harbor`,
sized and placed like a sprite. Use it for a cutscene, a screen in a room or a
moving background. It plays by itself, with its own sound:

- Pause with `entity.video.speed = 0`, start over with `entity.video.time = 0`,
  repeat with `video.loop: true`, silence with `video.volume: 0`.
- Move on when it ends with `if: entity.video.done`. There is no play command and
  no ended event.
- `chroma: green` works on it, and a key the creator saved on the video is used
  without asking.
- `visible: false` hides it and you still hear it. Set `enabled = false` to stop it.

A test run knows how long the video is, so `video.done` turns true there too, and
`renderRunFrames` shows its picture at each tick. A video that can't be found is
listed as `video:<name>` under `missingSprites`.

Released and exported games carry their videos: 32 MB each and 64 MB a game. A
Dose takes H.264 MP4 only, 3 MB each, 1280 pixels a side, and 5 MB with the art
and sound. Export warnings name a video that will not fit or will not play
everywhere; pass that on before the creator uploads anything.

## Rescuing a stranded generation — `importGeneration`

A finished image with `spriteName: null` in `listGenerations` was generated
without an import name. It sits in the Generated Images queue and **no script can
reference it** — but it is already paid for. Do **not** re-generate it to get a
usable sprite (that spends pennies again and leaves a duplicate). Call
`importGeneration` instead:

1. `importGeneration({ generationId, spriteName: "Duck" })` — imports the
   EXISTING image into the sprite library for **free**. Works with the IDE open
   (runs through the editor: thumbnail, full processing) or closed (imported
   server-side). If the generation already carried a name you can omit
   `spriteName`. It uses the frame size asked for at generation time; `width`,
   `height` and `mode` choose another.
2. `listUserSprites` — confirm the final name (a taken name becomes `Duck-2`).
3. `applyScriptOps` — an insert or update op carrying `sprite: <that name>`.

Only images can be imported this way. A rare server-side format it can't read
returns a "open the IDE" message — do that and retry, and the editor path
handles any format.

## Art made outside Gather — upload it, don't paste it

An image you made with your own tool (an image model on your side, a script that
draws one) or a file the creator gave you can become a sprite without spending
anything and without passing through the conversation:

1. `requestSpriteUpload({ count })` — one upload URL per file.
2. For each file: `curl -sf -X PUT -H "Content-Type: image/png" --data-binary
   @<file> "<uploadUrl>"`. Always send that content type; PNG, JPEG and WebP
   files all work. A URL lasts two hours and takes one file.
3. `importSprite({ name, images: [{ uploadId }, …] })` — one new sprite:
   - **One file** is a sheet: give `cols` and `rows` (and `frames` if the last
     row is short). Left out, it is a single frame.
   - **Several files** are one frame each, in the order listed. They must be one
     size, or give `width` and `height` to fit them all to one.
   - `width`/`height` also bring large art down to sprite size; `mode: "smooth"`
     suits painted art, the default `"pixel-art"` suits pixel art.
4. Wire `sprite: <savedAs>` into the script. A taken name gets a suffix; nothing
   is ever overwritten.

**When your client attaches files instead (ChatGPT does).** If your sandbox
cannot reach Gather's storage — `curl` fails to resolve the upload host — but
your client can attach a file in the conversation to a tool call, skip steps
1–2: call `importSprite({ name, files: [<attached file>, …] })` with the file
objects your client provides, unchanged and in frame order. Gather downloads
each one from your client's own file host, so nothing is uploaded and no bytes
pass through your context. Everything else above is the same. `setSpriteFrames`
takes `files` the same way, and `uploadScreenshot` takes one as `file`. Give
`images` or `files` in one call, not both. Only images your client attached
itself work this way: a path in your sandbox (`/mnt/data/...`) or any other link
is refused. If your image exists only as a file in your sandbox, attach it to
the conversation first, or fall back to `imageBase64` for a small one.

To put uploaded images into **frames of a sprite draft** instead — to keep
drawing on them, or to fill an animation you already started — pass the same
uploads to `setSpriteFrames({ draftId, revision, images: [{ uploadId }, …],
startFrame })`. Each image becomes one frame, from `startFrame` on (default 0,
appending past the end), brought to the draft's frame size with `mode` as
above. A draft holds pixel art, so each pixel ends up drawn or clear and busy art is
reduced to 64 colours; `notes` says what was done.

`imageBase64` in place of `uploadId` exists for clients that cannot run `curl`.
Every byte costs tokens, so it is the last resort, never the default.

## Sound — list it, upload it, or generate it

A `play:` line only works if a clip of that exact name is in the creator's audio
library (names are case-sensitive).

1. Write the `play:` lines, then `listUserAudio({ names })` with every clip name
   the script plays, including names held in Data rows or properties. `missing`
   is what to supply; `caseMismatch` hints at a clip that exists under another
   capitalisation, so fix the script instead of making a duplicate.
2. **Your own file** (WAV or MP3, up to 10 MB): `requestAudioUpload({ count })`,
   then `curl -sf -X PUT -H "Content-Type: audio/mpeg" --data-binary @<file>
   "<uploadUrl>"` for each. Always send that content type, even for WAV. A URL
   lasts two hours. Then `importAudio({ name, uploadId, category?, loopable?,
   folder? })`. A client that attaches files (ChatGPT) passes `file` instead;
   `audioBase64` (3 MB at most, costs tokens) is the last resort. It never
   replaces a clip: a taken name becomes `name-2`, so use the `savedAs` it
   reports.
3. **Generate** with `generateAudio({ kind, clips: [{ name, text }, …] })`, one
   to thirty clips per call, one `kind` per call:
   - `speech` needs `voiceId`: browse ElevenLabs' stock voices with
     `listAudioVoices({ search? })`. Any voice can speak about 30 languages.
     For words that are not English, pass `language` (`"ko"`, `"ja"`, `"es"`):
     left out, the language is guessed, and a letter, syllable or single word
     is often read as English. One call speaks one language. A voice the creator cloned in the Audio Editor is used from there,
     not over MCP.
   - `sfx` and `music` take `text` as the description and an optional `duration`
     (0.5 to 30 seconds). Left out, a one-shot effect is 2 seconds and music is
     30. `loop: true` makes a sound effect loop cleanly; music loops unless you
     pass `loop: false`.
   - `model` picks the ElevenLabs model; the tool lists them. Leave it out
     unless you have a reason. `eleven_v4` is the one for a line that needs
     acting. `music_v2_5` makes a richer track, and sings with `vocals: true`,
     but its end does not meet its beginning, so don't use it for a music bed
     that loops.
   - **Write for the model.** An effect: what happens, what it is made of, where,
     and how it ends ("Heavy wooden door creaks open in a stone hall, then
     latches shut"). It miscounts repeats, so don't ask for an exact number.
     Music: genre, mood, instruments, BPM and era, plus what to leave out. Ask
     for one idea at one energy if it loops. Never name an artist, band or song.
     Speech: write numbers as words and shape pauses with punctuation. Only
     `eleven_v4` and `eleven_v3` act on tags such as `[whispers]` or `[sighs]`;
     the others read them aloud.
4. It costs 5 pennies a clip and follows the approval flow below: the first call
   returns an approval link and charges nothing; once the creator answers, call
   again with the **same arguments** plus `confirm: <actionId>`. That call
   generates and saves synchronously and returns `{ status, made, failed?,
   notStarted?, chargedPennies }`: there is nothing to poll. One approval covers
   the whole batch, so ask for every clip the game needs at once. A failed clip
   is refunded; `notStarted` clips were never charged, so request just those
   again (a new approval).
5. Use each `savedAs` as the clip name in the script.
6. **Give the creator the link to the Audio Editor.** Every saved clip comes back
   with an `editUrl` that opens it there, and `listUserAudio` returns
   `editor.url`. You cannot arrange or mix clips over MCP; the creator can. In
   the editor they put sounds on tracks and slide them into place, set gain,
   volume and pan, add a normalizer, equalizer, compressor or reverb, cut, fade
   and silence parts of a sound, and record. Saving mixes the
   tracks down into the one clip scripts play, under the same name, and keeps the
   tracks so they can change it later. Offer it when a sound needs layering,
   trimming or timing, instead of generating again and spending more pennies.

## Several at once — `generateBatch`

When the creator wants more than one paid thing made (a set of backgrounds, a
title image and a music bed), send them together in ONE `generateBatch` call
instead of one call each. The creator gets one approval that lists every item
with its price, and approves them all or only the ones they want.

1. `generateBatch({ items: [...] })`, up to 12 items in any mix. Each item takes
   the same fields as its single tool, plus a `type`: `"image"` like
   `generateImage` (always with a `spriteName`), `"video"` like
   `generateVideo`, `"audio"` one clip like `generateAudio` (`kind`, `name`,
   `text`, `model`, `voiceId` and `language` for speech). One `folder` covers the batch. A bad item
   refuses the whole call and names the item, before anything is asked.
2. The approval works as below: a link and an `approval.actionId`, or a card in
   the chat that runs the confirm call itself. Confirm with the SAME `items`;
   changing any item needs a new approval.
3. The result lists every item in order. `denied` items were not made or
   charged: don't ask for them again unless the creator wants them. Image and
   video items come back `running` with a `requestId` to poll with
   `getGenerationResult`. Audio items come back `made` with the `savedAs` name.
   `failed` and `notStarted` items were not charged unless an error says
   otherwise; ask again for just those (a new approval).

## They never charge on their own

The creator approves every spend on a Gather page, the same way they approve a
publish. The Gather site does not need to be open:

1. Call `generateImage` (or `generateVideo`). Nothing is charged. The result
   carries an **Approve on Gather** link and an `approval.actionId`. Some clients
   also pop the page open, and an open Gather tab shows the same question as a
   card. If the creator answers within a few seconds, this call goes straight on
   to step 3.
2. Show them the link and say what it costs. Wait for them to tell you they
   answered. If the result says **an approval card is showing in the chat**,
   the card does steps 2 and 3 itself: the creator approves on it, the card
   makes the `confirm` call and follows the generation, and the outcome is
   added to your context. Don't call again with that actionId.
3. Call again with the **same arguments** and `confirm: <actionId>`. Gather
   generates it and returns a `requestId`. If you change the prompt, model or
   any option, that is a different spend and needs its own approval. The
   approval shows the exact price charged; if Gather's price changes before the
   run starts, nothing is charged and the call says so — ask again at the new
   price.
4. Poll `getGenerationResult` every few seconds. Each poll moves it forward,
   and when it finishes the image is saved to the sprite library (or the clip
   to the video library) under the name you asked for.

Do not badger. A generation commonly takes a while, and video can take several
minutes. The creator can watch it in Generated Images, so there is no need to
narrate the wait at them.

| Result | Meaning | What you do |
|---|---|---|
| `awaiting_approval` | They have not answered yet | Wait for them, then confirm |
| `running` | Approved and generating | Keep polling |
| `succeeded` | Paid, generated and saved | Finish the loop (below), using the `spriteName` it reports |
| `declined` | The user said no | Do **not** re-request the same thing. Ask what to change |
| `expired` | Nobody answered in time | Ask before requesting again |
| `failed` | Generation failed | The pennies are refunded. Say so |

## Rules

- **Quote before you ask.** `listImageModels` / `listVideoModels` return exact
  prices in pennies. Video costs far more than images. Put the price in the same
  sentence as the suggestion — never propose a spend the user has to go look up.
- **Only the creator can approve.** Never pass `confirm` before they say they
  answered, and never tell them it is done until `getGenerationResult` says so.
- **Reuse before you buy.** `listUserSprites` first. Existing art is free.
- **One plan, one approval.** Never chain generations speculatively or queue
  several to "save time". When the creator does want several, put them in one
  `generateBatch` so they answer once.

## Finish the loop: generation → sprite → script

A generated image is useless to a script until it is a **named sprite**. Always
pass `spriteName`, and always carry it through to a working entity:

1. `generateImage({ prompt, spriteName: "Duck" })` → approval link; once they
   approve, the same call with `confirm` → `requestId`
2. Poll `getGenerationResult` until `succeeded`
3. Use the `spriteName` it reports — the **final** name. A taken name becomes
   `Duck-2`, because Gather refuses to destroy existing art
4. `applyScriptOps` — an insert or update op using `sprite: <that exact name>`
5. `validateScript`, then `debugStep` to confirm it renders

Do not stop at step 2 and ask the user to import it by hand.

If you forgot `spriteName`, the image is stranded in the Generated Images queue.
Say that plainly and rescue it with `importGeneration` (above), which is free —
don't regenerate it, and don't pretend it landed.
