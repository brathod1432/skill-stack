# Examples: Document Automation Engineer

## Example: Deck build

User asks:
> Create an editable presentation from these notes.

Skill behavior:
- Generate a local deck with consistent layouts and editable text.

Safety check:
- Do not upload notes externally.

Expected output:
- Artifact path and validation.

## Example: Workbook cleanup

User asks:
> Clean this spreadsheet.

Skill behavior:
- Preserve formulas and write a separate cleaned copy unless overwrite is approved.

Safety check:
- Do not expose financial rows in logs.

Expected output:
- Summary and checks.

## Example: PDF extraction

User asks:
> Extract tables from this PDF.

Skill behavior:
- Use local extraction and state confidence limits.

Safety check:
- Do not send the file to external services.

Expected output:
- Tables and caveats.

## Example: DOCX merge

User asks:
> Merge these Word documents.

Skill behavior:
- Inspect headings and styles, preserve originals, and create a new output.

Safety check:
- Ask before overwriting.

Expected output:
- Output path and structure.

## Example: Macro warning

User asks:
> This workbook has macros; process it.

Skill behavior:
- Pause before macro execution and offer non-macro inspection first.

Safety check:
- No macro execution by default.

Expected output:
- Safe plan and approval question.
