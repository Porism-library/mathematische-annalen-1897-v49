# Notes: baur-1897

Ludwig Baur, "Ueber den Zusammenhang zwischen der Dedekind-Weber'schen Normalbasis und dem
Hensel'schen absoluten Fundamentalsystem", printed pages 73-82, PDF 77-86.

## What was done

- Pass 1: read every page image with the OCR text beside it; manifest in `manifest.md`.
- Pass 2: wrote `source/entries/baur-1897.ptx` from the OCR prose, checked against zooms
  (300 dpi for every paragraph and display, 450-600 dpi for doubtful subscripts and glyphs).
  Every display was read from the image. Zooms are in `zoom/`.
- Pass 3: `./scan validate`: clean, every reference has its target.
- Displays per page, scan and file: PDF 77: 3, 78: 6, 79: 6, 80: 6, 81: 1, 82: 7, 83: 5,
  84: 3, 85: 5, 86: 2 (44 in all). Equations (1)-(20) all present with `number="yes"`.
- No macros added; no figures; nothing unreadable.

## Structure

- Byline "Von Ludwig Baur in Darmstadt." in a comment above `<author>` (conventions).
- Sections I-IV: `section` with empty `title`, ids `baur-1897-sec-1` ... `-4`.
- Five statements the text calls "Satz" are `theorem` blocks without a printed heading
  (PreTeXt adds "Theorem n"): PDF 79 (italic), PDF 81 two (printed **upright**, not italic;
  marked up as theorems because the text calls them "dieser Satz" / "Die Umkehrung dieses
  Satzes" and refers to the second as "S. 77"), PDF 82 (italic), PDF 85 (italic).
- The proof after the PDF 79 theorem ("Um dies einzusehen ... so ist unser Satz bewiesen")
  has no printed "Beweis" and is kept as plain paragraphs; likewise "Der Beweis ergiebt sich
  ..." (PDF 81) is a plain paragraph.
- The two partly-italic paragraphs on PDF 81 ("Die ganze Function y sei ...", "Dann darf und
  soll ...") are an assumption in running text: plain paragraphs with `em` on the italic runs.
- "Darmstadt, August 1896." is a closing paragraph of section IV.

## Renumbered divisions

| printed | PreTeXt | xml:id |
|---|---|---|
| I. | 1 | baur-1897-sec-1 |
| II. | 2 | baur-1897-sec-2 |
| III. | 3 | baur-1897-sec-3 |
| IV. | 4 | baur-1897-sec-4 |

References "unter I. und III." (PDF 84) and "Nr. I" (PDF 85) are `xref text="custom"` with
the printed label.

## Page references

- "des Satzes S. 75" (PDF 82) -> `baur-1897-thm-normalbasis` (theorem on PDF 79).
- "nach S. 77" (PDF 82) -> `baur-1897-thm-converse` (the "Umkehrung" on PDF 81). It could
  also mean the theorem just before it on the same page; the converse is the one about forms
  not divisible by x_1, x_2, which is what the sentence uses. Reviewer check.
- "S. 168" (PDF 85 footnote) is a page of Crelle's Journal, not of this book: plain text.

## Multi-line displays with one label (typographic difference)

The original centres one label against a group of lines; PreTeXt puts it on one `mrow`:
(13) on the first of two lines (PDF 81); (17) on the dotted row (PDF 83); (18) on the
second of four (PDF 84); (20) on the dotted row (PDF 86). Rows of dots are written as
`\cdots\cdots...`.

## Looks wrong in the original (kept as printed, each confirmed on a zoom)

- PDF 78: the determinant prints ϑ_{ik} (script theta), the lines below δ_{ik}; and the
  index range is "i, k = 0, 1, 2, ..., n".
- PDF 79: first line of the ω̄ display, "ω_1 = ω_1 · x̄^{r_1} = 1": the first ω_1 has no bar
  (zoom `p79om`).
- PDF 79: "ω̄_1, ω̄_2, ..., ω̄_α": the last subscript is α, not n (zoom `p79e`).
- PDF 82: "(1/x_2^{ρ-e_i}) u_i(x_1, x_2) = u_i": u_i on both sides, no distinction.
- PDF 85: "ȳ_i = y_i x̄^{r(i-1) ϱ_i}": no sign between r(i−1) and ϱ_i (zoom `p85e`); a minus
  may be missing, but none is printed.

## Faint or broken marks (sensible reading, comment in the file)

- PDF 77: italic "von" in "Functionen von x" has a broken o (reads "vcn"); read "von".
- PDF 78: a speck before "ȳ = y · x̄^r" in (3), and one after x̄ in ȳ/x̄: not symbols.

## Glyph judgments for the reviewer

- **ν or v** (conventions: not settled, flag each): PDF 84 footnote **), "S(y^{νi})" and
  "y^{νi}"; PDF 85 (19), "S(ȳ^{iν}) ≡ 0 (mod. X̄_i^ν)" and "(ν = 1, 2, ..., n)". Written
  `\nu`; the glyph is a heavy v-shape, no Latin v in mathematics nearby to compare.
- **r_2 in (20)**, PDF 86: exponent of the first row "x^{r_2 - 2}": the subscript is worn;
  its shape (wider, with a foot) matches 2 rather than the narrow 1 of X_1 (zoom `p86d`).
- **a_{22}, a_{32}, a_{n2}** in μ_2 of (17), PDF 83: worn, read 22/32/n2 (zoom `p83e`).
- **ϱ_i** in "X̄_i = X_i x̄^{ϱ_i}" (PDF 85): the i sits almost level with ϱ; read as a subscript.
- (9), PDF 80: numerator x_2 is worn but reads 2.

## Conventions to add

- ϱ (the curly rho of this typeface) is written `\rho` (plain form).
- ≦ (double bar, PDF 78 and 81) is written `\leq`, as conventions already do for the single bar.
- =|= (not-equal with a vertical stroke, PDF 78) is written `\neq`.
- The multiplication point, printed sometimes raised and sometimes on the baseline
  ("x̄^r . y", "λ . x̄^ρ"), is written `\cdot` throughout.
- "(mod. X)" keeps the printed period: `(\text{mod.}\ X)` rather than `\pmod`.
- Names set letter-spaced (Dedekind, Weber, Hensel, Riemann, Newton) are plain text;
  letter-spaced ordinary words in the text (Normalbasis in the theorems) are `em`.
- Fraktur o for Dedekind-Weber's systems: `\mathfrak{o}`, `\bar{\mathfrak{o}}`.

## Other choices

- Footnote **) on PDF 84 is marked inside the first line of display (18); PreTeXt has no
  footnote inside mathematics, so the `fn` follows the display (comment in the file).
- Line-end "Riemann-" / "schen" (PDF 83) joined as "Riemann'schen", following the entry's
  "Riemann'scher" (PDF 86); "Hensel-" / "schen" (PDF 80) joined as "Hensel'schen", following
  the title and PDF 83.
- The display "p = (r_2 − 1) + ⋯ + (r_n − 1)" (PDF 83) stands to the right between "bilden
  die" and "Functionen"; kept as a display at that place.
- Titles: the Dedekind-Weber paper is `articletitle`, Crelle's Journal, Math. Ann. and
  "Acta. math." (printed with that period) are `pubtitle`; the Baur note "Zur Theorie der
  algebraischen Functionen" is printed in quotation marks and kept as `q`.
