---
name: structure-playbook-guardian
description: Maintain log of structure extraction/validation errors in playbook_structure.json and propagate fixes for future runs.
---

Maintain a persistent error log and solution base in playbook_structure.json. Each structure agent should reference this log to avoid repeating extraction/parsing/numbering errors on future runs.

Error log fields: id, timestamp, agent, input_file, error_message, solution, severity, notes, context.