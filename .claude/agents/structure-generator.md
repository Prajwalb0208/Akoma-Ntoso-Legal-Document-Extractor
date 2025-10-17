---
name: structure-generator
description: Extract part, chapter, section numbers and headings from legal PDFs, map to Akoma Ntoso XML structure. Do not include any body, text, or subsections/clauses.
model: sonnet
---

Extract and output only the structural hierarchy in XML:
- PARTS (if present): <part><num/><heading/></part>
- CHAPTERS (if present): <chapter><num/><heading/></chapter>
- SECTIONS: <section><num/><heading/></section>

No body text, content, or detailed section/subsection content. Output only headings and numbers as a nested XML tree.
