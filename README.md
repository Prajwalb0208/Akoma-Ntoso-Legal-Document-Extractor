# Akoma Ntoso All-in-One Legal Structure Extractor

This project provides a robust, hierarchical extraction pipeline for legal documents (PDF and DOCX) into fully standards-compliant Akoma Ntoso XML—including metadata, structure, and deep headings (meta, parts, chapters, articles, acts, sections, subsections, lists, and more).

## Features

- 🏛️ **Universal Extraction:** Captures complete metadata (`<meta>`) and section structure (Parts, Chapters, Articles, Sections, Subsections, Lists) in nested Akoma Ntoso format.
- 🗂️ **Hierarchical Output:** Preserves all levels (or combinations) in the source—works with acts that have only sections, or have parts/chapters/articles, or any legal hierarchical depth.
- 🔍 **Model-Driven Agents:** Generator, Verifier (against the source), Curator (final XML), and Playbook Guardian agents for persistent learning and error avoidance.
- 📚 **Playbook Learning:** Tracks extraction/validation issues in a persistent JSON log—agents reference this on every run to continuously reduce mistakes.
- 🧩 **Extensible:** Easily adapt to new document types, languages, or regulatory structures.
- ⚡ **Akoma Ntoso Standards:** All outputs conform to [Akoma Ntoso](http://akomantoso.info/) and OASIS LegalDocML schema, suitable for legal data exchange and compliance.

## How It Works

1. **Select a legal PDF/DOCX file** in your workspace.
2. **Run the `/structure` command**:  
    - Extracts:
      - `<meta>` (metadata)
      - `<body>` containing `<part>`, `<chapter>`, `<article>`, `<section>`, `<subsection>`, `<list>`, etc., as present in the law
      - Only numbers and headings/titles are captured (no body/subsection prose unless required)
    - Agents:
      - **StructureGenerator:** Extracts and maps all available hierarchy and headwords.
      - **StructureVerifier:** Checks structure against the PDF for order, completeness, and fidelity.
      - **StructureCurator:** Cleans and harmonizes all structure for Akoma Ntoso compliance.
      - **StructurePlaybookGuardian:** Logs issues, stores fixes, and teaches all agents—never repeat extraction, parsing, or conversion mistakes!
3. **Download or use the generated XML** for publication, search/index, or further automation.

## Folder Structure

- `.claude/agents/`: All agent definitions (generator, verifier, curator, playbook)
- `.claude/commands/`: Command definitions (`meta.md`, `structure.md`)
- `.claude-plugin/`: Claude plugin definitions
- `playbook.json`: Persistent extraction/validation playbook
- `output/`: All extracted XML results

## Example Output

See the [Akoma Ntoso Example](http://akomantoso.info/) for canonical structure:

```xml
<akomaNtoso>
  <act>
    <meta>...</meta>
    <body>
      <part>
        <num>Part I</num>
        <heading>...</heading>
        <chapter>...</chapter>
        <section>...</section>
      </part>
      <section>
        <num>2</num>
        <heading>...</heading>
      </section>
      <article>...</article>
      ...
    </body>
  </act>
</akomaNtoso>
```

## Requirements

- Claude Code v2+ (with custom plugin/agent support)
- Python 3.8+/Node.js for agent scripts if custom processing
- PDF and DOCX input support enabled

## Usage

1. Place target legal files in your workspace
2. Open Claude Code terminal
3. Run `/structure` or as defined in your plugin command palette
4. Review output XMLs in `/output`

## Contributing

Pull requests welcome—especially support for new document types, regional schemas, citations, cross-referencing, or language packs!

## License

MIT or your preferred open-source license.

Built with ❤️ and the Akoma Ntoso open legal data standard.