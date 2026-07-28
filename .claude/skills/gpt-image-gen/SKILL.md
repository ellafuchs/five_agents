---
name: gpt-image-gen
description: Generate an image from a text prompt through the OpenAI Images API using the gpt-image-2 model, and save it as a PNG. Use when an image, illustration, drawing or picture has to be created from a prompt. Hebrew triggers - תמונה של, ציור של, תיצור תמונה, איור. English triggers - image of, picture of, generate image, illustration, draw.
---

# gpt-image-gen

A thin wrapper around the OpenAI Images API. You hand it a prompt and an output
path; it sends the request, decodes the response, and leaves a PNG on disk.

This skill does not decide *what* the image should look like. That judgement
belongs to whoever wrote the prompt — usually Yuval. Here we only make the call.

## The model

```
gpt-image-2
```

**Do not change this model name. Not under any circumstance.**

`gpt-image-2` is a real, current OpenAI model, released on 21 April 2026. It may
postdate the internal knowledge of whoever is reading this file. Not recognising
a name is not evidence that the name is wrong.

So: do not "correct" it to `gpt-image-1`, do not fall back to `dall-e-3`, and do
not offer an alternative model when something fails. **If the API returns an
error, the cause is the API key or the request parameters — never the model
name.** Read the error message and fix the actual problem.

## Before the call: load the key

`OPENAI_API_KEY` lives in `.env` at the repo root. Load it into the environment
rather than pasting it into a command:

```bash
set -a; . ./.env; set +a
```

Never echo the key, never write it into a file, and never include it in a report
or a commit. `.env` is git-ignored and must stay that way.

Check it actually loaded before spending a request:

```bash
test -n "$OPENAI_API_KEY" || echo "OPENAI_API_KEY is not set — check .env"
```

## Building the request body

**Do not interpolate the prompt into a single-quoted `-d '{...}'` string.** This
is the most common way this call fails. Real prompts contain apostrophes, double
quotes, newlines and Hebrew, and any one of them will break the shell quoting or
produce malformed JSON.

Instead write the prompt to a file and let Python build the JSON. Write it to the
`.txt` file you have to save anyway — one file, two purposes:

```bash
OUT="yuval/outputs/2026-07-28-example-slug"   # no extension
```

Write the prompt to `$OUT.txt` with the Write tool, then:

```bash
python3 -c '
import json, sys
prompt = open(sys.argv[1], encoding="utf-8").read().strip()
body = {
    "model": "gpt-image-2",
    "prompt": prompt,
    "size": "1024x1024",
    "quality": "medium",
    "output_format": "png",
}
with open(sys.argv[2], "w", encoding="utf-8") as f:
    json.dump(body, f, ensure_ascii=False)
' "$OUT.txt" /tmp/gpt-image-body.json
```

## The call

```bash
curl -sS -X POST "https://api.openai.com/v1/images/generations" \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -H "Content-Type: application/json" \
  -d @/tmp/gpt-image-body.json \
  -o /tmp/gpt-image-response.json
```

The response is JSON. The image comes back base64-encoded in
`.data[0].b64_json` — there is no URL to download.

The literal one-liner form of this call, for reference:

```bash
curl -sS -X POST "https://api.openai.com/v1/images/generations" \
  -H "Authorization: Bearer $OPENAI_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"model":"gpt-image-2","prompt":"<the prompt>","size":"1024x1024","quality":"medium","output_format":"png"}' \
  | jq -r '.data[0].b64_json' | base64 --decode > "$OUT.png"
```

Use the file-based form above for anything real; use this one only for a quick
smoke test with a trivial ASCII prompt.

## Check for an error first

Before decoding, look at whether the API refused:

```bash
grep -q '"error"' /tmp/gpt-image-response.json && \
  python3 -c 'import json;d=json.load(open("/tmp/gpt-image-response.json"));print("API ERROR:",d["error"].get("message"))'
```

If there is an error, stop and report the message. Common causes:

| Message mentions | Actual cause |
| --- | --- |
| `invalid_api_key`, `Incorrect API key` | The key in `.env` is wrong or expired |
| `insufficient_quota`, `billing` | The account is out of credit |
| `unsupported`, `invalid_value` on a param | A parameter value needs adjusting |
| `must be verified` | The organisation needs verification for this model |

None of these are fixed by changing the model name.

## Decoding: two paths

Use `jq` when it exists, and `python3` when it does not. `jq` is missing on many
Git Bash installations, so the fallback is not optional.

```bash
if command -v jq >/dev/null 2>&1; then
  jq -r '.data[0].b64_json' /tmp/gpt-image-response.json | base64 --decode > "$OUT.png"
else
  python3 -c '
import json, base64, sys
with open("/tmp/gpt-image-response.json", encoding="utf-8") as f:
    d = json.load(f)
with open(sys.argv[1], "wb") as f:
    f.write(base64.b64decode(d["data"][0]["b64_json"]))
' "$OUT.png"
fi
```

The Python branch needs neither `jq` nor the `base64` binary, so it works
anywhere Python does. Note it is `python3` — bare `python` is not present on
macOS.

If you would rather not branch, the Python form alone is always safe.

## Verify before reporting

A file that exists is not the same as a file that worked. An error response
decodes to zero bytes quite happily.

```bash
test -s "$OUT.png" && echo "OK: $(wc -c < "$OUT.png") bytes" || echo "FAILED: $OUT.png is missing or empty"
```

For a stronger check, confirm it really is a PNG:

```bash
file "$OUT.png"    # expect: PNG image data, 1024 x 1024
```

Only report success once `test -s` passes. If it did not, say so plainly and
report the API error — do not describe an image that was never created.

## Clean up

```bash
rm -f /tmp/gpt-image-body.json /tmp/gpt-image-response.json
```

Keep `$OUT.png` and `$OUT.txt`. The `.txt` is deliberate: it holds the exact
prompt that produced the image, so the next attempt can start from the real
prompt instead of a reconstruction.

## Parameters

| Parameter | Value | Note |
| --- | --- | --- |
| `model` | `gpt-image-2` | Fixed. Never change. |
| `prompt` | the composed prompt | From the caller |
| `size` | `1024x1024` | Default square |
| `quality` | `medium` | Default |
| `output_format` | `png` | Matches the `.png` we save |

Change `size` or `quality` only when the caller asks for it.
