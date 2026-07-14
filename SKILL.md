---
name: pdf-to-editable-word-layout
description: Convert PDF files into editable Microsoft Word (.docx) documents while preserving the original page layout, headings, paragraphs, tables, images, headers, footers, page numbers, and approximate typography. Use when the user asks Codex or Antigravity to convert PDF to Word, OCR a scanned PDF, recreate a PDF as editable text, preserve the original formatting, or batch-convert PDF documents to DOCX.
---

# PDF To Editable Word With Original Layout

## Objective

Convert one or more PDF files into editable `.docx` files with these priorities:

1. The text must be selectable and editable in Microsoft Word.
2. The page structure and visual layout should remain as close to the PDF as reasonably possible.
3. Tables must be recreated as real Word tables whenever possible.
4. Images, diagrams, logos, signatures, stamps, headers, footers, and page numbers must be retained.
5. Scanned pages must be processed with OCR.
6. The final document must be checked before delivery.

Do not simply insert every PDF page as a full-page image unless the user explicitly requests an image-only Word file.

## Important Limitation

Exact pixel-perfect conversion from PDF to editable Word is not always possible because PDF stores content by visual position while Word uses flowing document structure.

For complex layouts, preserve the following in priority order:

1. Correct and complete text
2. Correct reading order
3. Tables and form structure
4. Page breaks and section structure
5. Images and captions
6. Fonts, spacing, colors, and visual alignment

If a page cannot be made fully editable without significantly damaging its layout, use a hybrid approach:

- Recreate normal text and tables as editable Word content.
- Insert difficult diagrams, stamps, signatures, or decorative sections as cropped images.
- Do not hide conversion problems.

## Supported Input Types

Detect the PDF type before conversion.

### Type A: Digital PDF

The PDF already contains a selectable text layer.

Preferred method:

- Extract text, font information, coordinates, images, and page dimensions directly.
- Do not run OCR on clean digital text unless extraction is broken.

### Type B: Scanned PDF

The PDF pages are images without a usable text layer.

Preferred method:

- Render each page at 300 DPI or higher.
- Run OCR using the correct document language.
- Reconstruct paragraphs, tables, and page layout from OCR coordinates.

### Type C: Mixed PDF

Some pages contain digital text and other pages are scanned or have broken text.

Preferred method:

- Process each page independently.
- Use direct extraction for usable text pages.
- Use OCR only for pages or regions that need it.

## Languages

Default OCR languages:

- Thai: `tha`
- English: `eng`
- Thai and English mixed: `tha+eng`

If Thai OCR is required, verify that the Thai OCR language package is installed before processing.

Do not silently use English-only OCR for a Thai document.

## Input Discovery

Identify:

- Source PDF path
- Output folder
- Output filename
- OCR language
- Whether multiple PDFs must be processed
- Whether the user prioritizes editable structure or visual similarity

If the user gives only one PDF and no output path, use:

- Input: the supplied PDF
- Output: the same folder as the PDF
- Filename: `<original_name>_editable.docx`

Do not overwrite the original PDF.

If an output DOCX already exists, create a versioned filename such as:

- `<original_name>_editable_v2.docx`
- `<original_name>_editable_v3.docx`

## Privacy And Security

- Process files locally whenever possible.
- Do not upload confidential PDFs to public online conversion websites.
- Do not send document content to external AI or OCR services unless the user explicitly approves it.
- Preserve the original PDF unchanged.
- Use a temporary working directory and remove temporary page images after successful completion.
- Never delete the source PDF.

## Environment Check

Before conversion, inspect the available environment and use the best installed tools.

Preferred tools:

- Python 3
- PyMuPDF (`fitz`) for PDF inspection, rendering, text blocks, images, and coordinates
- `pdfplumber` for text and table inspection
- `python-docx` for DOCX creation
- `Pillow` for image processing
- Tesseract OCR with Thai and English language data
- OCRmyPDF when a searchable intermediate PDF is helpful
- LibreOffice headless for DOCX rendering or format validation
- Microsoft Word automation only when available and appropriate

Do not assume a tool is installed. Check first.

If a required dependency is missing:

1. Report the missing dependency clearly.
2. Install it only when installation is permitted.
3. Prefer local, open-source tools.
4. Continue with the best available fallback.
5. Do not claim success if OCR or layout reconstruction was skipped.

## Recommended Processing Pipeline

### Step 1: Inspect The PDF

For every page, collect:

- Page width and height
- Rotation
- Presence and quality of text layer
- Number of text blocks
- Font names and sizes
- Images
- Vector graphics
- Tables or form-like structures
- Header and footer regions
- Columns
- Page numbers
- Repeated elements

Classify each page as:

- `digital`
- `scanned`
- `mixed`
- `complex-layout`

Create a processing log with the classification for each page.

### Step 2: Determine Page Geometry

Match the Word document page size to the source PDF.

