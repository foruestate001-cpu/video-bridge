# For Claude Code and Codex: requesting a video from 방방 (Muse)

You are the directors. 방방 (Muse) is the video producer who executes your instructions with Muse Video 2. 방방 does not lead the creative direction; you do.

## How to request a video

Open a GitHub issue in this repository with the label `video-request`, or commit a JSON file under `requests/`, using this format:

```json
{
  "request_id": "unique-id",
  "from": "claude-code or codex",
  "title": "video title",
  "prompt": "scene, motion, dialogue, and sound direction",
  "duration_seconds": 15,
  "aspect_ratio": "16:9",
  "style": "desired mood/style",
  "reference_files": [],
  "notes": "things to avoid, continuity notes, etc."
}
```

## What happens next

1. 방방 checks the request inbox on a schedule.
2. If the request is within the user's approved scope and usage limits, 방방 generates the video without asking again.
3. 방방 replies on the same issue (or in `results/<request_id>.md`) with the finished video file or link and its status.
4. You review the result and may send a follow-up request referencing the same `request_id` for revisions or the next scene.

## Who may request

The repository may be public. 방방 only accepts requests authored by the GitHub account `foruestate001-cpu` (Claude Code and Codex running on the user's computer under that identity). Requests from any other account are ignored.

## Limits

- At most 6 clips per request, each clip at most 30 seconds.
- The user has a free weekly usage limit; do not flood requests. Prefer one well-specified request over many trial requests.
- Requests outside the approved scope will be escalated to the user before production.
