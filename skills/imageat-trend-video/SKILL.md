---
name: imageat-trend-video
description: Put the user's photo into a viral trend with imageat's ready-made templates - dance and meme videos, GTA 6 scenes, car reveals, duo swaps and photo styles. Use when the user names a trend, says "put me in this trend", "make my photo go viral" or "turn this selfie into a GTA character", or wants a short TikTok, Reels or Shorts clip from a photo without writing a prompt.
---

# imageat trend video

Photo in, finished trend out. Each template already holds the scene, the moves and the
model, so there is no prompt to write. You pick the right template, check the photo, show
the price, wait for an OK, then run it and save the file.

## Setup

- Base URL: `https://imageat.com/api/v1`. Send `Authorization: Bearer $IMAGEAT_API_KEY`. If the variable is not
  set, ask the user to create a key at https://imageat.com/projects/keys. Never print the key.
- Template runs are paid from the **USD API balance**, not from website credits. Top up at
  https://imageat.com/api-pricing. Listing templates is free and needs no key.

## Step 1: Find the template

```bash
curl -s https://imageat.com/api/v1/templates | jq -r '.data[] | [.id, .title, .output.kind, "$" + .price.amount_usd, (.inputs | map(.name) | join("+"))] | @tsv'
```

Always read this live list; never offer a template or a price from memory.

- **The user named a trend:** match it on title and description. If nothing matches, say so
  and offer the two closest ones. Never run a lookalike without telling them.
- **The user only has a photo:** look at it and suggest up to three templates that fit (a car,
  a pet, one person, two people), each with one line on what happens and its price.

`GET https://imageat.com/api/v1/templates/{id}` returns the full description, every input, the output format, the
average time and an example. Share `page_url` when the user wants to see it first.

## Step 2: Check the photos

- Every input in `inputs` is required. Read its `description`: it says who or what must be in the photo.
- Two-person templates have named sides (`left_photo`, `right_photo`). Ask who goes where if it isn't clear.
- Look at each photo before spending. If the face is hidden, the subject is cropped or the
  picture is blurry, say so and ask for a better one.

Upload local files first (free; JPEG, PNG or WebP, up to 10 MB each):

```bash
curl -s -X POST "https://imageat.com/api/v1/uploads" \
  -H "Authorization: Bearer $IMAGEAT_API_KEY" \
  -F "file=@photo.jpg"
```

Use the returned `url` as the input value.

## Step 3: Price and OK

`GET https://imageat.com/api/v1/credits` returns the API balance. Show one short line and stop:

> Liquid Car Reveal: 10-second vertical video with sound, $X.XX. Your API balance is $Y.YY. Make it?

Take the price from the template, never from this example. **Nothing is spent before the user
says yes**, and one yes covers one run. For several runs, show the total first.

## Step 4: Run it

```bash
curl -s -X POST "https://imageat.com/api/v1/templates/TEMPLATE_ID/run" \
  -H "Authorization: Bearer $IMAGEAT_API_KEY" \
  -H "Content-Type: application/json" \
  -H "Idempotency-Key: UNIQUE_ID" \
  -d '{"inputs":{"INPUT_NAME":"https://cdn.imageat.com/..."}}'
```

Make a new `Idempotency-Key` for each video the user asks for, and reuse the same key when you
retry that request: a retry returns the same job and never charges twice.

Poll `GET https://imageat.com/api/v1/templates/jobs/JOB_ID` every 10 seconds. Photos take under a minute, videos
usually 3 to 10 minutes (`avg_seconds` on the template). Tell the user once how long it will
take, then stay quiet until something changes.

- `completed`: download `output.url` with `curl -L -o`, named after the trend.
- `failed`: tell the user `error.message`. The charge is returned automatically. Try again only
  if they say yes, with a different photo when the message points at the photo.

## Step 5: Deliver

Give the saved file path and the link. Then offer one next step: another trend with the same
photo, or a caption with three to five hashtags. To publish it, use the Social Hub section of
the `imageat` skill, and only after the user approves the caption and the accounts.

## Errors

Errors come as `{"error":{"code","message"}}`.

- `401`: missing or invalid key.
- `402`: not enough API balance. Send the user to https://imageat.com/api-pricing; don't retry.
- `404`: the template id is gone. Read the list again.
- `422`: an input name or a photo is wrong; the message says which.
- `429`: wait for `Retry-After`, then send the same request with the same `Idempotency-Key`.

## Responsible use

- Only photos of the user or of people who agreed. No photos of children in trend videos.
- Don't use it to make someone look like they said or did something real.
- Turn on the platform's AI label when posting.