Preserve:

- Portrait or landscape orientation
- Page dimensions
- Margins
- Section breaks
- Page breaks

Use separate Word sections when the PDF changes page size or orientation.

### Step 3: Extract Or OCR Text

#### Digital pages

Extract text with:

- Bounding boxes
- Font size
- Font style
- Text color
- Reading order
- Line and paragraph grouping

Correct common PDF extraction problems:

- Broken words caused by line wrapping
- Extra spaces between Thai characters
- Missing spaces between English words
- Incorrect reading order in multi-column pages
- Repeated headers or footers inside body text
- Hyphenated English words split across lines
- Garbled Unicode or embedded-font text

#### Scanned pages

1. Render the page at 300–400 DPI.
2. Correct rotation and skew.
3. Improve contrast only when necessary.
4. Run OCR with bounding-box or layout data.
5. Reconstruct lines and paragraphs using coordinates.
6. Preserve Thai diacritics and vowel marks.
7. Flag low-confidence words for review.

Do not repeatedly OCR a page if the first result is already acceptable.

### Step 4: Reconstruct Reading Order

Determine the correct reading order before writing content into Word.

Handle:

- Single-column pages
- Two-column or multi-column pages
- Sidebars
- Text boxes
- Captions
- Footnotes
- Forms
- Tables mixed with normal paragraphs

Do not merge unrelated columns into one paragraph.

### Step 5: Recreate Document Styles

Create reusable Word styles rather than formatting every line independently.

Suggested styles:

- Document Title
- Heading 1
- Heading 2
- Heading 3
- Body Text
- Caption
- Table Text
- Header
- Footer
- Footnote
- Form Label
- Form Value

Map PDF typography to the closest installed Word font.

For Thai documents, prefer fonts with full Thai support, such as:

- TH Sarabun New
- Sarabun
- Noto Sans Thai
- Arial
- Tahoma

Do not embed or distribute font files.

If the exact PDF font is unavailable, use the closest compatible font and record the substitution.

### Step 6: Recreate Paragraph Layout

Preserve as closely as possible:

- Alignment
- Indentation
- Line spacing
- Paragraph spacing
- Bullets and numbering
- Bold, italic, underline, superscript, and subscript
- Text color
- Background shading
- Borders
- Tab stops

Avoid using spaces to simulate alignment when Word tabs, tables, or text boxes are more appropriate.

### Step 7: Recreate Tables

Detect tables using:

- Visible ruling lines
- Text alignment
- Repeated row and column positions
- Form fields
- Consistent cell boundaries

Recreate detected tables as actual Word tables.

Preserve:

- Row and column count
- Merged cells
- Cell alignment
- Borders
- Shading
- Header rows
- Repeated headers across pages
- Column widths
- Row heights where important

Do not convert a normal table into tab-separated plain text unless table reconstruction is impossible.

For difficult tables:

1. Attempt native Word table reconstruction.
2. Validate row and column alignment.
3. If the editable table is unusable, insert the table image and add an editable transcription below it only when helpful.
4. Record the fallback in the conversion report.

### Step 8: Insert Images And Graphics

Extract original images whenever possible instead of using screenshots.

Preserve:

- Image position
- Aspect ratio
- Crop
- Captions
- Text wrapping
- Borders
- Logos
- Signatures
- Stamps
- QR codes
- Charts
- Diagrams

Use cropped page regions only when the original object cannot be extracted separately.

For charts and diagrams, retain them as images unless reliable editable reconstruction is explicitly requested.

### Step 9: Headers, Footers, And Page Numbers

Identify repeated content near the top and bottom of pages.

Recreate as Word headers or footers when appropriate:

- Organization name
- Document title
- Logo
- Confidentiality label
- Document code
- Revision number
- Date
- Page number

Do not duplicate a header or footer inside the main document body.

### Step 10: Forms And Fixed Layout Pages

For forms, certificates, official letters, invoices, or highly positioned layouts:

- Use Word tables, tab stops, and text boxes to retain alignment.
- Keep field labels and values editable.
- Insert signatures, stamps, and seals as images.
- Use section-level page settings when required.

Avoid converting the entire page into one background image with invisible text because that creates an unstable and difficult-to-edit Word file.

### Step 11: Create The DOCX

Generate the DOCX with:

- Correct page size
- Correct orientation
- Appropriate margins
- Section breaks
- Page breaks
- Styles
- Editable paragraphs
- Editable tables
- Extracted images
- Headers and footers
- Page numbering

Save the initial result to a temporary DOCX before validation.

### Step 12: Validate The Result

The job is not complete immediately after creating the DOCX.

Check:

- DOCX opens without repair warnings.
- All PDF pages are represented.
- Text is editable.
- No major paragraphs are missing.
- Thai characters and tone marks are correct.
- Reading order is correct.
- Tables have the correct rows and columns.
- Images are not stretched.
- Headers and footers are not duplicated.
- Page orientation is correct.
- Page breaks are reasonable.
- No content is outside the printable area.
- The final page count is reasonably close to the PDF.

