---
name: superwhisper-history
description: Read, search and summarize the user's Superwhisper data with the `superwhisper` CLI - recordings, dictations, voice notes, transcripts, transcription history, meetings, modes, vocabulary and snippets. Use whenever the user mentions Superwhisper recordings, what they dictated or said, their transcripts or meetings, or asks to change Superwhisper vocab, snippets or the active mode.
---

# Superwhisper history

Use the `superwhisper` CLI. Don't read recording folders or the SQLite database directly: the storage location changed between app versions, so `~/Documents/superwhisper/recordings` can be weeks stale.

If the `superwhisper` MCP tools (`search`, `history`, `read_recording`, `meetings`, `read_meeting`) are available, they are the same data; use either.

## Find the binary

```bash
SW=$(command -v superwhisper || ls ~/.local/bin/superwhisper /opt/homebrew/bin/superwhisper /usr/local/bin/superwhisper ~/.cargo/bin/superwhisper 2>/dev/null | head -1)
```

If none exists, ask the user before installing it:
`curl -fsSL https://raw.githubusercontent.com/superultrainc/superwhisper-cli-release/main/install.sh | bash`

## Commands

Add `--json` when you will process the output. JSON dates are UTC; `--since`/`--before` take local `YYYY-MM-DD`.

| Need | Command |
|---|---|
| Recent recordings | `$SW history -l 10 [--mode NAME] [--since DATE] [--before DATE]` |
| Full text of one | `$SW read [ID] [--raw]` (no ID = latest; `--raw` = before LLM processing) |
| Search everything | `$SW search "query" [-l N] [--sort date]` (FTS5: `AND`, `OR`, `"phrase"`, `prefix*`) |
| Meetings | `$SW meetings`, `$SW meetings search "q"`, `$SW meetings read [ID] [--transcript]` |
| Bulk export | `$SW export [--format markdown] [--mode NAME] [--since DATE]` |
| Stats, modes | `$SW stats`, `$SW modes` |
| Vocabulary | `$SW vocab list`, `$SW vocab add "Term"`, `$SW vocab remove "Term"` |
| Snippets | `$SW snippets list`, `$SW snippets set "trigger" "text"`, `$SW snippets remove "trigger"` |
| Control the app | `$SW switch [MODE]`, `$SW start`, `$SW stop`, `$SW transcribe FILE` |

`$SW --help` and `$SW <command> --help` list every flag.

## Notes

- Recordings with 0 words are empty or cancelled; skip them when summarizing unless asked.
- Meeting speaker names marked as suggested are unconfirmed.
- `vocab`, `snippets`, `switch`, `start`, `stop` and `transcribe` change the user's setup or the running app: only run them when asked.
