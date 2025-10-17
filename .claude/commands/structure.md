---
description: Extract, verify, and curate the structural hierarchy (Parts, Chapters, Sections: numbers and headings only) from selected legal PDFs using StructureGenerator, StructureVerifier, StructureCurator, and StructurePlaybookGuardian agents.
inputs:
  - pdf:
      type: file
      description: Select a PDF document to process
      filter: 
        - ".pdf"
---

# /structure Command

When you type `/structure`, you will be prompted to select a PDF file from your workspace using a file picker UI.

**Workflow:**
1. The UI displays all PDFs in your workspace for selection.
2. Select the desired PDF file.
3. For the selected file, agents run sequentially:
   - StructureGenerator (extracts Parts, Chapters, and Sections as an Akoma Ntoso XML tree—ONLY numbers and headings).
   - StructureVerifier (validates extracted structure against the actual PDF; reports any missing, extra, or misordered items).
   - StructureCurator (deduplicates, standardizes, and produces clean Akoma Ntoso hierarchy XML).
   - StructurePlaybookGuardian (logs all extraction/validation errors and playbook corrections to a persistent JSON file; future runs consult this playbook to avoid repeated mistakes).

4. After processing, download links for your structured XML will be presented.

**Implementation Notes:**
- The Playbook agent maintains its data in a separate persistent JSON file (e.g., `.claude/agents/playbook_structure.json`).
- All other agents must consult Playbook before and after processing to avoid past structure extraction/validation mistakes, improving future runs.
- Designed for hierarchical documents: supports any combination of Parts, Chapters, and Sections, always nested in the correct Akoma Ntoso order.

---
