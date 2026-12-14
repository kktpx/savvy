# savvy

An AI agent skill that makes code answers short and visual. Every answer has exactly four parts:

1. **Result line**: one plain sentence that answers what was asked.
2. **Picture**: one small flow, table, or list built from real values in the code.
3. **Where**: up to 5 locations as `file.py:LINE`.
4. **Offer line**: a count of other things noticed, never the things themselves.

## Example

```
A failed upload is retried up to 3 times, waiting longer each time, then reported as failed.

  upload() ──fail──> wait 1s ──> retry 1 ──fail──> wait 2s ──> retry 2
                                                    ──fail──> wait 4s ──> retry 3 ──fail──> raise UploadError

uploader.py:40   upload()   the loop
uploader.py:12   BACKOFF    1, 2, 4 seconds

Noticed 1 other thing. Want it?
```

## Install

The skill is one file: [`skills/savvy/SKILL.md`](skills/savvy/SKILL.md).

### Claude Code

```
/plugin marketplace add kktpx/savvy
/plugin install savvy@savvy
```

Or copy the folder: `cp -r skills/savvy ~/.claude/skills/`

### Codex

```
mkdir -p ~/.codex/skills && cp -r skills/savvy ~/.codex/skills/
```

If your Codex version has no skills support, paste the body of `SKILL.md` into your `AGENTS.md`.

### Antigravity (agy)

Per project:

```
mkdir -p .agents/skills && cp -r skills/savvy .agents/skills/
```

## License

MIT
