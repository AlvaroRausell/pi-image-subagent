# pi-image-subagent - Project Checkpoints

> **This is a living project document.** Update it as decisions are made and work progresses.

---

## Current Checkpoint

- **Project**: pi-image-subagent
- **Started**: 2026-04-15
- **Last session log**: 2026-04-19 publish-npm-package
- **Status**: Extension implemented; npm package metadata cleaned up, publish blocked pending npm auth capable of publishing

---

## Project Phases

| Phase | Description | Status | Started | Completed |
|-------|-------------|--------|---------|-----------|
| 1     | Research Pi extension architecture | [x] | 2026-04-15 | 2026-04-15 |
| 2     | Design tool schema and flow | [x] | 2026-04-15 | 2026-04-15 |
| 3     | Implement extension | [x] | 2026-04-15 | 2026-04-15 |
| 4     | Test with Pi | [ ] | - | - |
| 5     | Prepare npm package + publish | [~] | 2026-04-19 | - |

---

## Key Decisions

1. **Tool name**: `analyze_image` - descriptive and clear for LLM invocation
2. **Default model**: `gemma4:31b-cloud` - per user preference
3. **Image sources**: Local file paths only (clipboard images become temp files via Pi TUI Ctrl+V)
4. **Batch mode**: Multiple images analyzed together in a single subagent call
5. **System prompt**: Fixed, explicit instructions to read images first, return plain text only
6. **Subagent tools**: Only `read` - minimal, stateless, secure
7. **Standalone extension**: Independent of existing subagent extension
8. **No auto-resize**: Pass images through as-is
9. **Publish contents**: Restrict npm package contents via `package.json#files` so only distributable extension files are published

---

## Open Questions

- Does `--tools read` work as a Pi CLI flag? (Used by the existing subagent extension, should be fine)
- Will the vision model reliably call `read` on the images? (Mitigated by explicit system prompt)
- NPM publish requires a different auth method/token (current auth cannot publish; npm returned E403 requiring 2FA or a bypass-enabled granular token)

---
