# Notes: reye-1897

Th. Reye, *Neue Eigenschaften des Strahlencomplexes zweiten Grades*, printed pp. 585–595,
PDF 589–599. The entry runs from the heading on PDF 589 to the dateline at the foot of
PDF 599. Morley's article begins on PDF 600.

## What was done

- Pass 1: read every page image beside the OCR (`./scan pagetext 589 599`). Manifest in
  `manifest.md`.
- Pass 2: transcribed the whole entry into `source/entries/reye-1897.ptx`. Prose comes from the
  OCR, checked against 300-dpi zooms of every paragraph. Mathematics (exponents of ∞,
  subscripts, the footnote's determinants) comes from the zooms, and doubtful exponents from
  600-dpi zooms. Page comments mark every printed page, 585–595.
- Pass 3: `./scan validate` reports clean, and every reference has its target.
- Display count: PDF 592 has 5 (in the footnote) and PDF 593 has 4, so 9 in all. The file has 9 `md`.
- No macros added, no figures, no references to other entries.

## Judgments for the reviewer

1. **Footnote with displays (PDF 592).** The footnote *) to the italic statement holds five
   numbered displays, (1)–(5). A PreTeXt `fn` cannot contain `md` (the schema refuses it).
   So the mark is printed as `<xref ref="reye-1897-fn-1" text="custom">*)</xref>`, and the
   footnote is an untitled `aside` (`reye-1897-fn-1`) that begins with "*)". The aside comes
   right after the paragraph that ends PDF 592, which is where the scan has the footnote. The
   two other footnotes (PDF 594, 595) are ordinary `fn`s. **Conventions to add:** how a
   footnote that contains displays is set (this entry uses a linked `aside`).
2. **Theorem (PDF 591–592).** The statement "Durch den quadratischen Strahlencomplex ist
   ..." is set indented in italic, with no heading. Following the standing rule it is a
   `theorem` (`reye-1897-satz`), so PreTeXt prints a heading "Theorem" that the original
   does not have. No proof is printed, and the argument that follows is plain paragraphs.
3. **ϰ (PDF 597, twice; plane names).** "die eine ϰ durch k" and "eine durch k gehende
   Ebene ϰ". The glyph is the Greek ϰ form with curled ends. It is smaller than, and shaped
   unlike, the italic x of PDF 593 (x₁, x₂, …), and it stands among the Greek plane names α, β.
   Written `\varkappa`. The conventions mark x / ϰ as not settled, so this is flagged for the reviewer.
4. **∞³ vs ∞⁸ (PDF 591, "die ∞³ zweifachen Punkte des Raumes").** The OCR's reading is
   ambiguous. A 600-dpi zoom matches the glyph to the 3 of "∞³ zweifache Punkte" lower on
   the same page, so it is read as 3.
5. **pubtitle.** "Crelle's Journal" and the short form "Crelle" (in "Crelle 82, S. 184"
   and the like), Sturm's "Liniengeometrie", and "Geometrie der Lage" are marked `pubtitle`.
6. **"C." abbreviations** ("C.-Kegel", "C.-Curve", "C.-Tetraeder", "C.-Strahl") are kept as
   printed. "8. St." (PDF 594) is kept as printed.
7. **Quotation marks** „Φ²-Gewebes" (PDF 590) and „Complextetraeder" (PDF 590, 596) are `<q>`.
8. **Italic words:** "Curve" (PDF 593) and "ihm" (PDF 595) are `<em>`. Letter-spaced names
   (Sturm, Battaglini), the letter-spaced "Am" (PDF 590) and "Strassburg" in the dateline are
   typography, so they are plain text.
9. **F_1^2, Φ_1^2.** The page sets the subscript 1 and superscript 2 slightly staggered.
   They are written `F_1^2`, `\Phi_1^2`.

## Faint or stray marks (kept at their sensible reading, comment in the file)

- PDF 589: "F²·System" has its hyphen printed high, like a dot. Read as a hyphen.
- PDF 591: a speck after "bewiesen sind:". Ignored.
- PDF 595: "conjugirten" has a damaged n with a speck above it. Read as conjugirten.
- PDF 595: a stray raised dot in "Polare F² · von Φ²". Not transcribed.
- PDF 596: a raised speck after "nur" ("nur˙ aus ∞⁸"). Not transcribed.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 594: "Die Kegel des quadratisches Complexes" (for quadratischen).
- PDF 595: "die Eckpunkte B, D aber auf deren Polare g₂". The sense and "von C und D" in
  the next sentence ask for C, D. Comment in the file.

## Not settled

Nothing unreadable. The one open question is the ϰ above (item 3).

## Renumbered divisions

None.

## Conventions to add

- A footnote containing displays: set the mark as an `xref` with `text="custom"` printing
  the mark, to an untitled `aside` placed after the paragraph that ends the footnote's
  page, beginning with the printed mark (reye-1897, PDF 592).
