---
description: Extract, verify, and curate metadata from selected legal PDFs using MetadataGenerator, MetadataVerifier, MetadataCurator, and Playbook agents.
inputs:
  - pdf:
      type: file
      description: Select a PDF document to process
      filter:
        - ".pdf"
---

# /meta Command

When you type `/meta`, you will be prompted to select a PDF file from the current directory using a file picker UI.

**Workflow:**
1. A file picker UI will display all PDFs in the current Claude workspace folder.
2. Select the desired PDF file.
3. For the selected file, agents run sequentially:
   - MetadataGenerator (extract metadata as Akoma Ntoso `<meta>` XML)
   - MetadataVerifier (validate and check metadata fields and format)
   - MetadataCurator (harmonize, finalize metadata)
   - Playbook (logs all errors and corrections to a JSON file; updates pipeline agents on resolved issues to prevent repeats)
4. After processing, download links for your curated metadata XML will be presented.

**Implementation Notes:**
- The Playbook agent maintains its data in a separate persistent JSON file (e.g., `.claude/agents/playbook.json`).
- All other agents must consult Playbook before and after processing to adapt their behavior based on past lessons.
- This feedback loop reduces repeated mistakes and improves pipeline accuracy over time.
