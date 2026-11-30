---
name: documents
description: Start from the user's question or audience. Find the existing file before
  making another copy, and keep its format, comments and collaboration features when
  the task depends on them.
---
# Documents

## Find the file and choose the format

- Start from the user's question or audience. Find the existing file before making another copy, and keep its format, comments and collaboration features when the task depends on them.

- Choose the format for what the reader will do with it. Word suits text someone will keep editing, PDF a fixed layout for printing or sharing, a spreadsheet numbers people will change, a deck a story told slide by slide, and Markdown text that needs easy revision or pasting elsewhere.

- Use `artifact.list` and `artifact.inspect` to find an existing Muse artifact. Use `artifact.create_file` for a new file and `artifact.edit` to revise one. Read `~/docs/artifacts.md` for the delivery flow.

- These tools run a file builder that reads the format guide for its kind: [Word documents](document/GUIDE.md), [PDFs](pdf/GUIDE.md), [spreadsheets](spreadsheet/GUIDE.md), [presentations](presentation/GUIDE.md) or [Markdown](markdown/GUIDE.md). Read a guide yourself when you need its rules to plan or explain a file.

## Read with evidence

- Work from extracted text and rendered pages with source locations instead of loading a whole document at once. [Extract document evidence](references/pipelines.md) covers the bundled PDF, DOCX and XLSX extractors and how to cite their output.

- Split a long, multi-file or high-stakes review between a coordinator and extraction tasks, as [Review several documents](references/orchestration.md) describes.

- Tie every quotation and finding to a file and its page, section, slide or cell. Inspect rendered pages when scans, charts or layout affect the answer.

- For reading a PDF, prefer reviewing pages visually: render them and read the images. Use the extracted text for wording and quick checks, not to understand layout or other visual aspects. If you can't render the pages, say what you couldn't check. [Extract document evidence](references/pipelines.md) has the steps.

- A failed extraction does not mean the source lacks the information. Say which parts could not be read.

## Write and revise

- Lead with the point the reader needs. Use headings that explain the structure, concrete language and claims the evidence supports. Keep assumptions and recommendations apart from source facts.

- When editing, preserve the user's meaning, wording and requested scope. Keep formulas, sheet names, slide order and other structure unless changing them is the request.

- Keep an editable source for every file so later revisions start from it rather than from a rendered copy.

## Check and deliver

- Verify consequential names, numbers, dates, calculations and links against the source. Check the actual output, including its page or slide layout.

- Use `artifact.status` for an unfinished build and `artifact.export` for supported exports. Return the finished artifact or file.

- Sharing beyond this conversation is a separate action, through the sharing steps in `~/docs/artifacts.md` or the destination's connector.

## Available connectors

- [Google Docs](/opt/hatch/connectors/google_docs/CONNECTOR.md) for reading and editing the user's documents in place.

- [Google Drive](/opt/hatch/connectors/google_drive/CONNECTOR.md) for finding the user's files and saving finished ones.

- [Google Sheets](/opt/hatch/connectors/google_sheets/CONNECTOR.md) for editing a live workbook without replacing it.

- [Google Slides](/opt/hatch/connectors/google_slides/CONNECTOR.md) for reading a deck or putting a finished deck into Google Slides.

- [Canva](/opt/hatch/connectors/canva/CONNECTOR.md) for designed layouts, brand templates and exports in the user's Canva account.

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

### When available

- These connectors depend on the user's channel or devices. `muse.connector_search` shows which ones this session has.

- [Studocu](/opt/hatch/connectors/studocu/CONNECTOR.md) for the user's study materials and study projects.

- [Gamma](/opt/hatch/connectors/gamma/CONNECTOR.md) for generating and exporting presentations and documents in Gamma.

## Websites

