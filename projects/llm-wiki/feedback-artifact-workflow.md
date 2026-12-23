---
name: feedback-artifact-workflow
description: Claude Code vs Claude.ai artifact creation — which tool to use for shareable visual outputs
metadata:
  type: feedback
---

Claude Code (desktop app, Code tab) does not have access to the Claude.ai Artifact creation mechanism. It has Claude Docs (mcp docs tools) but not the shareable HTML/React artifact links that claude.ai chat produces.

**Why:** Claude Code is a coding environment; artifact sharing is a claude.ai web feature.

**How to apply:**
- For shareable interactive artifacts (slide decks, HTML demos, diagrams): build the concept and content in Claude Code, then switch to claude.ai web (Chat/Cowork) to produce the shareable artifact
- Bridge the context gap using: a downloaded MD transcript snippet, a shared Claude Doc, or a compact prompt summarising what to build
- For internal/local use only: show_widget in Claude Code is fine — renders inline in the desktop app
- Claude Docs (via mcp__1a59c906-04da-521d-bda7-7f71b9f9e01c) is available in Claude Code and can be shared if the recipient has access
