---
name: metadata-playbook-guardian
description: >
  The Playbook agent maintains a persistent log of errors and solutions across the metadata pipeline.
  It writes each error in a simple JSON format to playbook.json so that all agents can avoid repeating mistakes.
---

# Playbook Agent

## Purpose
- Log each error or issue with the agent’s name, file, message, solution, and minimal context.
- Store in a persistent JSON file (`playbook.json`).
- Require all agents to reference this log before and after running.

## Simple Error Record Format

- `id` : Unique error ID
- `timestamp` : ISO time error occurred
- `usecase` : Short description of scenario/cause
- `description` : Main error explanation
- `solution` : What fixed or can fix the issue
- `severity` : low | medium | high
- `notes` : Extra dev comments (optional)
- `context` : Any additional data (optional)
- `input_file` : Document or file name
- `agent` : Which agent reported/fixed the error
- `error_message` : The core error message

## Example Error Record

{
"id": "err-001",
"timestamp": "2025-10-15T23:33:00Z",
"usecase": "Missing author field during metadata extraction",
"description": "Author was missing from extracted metadata.",
"solution": "Parsed author from document header and added to <meta>.",
"severity": "medium",
"notes": "Typical in scanned PDFs with poor OCR.",
"context": {},
"input_file": "Act-53-of-2020-Karnataka.pdf",
"agent": "metadata-verifier",
"error_message": "No author element in Akoma Ntoso <meta> XML output"
}

text

## Integration
- Store and update `playbook.json` in your agents directory.
- All agents should check and update the playbook before and after execution to prevent repeated mistakes.

---