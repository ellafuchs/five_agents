# Generated Images

Finished images, written here by Yuval. Nothing in this directory is hand-made —
if you want to influence what appears here, add samples to `yuval/reference/`.

Every image is saved as a pair sharing one base name:

```
<YYYY-MM-DD>-<slug>.png    the image
<YYYY-MM-DD>-<slug>.txt    the exact prompt that produced it
```

- The date is the day it was generated.
- The slug is lowercase, hyphenated and ASCII — short, drawn from the request,
  and in English even when the request was in Hebrew, so filenames stay portable.

The `.txt` is the point of the convention. It holds the real prompt, not a
summary of it, so a later attempt can start from what was actually sent and
change one thing. Reconstructing a prompt from memory is how visual consistency
quietly rots.

If a `.png` is missing while its `.txt` is present, the API call failed after the
prompt was written. The prompt is still good; the generation is what needs
re-running.