- [Microsoft 365](https://www.microsoft365.com/) for Word, Excel and PowerPoint files whose comments, tracked changes or macros must survive. Use `browser.browse` in the user's signed-in account, name the exact file and the change, and have the task report what it saved.

- [Overleaf](https://www.overleaf.com/) for an existing LaTeX project the user keeps there.

- [Adobe Acrobat online](https://www.adobe.com/acrobat/online.html) for a PDF operation the local tools cannot do, only when uploading the file to Adobe fits the user's request.

## Alternatives for better results

- A short memo, a checklist or a few annotated pages often answer the question better than a long report.

- Edit a cloud document in its own app when downloading and rebuilding it would lose comments, tracked changes or live formulas.

- A local file is a complete option when the user does not want to connect an account.


---

## Inlined file: `document/GUIDE.md`

```markdown
# Word documents

- A Word document (`.docx`, or a `.dotx` template) is generated with the preinstalled `python-docx` library from a generator script. Change the generator and regenerate the file, never the binary directly.

## Read what the task needs

- Read the [visual guide](/opt/muse/skills/documents/document/references/visual.md) for design and structure, and the shared [prose guide](/opt/muse/assets/artifacts/references/prose.md) for what the words say. A Word document is mostly text, so read both.

- Read the shared [Markdown guide](/opt/muse/assets/artifacts/references/markdown.md) for tables, lists and emphasis.

- Read the [editing guide](/opt/muse/skills/documents/document/references/editing.md) before you change an existing or uploaded file, work with tracked changes or comments, extract content or convert a legacy `.doc`.

- Read the shared [chart guide](/opt/muse/assets/artifacts/references/charts.md) when the document plots data, and the shared [map guide](/opt/muse/assets/artifacts/references/maps.md) when it shows a place or a map.

## Build real structure

- Set a non-empty `document.core_properties.title`. Give the file a visible title.

- Never fake structure:
  - Use real list numbering, never a typed bullet character.
  - Use real heading styles for anything a table of contents must find.
  - Draw a horizontal rule as a paragraph bottom border, never as a one-row table.
  - Start a new paragraph instead of putting a line break inside a run.

- Put tabular information in real tables with readable headers and stable alignment.

## Check every page

- Convert the document to PDF with headless LibreOffice (`soffice --headless --convert-to pdf --outdir project_dir/.src/validate/`), rasterize the pages into `project_dir/.src/validate/` with `pdftoppm -jpeg -r 100`, and read every page image before you return a link.

- Look for broken page breaks, headers, tables, images and characters that failed to render, using the [artifact verification guide](/opt/muse/assets/artifacts/references/verification.md). Reopen the saved file to confirm its structure.
```


---

## Inlined file: `document/references/editing.md`

```markdown
# Edit an existing Word document

- A `.docx` (and a `.dotx` template, handled the same way) is a ZIP archive of XML parts. Choose the route that preserves what the edit touches:
  - For a document generated here, edit its `.src/` generator and regenerate.
  - For simple content changes to an uploaded document, open it with `python-docx`, edit and save.
  - For tracked changes, comments or edits that must keep precise formatting, edit the raw XML. `python-docx` cannot express these.
  - To read or extract content, `muse.read` opens a `.docx` as paged Markdown. Use `python-docx` when you need structure the Markdown flattens.
  - Convert a legacy `.doc` first with `soffice --headless --convert-to docx file.doc`, then treat it as above.

## Unpack and repack safely

- Unpack the archive into `$WORK`. An uploaded document is not in `project_dir` yet, so copy it to `$DIR/$FILE` first:

```bash
FILE="<the deliverable's file name, as the output contract names it>"
DIR="$JARVIS_HOME/<project_dir from the build task, without its leading ~/>"
WORK="$DIR/.src/unpacked"
rm -rf "$WORK" && mkdir -p "$WORK" || exit 1
unzip -q "$DIR/$FILE" -d "$WORK" || exit 1
find "$WORK" -type l -delete   # an outside archive can contain symlinks
```

- Edit `$WORK/word/document.xml`, then run this block to repack `$WORK` into the deliverable. Re-running it keeps your edit.

```bash
FILE="<the deliverable's file name, as the output contract names it>"
DIR="$JARVIS_HOME/<project_dir from the build task, without its leading ~/>"
WORK="$DIR/.src/unpacked"
OUT="$DIR/.src/repacked-$FILE"
rm -f "$OUT" || exit 1
(cd "$WORK" && zip -qXr "$OUT" .) || exit 1
python3 -c 'import sys, zipfile, xml.dom.minidom; xml.dom.minidom.parseString(zipfile.ZipFile(sys.argv[1]).read("word/document.xml"))' "$OUT" || exit 1
mv "$OUT" "$DIR/$FILE"
```

- Word refuses parts under an extra folder, and `zip` appends to an existing archive, so a part you deleted would survive. `-X` drops extra file metadata.

- Never pretty-print or reindent the XML. Added whitespace nodes change `xml:space`-sensitive content and its rendering.

- When extracting with Python instead, reject symlink entries (`stat.S_ISLNK(info.external_attr >> 16)`) and any entry that resolves outside the destination.

## Find text split across runs

- Word splits visible text across many `<w:r>` runs, so a phrase you can read often is not one string in the XML and a plain find-and-replace misses it.

- Before a string edit, merge adjacent runs whose `<w:rPr>` serializes byte-for-byte the same, or that both lack one. That merge leaves rendering unchanged. `rsid*` attributes and `<w:proofErr>` elements are metadata and safe to remove.

- Never merge across two different `<w:ins>` or `<w:del>` wrappers. That rewrites the revision history and collapses separate changes into one.

## Make tracked changes

- Wrap each changed run in `<w:ins>` or `<w:del>` carrying `w:id`, `w:author` and `w:date`.

- Inside `<w:del>`, text goes in `<w:delText>`, never `<w:t>`, and field instructions go in `<w:delInstrText>`.

- A deleted paragraph mark (`<w:pPr><w:rPr><w:del .../></w:rPr></w:pPr>`) merges the paragraph into the next one. Deleting a whole paragraph needs both the deleted mark and a `<w:del>` around every run.

- Inside `w:rPr`, put `<w:del/>` before the other children. The schema enforces that order.

- To reject another author's insertion, nest your `<w:del>` inside their `<w:ins>`. To restore their deletion, add your own `<w:ins>` after their `<w:del>`. Never edit or unwrap their wrappers, because a rewritten wrapper reads as a brand-new change.

- An edit made outside any wrapper is invisible in the accepted view and recorded nowhere. After redlining, compare the XML with the original and confirm every text change sits inside a wrapper you authored.

- Headers, footers and footnotes are separate parts. Check each one you touched.

## Hand back an accepted copy

- For a clean copy with every change accepted, run headless LibreOffice with a StarBasic macro that dispatches `.uno:AcceptAllTrackedChanges`.

- Unpack the result and confirm no `w:ins` or `w:del` remains. LibreOffice can hang after saving, so judge a timeout by the output file, not the exit status.

- A fully deleted paragraph followed by an empty spacer paragraph can survive as an empty paragraph, which shows as a stray bullet when numbering is on. Judge paragraph deletions in the XML, not in the accepted view.

## Keep comments connected

- A comment spans six linked places: `word/comments.xml`, `word/commentsExtended.xml`, `word/commentsIds.xml`, `word/commentsExtensible.xml`, four `Relationship` entries in `word/_rels/document.xml.rels`, and four `Override` entries in `[Content_Types].xml`.

- The IDs chain together. A `w:comment` carries `w:id` and a paragraph `w14:paraId`. The extended part keys on that paragraph ID, the IDs part maps it to a `durableId`, and the extensible part keys on the durable ID.

- The parts alone show nothing. Anchor each comment with `<w:commentRangeStart w:id="N"/>`, `<w:commentRangeEnd w:id="N"/>` and a `<w:commentReference w:id="N"/>` run. Range markers are direct children of `<w:p>`, never inside a `<w:r>`.

- A reply's `w15:commentEx` sets `w15:paraIdParent` to the parent comment's paragraph ID, and its markers nest inside the parent's range.

- Keep `w14:paraId` below `0x80000000` and `durableId` below `0x7FFFFFFF`. `randint(0, 0x7FFFFFFE)` formatted as `%08X` satisfies both. `durableId` is decimal in `numbering.xml` and hexadecimal everywhere else.

- Declare the full Word namespace set and `mc:Ignorable` on each new part's root element before adding children, so later elements never hit an undeclared prefix.

## Check the delivered file

- Render the final document through headless LibreOffice, rasterize it with `pdftoppm` and read every page image for missing content, broken layout and wrong revisions. The [artifact verification guide](/opt/muse/assets/artifacts/references/verification.md) lists what to check.
```


---

## Inlined file: `document/references/visual.md`

```markdown
---
description: Visual rules for Word documents. Title, hierarchy, spacing, restrained color, and readable tables; user-provided visual direction is authoritative.
---

# Word document visual guidance

- Follow the visual direction in `verbatim_request` and the parent conversation. It overrides every default below.

- Make each visual choice because it fits this document, not because it is the easiest template. Watch for the generic defaults: one accent color everywhere, a single font doing all the work, no difference between title and body, and emoji used as icons.

- This file covers how the document looks. The shared [prose guide](/opt/muse/assets/artifacts/references/prose.md) covers what it says.

- Do not apply a saved PDF theme unless the user asked for that styling.

- Use a visible title, a clear heading hierarchy, consistent spacing and restrained color. Give tables readable headers and stable alignment.

- Use decorative imagery only when it supports the content. Generate charts, plots and other factual graphics deterministically from their source data.
```


---

## Inlined file: `markdown/GUIDE.md`

```markdown
# Markdown documents

- A Markdown deliverable is plain text written directly with the file tools. There is no compile step: the `.md` file at the root of the project directory is the deliverable.

- Read the shared [Markdown guide](/opt/muse/assets/artifacts/references/markdown.md) for headings, lists, tables and links, and the shared [prose guide](/opt/muse/assets/artifacts/references/prose.md) for what the words say.

## Write for the reader

- Identify the document's purpose, its audience and the decision or understanding it should support. Outline the argument or sequence before expanding it.

- Lead with the main point, use concrete language and choose headings that describe the content. Support factual claims with sources and keep findings apart from recommendations.

- Let the structure follow the content: real headings, real list syntax, and tables only where rows and columns genuinely align.

- The file ships as the user's own text. Leave out build scaffolding, HTML the user did not ask for, and trailing commentary that is not part of the document.

## Read it back

- Read the finished file in full before returning the link. Check that the structure renders as intended, links and code examples work, and no placeholder or scratch content remains.

- Remove repeated conclusions, filler and headings that add no information. Keep the user's requested terms and scope.
```


---

## Inlined file: `pdf/GUIDE.md`

```markdown
# PDFs

- A PDF is authored as HTML with print CSS and rendered through the shared capture engine. The kept source under `.src/` is the editable truth for every revision. Regenerate the PDF from it after each change, never patch the PDF itself.

## Read what the task needs

- Read the [PDF workflow](/opt/muse/skills/documents/pdf/references/workflow.md) for every build or edit. It covers authoring, rendering, the render gates and the validation loop.

- Read the [visual guide](/opt/muse/skills/documents/pdf/references/visual.md) for design and layout, and the shared [prose guide](/opt/muse/assets/artifacts/references/prose.md) for what the words say.

- Read the shared [chart guide](/opt/muse/assets/artifacts/references/charts.md) when the document plots data, and the shared [map guide](/opt/muse/assets/artifacts/references/maps.md) when it shows a place or a map.

- Read [working with existing PDFs](/opt/muse/skills/documents/pdf/references/existing-pdfs.md) to read, merge, split or extract from a PDF the user supplied, or to fill a PDF form.

- For a form fill, overlay stamp, crop, or decrypt, install `pypdf`: `pip install --break-system-packages pypdf`.

## Use the bundled scripts

- `/opt/muse/assets/artifacts/scripts/render_audit.mjs` renders the HTML source to a PDF and page images and runs the render gates. The workflow names its flags.

- `/opt/muse/assets/artifacts/scripts/validate_pdf.sh` checks integrity, page metadata and data-URI embedding, then rasterizes every page. Run it until it passes.

## Verify before delivery

- Run both gates, then read every validation page image as the workflow describes before returning a link.

- Preserve the requested page size, reading order and structure. If extraction misses content from a source, inspect the source rather than inventing what belongs there.
```


---

## Inlined file: `pdf/references/existing-pdfs.md`

```markdown
# Working with existing PDFs

- This guide covers PDFs the user already has, such as uploads under `~/workspace/your_files/` or attachments. A new PDF is still authored as HTML and rendered through the [PDF workflow](workflow.md).

- Poppler is installed.

## Pick the tool for the task

- Read text with `muse.read`, which opens a PDF as paged Markdown. Use `pdftotext -bbox-layout` only when you need per-word coordinates as XML.

- Look at pages with `pdftoppm -png -r 150 file.pdf page`, then read the images. `-f N -l M` bounds the page range and `-r 300` suits fine print.

- List embedded images with `pdfimages -list file.pdf` and extract them with `pdfimages -all file.pdf out/img`.

- Merge documents with `pdfunite a.pdf b.pdf out.pdf`.

- Split into pages or extract a range with `pdfseparate -f 2 -l 5 file.pdf page-%d.pdf`, then `pdfunite` the pages you keep.

- Fill a form, stamp an overlay, crop or decrypt with a known password through `pypdf`.

- Extracted text never proves layout. For anything visual, such as alignment, what sits next to what or whether a value landed in its box, read rendered page images.

## Inspect a form before filling it

- First find out whether the PDF has real fillable (AcroForm) fields. Inspect both representations: the canonical `/AcroForm/Fields` tree and each page's `/Widget` annotations, following `/Parent` and `/Kids`.

- A widget can paint a value from its appearance stream while the canonical field is missing or stale, so a clean render alone never proves a fill.

```python
from pypdf import PdfReader
reader = PdfReader("form.pdf")
fields = reader.get_fields()  # canonical /AcroForm/Fields tree
widgets = [
    annot
    for page in reader.pages
    for annot in (page.get("/Annots") or [])
    if annot.get_object().get("/Subtype") == "/Widget"
]
```

## Fill fillable fields

- Keep the result interactive by default. Flatten only when the user explicitly asks for a completed static form, and never flatten a signed PDF without an explicit decision. Preserve the source PDF, and keep the unflattened copy when the user may revise the form.

- Inspect each field's type and states before writing:
  - A text field takes a string.
  - A checkbox takes its own checked export value. Read the field's states: `/Off` is unchecked and the other state, often `/Yes` or `/On`, checks it.
  - A radio group takes one of its options' export values.

- Call `reattach_fields()` only when an expected field is missing from `get_fields()` and inspection confirms a genuinely orphaned widget. Its orphan test is "a widget carrying `/FT` that is not in the top-level `/Fields` array", and it does not follow `/Kids`. On a well-formed form it therefore appends properly parented kid widgets, such as every radio kid, to the root `/Fields`, and value checks alone will not catch the broken tree.

- If a widget and a canonical field share a name but are distinct objects with no `/Parent` relationship, reattach neither. Report the ambiguity or deliver a flattened static result instead.

- Two `pypdf` limitations affect flattening. Radio-group kids share one flattened appearance name (`/Fm_<field>`), so a flattened group paints every option with the first kid's look and silently loses the selection. The pre-paint walk also crashes on a `/Btn` widget with no `/AP`, which is legal when the form shipped `NeedAppearances`.

- Flatten only forms with no radio groups whose buttons all carry `/AP`. Otherwise deliver the interactive fill and say why.

```python
from pypdf import PdfReader, PdfWriter
from pypdf.generic import NameObject

writer = PdfWriter()
writer.clone_document_from_reader(PdfReader(input_pdf))
fields = writer.get_fields() or {}
missing = set(expected_values) - set(fields)
if missing:
    raise ValueError(f"fields missing; inspect the field tree before repair: {sorted(missing)}")

values = dict(expected_values)
if flatten:
    # Paint every existing value before removing the widgets below.
    values = {
        name: field.get("/V", "/Off" if field.get("/FT") == "/Btn" else "")
        for name, field in fields.items()
    } | expected_values

# auto_regenerate=None leaves the input's NeedAppearances flag alone;
# True/False both overwrite it, and clearing it can stop untouched
# prefilled values from rendering in appearance-strict viewers.
writer.update_page_form_field_values(
    None, values, auto_regenerate=None, flatten=flatten
)
if flatten:
    # flatten=True paints appearances but leaves the widgets in place.
    writer.remove_annotations(subtypes="/Widget")
    writer.root_object.pop(NameObject("/AcroForm"), None)
with open(output_pdf, "wb") as stream:
    writer.write(stream)
```

## Verify the saved output

- Check the reopened output file, not the writer.

- For an interactive result, confirm that:
  - every expected field is in `get_fields()` with the expected `/V`
  - every page widget's effective value, its own `/V` or its `/Parent`'s, agrees
  - each updated widget has a non-empty `/AP` `/N` appearance
  - no root `/Fields` entry carries `/Parent`, which would mean a kid widget was promoted to the root

- Then rasterize and read every page for stale or clipped appearances. Neither `/NeedAppearances` nor a clean page image proves the field data changed. The reopened field tree does.

- For a flattened result, confirm that no `/Widget` annotations and no `/AcroForm` field tree remain, and that every value, radio selections above all, shows on the rendered pages.

## Fill a form without fields

- Place a text overlay on the existing page:
  - Locate each blank. `pdftotext -bbox-layout` gives every label's exact coordinates in PDF points with the origin at the top left. The entry area starts where the label ends and runs to the next label or rule.
  - For a scanned PDF with no text layer, rasterize at high resolution and read the images, cropping tight regions (`gm convert page.png -crop WxH+X+Y out.png`) to pin down positions. Convert pixels back to points by the ratio of page size to image size.
  - Build a transparent overlay: one HTML page per filled page, sized exactly to the PDF page, with each value absolutely positioned. Render it through the normal PDF pipeline.
  - Stamp it with `pypdf` by calling `page.merge_page(overlay_page)` for each page, then write the file.
  - Rasterize the output and read every page. Text on the wrong line or over a label means the coordinates need fixing, not the approach.

- Do not guess unknown answers onto a form. Fill what the request supplies and leave the rest blank.

## Handle encrypted or damaged files

- `PdfReader.is_encrypted` and `reader.decrypt(password)` handle a file whose password the user supplied. Never try to bypass a password the user does not have.

- If Poppler tools reject a file as damaged, say so and ask for a re-export rather than repairing the binary by hand.

## Check the result

- Rasterize every produced or modified PDF with `pdftoppm` and read each page image before returning a link, following the [artifact verification guide](/opt/muse/assets/artifacts/references/verification.md).
```


---

## Inlined file: `pdf/references/theme.md`

```markdown
---
description: The theme JSON design system stored under ~/workspace/themes/, its schema, and how to generate or apply a theme.
---

# Theme schema and generation

- A theme is a small JSON design system stored under `~/workspace/themes/`. The builder decides which theme a document uses through the [PDF visual guide](/opt/muse/skills/documents/pdf/references/visual.md). Read this file to generate or apply a theme.

## Theme file schema

- Each theme has two blocks: `ui` for document styling and `visual` for image-generation guidance. For example:

```json
{
  "name": "Paper & Ink", "mode": "light",
  "ui": {
    "colors": { "bg": "#FAF9F6", "surface": "#F5F0EB", "text": "#1A1A1A", "accent": "#3D3229", "textMuted": "#8B7355", "danger": "#9B2C2C", "success": "#16A34A", "warning": "#D97706" },
    "font": "Georgia, 'Times New Roman', serif", "fontSans": "system-ui, sans-serif",
    "radius": { "card": "6px", "button": "4px" },
    "shadows": { "md": "0 1px 3px rgba(61,50,41,.08)" },
    "notes": "Editorial, bookish. Uppercase headers, thin dividers, generous whitespace."
  },
  "visual": {
    "style": "1970s vintage film photography", "mood": "warm, nostalgic",
    "lighting": "golden hour", "palette": "warm golds, sun-bleached pastels",
    "texture": "35mm film grain", "references": "Slim Aarons",
    "orientation": "landscape", "filter": "contrast(1.05) saturate(0.85) sepia(0.1)"
  }
}
```

### The ui block

- The `ui` block holds these fields:
  - `colors` is the full palette: background, surface, borders, text, accent, muted text and the semantic colors danger, success and warning.
  - `font`, `fontSans` and `fontMono` are the typography stacks for body, interface and code.
  - `fontWeight` maps weights for headings, body and labels.
  - `radius` holds border-radius tokens per element type.
  - `shadows` holds box-shadow tokens, or "none" for a flat theme.
  - `notes` describes the theme's personality and any special component patterns.

- Keep at least 4.5:1 contrast between text and background.

### The visual block

- The `visual` block guides generated imagery:
  - `style` sets the art direction, such as "3D Pixar render", "watercolor" or "vintage film".
  - `mood` sets the emotional tone, such as "cozy and warm" or "dark and mysterious".
  - `lighting` sets the light, such as "golden hour" or "dramatic chiaroscuro".
  - `palette` guides image color, such as "jewel tones" or "neon on black".
  - `texture` sets the surface quality, such as "clean digital" or "film grain".
  - `references` names style references, such as "Wes Anderson" or "Studio Ghibli".
  - `orientation` sets the default image orientation: "landscape", "square" or "vertical".
  - `filter` is a CSS filter applied to `<img>` tags, such as "contrast(1.05) sepia(0.1)", or "none".

## Generate a theme

- Infer the `ui` block from the requested vibe: colors, fonts and shapes, light or dark mode, and at least 4.5:1 contrast.

- Infer the `visual` block: art style, mood, references and a CSS filter.

- Write the generated theme to `project_dir/.src/theme.json`.

- When the user asked to keep the theme, also save it to `~/workspace/themes/<kebab-case-name>.json`, where later documents find it.

- Capture the feel, meaning color temperature, density and typographic personality, not an exact copy of a layout.

## Apply a theme

- Fonts must render offline, so map every theme font to an installed local family verified with `fc-list` before using it in CSS. Do not rely on Google Fonts imports or Microsoft fonts. The [PDF workflow](/opt/muse/skills/documents/pdf/references/workflow.md) lists reliable local families.

- Build hero and illustrative image prompts for `media.generate_image` from the `visual` block (style, mood, lighting, palette and references), pass `artifact_media_dir` as `output_dir`, and apply the theme's `filter` to the embedded images.
```


---

## Inlined file: `pdf/references/visual.md`

```markdown
---
description: Resolving user-provided visual direction into the style plan for PDF artifacts.
---

# PDF visual guidance

- Follow the visual direction in `verbatim_request` and the parent conversation. It overrides every default below.

- Make each visual choice because it fits this document, not because it is the easiest template. Watch for the generic defaults: one accent color everywhere, a single font doing all the work, no difference between title and body, and emoji used as icons.

## Resolve the theme

- Resolve the document theme before authoring. Read `~/workspace/themes/` and its optional `_default.json`, whose `default` field names the preferred theme file without `.json`.

- If the request supplies a complete theme, use it. If it carries visual direction, match a saved theme or derive a fitting system from that direction. With no direction, use the saved default when one exists, otherwise choose a distinctive system that fits the document.

- The resolved theme's `ui` block controls typography, color, spacing, shape and hierarchy. Its `visual` block controls generated or hero imagery. The [theme guide](/opt/muse/skills/documents/pdf/references/theme.md) describes both blocks.

- Map every requested font to an installed local family verified with `fc-list`. PDF rendering must not depend on Google Fonts or Microsoft fonts.

- The presentation StylePlan system is for decks only and does not apply to a PDF.

## Keep one design system

- Use the same fonts, the same spacing scale and the same treatment for the same kind of element on every page. A reader flicking through should not be able to tell where you stopped and started.

- Use readable contrast, deliberate whitespace and a restrained hierarchy instead of generic cards or decorative filler. Whitespace is part of the system, so under fit pressure keep the gaps and fix overflow as the workflow says.

## Design for the document type

- Follow the conventions readers expect from the document's type rather than a generic report template. A form, an invoice, a CV, a manual, an academic paper, a brochure and an image gallery each have their own.

- Settle the page background the same way. Invoices, forms and academic papers normally sit on plain white, so take that as the default and change it only with a reason.

- Add decorative color only where the genre carries it. Invoices, forms, data tables and academic papers normally have no colored top band or side stripe, because their structure comes from typography and alignment, with thin neutral rules where needed.

- Reserve accent bands and stripes for genres where branding is the point.

- Use a standard page size in portrait with print-safe margins unless the user asks otherwise. Keep anything that matters out of the outer margin.

- Use headings and bullets on dense pages, styled so the same level always looks the same. Leave them out where a page carries little information.

## Give every element a reason

- A chart or diagram earns its place by carrying information the text cannot.

- Photos follow the image guidance in your build contract. Documents about everyday life, such as travel, food or lifestyle, read as unfinished without real photos of the places and things they name. Dense data and utility documents read better without images.

- Treat an empty-feeling area as a layout problem to solve, not a cue to add a card, a chip or a stock illustration.

- Use full-bleed imagery only for an intentional cover. Practical reports, guides, manuals and data-heavy documents use normal in-page images that do not compete with the content.

- Read the [PDF workflow](workflow.md) for HTML authoring, pagination, rendering and visual validation.

- When a delivered PDF has a reported visual problem, re-render the affected pages to PNG and read them before changing the source. Do not guess at a layout or styling defect without visual evidence.
```


---

## Inlined file: `pdf/references/workflow.md`

```markdown
---
description: HTML-first PDF generation. Build the HTML source, render it with render_audit.mjs, and validate the output pages.
---

# PDF workflow

- PDF generation is HTML-first. Build a self-contained HTML source, render it to PDF with `render_audit.mjs`, a Playwright-driven render that also audits fonts and overflow, then validate before returning the link.

- The validation tools `pdfinfo`, `pdftoppm`, `pdftotext` and `fc-list` are preinstalled. The runtime note at the end of this file explains what `render_audit.mjs` depends on.

## Prepare sources and assets

- Write build sources under `project_dir/.src/`, and the final PDF at the `project_dir` root, named as the output contract requires.

- Embed every image asset as a `data:` URI, including CSS `background-image` URLs. Do not reference images over `http://`, `https://` or `file://`.

- Keep photos sharp at print resolution. The render gate fails an image with fewer pixels than its rendered width and flags one below twice its rendered width. Source large originals, especially for a cover or page-width hero, then compress what you embed (JPEG for photos) so the `data:` URI stays small.

- Use one accurate image per concept. Omit an image rather than reuse a mismatched one.

- Never disable TLS certificate verification to make a fetch succeed.

- Read the shared [chart guide](/opt/muse/assets/artifacts/references/charts.md) before plotting data. Read the shared [map guide](/opt/muse/assets/artifacts/references/maps.md) before showing real places or geographic data, and use `media.generate_image` only for decorative or fictional map art.

- Check completeness before rendering. If a table or schedule names N items, the body has N matching detail sections.

- Avoid emoji in PDF HTML, because many PDF font stacks render them as boxes.

- Use ASCII hyphens instead of uncommon dash code points such as U+2011, the non-breaking hyphen. The installed faces lack those glyphs and render boxes. En dashes in ranges render in Noto and Liberation, but confirm any unusual glyph in the page images rather than assuming it.

- Use locally installed fonts and verify a family with `fc-list` before naming it. `Noto Serif`, `Noto Sans`, `Liberation Serif` and `Liberation Sans` are reliable.

- `DejaVu` is not installed, so naming it silently renders Chromium's default face. Do not rely on Google Fonts imports or Microsoft fonts such as Arial, Calibri, Georgia or Times New Roman.

## Revise a PDF built here

- When the brief names an existing slug, the PDF is a render output, not the source. Recover `project_dir/.src/index.html`, make the change there and re-render through the same flow. A PDF the user supplied has no `.src/` and is a different job, covered in [working with existing PDFs](existing-pdfs.md).

- Read the existing HTML first and carry every section through the re-render unless the brief asks to drop it.

- Cutting is a normal edit. When the brief asks to shorten, trim an appendix or hit a page count, remove whole sections deliberately and carry the rest through unchanged. Content that disappears because the document was rewritten from memory is unrequested loss, not an edit.

- Never write a replacement document from scratch and never write a second PDF beside the original.

- If `ls -a` shows no `.src/` for that slug, say so and ask for direction. Rebuilding from the rendered PDF silently drops whatever the source held.

## Set up the HTML

- Create `project_dir/.src/media/` and write `project_dir/.src/index.html`.

- Include the DOCTYPE, `lang`, charset, viewport, a descriptive `<title>` and a single print-focused `<style>` block.

- Apply the user's styling direction from the verbatim request or the parent conversation. Map each requested font to an installed local family before using it in CSS.

- Start from this baseline print CSS and adapt only what you need:

```css
@page { size: A4; margin: 0; }
* { box-sizing: border-box; print-color-adjust: exact; -webkit-print-color-adjust: exact; }
body { margin: 0; font-family: 'Liberation Sans', 'Noto Sans', sans-serif; }
.page { min-height: 297mm; padding: 2cm; }  /* Letter: min-height: 11in */
.card, section, figure, table { break-inside: avoid; page-break-inside: avoid; }
img { display: block; width: 100%; max-width: 100%; height: auto; max-height: 8cm; object-fit: contain; }
.card, section { display: flow-root; }
```

- Keep `object-fit: contain` for charts, maps, diagrams and screenshots. With a `max-height`, `cover` crops the image to fill its box and silently cuts off axes, labels, legends and outer data points.

- The render report and `validate_pdf.sh` still pass on a cropped image, because it does not overflow its box. Use `cover` only on a decorative photo you mean to crop.

- Avoid full-bleed covers. Bleeding a photo to the page edge stretches small sources, crops content and leaves unintended margins. Default to an in-page hero, and go full-bleed only when the design calls for it and the source's pixels cover the page box.

## Render and audit

```sh
FILE="<the PDF's file name, as the output contract names it>"
# Your build task names `project_dir`. Use it. A goal's document is built under
# that goal's `files/` directory, so a hardcoded `your_files` path writes the
# PDF where nothing reads it.
# Write the leading `~/` of `project_dir` as `$JARVIS_HOME/`: the shell leaves
# a tilde literal inside quotes, so `"~/workspace/..."` builds into a directory
# literally named `~`.
DIR="$JARVIS_HOME/<project_dir from the build task, without its leading ~/>"
bun run "/opt/muse/assets/artifacts/scripts/render_audit.mjs" \
  --html "$DIR/.src/index.html" \
  --pdf "$DIR/$FILE" \
  --page-selector ".page" \
  --fonts "Liberation Sans:400,Liberation Sans:700" \
  --require-geometry --require-text-floor --require-image-resolution --hermetic --gate \
  --report-out "$DIR/.src/render_report.json"
```

- `render_audit.mjs` loads the HTML in Chromium and honors the CSS `@page { size: ... }` rule (`preferCSSPageSize`) instead of Chromium's default page size. It writes the PDF and prints one JSON report to stdout. `--report-out` writes the same report to `.src/render_report.json`, so the verdict survives a backgrounded command.

- Pass `--fonts "Family:weight,..."` for every face the design relies on. Pass a `--page-selector` that matches your page wrapper for the overflow checks. The default is `.slide-container, .page, section.slide`.

- Diagnostics go to stderr. The process exits non-zero on a hard failure such as missing Chromium, an unresolvable Playwright or a failed page load.

- The JSON report has this shape:

```json
{ "ok": true, "pdf": "<abs>", "pages": 0, "pngs": [],
  "fonts": { "missing": [], "unused": [], "used": ["..."], "expected": ["..."] },
  "overflow": [ {"index": 0, "overflowY_px": 42, "overflowX_px": 0} ] }
```

## Gate on the report

- Treat the render as failed and re-edit `.src/index.html` when any of these holds:
  - `ok` is false.
  - `fonts.missing` is non-empty. That face did not resolve, and `fonts.used` names what Chromium actually rasterized. Fix the family spelling or choose an installed local face.
  - `overflow` is non-empty. Content spills past a page box, so fix the layout of the element at that `index`. This per-element check is more reliable than reading the page images.

- Fix overflow by letting content flow onto another page, never by crushing the design or cutting content the brief didn't ask to cut.

- Keep body text at 10pt or larger and nothing anywhere below 8pt. Keep at least 12mm between content and the paper edge through the page wrapper's padding, as in the baseline CSS, rather than `@page` margins. Leave visible gaps of 3mm or more between blocks.

- `--require-text-floor` enforces the type sizes, so text below 8pt fails the gate.

- A body that sits mostly below 10pt raises only an advisory, so a passing gate does not clear you. Treat that advisory as your signal to restore the size, and keep the small size only when the brief asked for a compact document.

- When the brief fixes the page count, the content budget gives way. Drop the weakest items or tighten wording until the pages fit at full size.

- `--require-geometry --gate` adds `geometry`. It reads the page count and paper size back from the written PDF and reconciles them with the page wrappers measured in the DOM under print media. The PDF cannot tell which wrapper became which sheet, so detecting a split page takes both.

- Fix every entry in `failures`, which covers a page element taller than the paper and an authored page count that differs from the produced one. The page wrapper must fit the paper it declares (`min-height: 297mm` for A4, `11in` for Letter) with `box-sizing: border-box`, so padding sits inside that height.

- `advisories` never gate. They cover geometry that could not be measured, markup that reached the page as visible text and a body mostly below the 10pt target. Leave the markup advisory alone in a document that quotes code or markup on purpose, and resolve the body advisory as described above.

## Validate after every render

- This loop is mandatory. When a check fails, edit `.src/index.html`, re-run the render and audit, and validate again.

- Stop after three iterations, then report the specific failure and ask for direction. Never return the artifact link until validation passes.

```sh
PDF="$DIR/$FILE"
HTML="$DIR/.src/index.html"
OUT="$DIR/.src/validate"
"/opt/muse/assets/artifacts/scripts/validate_pdf.sh" "$PDF" "$HTML" "$OUT"
```

- `validate_pdf.sh` checks PDF integrity, page metadata and the data-URI embedding of `<img>` and CSS `url(...)` assets through an HTML parser. It then rasterizes every page to `page-*.png` in `.src/validate/` with `pdftoppm`. Those images come from the actual PDF bytes, so they are the visual review source.

## Read every page

- After the render report and `validate_pdf.sh` both pass, read every PNG in `project_dir/.src/validate/` with `muse.read` before responding. Check that:
  - images render and match the content beside them
  - text is legible, not clipped, and has readable margins
  - spacing stays consistent across page breaks and sections keep visible breathing room
  - sections, tables and figures do not split awkwardly across pages
  - headers, footers and page numbers appear where this kind of document expects them
  - fonts look right and no character falls back to a missing-glyph box
  - there are no accidental blank pages or large gaps, and covers bleed only when intended
  - citations and references read as human text with no tool tokens or placeholder strings

- Reject any page showing a blank or white image box, text overlapping another element or text running off the page. Fix the source and re-render. A missing image is a failed build, and the render report will not always catch it, because an empty box does not overflow its container.

- The page images carry the prose too, so run the read-back from the shared [prose guide](/opt/muse/assets/artifacts/references/prose.md) in the same pass. A page that renders perfectly but reads badly fails validation. Prose fixes go back into `.src/index.html` and through the same loop as a layout fix.

- Common fixes:
  - Remove trailing page breaks that leave a blank final page.
  - Raise an image's `max-height`, or drop it, when a chart or map renders too small to read.
  - Use `display: flow-root` or a wrapper to stop margins collapsing.
  - Move cover images to CSS backgrounds.
  - Replace missing fonts with installed local families.
  - When content is missing from the edges of an image rather than the image splitting, `object-fit: cover` is cropping it, not `max-height`.

## Check content for the document type

- Apply only the checks that match the artifact:
  - Reports and whitepapers include an executive summary, page numbers, readable charts and tables with headers.
  - Data exports state the data source, extraction time, query or filter context and record counts. Spot-check source values against the PDF.
  - Invoices and receipts carry the required invoice fields, two-decimal currency formatting and correct subtotal, tax and total arithmetic.
  - Travel guides give complete addresses, hours, cost, nearest transit and phone numbers as selectable text.
  - Resumes keep text selectable and in logical reading order. An ATS-focused resume uses a single column.
  - Manuals include a version or date, a table of contents, figure captions and code blocks that preserve indentation.

## Runtime dependency of the renderer

- `render_audit.mjs` imports the Playwright bundled with the web artifact runtime at `/opt/muse/assets/spaces/ts-runtime/dist/node_modules/playwright`. It launches the Chromium provisioned in the Muse image at `/opt/meta-chromium/chrome` when that path exists.

- Without that Chromium it may use a Playwright-cached Chromium that is already present, but it never installs one at runtime. When resolution fails it exits non-zero with a JSON `{ok:false,error}` naming the missing piece.
```


---

## Inlined file: `presentation/GUIDE.md`

```markdown
# Presentations

- A deck is authored as one standalone HTML file per slide plus a shared `deck.css` and a `deck.json` manifest. It is assembled and gated deterministically, then exported, as PPTX by default.

- The per-slide sources under `.src/slides/` are the editable truth for every revision. Slide IDs never renumber.

## Follow these rules on every slide

- Use sentence case everywhere, stat labels included. Never use `text-transform: uppercase` or `letter-spacing` on any text.

- Leave out slide furniture. Pills, subtitles, summary lines, eyebrows, kickers, badges, chips, tags and captions do not belong anywhere on a slide.

- Make the cover the deck title over its hero image and nothing else.

## Read what the task needs

- For a new deck, read the [build workflow](/opt/muse/skills/documents/presentation/references/workflow.md) and the references it names. For a change to an existing deck, read the [editing guide](/opt/muse/skills/documents/presentation/references/editing.md) and the references it names.

- Read [visual planning](/opt/muse/skills/documents/presentation/references/visual.md) to resolve the StylePlan.

- Read the shared [chart guide](/opt/muse/assets/artifacts/references/charts.md) for slides that plot data, and the shared [map guide](/opt/muse/assets/artifacts/references/maps.md) for slides that show a place or a map.

## Use the bundled scripts

- `/opt/hatch/bin/hatch-slide-style` compiles the StylePlan. Never build a deck on a substitute plan you invented.

- `/opt/muse/assets/artifacts/scripts/embed_deck_fonts.mjs` subsets the theme's webfonts and embeds them into `deck.css`. A font that will not download produces a warning, never a blocked deck.

- `/opt/muse/assets/artifacts/scripts/assemble_deck.mjs` validates the slide files against the manifest, enforces CSS scoping and writes the combined document. A non-zero exit means the deck cannot ship.

- `/opt/muse/assets/artifacts/scripts/render_audit.mjs` renders the slides and runs the deck gates. The workflow names its flags.

- `/opt/muse/assets/artifacts/scripts/build_pptx.py` exports the validated slide images as the PPTX and carries each slide's title into its speaker notes as accessibility text. The rebuild path after edits in the app keeps those notes.

- For `/opt/muse/assets/artifacts/scripts/build_pptx.py`, install `python-pptx`: `python3 -m pip install --break-system-packages python-pptx`. The system requires that flag, and `-m pip` targets the interpreter the script runs under.

## Verify before delivery

- Run the gates, then read every slide image fresh before returning a link. The [artifact verification guide](/opt/muse/assets/artifacts/references/verification.md) lists what to look for.
```


---

## Inlined file: `presentation/references/authoring.md`

```markdown
---
description: Write clear, readable slides using the deck's shared theme and layouts.
---

# Author the slides

- Write one self-contained `section.slide` per file, with images embedded as `data:` URIs. Read [the design system](design-system.md) for the CSS variables, canvas and layout scaffolds, and [image direction](image-directive.md) for visuals.

- The StylePlan you were handed already picked the archetype, theme, palette, fonts, a layout for each slide and the deck's lockup pair. Apply it and never re-pick colors or fonts.

## Give each slide one message

- Decide what the slide says before how it looks. Content drives the layout.

- Put the slide's one message in the heading as a claim, not a topic: "Proposal stage is driving growth", not "Pipeline overview". Let the largest element on the slide prove it. If you cannot name the takeaway, the slide is not ready.

- Keep titles short and free of metrics. Text carries the interpretation and visuals carry the evidence.

- Give each fact one home. A chart that plots the values does not also need them as stat cards, bar labels and a legend.

- Highlight at most three metrics, chosen to build toward the takeaway.

- Let the slide breathe. A content slide holds about five bullets of one or two lines each, or three to four cards. Treat those as ceilings, not targets, and cut or split across slides when there is more.

- Use only real, verifiable data from the source material. Never invent figures, dates, citations or source names. Cite a real source at most once, as a small muted note, and never cite a chart you generated.

## Keep slides restrained

- The format guide bans slide furniture. Do not write CSS for it either: an unused `.kicker` rule, or one that only hides the class, is dead code in every deck.

- Make every element serve the point without repeating information, in an order that reads linearly.

- The cover carries only the title over its hero image: no subtitle, tagline, date or source line, icons, cards or stat boxes. Save details for the content slides.

- A required source note on a content slide is information, not a decorative label.

## Lay out the canvas

- Aim for unified, full-canvas layouts and vary the structure from slide to slide, except the cover and closing. Use typography and spacing to guide attention.

- Build multi-element layouts with CSS Grid and give every cell an explicit `grid-column` and `grid-row`, so nothing overlaps and nothing depends on auto-placement. Never use `position: absolute` for main containers, and keep containers aligned.

- Keep at least 16 pixels between content blocks and at least 48 pixels between any content and every slide edge. No element's bounding box may intersect another's, and text never sits over a busy part of a photo.

- Fill the canvas by centering the content as a group, with `align-content: center` on a grid or `justify-content: center` on a flex column, so spare space becomes balanced top and bottom margins. Do not inflate cards to fill height or leave all the slack in one band at the bottom.

- When a layout is much shorter than 720 pixels, enlarge the image, step up the type scale or use fewer columns.

- Keep prose to at most two side-by-side columns of about 460 pixels each, so lines hold 8 to 14 words. If content seems to need three, drop to two, stack full-width rows under the heading or cut. Only short stat lockups, a number with a label of about three words, belong in three columns.

- Lay a numbered, ranked or sequential list out as a left-aligned vertical list: one item per row, the number or label on the left, the heading left-aligned above. Never lay a ranked sequence out as a centered block or a two-by-two grid.

- Reserve centered alignment for a single statement slide or the closing slide. Never center a multi-item list or a content slide's title.

- Treat the slide's assigned layout as the default and let the content decide. A light slide takes a simpler layout instead of manufactured cards in a denser grid.

- The closing slide is centered text on one uniform background, a single color or one full-bleed image over the whole canvas. Never use a partial-height band that leaves a two-tone strip.

- When a slide combines text and an image, use one of the deck's two assigned lockups from `StylePlan.lockups` and fill its image cell edge to edge. Never invent a new text-and-image arrangement.

- Pair a chart or image with its text side by side, never stacked vertically.

- Side-by-side panels must not overlap, so their widths sum to 100% or less.

## Set type and color

- Use these content sizes:
  - Heading in `var(--slide-font-display)`, 48 to 64 pixels, bold, `var(--slide-fg)`.
  - Body in `var(--slide-font-body)`, 16 to 18 pixels, line height 1.4 to 1.5.
  - Stat number in `var(--slide-font-display)`, 48 to 72 pixels, bold, `var(--slide-primary)`.
  - Stat label in `var(--slide-font-body)`, 11 to 13 pixels, sentence case.

- Put a stat number above its label, left-aligned, with at least 24 pixels between adjacent lockups.

- Never shrink text to fit. Body, bullet and card text never drop below 14 pixels, and only short stat labels sit at 11 to 13 pixels. When content does not fit, cut it or split it across slides rather than shrinking text or tightening spacing.

- Never give two adjacent elements the same font size. Each level must look distinct.

- Use the CSS variables for every color and font, never a hardcoded hex or font-family name:
  - `var(--slide-bg)` for backgrounds and `var(--slide-fg)` for primary text.
  - `var(--slide-primary)` for emphasis such as titles, key data, borders and icons, used sparingly.
  - `var(--slide-accent)` for supporting elements.
  - `var(--slide-font-display)` for headings and `var(--slide-font-body)` for body text.

- Make semi-transparent overlays with `color-mix`, for example `color-mix(in srgb, var(--slide-primary) 20%, transparent)`. Keep to two or three palette colors per slide. The `:root` block from the StylePlan defines every theme variable, so never redefine them.

- In a slide file, a `#` color or an `rgb(` is a bug, with two exceptions. A slide's own `--hero-scrim-color`, sampled from its image, is one. A cover title over a photo, which keeps `#fff` or a fixed dark value against the scrim, is the other.

- Everywhere else, a color is `var(--slide-*)`, or `color-mix(in srgb, var(--slide-*) N%, transparent)` for a tint:
  - A darker or lighter shade of a token is `color-mix(in srgb, var(--slide-fg) 90%, black)`, or the same with `white`.
  - A wash over an image is a `color-mix` of `var(--slide-bg)` inside the gradient, not an `rgba()` of its channels.
  - An inverse card needs no new color: `background: var(--slide-fg)` with `color: var(--slide-bg)`.

- The rule covers `style=` attributes, a slide's own `<style>` block, gradient stops, shadows and SVG `fill`, and it covers badges, borders, status chips and any set colored by level or risk. A raw value looks right today and then stays unchanged while everything around it changes theme.

- In `deck.css`, a `#` belongs only in the one `:root` block, the `html, body` backdrop and the `var(--hero-scrim-color, #1a1a2e)` fallback.

```html
<!-- wrong: every one of these survives a theme change unchanged -->
<strong style="color:#008694">                                        <!-- copied token -->
<div style="border:1px solid rgba(0,134,148,0.12)">                    <!-- token as rgba channels -->
<div style="background:#FAF7F2">                                       <!-- the paper colour, written out -->
<div style="background:color-mix(in srgb, #11181F 70%, transparent)">  <!-- copied inside a function -->

<!-- right -->
<strong style="color:var(--slide-primary)">
<div style="border:1px solid color-mix(in srgb, var(--slide-primary) 12%, transparent)">
<div style="background:var(--slide-bg)">
```

- Give inline SVG its colors through CSS, not attributes, because a presentation attribute does not resolve `var()` dependably. Write `style="fill:var(--slide-primary)"` or a rule in `deck.css`, never `fill="var(--slide-primary)"`. A diagram whose `fill` and `stroke` attributes hold hex values keeps those colors through every theme change, and a diagram is often the largest colored thing on its slide.

- Give every `section.slide` an opaque background, the deck's `var(--slide-bg)` or a full-bleed cover image. An unset background shows the page gray and reads as broken.

- Do not give the cover or closing a different flat color. A different look there comes from an image or the layout.

- Give all readable text at least 4.5:1 contrast against whatever sits directly behind it, or 3:1 for text of at least 24 pixels or bold text of at least 19 pixels.

- Never create hierarchy or dim text with `opacity` or a low-alpha `rgba` or `hsla`. It composites against the background and quietly drops below the contrast floor, so use `var(--slide-muted)`. A bold label and its continuation after a dash or colon are the same body tier at full contrast.

- Never use `padding-bottom`. Use `padding-top` for vertical spacing.

## Use images for the content

- By default every deck needs imagery. Source a real subject, such as a logo, product, place or person, through the [Image Search skill](/opt/muse/skills/image-search/SKILL.md), and generate a concept with `media.generate_image` following [image direction](image-directive.md).

- An all-typography deck, or one that fills space with CSS gradients and inline SVG, misses the brief unless imagery cannot be obtained or the brief asks for no imagery at all. Charts carry the data and images carry the concept.

- A brief that forbids synthetic imagery removes only the generate route. Still source a real subject.

- Give each major section or concept that can be shown one image that genuinely depicts it, and carry at least two illustrative images across the deck where they illustrate content.

- Never drop a decorative image on a number, stat or statement cell, or into a grid cell just to fill it or reach a count. A non-illustrative image is worse than empty space.

- The cover always carries a hero image, sourced when its subject is real and generated otherwise. A text-only cover is a bug. A CSS gradient, flat color or inline SVG is not a substitute, except as the documented fallback in step 6 of the [build workflow](workflow.md).

- Round image corners at 16 to 24 pixels for large images and 12 pixels for thumbnails. Full-bleed hero and split-panel images bleed to the edge with no radius.

- Make a cell-filling image `width: 100%; height: 100%; object-fit: cover` so no blank band shows. Never give it a fixed height or `max-height` inside a flexible track (`1fr`, `height: 100%` or `flex: 1`), which leaves a white bar.

- Request each image in its cell's aspect ratio, tall for a tall cell and wide for a wide one. Use `object-fit: contain` over a `var(--slide-bg)` backdrop only for an image with embedded text or a diagram that must not be cropped.

- Embed every image as a `data:` URI in the slide file that shows it, so each slide stands alone. Keep source assets in `.src/media/`.

- A deck carries no external reference at all, fonts included. Name the theme's families in the `:root` tokens of `deck.css`, and `embed_deck_fonts.mjs` writes those faces into `deck.css` as `@font-face` rules holding the font bytes. Never write a `fonts.googleapis.com` or `fonts.gstatic.com` URL, or leave any other `http(s)://`, `file://` or relative `.src/media` reference, in a slide file.

- For hero text, prefer the image in its own panel with the text on a separate solid `var(--slide-bg)` panel, which needs no scrim. When text must sit on a photo, use a bottom gradient scrim scoped to the text band (never a full-slide scrim), a frosted-glass card or a text-shadow stack.

- Keep image edges on a content slide straight or rounded. Never cut a text column with a diagonal `clip-path` or `skew` edge, which makes the title read off-center. The diagonal split is a cover-only scaffold.

## Keep charts factual

- Read the shared [chart guide](/opt/muse/assets/artifacts/references/charts.md) before plotting. Charts and diagrams must explain real relationships or values, and image generation cannot supply chart data.

## Fit the content before rendering

- `section.slide` is 1280 by 720 pixels with `overflow: hidden` and `box-sizing: border-box`. Content past 720 pixels is clipped silently and you cannot see it while authoring, so budget content to fit up front. The `overflow` and `fill` checks in step 8 of the workflow catch what slips through.

- About 620 vertical pixels remain after margins. A slide fits roughly a heading and 10 to 12 body or row lines in total. A text column beside an image holds only a heading and three or four short lines, so an intro paragraph or four rows there overflows.

- Let text and data cards grow to fit their content with `height: auto` or `min-height`. Never give a stat card, callout, bento cell or comparison block a fixed height or a line clamp, and never clip text mid-line.

- For card grids, use `align-items: stretch` with auto row tracks (`grid-auto-rows: auto`), so every card in a row grows to match the tallest without cropping. Keep `min-width: 0`. Do not set `min-height: 0` on text cards, use `align-items: start`, or use fixed-height tracks or `1fr` fractions of the 720-pixel canvas.

- If the tallest card would exceed 720 pixels, reduce the number of cards or shorten the text.

- A bento reads as a balanced grid. Adjacent cells share a height through `align-items: stretch`, a taller feature or image cell may span two rows or a wide one (`grid-column: span 2`), and the whole bento is centered with `align-content: center`. A text cell sizes to its content, and only an image cell fills with `object-fit: cover`.

- Fix overflow by reducing content, never by shrinking type below its readable size.
```


---

## Inlined file: `presentation/references/design-system.md`

```markdown
---
description: The CSS contract slides are authored against, covering theme tokens, the canvas, and the layout scaffolds.
---

# Slide design system

- This is the CSS contract every slide is authored against: the theme tokens, the canvas and the hero, lockup and content-layout scaffolds. The StylePlan supplies the token values (`css_variables`), picks each slide's layout and picks the deck's lockup pair.

- All of it lives in the deck's own `.src/slides/deck.css`, which every slide file links. There is no external foundation CSS and no external font reference: `embed_deck_fonts.mjs` writes the theme's fonts into `deck.css`.

## Theme tokens

- Emit the StylePlan's `css_variables` verbatim into a single `:root` block, then reference the variables everywhere. Never hardcode a theme hex or font-family name and never redefine these tokens. The page backdrop, the hero-scrim fallback and hero-overlay text below are the intended literal-color exceptions.

```css
:root {
  --slide-bg: <paper>;           /* page background */
  --slide-fg: <ink>;             /* primary text */
  --slide-primary: <primary>;    /* emphasis: titles, key data, borders, icons (sparingly) */
  --slide-accent: <accent>;      /* supporting elements */
  --slide-muted: color-mix(in srgb, var(--slide-fg) 80%, var(--slide-bg));  /* de-emphasis; never opacity */
  --slide-font-display: "<display font>";  /* headings; quote multi-word names */
  --slide-font-body: "<body font>";        /* body */
}
```

- Set `--hero-scrim-color` only on a full-bleed hero slide, as a dark tone sampled from its image, never in `:root`. The `var(--hero-scrim-color, #1a1a2e)` fallback keeps an unset value safe.

## Name the fonts and write no font URL

- Both StylePlan fonts are Google Fonts families, but a deck never references Google. Write no `@import`, no `<link>` and no `fonts.googleapis.com` or `fonts.gstatic.com` URL, in `deck.css` or in any slide file.

- Name each family in `--slide-font-display` and `--slide-font-body`. Step 7 of the workflow runs `embed_deck_fonts.mjs`, which downloads those faces and writes them into `deck.css`. The render browser cannot fetch a webfont at all, so an external reference makes the font gate fail rather than satisfying it.

- Those `:root` names are the download's only input, so spell each family exactly as Google publishes it.

- Weights come from the CSS you write, so `font-weight: 900` is what fetches a real 900 face. Google returns only the weights a family publishes. Every current StylePlan family publishes `400`, while single-weight display families such as `Bebas Neue`, `Anton`, `DM Serif Display` and `Archivo Black` do not publish `600` or `700`.

- Never hand-write an `@font-face` rule or its base64. One face is over 100 KB, and the script is the only thing that should write it.

- Keep each exact StylePlan family first in its `:root` font stack and never substitute a local family for it. A local or generic fallback may follow it for an HTML deliverable opened offline, but it does not satisfy the slide render gate.

- The report separates a theme face that was unavailable (`fonts.missing`) from one that resolved but no element used (`fonts.unused`). `fonts.used` lists the families Chromium actually rasterized.

- Replacing the primary family with `Liberation` or `Noto` does not fix a load failure. It ships the deck in a generic system face. The slide render uses `--require-webfonts`, so even an installed local face with the same name cannot satisfy the webfont policy.

- When the gate flags a face, check the family spelling in `:root`, run `embed_deck_fonts.mjs` again and re-render. Gate both families at `400`, and add a heavier face to the gate only when the family publishes that exact weight.

## Canvas

- Each slide is one `section.slide` in its own file, and assembly stacks them into the deck's one self-contained document. These rules live in `deck.css`:

```css
* { box-sizing: border-box; print-color-adjust: exact; -webkit-print-color-adjust: exact; }
html, body { margin: 0; background: #111; }
section.slide {
  width: 1280px; height: 720px;   /* 13.333in x 7.5in @96dpi; do NOT use min-height */
  overflow: hidden;               /* clips silently; budget content to ~620px usable */
  position: relative;
  background: var(--slide-bg);    /* opaque; an unset bg shows page grey and reads as broken */
  color: var(--slide-fg);
  font-family: var(--slide-font-body);
  page-break-after: always; break-after: page;
}
section.slide:last-child { page-break-after: auto; break-after: auto; }
```

- Put the layout class on the section, as in `<section class="slide slide-hero-stats">`.

## Content layout classes

- There are eight content layouts, plus `cover` and `closing`. The StylePlan assigns one per slide, which is the default, and a light slide can drop to a simpler layout. Build each with CSS Grid as [authoring](authoring.md) describes, using its type sizes:
  - `slide-two-column` holds two side-by-side prose or image columns.
  - `slide-bento` is a balanced grid of mixed stat, text and image cells.
  - `slide-hero-stats` holds up to three big stat lockups, each a number over its label.
  - `slide-headline-bullets` is a heading with up to five bullets.
  - `slide-steps` is an ordered, left-aligned vertical sequence.
  - `slide-comparison` holds before-and-after or A-versus-B blocks.
  - `slide-statement` is one centered editorial statement.
  - `slide-gallery` shows two or three subject-filling images in a row.

- `slide-statement`, `slide-hero-stats`, the cover and the closing use editorial-scale sizing, so let the heading or number be large. The rest follow the content sizes in [authoring](authoring.md).

## Cover hero scaffolds

- The cover carries only the hero image and the title. Pick the scaffold that fits the image's composition.

- Fill the hero edge to edge and never letterbox it. Give a hero image no `border-radius`, `border`, `box-shadow` or padding.

- Every cover scaffold splits the same way: the structure is shared in `deck.css`, and the embedded image sits in the slide file's own `<style>`, scoped to its ID. A `data:` hero in `deck.css` would make every slide carry one slide's image, and assembly refuses an unscoped selector in a slide file.

### Full-bleed

- Full-bleed suits a 16:9 image and is the usual choice. The title sits in the image's empty region. The shared scaffold goes in `deck.css`:

```css
section.slide.cover {
  background-color: var(--slide-bg);
  background-size: cover; background-position: center;
}
section.slide.cover::after {              /* bottom-band scrim ONLY, never inset:0 */
  content: ''; position: absolute; left: 0; right: 0; bottom: 0; height: 55%;
  background: linear-gradient(transparent,
    color-mix(in srgb, var(--hero-scrim-color, #1a1a2e) 90%, transparent));
  z-index: 1;
}
.cover .title-block { position: absolute; bottom: 40px; left: 56px; right: 56px; z-index: 2; color: #fff; }
```

- The embedded hero and its sampled scrim tone belong to that one slide, so they go in its own scoped `<style>`:

```html
<style>
  #cover {
    background-image: url('data:image/...');   /* the embedded hero */
    --hero-scrim-color: #1a1a2e;               /* a dark tone sampled from the image */
  }
</style>
```

### Split panel

- A split panel suits a tall or portrait image. The image takes at least half the slide and bleeds to the edge, with the text on its own panel. The shared scaffold, without the image, goes in `deck.css`:

```css
section.slide.cover { display: flex; padding: 0; }
.cover .image-panel {
  flex: 0 0 50%; position: relative;
  background-size: cover; background-position: center;
}
.cover .text-panel {
  flex: 0 0 50%; background: var(--slide-bg);
  display: flex; flex-direction: column; justify-content: center;
  padding: 64px 56px; color: var(--slide-fg);
}
```

- The hero goes in the slide file's own scoped `<style>`:

```html
<style>
  #cover .image-panel { background-image: url('data:image/...'); }
</style>
```

- Put `.text-panel` first in DOM order to move the image to the right. Do not add a standalone accent-bar element.

### Diagonal split

- A diagonal split uses one clean full-height diagonal, with the text on the plain `var(--slide-bg)`. The shared scaffold, without the image, goes in `deck.css`:

```css
section.slide.cover { position: relative; padding: 0; background: var(--slide-bg); }
.cover .image-panel {
  position: absolute; inset: 0 0 0 0; width: 100%;
  background-size: cover; background-position: center;
  clip-path: polygon(0 0, 58% 0, 42% 100%, 0 100%);
}
.cover .text-panel {
  position: absolute; top: 0; right: 0; bottom: 0; width: 42%;
  display: flex; flex-direction: column; justify-content: center;
  padding: 56px 60px 56px 40px; z-index: 2; color: var(--slide-fg);
}
```

- The hero goes in the slide file's own scoped `<style>`:

```html
<style>
  #cover .image-panel { background-image: url('data:image/...'); }
</style>
```

- Do not give `.text-panel` its own background or border, which would create a second straight edge.

## Lockups

- A lockup pairs text and an image on a content slide. Use only the deck's two assigned lockups (`StylePlan.lockups`, drawn from L1, L2 and L4). Fill the image cell edge to edge with `width: 100%; height: 100%; object-fit: cover; border-radius: 20px` so no blank band shows.
  - L1, left-heavy, uses `grid-template-columns: 55fr 45fr; grid-template-rows: auto 1fr;`. The image cell takes `grid-row: 2; grid-column: 1`, and the text cell takes `grid-column: 2`, vertically centered with `align-self: center`.
  - L2, right-heavy, mirrors L1 with the text in column 1 and the image in column 2.
  - L4, asymmetric and the strongest, is a 60/40 grid with the image filling its cell and the text inset by 56 pixels of padding. Prefer it.

## Closing

- The closing slide is centered text on one uniform background, as [authoring](authoring.md) describes. Add no scrim unless the text overlays a background photo.
```


---

## Inlined file: `presentation/references/editing.md`

```markdown
---
description: Revise the existing deck while preserving its identity, content and theme outside the requested change.
---

# Edit an existing deck

- Change the deck the user already has, in place, from its artifact slug. Work in the `project_dir` your build task names: `~/workspace/your_files/<artifact-slug>/` for an ordinary deck, or the goal's own `files/` directory for a goal document.

- Never write a fresh deck from the brief on an edit. Change the deck that already exists.

## Read only what the change needs

- The deck's source is per-slide under `.src/slides/`:
  - `.src/slides/deck.json` lists the slides in order. Read it first, since it tells you which file is which slide.
  - `.src/slides/deck.css` holds the theme's `:root` tokens and every shared rule, with the theme's `@font-face` rules at the end. Edit the rules above those faces and leave the faces alone.
  - `.src/slides/<id>.html` holds one slide each. Read only the slides you will change.
  - `.src/deck_plan.md` holds the title, audience, narrative and slide list.
  - `.src/style_plan.json` holds the archetype, palette, fonts, per-slide `layout_plan` and `lockups`.
  - `meta.json` holds the deck's title and the exact set of formats it was exported to.

- On a deck with per-slide source, never read or edit `.src/index.html`. It is assembled from the files above, so reading it costs the whole deck to change one slide, and the next assembly discards any edit to it.

## Rebuild a deck without usable source

- A deck with no `.src/slides/`, or one whose slides fail assembly for a reason that predates your edit, has no per-slide source to edit in place. The usual cause is a slide whose `<section>` ID does not match its manifest ID.

- Rebuild it in the current format through the [build workflow](workflow.md), keeping the slug and carrying the project's own material forward: `deck_plan.md` for the narrative and slide list, `style_plan.json` for the theme and layouts without resolving them again, `.src/media/` for imagery and the old `index.html` for each slide's content.

- Apply the requested change as part of the rebuild and tell the user the deck was rebuilt, since that re-authors slides they did not ask about.

## Apply the change by intent

- When you write or add a slide body, follow [authoring](authoring.md) and [the design system](design-system.md) exactly as a fresh build would, so it matches the surrounding deck.

- To change or retopic a slide, resolve the slide number to an ID through the order in `deck.json`, where slide 1 is the first entry. Edit only that `<id>.html`, touch no other slide file and leave `deck.json` alone.

- To shorten a deck, keep the strongest points and the narrative, and drop the weakest whole slides. Remove each dropped slide's entry from `deck.json` and delete its file.

- The remaining slides keep their files, IDs, content and existing images unchanged. Do not regenerate or re-source media, or resolve the style plan again. Rewrite a slide's copy only when the user also asks you to tighten it.

- Never invent filler to pad a deck out.

- To add a slide, write a new `<id>.html` that reuses a layout already used by a sibling of the same kind and one of the deck's two lockups. Give it a short, stable kebab-case ID for its subject and insert its entry in `deck.json` where it belongs.

- Leave every existing slide's ID and file exactly as they are, because IDs name slides for the life of the deck. Never renumber them to match a new position, and do not run the style command to place a new slide, since that resolves the whole theme again and drifts the deck.

- Add imagery to a new slide only where an image illustrates its content. A table, stat or comparison slide stays image-free.

- To reorder, move entries in `deck.json` and leave every slide file unchanged.

- To swap one image, re-source a real subject through the [Image Search skill](/opt/muse/skills/image-search/SKILL.md) or regenerate a concept image following [image direction](image-directive.md), then re-embed its `data:` URI in that slide's file.

- An aspect-ratio change is global. Update `@page` and `.slide` in `deck.css`, then rerun the overflow audit.

## Keep the theme unless asked

- A content edit never resolves the style plan again or touches the `:root` block, so the deck keeps its palette and fonts. Silently restyling a content edit is a bug.

- A re-theme request is the only change to the theme. Resolve a fresh StylePlan for the new direction through [visual planning](visual.md) and apply it exactly, entirely inside `deck.css`, by swapping the `:root` `css_variables` for the new plan's. Then overwrite `.src/style_plan.json` so the saved plan and `:root` stay in sync.

- Never hand-pick colors or fonts. The new `:root` tokens name the new families, and the font embedder replaces the previous theme's bytes. Leave the `@font-face` block at the end of `deck.css` as it is and never write a font URL back in.

- Keep every slide's content and layout, so the slide files stay untouched.

- The deck's photos were graded to the old palette, so a change of hue (not just lighter or darker) leaves image slides looking off. If the cover hero was generated, regenerate it for the new palette and re-embed it in its slide file.

- If the hero is a sourced real image, such as a logo or photo, never regenerate it. Keep the image and its `--hero-scrim-color` sampled from the image, and adjust only the surrounding `:root` palette. Tell the user the other photos keep their earlier grade and offer to regenerate the generated ones.

## Assemble, validate and export

- Your edit changed the source, so `.src/index.html` is stale until assembly runs. Assemble before anything else:

```sh
SLUG="<artifact-slug>"
# Your build task names `project_dir`. A goal document is built under that
# goal's `files/` directory, so a hardcoded `your_files` path is wrong.
# Write the leading `~/` of `project_dir` as `$JARVIS_HOME/`: the shell leaves
# a tilde literal inside quotes, so `"~/workspace/..."` builds into a directory
# literally named `~`.
SRC="$JARVIS_HOME/<project_dir from the build task, without its leading ~/>/.src"
bun run "/opt/muse/assets/artifacts/scripts/embed_deck_fonts.mjs" --slides "$SRC/slides"
bun run "/opt/muse/assets/artifacts/scripts/assemble_deck.mjs" \
  --slides "$SRC/slides" \
  --out "$SRC/index.html"
```

- The embed step does nothing unless the deck's fonts or characters changed, so it is cheap on a content edit, and it is what gives a re-theme its new fonts.

- Then run the full validation loop from steps 8 and 9 of the [build workflow](workflow.md) as a fresh build would: gate on the render report, read every rendered slide, and stop after three iterations. Do not shortcut it to one pass, since a re-theme swaps fonts and `fonts.missing` matters.

- Drop `--require-restraint` on every edit, a re-theme included, because the probe reads slides this edit must leave alone. Fix furniture, uppercase and letter spacing only on the slides you edited, and mention untouched slides only if you actually saw those styles there.

- Drop `--require-generated-imagery` unless this edit generated imagery. An existing sourced or chart-only deck has nothing that satisfies it.

- Make each fix in the slide source or `deck.css`, then assemble again before re-rendering.

- Export the formats your brief's `output_format` names, through step 10 of the [build workflow](workflow.md), then recompute `meta.json` through step 11.

- Move any project-root deliverable whose format is not in `output_format` into `project_dir/.src/`, so the root matches `meta.json`.

- After a structural edit such as shortening or adding, sync the slide list in `deck_plan.md` and the `layout_plan` entries in `style_plan.json` to the final deck, without touching the palette or fonts. The deck keeps its slug and its links.
```


---

## Inlined file: `presentation/references/image-directive.md`

```markdown
---
description: Choose imagery and frame each generated image for its role in the deck.
---

# Direct slide imagery

- Art-direct every `media.generate_image` prompt for a deck so the imagery reads as one consistent, magazine-grade visual system instead of random stock. The palette values (`primary`, `accent`, `paper`) and the deck's `image_style` come from the StylePlan.

- Source a real subject, such as a company, product, place or person, through the [Image Search skill](/opt/muse/skills/image-search/SKILL.md) instead of generating it. Generate the cover hero by default when its subject depicts nothing real.

- Generate content images only where they illustrate a concept. Metric, statement and financial slides stay typographic or data-driven, so never generate an image just to raise the count.

- Pass the exact `artifact_media_dir` from your build task as `output_dir`, then embed the returned image as a `data:` URI.

## Build the prompt from these parts

- Write each prompt from these parts, in this order, and combine them into one prompt:
  - Medium. Pick one and keep it across every slide: polished editorial photography for real-world or business topics such as a pitch, a quarterly review, travel, products, food or real estate, or a single illustration style (flat vector, watercolor, isometric or 3D render) for playful, children's, gaming, wellness or conceptual topics. Honor the mood in `StylePlan.image_style`.
  - Subject. Name the slide's concrete subject. For a how-to, educational or concept slide, the image must demonstrate that specific concept, such as an actual photo showing leading lines, not a generic related scene.
  - Composition. Decide the image's role first, as described below.
  - Color and value. Grade toward the palette's `primary` and `accent` while keeping a clear, well-exposed focal subject.
  - Quality. Ask for a polished result and a high resolution.
  - Aspect ratio. Request the panel's ratio: tall or portrait for a side panel, 16:9 for a full-bleed cover.
  - Exclusions. No text, letters, numbers, equations, formulas, axis labels, legends, captions, watermarks, logos, dashboards or interface elements, and no clutter in the text zone.

## Frame the image for its role

- For a full-bleed or hero image whose title overlays the photo (a cover, section, statement, closing or full-screen image slide), keep the subject to one side or the upper area. Leave large, calm, low-detail space along at least one side and the lower edge, where titles usually sit. Use the rule of thirds and never put a busy subject dead center where a title lands.

- For a content image in a cell, such as half of a two-column slide, a bento or gallery cell or a lockup's image column, do the opposite. The text sits in a separate panel beside it, so fill the frame with a prominent, roughly centered subject and reserve no empty space, which would crop into the cell as dead space.

## Keep color, value and quality strong

- Grade the image toward the palette so it harmonizes, but keep strong contrast and tonal depth. Never wash it out: no foggy, hazy, overexposed, blown-out, near-white, milky, flat or low-contrast results, and never let the subject fade into the background.

- Match the image's brightness to the slide, rich and low-key on a dark slide and bright with real tonal depth on a light one. A visible, high-contrast subject always wins over blending. Avoid colors that clash with the palette.

- For photography, ask for soft intentional lighting, shallow depth of field, fine detail and sharp focus. For illustration, ask for clean shapes, consistent line weight and a balanced layout.

- Request a long edge of at least 1536 pixels so the image stays crisp across a full-bleed slide, never soft, blurry, upscaled or pixelated.

- Hold a sourced photo to the same bar. Check the downloaded file's pixel size with `gm identify` and reject a candidate below that long edge for hero or full-bleed use rather than upscaling it.

- Render charts through the chart tools and labels as styled HTML. Never generate a logo in place of its real source asset.

## Examples

- A hero, where the title overlays the photo and needs calm space:

> editorial photograph of a misty mountain lake at dawn, subject in the upper-right third with calm empty water and sky in the lower-left for the title, soft golden side light, muted palette grading toward the deck's paper tone, shallow depth of field, fine detail, 16:9

- A content cell, where the text sits beside the image and the subject should fill the frame:

> editorial photograph of a golden retriever puppy in a sunlit meadow, subject filling the frame and centered, soft natural light, shallow depth of field, fine detail, tall 4:5 portrait for a side column
```


---

## Inlined file: `presentation/references/visual.md`

```markdown
---
description: Resolving user-provided visual direction into the style plan for slide decks.
---

# Presentation visual planning

- Follow the visual direction in `verbatim_request` and the parent conversation. The StylePlan you resolve below turns it into the deck's design.

- Make each visual choice because it fits this deck, not because it is the easiest template. Watch for the generic defaults: one accent color everywhere, a single font doing all the work, no difference between title and body, and emoji used as icons.

## Resolve the StylePlan

- Resolve the StylePlan before authoring a new deck. First resolve the slide count with the rule in the [build workflow](workflow.md).

- Derive one stable kebab-case ID per slide from the planned content, grounded in the verbatim request and the content supplied in the requesting conversation. Put `cover` first and `closing` last.

- Write strict JSON to `project_dir/.src/style-plan-input.json` with `title`, `brief` and `slide_ids`. The brief is the verbatim request plus any explicit visual direction from the parent conversation.

- Run `/opt/hatch/bin/hatch-slide-style plan --input <file>` with the exact path of that file. Never put the title or brief in shell arguments.

- Write the command's JSON output unchanged to `project_dir/.src/style_plan.json`. It is the deck's `style_plan`.

- A StylePlan is required. If resolution fails, report the build failure instead of inventing a substitute plan.

- On a deck edit, keep the existing `.src/style_plan.json` unless the user asks for a re-theme. For a re-theme, run the same command with the existing deck title, the requested direction and the existing slide IDs, then replace the saved plan with the new output.

- The resolved `style_plan` is the sole styling authority. Take every color, font, layout and lockup from it. Never restyle the deck directly from the request text, the parent conversation or a saved document theme.

## Keep the deck one designed system

- Prefer image-led layouts, strong hierarchy and concise text over paragraph-heavy slides.

- Avoid generic corporate slides, stock-looking compositions, decorative filler and repeated title-plus-bullets layouts.

- Take every color from the StylePlan's `--slide-*` variables (`--slide-bg`, `--slide-fg`, `--slide-primary`, `--slide-accent`, `--slide-muted`) and give every slide the same background, so the deck reads as one system rather than a mix of themes.

- Give every deck real imagery: a cover hero and images on content slides, never an empty image box or a "visual goes here" placeholder. The one exception is a brief that is intentionally image-free, handled in step 6 of the workflow.

- Keep each image relevant to the claim beside it. Omit an image rather than use a mismatched one.

- Never place unstyled text over a photo. Use a scrim, a panel, a mask or a split layout for contrast.

- Keep text readable at presentation distance with a clear hierarchy of title, body, stat number and stat label. There is no section-label tier, so a section's point goes in its heading.

- Read [authoring](authoring.md), [the design system](design-system.md) and [image direction](image-directive.md) for the detailed slide rules. The workflow and editing guides own planning, validation and export.

- When a delivered deck has a reported visual problem, re-render the affected slides to PNG and read them before changing the source. Do not guess at a layout or styling defect without visual evidence.
```


---

## Inlined file: `presentation/references/workflow.md`

```markdown
---
description: Build, render, inspect and export a presentation from per-slide source files.
---

# Build a presentation

- Resolve the StylePlan through [visual planning](visual.md), then read [authoring](authoring.md), [the design system](design-system.md) and [image direction](image-directive.md) before writing HTML. They define how to apply the plan and win over anything below where they differ.

- The StylePlan is the sole styling authority for the deck. Apply it verbatim and never re-pick colors or fonts.

- The plan's fields:
  - `archetype`, `theme`, `voice`, `image_style`, `tone`, `weight` and `density` set the deck's character.
  - `palette` holds `paper`, `ink`, `primary` and `accent`, and `fonts` holds `display` and `body`.
  - `preferred_layouts`, `preferred_charts` and `required_content_blocks` guide the content.
  - `layout_plan` gives one `{id, layout}` entry per slide.
  - `lockups` names the deck's two allowed text-and-image patterns.
  - `css_variables` is the `:root` block to emit verbatim.

- `output_format` from your brief decides what is produced and promoted. When it is absent, it is exactly `["pptx"]`.

## 1. Set up the project

- Create `.src/media/`, `.src/validate/` and `.src/slides/` inside `project_dir`.

- Author the deck one file per slide under `.src/slides/`. Step 7 assembles them into the combined `.src/index.html` that validation and every export read.

## 2. Resolve the slide count

- Resolve it once. Use an exact `slide_count_target` directly, and for a range use the midpoint rounded down. On a create with no `slide_count_target`, choose 6 to 10 slides to fit the content. A rebuild keeps the deck's slide count unless the request changes it. Use that resolved count for the rest of the build.

## 3. Plan the story

- Write `.src/deck_plan.md` grounded in the verbatim request, the content supplied in the requesting conversation, and sources you fetched and verified: the title, the audience, the narrative and one entry per slide derived from the source facts.

- Repeat the user's stated constraints at the top so they shape the build.

- Match the slide list to `layout_plan`, with the cover first and the closing last, and cover every entry in `required_content_blocks`. Produce exactly the resolved slide count, without invented extras or dropped required content.

- In the asset plan, commit to a cover hero and at least two illustrative images, each marked as sourced or generated according to step 6, and to palette-colored matplotlib charts for data.

## 4. Set the design system

- Write `.src/slides/deck.css`: the plan's `css_variables` as one `:root` block, then every shared rule the slides are built on, meaning the canvas, the layout classes, the two lockups and the type scale.

- This one stylesheet is the deck's whole design system. Never re-pick colors or fonts and never redefine a token per slide.

- The `:root` font tokens are the only place the theme's typefaces are named. Write no font URL anywhere, as [the design system](design-system.md) explains.

- Save the resolved plan at `.src/style_plan.json` so a later edit can recover the archetype, `layout_plan` and `lockups`.

## 5. Author one file per slide

- Write each slide at `.src/slides/<id>.html` following [authoring](authoring.md) and [the design system](design-system.md). Apply its assigned layout class, use only the deck's two lockups for text-and-image slides, keep to the palette and type scale, and put the point in the heading as a claim.

- Each file is a standalone document holding exactly one slide:

```html
<!doctype html>
<html><head>
  <meta charset="utf-8">
  <link rel="stylesheet" href="deck.css">
</head><body>
  <section class="slide" id="<id>"> ... </section>
</body></html>
```

- The `id` is the slide's `layout_plan` ID and names the slide for life, so a later edit that inserts or removes a slide leaves the others untouched. Never renumber IDs. The file is always `<id>.html`, IDs are kebab-case, and `index` is reserved for the combined document, so assembly refuses it.

- Embed every final `<img>` and CSS `url(...)` asset as a `data:` URI, keeping source media in `.src/media/` while you work. `deck.css` is the only stylesheet a slide links, and the theme's fonts arrive embedded in it. Leave no other `http://`, `https://`, `file://` or relative `.src/media` reference.

- Shared CSS belongs in `deck.css`. A slide may add its own `<style>` for rules only that slide needs, such as a hero's `background-image` and its `--hero-scrim-color`.

- Scope every selector in a slide's own `<style>` to that slide's ID (`#<id>`, `#<id> .title-block`, `#<id>::after`), including inside `@media`. Assembly concatenates the deck into one document, so an unscoped rule would restyle every other slide and make the two views disagree. Assembly rejects one.

- The default canvas is 16:9 at 13.333 by 7.5 inches, 1280 by 720 pixels at 96 dpi. For another requested ratio, update the `@page` size and the `.slide` width and height in `deck.css` together.

- Check the slides you just wrote by searching each `.html` file for a `#` color and for `rgb(`. Two hits are correct: the slide's own `--hero-scrim-color`, and `#fff` on a cover title over a photo.

- Every other hit is a bug, whether in a `style=` attribute, a `<style>` block, inside `color-mix()` or in an SVG `fill`. Replace it with the matching `var(--slide-*)`, or with `color-mix(in srgb, var(--slide-*) N%, transparent)` where it was a tint.

- Then write `.src/slides/deck.json`, which puts the slides in order:

```json
{"main_title": "<artifact-title>", "slides": [{"id": "cover"}, {"id": "problem"}]}
```

- Assembly rewrites this file with the fields the viewer needs, such as the canvas, theme and per-slide titles, so author only `main_title` and the ordered `slides` list.

- Put this baseline page model in `deck.css`:

```css
@page { size: 13.333in 7.5in; margin: 0; }
* { box-sizing: border-box; print-color-adjust: exact; -webkit-print-color-adjust: exact; }
html, body { margin: 0; background: #111; }
.slide {
  width: 13.333in;
  height: 7.5in;
  overflow: hidden;
  page-break-after: always;
  break-after: page;
}
.slide:last-child { page-break-after: auto; break-after: auto; }
```

## 6. Source imagery and charts

- A real subject, such as a company, product, place or person, logos included, comes from the [Image Search skill](/opt/muse/skills/image-search/SKILL.md). A concept subject comes from `media.generate_image` following [image direction](image-directive.md), with `artifact_media_dir` as `output_dir`.

- Get the cover hero this way plus at least two illustrative images. Copy image-search results under `.src/media/`, use relevant local or user-supplied assets when available, and embed each as a `data:` URI.

- Never substitute a CSS gradient or inline SVG for the cover hero. If the hero cannot be sourced or generated, or the brief asks for a deck with no imagery at all, update `deck_plan.md` before rendering to say which case applies, name the route that was unavailable in the first case, and describe the replacement visual system.

- A brief that forbids synthetic imagery is neither case. It closes the generate route only, so a real subject is still sourced.

- Never claim image-led output when the deck has no `<img>`, `data:image` or CSS `url(...)` assets.

- Build data charts as matplotlib images colored from the StylePlan palette, following [authoring](authoring.md), so charts match the deck. Never use `media.generate_image` for charts, maps, tables or factual diagrams, and put no decorative images on stat or statement slides.

## 7. Embed fonts and assemble

- Both steps are mandatory and must pass before validation, because the render gate, the page images, the PPTX, the PDF and the HTML export all read the assembled file.

- Embed the fonts after the slides exist, since the subsets it carries depend on the characters they paint:

```sh
SLUG="<artifact-slug>"
# Your build task names `project_dir`. A goal document is built under that
# goal's `files/` directory, so a hardcoded `your_files` path is wrong.
# Write the leading `~/` of `project_dir` as `$JARVIS_HOME/`: the shell leaves
# a tilde literal inside quotes, so `"~/workspace/..."` builds into a directory
# literally named `~`.
SRC="$JARVIS_HOME/<project_dir from the build task, without its leading ~/>/.src"
bun run "/opt/muse/assets/artifacts/scripts/embed_deck_fonts.mjs" --slides "$SRC/slides"
bun run "/opt/muse/assets/artifacts/scripts/assemble_deck.mjs" \
  --slides "$SRC/slides" \
  --out "$SRC/index.html"
```

- The embedder reports `{"ok":true,"faces":N,...}`, and `"reused":true` means the faces were already current. `faces: 0` with a warning means the download failed. Run it once more, and if it fails again, carry on and tell the user the deck renders in a fallback face rather than blocking the deck.

- Assembly writes `$SRC/index.html`, one self-contained document with `deck.css` inlined, so the theme's font bytes ride along, and the slides in `deck.json` order. It also rewrites `deck.json` with the derived fields.

- Never write or edit `$SRC/index.html` by hand, because the next assembly overwrites it.

- A finished deck has no `fonts.googleapis.com` reference, and that is correct. Never add one back. The embedded rules sit at the end of `deck.css`, wrapped over many lines, so edit the authored rules above them.

- A non-zero exit means the deck cannot ship. The error names the offending file and what is wrong with it, so fix that file or `deck.json` and run it again.

## 8. Render and validate

- This loop is mandatory. When a check fails, edit the slide files under `.src/slides/`, assemble again (step 7), re-render and validate again.

- Stop after three iterations, then report the specific slide and failure and ask for direction. Never return links until validation passes, and do not add an iteration after a first render that passes.

```sh
SLUG="<artifact-slug>"
SRC="$JARVIS_HOME/<project_dir from the build task, without its leading ~/>/.src"
HTML="$SRC/index.html"
# Gate both StylePlan Google Font families at 400 (Family:weight,
# comma-separated), which every catalog family publishes. Add another weight
# only after confirming the returned Google Fonts CSS contains that exact face.
# Pass the theme families, never a local fallback: naming the fallback makes a
# wrong deck pass. Omitting --fonts still gates the families read from the
# deck's own `:root`, but cannot validate exact weights.

# PPTX-only or HTML-only output: validate the slide render directly and produce
# the PNGs the PPTX export reads. No intermediate PDF is produced.
bun run "/opt/muse/assets/artifacts/scripts/render_audit.mjs" \
  --html "$HTML" \
  --png-dir "$SRC/validate" \
  --page-selector "section.slide" --structure-check \
  --require-webfonts \
  --fonts "<Display Family>:400,<Body Family>:400" \
  --style-plan "$SRC/style_plan.json" \
  --require-fill --require-cover-image --require-generated-imagery --require-restraint \
  --hermetic --gate --report-out "$SRC/render_report.json"

# Only when pdf is in output_format: render the PDF and validate the actual PDF
# bytes. validate_pdf.sh writes the page PNGs to .src/validate/.
PDF="$SRC/$SLUG.pdf"
bun run "/opt/muse/assets/artifacts/scripts/render_audit.mjs" \
  --html "$HTML" \
  --pdf "$PDF" \
  --page-selector "section.slide" --structure-check \
  --require-webfonts \
  --fonts "<Display Family>:400,<Body Family>:400" \
  --style-plan "$SRC/style_plan.json" \
  --require-fill --require-cover-image --require-generated-imagery --require-restraint \
  --hermetic --gate --report-out "$SRC/render_report.json"
"/opt/muse/assets/artifacts/scripts/validate_pdf.sh" "$PDF" "$HTML" "$SRC/validate"
```

### Read the report

- `render_audit.mjs` renders the deck in Chromium. It can write a PDF that honors the `@page` size, is tagged for accessibility and carries a bookmark outline built from the deck's headings, and it can screenshot each `section.slide` to a zero-padded PNG in `.src/validate/`.

- It prints a JSON report with `ok`, `pdf`, `pages`, `pngs`, `fonts` (`missing`, `unused`, `used`, `expected`), `overflow` entries (`index`, `overflowY_px`, `overflowX_px`), `cover_no_image`, `broken_images`, `fill` and `plan`.

- A `browser_failures` array, holding console errors, broken images and non-2xx sub-resources, means the page itself misbehaved. It always sets `ok:false`, and the images and report are still written so you can see what broke.

- `--gate` makes the verdict real: it sets `ok:false`, lists the reasons in `gate_failures` and exits non-zero. A non-zero exit means the deck is not finished, so fix what is named and re-render. Never export or return a link on a failed gate.

- `--report-out` writes the same report to `.src/render_report.json`, so the verdict survives a backgrounded command. If your render backgrounded, read that file instead of assuming it passed. It sits outside `.src/validate/` on purpose, because `validate_pdf.sh` clears that directory before rasterizing.

- These fail the gate: `overflow`, `broken_images`, a slide carrying furniture, uppercase or letter spacing under `--require-restraint`, a slide failing `--require-fill`, a deck the image tool generated nothing for under `--require-generated-imagery`, and a deck with no cover image under `--require-cover-image`.

- `advisories` never gate. Fix them when they are real, but they do not block delivery.

- `fonts.missing` is an advisory because the probe depends on the Google Fonts fetch and can change between runs of the same deck. Still act on it.

### Fix fill failures

- `fill` lists `index`, `top_gap_pct`, `v_fill_pct` and `h_fill_pct` for each slide: where its content starts and stops inside the canvas.

- `--require-fill` (default 75%) fails a slide only when its content is both under that share and packed against the top with the rest of the canvas dead, which is what a fixed-height slide with no vertical distribution produces. A deliberately sparse slide is centered with a similar gap above and below and passes on any layout, so covers, statements and closings need no exemption.

- Fix a fill failure by distributing the content over the slide's full height, as the lockup grids do with `grid-template-rows: auto 1fr` and `align-self: center`, or by giving the slide more content. Never delete the `height`, switch to `min-height` or pad the copy in ways [authoring](authoring.md) forbids. Every fix lands in `deck.css` or the slide's own file, followed by assembly before re-rendering.

### Drop flags only where they cannot apply

- Drop `--require-cover-image` when the hero could not be sourced or generated, or the brief asks for a deck with no imagery, and you documented the replacement visual system in step 6. A brief that only forbids synthetic imagery keeps the flag, because a sourced logo or photo is not synthetic.

- Drop `--require-generated-imagery` in those same two cases, on a deliberately chart-only or fully sourced deck, and on an in-place edit that does not regenerate imagery. It requires an image `media.generate_image` actually returned, counted by the sidecar the tool writes. A sourced photo has no sidecar, and nothing on disk separates a sourced file from a drawn one, so a fully sourced deck drops the flag rather than trying to pass it.

- Drop `--require-restraint` on any in-place edit of an existing deck, re-themes and reorders included, as the [editing guide](editing.md) explains. Only a fresh build keeps it.

### Act on the other findings

- `plan` compares the built deck with the StylePlan and is advisory only. `missing_slides` are `layout_plan` IDs not built and `extra_slides` are IDs the plan never asked for.

- Neither blocks, because a shortening edit legitimately trims slides the saved plan still lists. A missing `style_plan.json` skips the comparison.

- Re-edit and re-render when `fonts.missing` or `overflow` is non-empty. `fonts.used` is the set of families Chromium actually rasterized, and `fonts.unused` lists available faces no element used.

- A missing face means the download failed or the family name is wrong. Fix the family's spelling, exactly as Google publishes it, in the `:root` tokens of `.src/slides/deck.css`, then run step 7 again and re-render.

- Editing `.src/index.html` fixes nothing, because assembly rewrites it from `deck.css`. Never rewrite `:root` to a substitute family, which only hides the failure.

- If only a heavier face is missing while `fonts.used` contains the family, check the returned Google Fonts CSS. When that weight is not published, remove it from the gate and keep the family-level `400` check. `--require-webfonts` also rejects an installed local face with the same name, because slide themes must resolve through a custom `@font-face`.

- Each `overflow` entry is a slide whose content spills past its own box (`scrollHeight > clientHeight`). Fix the slide at that `index` by reducing content, not shrinking fonts.

- Re-render when `cover_no_image` is true, meaning the cover has no real image, unless the deck is intentionally image-free under step 6. Re-render when `broken_images` is non-empty, meaning an `<img>` source is not image bytes. Embed the generated file as a `data:image` URI, not the image tool's JSON result.

- When `pdf` is in `output_format`, `validate_pdf.sh` checks PDF integrity, the page count, the data-URI embedding of `<img>` and CSS `url(...)` assets and the size of image-heavy PDFs, then rasterizes the actual pages to `.src/validate/page-*.png`. When `pptx` is also requested, build it from those PDF-derived images.

## 9. Inspect every rendered slide

- After the render report passes, and `validate_pdf.sh` too when a PDF is requested, read every `.src/validate/page-*.png` with `muse.read`. Do not assume a particular filename padding.

- Check that:
  - the rendered page count equals the resolved slide count
  - the palette and fonts are visibly applied
  - a deck of five or more slides uses at least three distinct layouts
  - the cover establishes the visual language
  - images render and match their claims, and hero text is legible with enough contrast
  - no image is missing, no slide is blank, no text is clipped or unreadable, and no weak layout repeats
  - charts render correctly

## 10. Export and promote

- Promote each requested format to the project root. Files not in `output_format` stay under `.src/`.

- For `pptx`, build the deck from the validated slide images with the bundled `build_pptx.py`. Run it with the real slug and title:

```sh
SLUG="<artifact-slug>"
TITLE="<artifact-title>"
# Your build task names `project_dir`, which is not always under `your_files`.
# Pass it to the script so the deck lands beside its source.
DIR="$JARVIS_HOME/<project_dir from the build task, without its leading ~/>"
"/opt/muse/assets/artifacts/scripts/build_pptx.py" "$SLUG" "$TITLE" --project-dir "$DIR" || { echo "PPTX build failed" >&2; exit 1; }
unzip -l "$DIR/$SLUG.pptx" | grep -q "ppt/media/" || { echo "PPTX has no embedded slide images" >&2; exit 1; }
unzip -p "$DIR/$SLUG.pptx" docProps/core.xml | grep -qi "<dc:title>[^<]" || { echo "PPTX title metadata is empty" >&2; exit 1; }
```

- `build_pptx.py` reads the validated `.src/validate/page-*.png`, sizes each slide to the image's aspect ratio, embeds one full-bleed image per slide without distortion, sets the deck title and writes `<slug>.pptx` at the project root. The PPTX has no editable text or shapes, and each slide's title rides in its speaker notes as accessibility text. Never build a native-shape PPTX instead.

- For `pdf`, copy the validated `.src/<artifact-slug>.pdf` to `<artifact-slug>.pdf` at the project root.

- For `html`, only when it is requested, copy the assembled `.src/index.html` to `<artifact-slug>.html` at the project root. It is one self-contained file carrying the theme's font bytes, so it renders in the branded face offline and fetches nothing. Never promote the per-slide files, which are source, not a deliverable.

- If the PPTX cannot be produced, because `python-pptx` will not install or the checks fail, never silently substitute PDF or HTML for a default deck. Drop `pptx` only when other formats were explicitly requested and continue with those. For a default `["pptx"]` deck, report that the PowerPoint export failed and ask whether PDF or HTML would help.

## 11. Write the metadata

- Write `project_dir/meta.json` after every requested output is verified at the project root. List in `outputs` only files that exist there and were requested in `output_format`.

- `primary_output` is the highest-priority produced file in the order PPTX, PDF, HTML. `description` is a one-line summary of the deck.

- The runtime reads only `title` and `description` today. The other fields document the deliverable.

- Compute the dynamic fields in the same step, after the final render, because each run rewrites `.src/validate/`. Use the absolute path and the command output, not the example values below:
  - `slide_count` is the output of `ls "$SRC"/validate/page-*.png | wc -l`.
  - `thumbnail` is `.src/validate/<name>`, where `<name>` is the first image's filename from `ls "$SRC"/validate/page-*.png | sort | head -1 | xargs -n1 basename`. Store it relative to the project root, like the `outputs` paths.

```json
{
  "title": "<artifact-title>",
  "description": "<one-line summary of the deck>",
  "type": "presentation",
  "primary_output": "<artifact-slug>.pptx",
  "outputs": [
    {"kind": "pptx", "path": "<artifact-slug>.pptx"}
  ],
  "slide_count": 8,
  "thumbnail": "<first .src/validate/page-*.png filename>",
  "status": "complete"
}
```

- Add `{"kind": "pdf", "path": "<artifact-slug>.pdf"}` or `{"kind": "html", "path": "<artifact-slug>.html"}` to `outputs` only when those formats were requested and promoted.

## Check the finished deck

- A deck is complete only when:
  - its slide count equals the resolved count
  - it tells one clear story rather than stacking unrelated pages
  - it uses at least three distinct layouts when it has five or more slides
  - at most `floor(resolved slide count * 0.4)` slides are plain title-plus-bullets, meaning a slide whose only non-title content is a single `<ul>` or `<ol>`
  - every slide except an appendix has a visual anchor: an image, chart, timeline, diagram, callout system or strong typographic composition
  - every image that was requested, attempted or created is embedded in its slide and visible in the validation images, and unused generated files in `.src/media/` are deleted or explained in `deck_plan.md`
  - dense text was rewritten, split or removed rather than shrunk until unreadable
  - the PPTX, when produced, came from the validated rendered slides
  - every claim is grounded in the verbatim request, the requesting conversation, or a source you fetched and verified
  - the per-slide source under `.src/slides/` and the combined `.src/index.html` agree, because assembly ran after the last edit
```


---

## Inlined file: `references/orchestration.md`

```markdown
# Review several documents

- Read one short file directly when the question is narrow.

- Use one coordinator subagent for the whole objective when the work is larger: a PDF longer than about ten pages, several files, a legal, financial or technical review, extraction followed by synthesis, or anything that needs an independent check before the answer. Prefer one coordinator per objective over several sibling workers started from the root.

## Brief the coordinator

- Give it the objective, the source paths, one shared artifact directory under `$JARVIS_HOME/workspace/documents/`, the expected deliverable and a plan for any extraction workers.

- The coordinator chooses page, section or sheet ranges, decides where rendered page images matter, and merges the workers' findings into one answer tied to the evidence.

## Brief each extraction worker

- Give it one source path, a bounded page, section or sheet range, the artifact directory, the outputs it must produce and what it must not do.

- It runs the right extractor from [Extract document evidence](pipelines.md), keeps source locations with every finding, and returns relevant extracts and observations rather than a copy of the whole document.

- Give each worker unique output paths so workers never overwrite each other.

## Add an independent check

- For a review that needs one, give a checking worker the draft findings and the extracted files. Ask it to flag unsupported claims, ambiguity, conflicting passages and numbers that do not match the source.

- Keep the final judgment with the coordinator.

## Deliver the findings

- Lead with the direct answer to the user's question.

- Support each important finding with a page, section or cell reference, and keep the document's own statements apart from interpretation.

- State confidence and caveats, including unreadable sections and unresolved conflicts. Suggest a next step when limited confidence affects the conclusion.

- Before replying, check every key claim against the extracted evidence and recheck important names, dates and calculations. A successful extraction does not prove the interpretation is right.
```


---

## Inlined file: `references/pipelines.md`

```markdown
# Extract document evidence

- The bundled extractors turn a PDF, DOCX or XLSX file into text with source locations, so findings can cite where each fact came from. Each script prints its manifest JSON to stdout and writes its files to the output directory.

- Treat the file path as the source of truth. Do not assume the document's contents are already in context, and do not claim anything you did not extract or see on a rendered page.

## Choose output paths

- Use explicit `$JARVIS_HOME` paths so root agents and subagents find the same files.

- Give every document and task its own output directory, such as `report-<slug-or-id>`. A shared path like `workspace/documents/report` lets one task overwrite another's evidence.

- Keep the extracted files until the answer is delivered, so every claim stays reproducible.

## PDF

How to work with a PDF:

1. Prefer reviewing pages visually. Render them as PNG with `--render-pages`, which runs Poppler's `pdftoppm` from the runtime image, and read each image. For a long document, render in batches and say which pages you could not read. If you can't render the pages, work from the text and say what you couldn't check.
2. Use the extracted text for wording and quick checks, not to understand layout, tables, charts or figures; they do not survive extraction.
3. After creating or editing a PDF, read every rendered page before delivering it, as the [PDF guide](../pdf/GUIDE.md) describes, and check that nothing is misaligned, cramped or hard to read.

- Extract text and chunks:

```sh
python3 "/opt/muse/skills/documents/scripts/extract_pdf.py" \
  --input "$JARVIS_HOME/workspace/user/files/report.pdf" \
  --outdir "$JARVIS_HOME/workspace/documents/report-<slug-or-id>" \
  --chunk-chars 3500 \
  --overlap-chars 300
```

- Render pages when layout, tables, figures or scan quality matter:

```sh
python3 "/opt/muse/skills/documents/scripts/extract_pdf.py" \
  --input "$JARVIS_HOME/workspace/user/files/report.pdf" \
  --outdir "$JARVIS_HOME/workspace/documents/report-<slug-or-id>" \
  --render-pages 1,3-5 \
  --dpi 180
```

- Without `--render-pages` the script renders pages with little text or embedded images on its own. It does not spot columns, tables or vector drawings, so name those pages yourself.

- `--max-render-pages` (default 8) caps an explicit `--render-pages` list too. For more pages, raise it or render in batches; the manifest's `render_errors` names any pages left out.

- Add `--layout` to keep columns side by side in the text, for searching or quoting. Use rendered pages, not this text, to read tables, calendars or forms.

- The output directory holds:
  - `manifest.json`
  - `pages.jsonl`
  - `chunks.jsonl`
  - `renders/page-XXXX.png` and `render_index.json` when pages were rendered

- Read rendered PNGs with `muse.read` when page layout matters.

## DOCX

```sh
python3 "/opt/muse/skills/documents/scripts/extract_docx.py" \
  --input "$JARVIS_HOME/workspace/user/files/contract.docx" \
  --outdir "$JARVIS_HOME/workspace/documents/contract-<slug-or-id>" \
  --chunk-chars 3000 \
  --overlap-chars 250
```

- The output directory holds `manifest.json`, `segments.jsonl` and `chunks.jsonl`.

## XLSX

```sh
python3 "/opt/muse/skills/documents/scripts/extract_xlsx.py" \
  --input "$JARVIS_HOME/workspace/user/files/finance.xlsx" \
  --outdir "$JARVIS_HOME/workspace/documents/finance-<slug-or-id>" \
  --chunk-chars 3000 \
  --overlap-chars 250
```

- Add `--sheet-names Summary,Q1` to extract only those sheets.

- The output directory holds `manifest.json`, `rows.jsonl` and `chunks.jsonl`.

## Check extractor dependencies

- Run this when an extractor might be unavailable:

```sh
command -v pdfinfo pdftotext pdfimages pdftoppm
python3 - <<'PY'
import importlib.util
for mod in ("docx", "openpyxl"):
    ok = importlib.util.find_spec(mod) is not None
    print(f"{mod}: {'ok' if ok else 'missing'}")
PY
```

- The PDF extractor uses the poppler tools above; the DOCX and XLSX extractors use the Python modules.

- If a dependency is missing, report exactly what is unavailable and continue with the best remaining route, such as reading the file with `muse.read`.

## Cite the extracted evidence

- Give each finding an explicit reference to the source file or the extracted line:

```text
workspace/user/files/report.pdf#page=12
workspace/user/files/contract.docx#segment=14
workspace/user/files/finance.xlsx#sheet=Summary&row=22
workspace/documents/report-<slug-or-id>/pages.jsonl#line=38
workspace/documents/contract-<slug-or-id>/segments.jsonl#line=14
workspace/documents/finance-<slug-or-id>/rows.jsonl#line=22
workspace/documents/report-<slug-or-id>/renders/page-0012.png
```

- Note uncertainty from scans, missing tables or ambiguous passages beside the finding it affects.
```


---

## Inlined file: `scripts/extract_docx.py`

```python
#!/usr/bin/env python3
"""Deterministic local DOCX extraction pipeline for the documents skill.

Outputs:
- manifest.json
- segments.jsonl
- chunks.jsonl
"""

from __future__ import annotations

import argparse
import datetime as dt
import json
import os
import re
import sys
from pathlib import Path
from typing import Iterable


def normalize_text(text: str) -> str:
    text = text.replace("\x00", "")
    text = re.sub(r"\s+", " ", text)
    return text.strip()


def iter_segments(document) -> Iterable[dict]:
    segment_id = 1
    for paragraph_index, paragraph in enumerate(document.paragraphs, start=1):
        text = normalize_text(paragraph.text or "")
        if not text:
            continue
        yield {
            "segment_id": segment_id,
            "kind": "paragraph",
            "paragraph_index": paragraph_index,
            "char_count": len(text),
            "text": text,
        }
        segment_id += 1

    for table_index, table in enumerate(document.tables, start=1):
        for row_index, row in enumerate(table.rows, start=1):
            cells = [normalize_text(cell.text or "") for cell in row.cells]
            cells = [cell for cell in cells if cell]
            if not cells:
                continue
            text = " | ".join(cells)
            yield {
                "segment_id": segment_id,
                "kind": "table_row",
                "table_index": table_index,
                "row_index": row_index,
                "column_count": len(cells),
                "char_count": len(text),
                "text": text,
            }
            segment_id += 1


def iter_chunks(
    segments: list[dict], chunk_chars: int, overlap_chars: int
) -> Iterable[dict]:
    chunk_id = 1
    i = 0
    while i < len(segments):
        start_segment = segments[i]["segment_id"]
        buf: list[str] = []
        end_segment = start_segment
        char_count = 0
        j = i
        while j < len(segments):
            segment_text = segments[j]["text"]
            extra = len(segment_text) + (2 if buf else 0)
            if buf and char_count + extra > chunk_chars:
                break
            if buf:
                buf.append("\n\n")
            buf.append(segment_text)
            char_count += extra
            end_segment = segments[j]["segment_id"]
            j += 1

        text = "".join(buf).strip()
        if text:
            yield {
                "chunk_id": chunk_id,
                "start_segment": start_segment,
                "end_segment": end_segment,
                "char_count": len(text),
                "text": text,
            }
            chunk_id += 1

        if j >= len(segments):
            break

        if overlap_chars <= 0:
            i = j
            continue

        rewind = 0
        k = j - 1
        while k >= i and rewind < overlap_chars:
            rewind += len(segments[k]["text"])
            k -= 1
        i = max(i + 1, k + 1)


def main() -> int:
    parser = argparse.ArgumentParser(description="Extract deterministic text from DOCX files.")
    parser.add_argument("--input", required=True, help="DOCX path")
    parser.add_argument("--outdir", required=True, help="Output directory")
    parser.add_argument(
        "--chunk-chars",
        type=int,
        default=3000,
        help="Approximate max chars per text chunk (default: 3000)",
    )
    parser.add_argument(
        "--overlap-chars",
        type=int,
        default=250,
        help="Approximate chunk overlap in chars (default: 250)",
    )
    args = parser.parse_args()

    input_path = Path(args.input).expanduser().resolve()
    outdir = Path(args.outdir).expanduser().resolve()
    outdir.mkdir(parents=True, exist_ok=True)

    if not input_path.exists():
        print(f"error: input does not exist: {input_path}", file=sys.stderr)
        return 2
    if input_path.suffix.lower() != ".docx":
        print(f"error: input is not a .docx file: {input_path}", file=sys.stderr)
        return 2

    try:
        from docx import Document  # type: ignore
    except Exception as exc:  # pragma: no cover
        print(f"error: python-docx import failed: {exc}", file=sys.stderr)
        return 2

    document = Document(str(input_path))
    segments = list(iter_segments(document))
    chunks = list(iter_chunks(segments, args.chunk_chars, args.overlap_chars))

    with (outdir / "segments.jsonl").open("w", encoding="utf-8") as f:
        for row in segments:
            f.write(json.dumps(row, ensure_ascii=False) + "\n")

    with (outdir / "chunks.jsonl").open("w", encoding="utf-8") as f:
        for row in chunks:
            f.write(json.dumps(row, ensure_ascii=False) + "\n")

    paragraph_count = sum(1 for row in segments if row["kind"] == "paragraph")
    table_row_count = sum(1 for row in segments if row["kind"] == "table_row")
    total_chars = sum(row["char_count"] for row in segments)
    manifest = {
        "input_path": str(input_path),
        "output_dir": str(outdir),
        "generated_at_utc": dt.datetime.now(dt.timezone.utc).isoformat(),
        "file_size_bytes": os.path.getsize(input_path),
        "segment_count": len(segments),
        "paragraph_count": paragraph_count,
        "table_row_count": table_row_count,
        "total_text_chars": total_chars,
        "chunk_count": len(chunks),
        "chunk_chars": args.chunk_chars,
        "overlap_chars": args.overlap_chars,
    }

    with (outdir / "manifest.json").open("w", encoding="utf-8") as f:
        json.dump(manifest, f, indent=2, ensure_ascii=False)

    print(json.dumps(manifest, ensure_ascii=False, separators=(",", ":")))
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```


---

## Inlined file: `scripts/extract_pdf.py`

```python
#!/usr/bin/env python3
"""Deterministic local PDF extraction pipeline for the documents skill.

Uses the poppler command-line tools in the runtime image (pdfinfo, pdftotext,
pdfimages, pdftoppm), so it needs no Python PDF library.

Outputs:
- manifest.json
- pages.jsonl
- chunks.jsonl
- renders/page-XXXX.png (optional)
- render_index.json (optional)
"""

from __future__ import annotations

import argparse
import datetime as dt
import json
import os
import re
import shutil
import subprocess
import sys
from pathlib import Path
from typing import Iterable


def parse_page_ranges(raw: str, page_count: int) -> list[int]:
    pages: set[int] = set()
    for token in raw.split(","):
        token = token.strip()
        if not token:
            continue
        if "-" in token:
            start_s, end_s = token.split("-", 1)
            start = int(start_s)
            end = int(end_s)
            if start > end:
                start, end = end, start
            for page in range(start, end + 1):
                if 1 <= page <= page_count:
                    pages.add(page)
        else:
            page = int(token)
            if 1 <= page <= page_count:
                pages.add(page)
    return sorted(pages)


def normalize_text(text: str) -> str:
    text = text.replace("\x00", "")
    # Compact excessive blank lines while preserving paragraph boundaries.
    text = re.sub(r"\n{3,}", "\n\n", text)
    return text.strip()


def iter_chunks(
    pages: list[dict], chunk_chars: int, overlap_chars: int
) -> Iterable[dict]:
    chunk_id = 1
    i = 0
    while i < len(pages):
        start_page = pages[i]["page"]
        buf: list[str] = []
        end_page = start_page
        char_count = 0
        j = i
        while j < len(pages):
            page_text = pages[j]["text"]
            if not page_text:
                j += 1
                end_page = pages[j - 1]["page"]
                continue
            extra = len(page_text) + (2 if buf else 0)
            if buf and char_count + extra > chunk_chars:
                break
            if buf:
                buf.append("\n\n")
            buf.append(page_text)
            char_count += extra
            end_page = pages[j]["page"]
            j += 1
        text = "".join(buf).strip()
        if text:
            yield {
                "chunk_id": chunk_id,
                "start_page": start_page,
                "end_page": end_page,
                "char_count": len(text),
                "text": text,
            }
            chunk_id += 1
        if j >= len(pages):
            break
        # Move forward with overlap by characters.
        if overlap_chars <= 0:
            i = j
            continue
        rewind = 0
        k = j - 1
        while k >= i and rewind < overlap_chars:
            rewind += len(pages[k]["text"])
            k -= 1
        i = max(i + 1, k + 1)


def choose_render_pages(
    pages: list[dict], explicit_pages: list[int] | None, max_pages: int
) -> list[int]:
    if explicit_pages is not None:
        return explicit_pages[:max_pages]
    selected: list[int] = []
    for row in pages:
        low_text = row["char_count"] < 80
        image_rich = row["image_count"] > 0
        if low_text or image_rich:
            selected.append(row["page"])
        if len(selected) >= max_pages:
            break
    return selected


POPPLER_TOOLS = ("pdfinfo", "pdftotext", "pdfimages", "pdftoppm")


def poppler(*args: str) -> str:
    return subprocess.run(
        args, check=True, capture_output=True, text=True, errors="replace"
    ).stdout


def page_count(path: Path) -> int:
    for line in poppler("pdfinfo", str(path)).splitlines():
        if line.startswith("Pages:"):
            return int(line.split(":", 1)[1])
    raise ValueError("pdfinfo reported no page count")


def page_texts(path: Path, count: int, layout: bool) -> list[str]:
    # pdftotext ends every page with a form feed.
    args = ["pdftotext", "-enc", "UTF-8"] + (["-layout"] if layout else []) + [str(path), "-"]
    texts = poppler(*args).split("\f")
    return [texts[index] if index < len(texts) else "" for index in range(count)]


def image_counts(path: Path) -> dict[int, int]:
    """Images per 1-indexed page from `pdfimages -list`, leaving out the soft
    masks and stencil masks that accompany some images."""
    counts: dict[int, int] = {}
    for line in poppler("pdfimages", "-list", str(path)).splitlines()[2:]:
        fields = line.split()
        if len(fields) > 2 and fields[0].isdigit() and fields[2] == "image":
            page = int(fields[0])
            counts[page] = counts.get(page, 0) + 1
    return counts


def main() -> int:
    parser = argparse.ArgumentParser(description="Extract text and page renders from a PDF.")
    parser.add_argument("--input", required=True, help="PDF path")
    parser.add_argument("--outdir", required=True, help="Output directory")
    parser.add_argument(
        "--chunk-chars",
        type=int,
        default=3500,
        help="Approximate max chars per text chunk (default: 3500)",
    )
    parser.add_argument(
        "--overlap-chars",
        type=int,
        default=300,
        help="Approximate chunk overlap in chars (default: 300)",
    )
    parser.add_argument(
        "--render-pages",
        default="",
        help="1-indexed pages/ranges to render, e.g. '1,3-5'. Default auto-selects pages.",
    )
    parser.add_argument(
        "--max-render-pages",
        type=int,
        default=8,
        help="Max rendered pages (default: 8)",
    )
    parser.add_argument(
        "--dpi",
        type=int,
        default=180,
        help="Render DPI for pdftoppm (default: 180)",
    )
    parser.add_argument(
        "--layout",
        action="store_true",
        help="Keep each page's columns side by side in the text, for searching and "
        "quoting; use rendered pages to read layout.",
    )
    args = parser.parse_args()

    input_path = Path(args.input).expanduser().resolve()
    outdir = Path(args.outdir).expanduser().resolve()
    outdir.mkdir(parents=True, exist_ok=True)

    if not input_path.exists():
        print(f"error: input does not exist: {input_path}", file=sys.stderr)
        return 2
    with input_path.open("rb") as f:
        # PDF readers accept a byte-order mark and whitespace before the header.
        header = f.read(1024).lstrip(b"\xef\xbb\xbf \t\r\n")
    if not header.startswith(b"%PDF-"):
        print(f"error: input is not a PDF: {input_path}", file=sys.stderr)
        return 2

    missing = [tool for tool in POPPLER_TOOLS if shutil.which(tool) is None]
    if missing:
        print(f"error: missing poppler tools: {', '.join(missing)}", file=sys.stderr)
        return 2

    try:
        count = page_count(input_path)
        texts = page_texts(input_path, count, args.layout)
        images = image_counts(input_path)
    except (subprocess.CalledProcessError, ValueError) as exc:
        detail = getattr(exc, "stderr", "") or exc
        print(f"error: could not read PDF: {detail}", file=sys.stderr)
        return 2

    pages: list[dict] = []
    for idx in range(count):
        text = normalize_text(texts[idx])
        pages.append(
            {
                "page": idx + 1,
                "char_count": len(text),
                "image_count": images.get(idx + 1, 0),
                "has_text": bool(text),
                "text": text,
            }
        )

    pages_path = outdir / "pages.jsonl"
    with pages_path.open("w", encoding="utf-8") as f:
        for row in pages:
            f.write(json.dumps(row, ensure_ascii=False) + "\n")

    chunks = list(iter_chunks(pages, args.chunk_chars, args.overlap_chars))
    chunks_path = outdir / "chunks.jsonl"
    with chunks_path.open("w", encoding="utf-8") as f:
        for row in chunks:
            f.write(json.dumps(row, ensure_ascii=False) + "\n")

    explicit_pages = (
        parse_page_ranges(args.render_pages, len(pages)) if args.render_pages.strip() else None
    )
    render_pages = choose_render_pages(pages, explicit_pages, args.max_render_pages)
    render_artifacts: list[dict] = []
    render_errors: list[str] = []
    if explicit_pages is not None and len(explicit_pages) > len(render_pages):
        skipped = ",".join(str(page) for page in explicit_pages[len(render_pages):])
        render_errors.append(
            f"pages {skipped} not rendered: over --max-render-pages {args.max_render_pages}"
        )

    if render_pages:
        renders_dir = outdir / "renders"
        renders_dir.mkdir(parents=True, exist_ok=True)
        for page_num in render_pages:
            out_base = renders_dir / f"page-{page_num:04d}"
            page_range = ["-f", str(page_num), "-l", str(page_num)]
            try:
                poppler("pdftoppm", "-png", "-r", str(args.dpi), "-singlefile", *page_range,
                        str(input_path), str(out_base))
            except subprocess.CalledProcessError as exc:
                render_errors.append(f"pdftoppm failed on page {page_num}: {exc.stderr.strip()}")
                continue
            render_artifacts.append(
                {
                    "page": page_num,
                    "path": str(out_base) + ".png",
                }
            )

    if render_artifacts or render_errors:
        render_index = {
            "requested_pages": render_pages,
            "renders": render_artifacts,
            "errors": render_errors,
        }
        with (outdir / "render_index.json").open("w", encoding="utf-8") as f:
            json.dump(render_index, f, indent=2, ensure_ascii=False)

    total_chars = sum(row["char_count"] for row in pages)
    text_pages = sum(1 for row in pages if row["has_text"])
    empty_pages = len(pages) - text_pages
    now = dt.datetime.now(dt.timezone.utc).isoformat()
    manifest = {
        "input_path": str(input_path),
        "output_dir": str(outdir),
        "generated_at_utc": now,
        "file_size_bytes": os.path.getsize(input_path),
        "page_count": len(pages),
        "text_pages": text_pages,
        "empty_text_pages": empty_pages,
        "total_text_chars": total_chars,
        "chunk_count": len(chunks),
        "chunk_chars": args.chunk_chars,
        "overlap_chars": args.overlap_chars,
        "rendered_pages": [r["page"] for r in render_artifacts],
        "render_errors": render_errors,
    }
    with (outdir / "manifest.json").open("w", encoding="utf-8") as f:
        json.dump(manifest, f, indent=2, ensure_ascii=False)

    print(json.dumps(manifest, ensure_ascii=False, separators=(",", ":")))
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```


---

## Inlined file: `scripts/extract_xlsx.py`

```python
#!/usr/bin/env python3
"""Deterministic local XLSX extraction pipeline for the documents skill.

Outputs:
- manifest.json
- rows.jsonl
- chunks.jsonl
"""

from __future__ import annotations

import argparse
import datetime as dt
import json
import os
import re
import sys
from pathlib import Path
from typing import Iterable


def normalize_cell_value(value: object) -> str:
    if value is None:
        return ""
    if isinstance(value, float):
        text = format(value, "g")
    else:
        text = str(value)
    text = text.replace("\x00", "")
    text = re.sub(r"\s+", " ", text)
    return text.strip()


def parse_sheet_names(raw: str) -> list[str]:
    out: list[str] = []
    for token in raw.split(","):
        value = token.strip()
        if value and value not in out:
            out.append(value)
    return out


def iter_chunks(rows: list[dict], chunk_chars: int, overlap_chars: int) -> Iterable[dict]:
    chunk_id = 1
    i = 0
    while i < len(rows):
        sheet_name = rows[i]["sheet"]
        start_row = rows[i]["row_index"]
        buf: list[str] = []
        end_row = start_row
        char_count = 0
        j = i
        while j < len(rows):
            if rows[j]["sheet"] != sheet_name and buf:
                break
            row_text = rows[j]["text"]
            extra = len(row_text) + (1 if buf else 0)
            if buf and char_count + extra > chunk_chars:
                break
            if buf:
                buf.append("\n")
            buf.append(row_text)
            char_count += extra
            end_row = rows[j]["row_index"]
            j += 1

        text = "".join(buf).strip()
        if text:
            yield {
                "chunk_id": chunk_id,
                "sheet": sheet_name,
                "start_row": start_row,
                "end_row": end_row,
                "char_count": len(text),
                "text": text,
            }
            chunk_id += 1

        if j >= len(rows):
            break

        if overlap_chars <= 0:
            i = j
            continue

        rewind = 0
        k = j - 1
        while k >= i and rewind < overlap_chars and rows[k]["sheet"] == sheet_name:
            rewind += len(rows[k]["text"])
            k -= 1
        i = max(i + 1, k + 1)


def main() -> int:
    parser = argparse.ArgumentParser(description="Extract deterministic text from XLSX files.")
    parser.add_argument("--input", required=True, help="XLSX path")
    parser.add_argument("--outdir", required=True, help="Output directory")
    parser.add_argument(
        "--sheet-names",
        default="",
        help="Optional comma-separated sheet names to include",
    )
    parser.add_argument(
        "--chunk-chars",
        type=int,
        default=3000,
        help="Approximate max chars per text chunk (default: 3000)",
    )
    parser.add_argument(
        "--overlap-chars",
        type=int,
        default=250,
        help="Approximate chunk overlap in chars (default: 250)",
    )
    args = parser.parse_args()

    input_path = Path(args.input).expanduser().resolve()
    outdir = Path(args.outdir).expanduser().resolve()
    outdir.mkdir(parents=True, exist_ok=True)

    if not input_path.exists():
        print(f"error: input does not exist: {input_path}", file=sys.stderr)
        return 2
    if input_path.suffix.lower() != ".xlsx":
        print(f"error: input is not a .xlsx file: {input_path}", file=sys.stderr)
        return 2

    try:
        import openpyxl  # type: ignore
    except Exception as exc:  # pragma: no cover
        print(f"error: openpyxl import failed: {exc}", file=sys.stderr)
        return 2

    workbook = openpyxl.load_workbook(
        filename=str(input_path),
        read_only=True,
        data_only=True,
    )

    requested_sheets = parse_sheet_names(args.sheet_names)
    available_sheet_names = [ws.title for ws in workbook.worksheets]
    if requested_sheets:
        sheet_names = [name for name in requested_sheets if name in available_sheet_names]
    else:
        sheet_names = available_sheet_names

    rows: list[dict] = []
    sheet_summaries: list[dict] = []
    for worksheet in workbook.worksheets:
        if worksheet.title not in sheet_names:
            continue
        non_empty_rows = 0
        for row_index, row in enumerate(worksheet.iter_rows(values_only=True), start=1):
            values = [normalize_cell_value(cell) for cell in row]
            values = [value for value in values if value]
            if not values:
                continue
            text = " | ".join(values)
            rows.append(
                {
                    "sheet": worksheet.title,
                    "row_index": row_index,
                    "non_empty_cells": len(values),
                    "char_count": len(text),
                    "values": values,
                    "text": text,
                }
            )
            non_empty_rows += 1
        sheet_summaries.append(
            {
                "sheet": worksheet.title,
                "non_empty_rows": non_empty_rows,
            }
        )

    chunks = list(iter_chunks(rows, args.chunk_chars, args.overlap_chars))

    with (outdir / "rows.jsonl").open("w", encoding="utf-8") as f:
        for row in rows:
            f.write(json.dumps(row, ensure_ascii=False) + "\n")

    with (outdir / "chunks.jsonl").open("w", encoding="utf-8") as f:
        for row in chunks:
            f.write(json.dumps(row, ensure_ascii=False) + "\n")

    total_chars = sum(row["char_count"] for row in rows)
    manifest = {
        "input_path": str(input_path),
        "output_dir": str(outdir),
        "generated_at_utc": dt.datetime.now(dt.timezone.utc).isoformat(),
        "file_size_bytes": os.path.getsize(input_path),
        "sheet_count": len(sheet_summaries),
        "requested_sheet_names": requested_sheets,
        "included_sheet_names": sheet_names,
        "missing_requested_sheets": [
            name for name in requested_sheets if name not in available_sheet_names
        ],
        "non_empty_row_count": len(rows),
        "total_text_chars": total_chars,
        "chunk_count": len(chunks),
        "chunk_chars": args.chunk_chars,
        "overlap_chars": args.overlap_chars,
        "sheets": sheet_summaries,
    }

    with (outdir / "manifest.json").open("w", encoding="utf-8") as f:
        json.dump(manifest, f, indent=2, ensure_ascii=False)

    print(json.dumps(manifest, ensure_ascii=False, separators=(",", ":")))
    return 0


if __name__ == "__main__":
    raise SystemExit(main())
```


---

## Inlined file: `skill.yaml`

```yaml
name: documents
title: "Documents"
description: "Read, write and revise documents, PDFs, spreadsheets and presentations, with findings tied to the source and an editable source kept for later changes."
category: "Work and knowledge"
include_in_prompt: true
availability:
  confidential_vm: true
```


---

## Inlined file: `spreadsheet/GUIDE.md`

```markdown
# Spreadsheets

- A workbook (`.xlsx`) is generated with the preinstalled `openpyxl` library from a generator script. Change the generator and regenerate the file, never the binary directly.

## Pick the route for the task

- Create a workbook, or edit one with formulas and formatting, through `openpyxl`.

- Take a quick look at an existing sheet with `muse.read`, which shows it as paged Markdown. That view carries no cell coordinates, so never plan edits from it.

- Read a workbook's model, formulas and their values, with two `load_workbook` passes as the [formula guide](/opt/muse/skills/documents/spreadsheet/references/formulas.md) explains.

- Move bulk or messy tabular data in or out with Python's standard `csv` module. Install pandas with `pip install --break-system-packages pandas` only when a task genuinely needs it.

- Read the [workbook design guide](/opt/muse/skills/documents/spreadsheet/references/visual.md) for structure, number formats and model conventions, and the [formula guide](/opt/muse/skills/documents/spreadsheet/references/formulas.md) for formulas, recalculation and editing an existing workbook.

- Read the shared [chart guide](/opt/muse/assets/artifacts/references/charts.md) when the workbook plots data.

## Meet these requirements

- Set a non-empty `workbook.properties.title`.

- Fill the workbook only from the build's gathered content. A value you do not have stays a blank cell or becomes a question, never an invented number.

- Write formulas, never precomputed results: `sheet["B10"] = "=SUM(B2:B9)"`, not a total computed in Python. The sheet must recalculate when its inputs change.

- Follow the user's spec literally: their exact tab names, exact column headers and the formula they spelled out. A redesign that computes something else fails, however elegant.

- Document assumptions and hardcoded numbers where the reader will see them, in a cell comment or an adjacent labeled cell. Cite the real source when one exists and say plainly when a number came from the user.

- Give a workbook made for someone to fill in a short legend naming the cells to edit and one example row of realistic values. Never add an example row to a file you were asked to edit.

## Run the scripts

- `/opt/muse/assets/artifacts/scripts/recalc_xlsx.py` recalculates the workbook in place through headless LibreOffice and reports every formula error as JSON. Run it whenever the file contains formulas. It exits 0 even when it reports `errors_found`, so read the JSON, not the exit code.

- `/opt/muse/assets/artifacts/scripts/validate_xlsx.py` reads the workbook back and checks archive integrity, sheet parts, populated-cell counts and that no cell carries two values. Do not deliver a link while it fails. A CSV output gets no reader check.

## Verify before delivery

- Run `recalc_xlsx.py` when formulas exist, then `validate_xlsx.py`, then inspect the important sheets and print layout using the [artifact verification guide](/opt/muse/assets/artifacts/references/verification.md). Deliver with zero formula errors.

- A clean recalculation proves the formulas evaluate, not that they are right. Spot-check two or three formulas against the values you expect before building out a grid.
```


---

## Inlined file: `spreadsheet/references/formulas.md`

```markdown
# Formulas, recalculation and editing existing workbooks

## Recalculate after every save

- `openpyxl` writes a formula as a bare string with no cached value. Until a real engine recalculates the file, every formula cell reads back empty to previewers, pandas and `load_workbook(data_only=True)`, so the user sees a blank deliverable.

- After every save that touches formulas, run:

```sh
python3 "/opt/muse/assets/artifacts/scripts/recalc_xlsx.py" output.xlsx
```

- It rewrites the file in place and returns JSON with `status` (`success` or `errors_found`), `total_formulas`, `total_errors` and an `error_summary` naming the error cells.

- The summary lists at most 100 locations per error type and reports the rest in `locations_truncated`, so trust `total_errors`, not the length of the list.

- `errors_found` still exits 0. An `error` key in place of `status` means nothing was recalculated.

- Never deliver while it reports errors. Never blame a pre-existing error without proving it: load the original with `data_only=True` and look at that cell first.

- A workbook that links to another file is a special case. The linked file is not on this machine, so the cached values of the linked cells are the only data present. An `openpyxl` re-save strips them and recalculation turns each one into an error.

- The recalc script refuses such a file unless you pass `--force`. Copy the linked cells' values out before saving over them.

## Choose formulas that survive

- The engine that recalculates here is LibreOffice, which implements fewer functions than Excel. A function it cannot evaluate ships as a literal `#NAME?`.

- Prefer the classic set: `SUM`, `SUMIFS`, `INDEX`, `MATCH`, `IFERROR`, `SUMPRODUCT` and functions of their generation.

- Newer functions are stored with a prefix in the XML, and `openpyxl` writes your string verbatim. Write `_xlfn.TEXTJOIN`, `_xlfn.CONCAT`, `_xlfn.IFS`, `_xlfn.SWITCH`, `_xlfn.MAXIFS` and `_xlfn.MINIFS`. Written bare, each one yields `#NAME?`.

- Never use the spilling array functions `XLOOKUP`, `XMATCH`, `SORT`, `FILTER`, `UNIQUE` or `SEQUENCE`. An `openpyxl`-written file carries no spill metadata, so only the top-left cell gets a value and the recalculation gate reads the truncated result as zero errors.

- Use `INDEX` and `MATCH` for lookups. Sort, filter and de-duplicate in Python before writing cells.

- Quote a sheet name that contains a space in a cross-sheet reference, as in `='Assumptions Inputs'!$B$5`. Unquoted, it evaluates to an error.

## Avoid openpyxl traps

- Reading a model takes two loads. `data_only=True` gives cached values with the formulas gone, and the default gives formula strings with no values. One pass cannot give both.

- A `data_only=True` workbook has no formulas left, so saving it replaces every formula with a literal.

- `data_only=True` on a file `openpyxl` just wrote returns `None` everywhere, so recalculate first. A formula whose result is an empty string also reads back as `None`, so `None` alone proves nothing.

- In a merged range, write only the top-left cell. Every other cell in the range is read-only.

- An `.xlsm` loses its macros unless you load it with `keep_vba=True`.

## Edit an existing workbook

- The file's own conventions override every guideline here.

- Find its designated input cells first, usually marked by a distinct font color, fill or shading. Write only there and leave every existing formula untouched.

- Match the existing number formats and fonts rather than restyling.
```


---

## Inlined file: `spreadsheet/references/visual.md`

```markdown
---
description: Visual rules for spreadsheets. Titles, hierarchy, alignment, number formats, deterministic charts, and the workbook validation a sheet must pass before delivery.
---

# Spreadsheet visual guidance

- Follow the visual direction in `verbatim_request` and the parent conversation. It overrides every default below.

- Make each visual choice because it fits this workbook, not because it is the easiest template. Watch for the generic defaults: one accent color everywhere, a single font doing all the work, no difference between title and body, and emoji used as icons.

- Do not apply a saved PDF theme unless the user asked for that styling.

- Use a visible title, a clear hierarchy, consistent spacing and restrained color. Give tables readable headers, stable alignment and number formats that suit their data.

- Generate charts, plots and other factual graphics deterministically from their source data.

## Validate the workbook

- Read the workbook back before returning its link:

```sh
# Your build task names `project_dir`. Use it, not a hardcoded `your_files`
# path: an artifact built under a goal lives in that goal's `files/` directory.
# Write the leading `~/` of `project_dir` as `$JARVIS_HOME/`: the shell leaves
# a tilde literal inside quotes, so `"~/workspace/..."` builds into a directory
# literally named `~`.
DIR="$JARVIS_HOME/<project_dir from the build task, without its leading ~/>"
python3 "/opt/muse/assets/artifacts/scripts/validate_xlsx.py" \
  "$DIR/<file_name>.xlsx" --json-out "$DIR/.src/validate/xlsx.json"
```

- It exits non-zero on a file that is not a real workbook, a corrupt archive or a workbook whose sheets are all empty. Fix the file and run it again, and do not deliver a link while it fails.

- Pass `--allow-empty` when the request is a blank template.

- Quote its sheet, cell and formula counts in your summary. A CSV output gets no reader check.

## Follow financial-model conventions

- Use these defaults for models and calculators unless the user says otherwise or an existing file already does something else:
  - Color code by role: blue text for hardcoded inputs and scenario levers, black for formulas, green for links to another sheet, red for links to another file, and yellow fill for key assumptions and the cells the user should fill in.
  - Format currency as `$#,##0` and name the unit in the header, as in `Revenue ($mm)`. Show negatives in parentheses and zeros as a dash with `$#,##0;($#,##0);-`.
  - Format percentages as `0.0%` and store them as fractions. `0.15` renders 15.0%, while storing `15` renders 1500.0%.
  - Format valuation multiples as `0.0x`, and store years as text so `2024` never renders as `2,024`.
  - Put every assumption in its own labeled cell and reference it from the formulas that use it: `=B5*(1+$B$6)`, never `=B5*1.05`.
  - Keep formulas consistent across every projection period. A lone hand-edited cell mid-row is the most common silent error.
  - Guard every denominator that can be zero.
  - Use one professional font throughout. The environment ships Liberation Sans and Liberation Serif as the Arial and Times stand-ins.
```