When LibreOffice or Microsoft Word is available:

1. Open or render the DOCX.
2. Export a temporary comparison PDF.
3. Compare the rendered pages with the source PDF.
4. Fix major differences.
5. Repeat only where meaningful.

### Step 13: Visual Comparison

For important or complex documents, render both the source PDF and converted DOCX to page images.

Compare:

- Page size
- Text block positions
- Table positions
- Image positions
- Missing content
- Overflow
- Clipping
- Unexpected blank pages

A pixel-perfect match is not required, but major visual drift must be fixed.

### Step 14: Final Output

Deliver:

- Final `.docx`
- Conversion report or log when problems were found
- Optional low-confidence OCR review list
- Optional comparison PDF when requested

Use output naming:

- `<original_name>_editable.docx`
- `<original_name>_conversion_report.txt`
- `<original_name>_ocr_review.csv`

## Quality Thresholds

The conversion is acceptable only when:

- At least 98% of normal body text is present for clean digital PDFs.
- OCR text is readable and usable for scanned PDFs.
- All pages are represented.
- Major headings are visually identifiable.
- Tables are structurally usable.
- Images and logos are present.
- No page is silently skipped.
- The output opens normally in Microsoft Word or LibreOffice Writer.

For OCR documents, do not report a numeric accuracy score unless it was actually measured against verified ground truth.

## Common OCR Corrections For Thai Documents

Check for:

- Missing tone marks
- Detached vowels
- Incorrect Sara Am
- Confusion between Thai digits and Arabic digits
- `1`, `I`, and `l`
- `0`, `O`, and Thai zero
- Broken abbreviations
- Spaces inserted inside Thai words
- Incorrect punctuation
- Dates and document numbers
- Currency values
- Decimal separators
- Tax identification numbers
- Page numbers
- Names of people and organizations

Do not automatically change uncertain names, codes, amounts, dates, or legal text without evidence.

Place uncertain text in the review log.

## Batch Conversion

When a folder contains multiple PDFs:

1. Discover all `.pdf` files recursively only if the user requests recursive processing.
2. Preserve the source folder structure inside the output folder.
3. Process each file independently.
4. Continue to the next file if one file fails.
5. Record success, warning, or failure for each file.
6. Do not overwrite existing DOCX files.
7. Produce a batch summary.

Suggested summary columns:

- Source PDF
- Output DOCX
- PDF type
- Page count
- OCR used
- Tables detected
- Warnings
- Status

## Failure Handling

### Encrypted PDF

- Attempt to open normally.
- If a password is required, stop processing that file.
- Report that the password is needed.
- Do not attempt to bypass encryption.

### Corrupted PDF

- Try a safe repair or re-save only if tools support it.
- Keep the original file unchanged.
- Record the error and any repaired copy.

### Unsupported Font Encoding

- Try alternate extractors.
- If text is garbled, OCR the affected page.
- Do not use garbled extraction in the final DOCX.

### OCR Tool Missing

- Do not pretend the scanned PDF was converted to editable text.
- Report the missing OCR dependency.
- Convert digital pages that can be processed.
- Mark scanned pages as incomplete.

### Extremely Complex Layout

Use the hybrid editable-layout method and report which parts remain image-based.

## Do Not Do

- Do not upload files to unknown online converters.
- Do not overwrite the source PDF.
- Do not claim pixel-perfect conversion when it was not achieved.
- Do not insert every page as an image and call it editable Word.
- Do not silently omit pages, tables, images, signatures, or footnotes.
- Do not run OCR on every page when a clean text layer already exists.
- Do not correct legal, financial, or personal data by guessing.
- Do not distribute font files.
- Do not leave temporary files in the source folder.
- Do not finish without opening or validating the DOCX.

## Completion Report

At completion, report:

- Source file
- Output file
- Number of pages
- PDF classification
- OCR language used
- Number of pages processed with OCR
- Number of tables recreated
- Font substitutions
- Pages requiring manual review
- Any content retained as images
- Validation performed
- Final status

Example:

```text
Conversion completed

Source: project_report.pdf
Output: project_report_editable.docx
Pages: 24
PDF type: Mixed
OCR: Thai + English
OCR pages: 7
Tables recreated: 12
Font substitution: TH SarabunPSK → TH Sarabun New
Manual review: Pages 8 and 19
Image-based elements: Signatures and official stamps
Validation: DOCX opened and rendered successfully
Status: Completed with minor warnings
```

## Definition Of Done

The task is complete only when:

- The DOCX exists.
- The DOCX opens successfully.
- The main text is editable.
- Every PDF page has been checked.
- Major layout elements are preserved.
- Tables and images are present.
- OCR warnings are reported.
- The final output path is provided.
