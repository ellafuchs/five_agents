# Chen — Search Log

Every search Chen runs is recorded here. She greps this file **before** every
search: if she researched something similar in the last 30 days, she stops and
asks Tamar whether to reuse the existing file instead of searching again.

**Newest entries go at the top**, directly under this header.

The `**Keywords:**` line is the grep target — it is what makes the memory work,
so entries carry generous keywords, including Hebrew terms when the request came
in Hebrew.

Entry format:

```markdown
## YYYY-MM-DD HH:MM | <search topic>
**Keywords:** keyword1, keyword2
**Queries run:** "query 1", "query 2"
**Sources found:**
- [title](URL) - quality: ⭐⭐⭐⭐ - <note>
- [title](URL) - quality: ⭐⭐⭐ - <note>
**Chosen:** <the selected source and why>
**File in Content:** <filename>.md
---
```

The `HH:MM` is dropped when no time is available — Chen has no Bash and no clock,
and takes the date from her session context.

Rejected sources are logged too, with their rating and the reason, so a later
search does not re-fetch them.

---

_No searches logged yet._
