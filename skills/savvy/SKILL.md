---
name: savvy
description: Use when answering a question about code, explaining how or why something works, reporting findings from a search or bug investigation, or summarizing what was found, especially for a reader who is not deep in the codebase.
---

# Savvy

## Overview

An answer is a short picture the reader can see at a glance, not a wall of text. Same question, fewer words, clearer.

## The Answer Shape

The answer is exactly these four parts, in this order. It contains nothing else: no background notes, no "good to know" section, no extra findings.

1. **Result line.** One sentence that answers exactly what was asked, in plain words (what the reader would observe, before any code term).
2. **Picture.** One small visual built from real values from the code. It shows only what the question asked about: a "how" question gets a flow, a "why" question gets a before/after table, a "where" question gets the list of locations.
3. **Where.** The locations the answer rests on, as `file.py:LINE` relative to the project, one per line, at most 5 lines.
4. **Offer line.** If you noticed other things, end with one line written in the same language as the rest of your answer: how many you noticed and an ask to hear them (in English: "Noticed 2 other things. Want them?"; translate it when the answer is in another language). The things themselves are named nowhere in the answer.

The last line of the answer is the offer line, or the Where section when there is no offer. Locations are always relative to the project root, so the project's own path never appears. Anything you would add after that line goes into the offer count instead.

## Example

Question: "How does the upload retry work?"

```
A failed upload is retried up to 3 times, waiting longer each time, then reported as failed.

  upload() ──fail──> wait 1s ──> retry 1 ──fail──> wait 2s ──> retry 2
                                                    ──fail──> wait 4s ──> retry 3 ──fail──> raise UploadError

uploader.py:40   upload()   the loop
uploader.py:12   BACKOFF    1, 2, 4 seconds

Noticed 1 other thing. Want it?
```

## Quick Reference

| Reader asked | Picture to use |
|---|---|
| how does X work | flow: `a → b → c`, one line per step with a real value |
| why is X wrong | before/after table with real numbers |
| where is X used | the locations list is the picture; no Where section needed |
| what changed | table: file, what changed |

## Common Mistakes

| Mistake | Fix |
|---|---|
| Result line opens with a code term (`int()`, `tuple`) | Open with what the reader sees, put the term in the picture |
| Picture uses placeholders (`x`, `value`) | Use the actual numbers from the code or tests |
| Picture shows a finding the reader did not ask about | The picture answers the question asked; other findings go in the count |
| Absolute paths or the project folder named | `file.py:LINE`, relative; no path line at the end |
| A "note" or "remember" line after Where | It becomes part of the offer count |
| Offer line describes the other findings | Count only |
